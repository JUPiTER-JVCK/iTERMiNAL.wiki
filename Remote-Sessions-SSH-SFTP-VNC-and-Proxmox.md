# Remote Sessions: SSH, SFTP, VNC, and Proxmox

iTERMiNAL delegates SSH and SFTP authentication to macOS's system `ssh`, `sftp`, and `mosh` binaries rather than reimplementing SSH in Swift or storing server passwords. Saved connections store routing and display options only—no SSH passwords or private keys are ever saved by the app.

---

## Transports, saved connections, and routing guards

- **Three transports:** **SSH** (`ssh`), **Mosh** (`mosh`), and **Custom command** (a full user-supplied command line).
- **Per-connection options:** Port (default `22`), identity file (`-i`), initial directory (`cd <quoted> && exec $SHELL -l`), extra arguments, terminal profile (theme and font only), terminal type, IP family (`-4` / `-6`), compression (`-C`), keep-alive interval (`5–600` seconds), and port forwards.
- **Scripting and import safety:** `allowScriptedCommands` defaults to `false`, is never included in `.iterminal` exports, and is always cleared on import. Imported connections are also flagged with `confirmBeforeConnecting` so iTERMiNAL shows a one-time review prompt before the first connection.
- **Leading-`-` injection guard:** Across all transports, iTERMiNAL refuses any host or username starting with `-` so untrusted strings cannot smuggle options like `-oProxyCommand=…`.
- **`~/.ssh/config` defaults via `ssh -G`:** Before connecting, iTERMiNAL runs `ssh -G` (2-second timeout) to inspect your effective `~/.ssh/config` without opening a network connection. It fills in defaults only where OpenSSH is still at its built-in unset value:
  - `ServerAliveInterval=15` (if `0`)
  - `ConnectTimeout=10` (if `none` or `-1`)
  - `ConnectionAttempts=2` (if `1`; skipped during auto-reconnect)
- **Jump hosts (`-o ProxyJump=`):** Applies to SSH connections only. Accepts comma-separated `[user@]host[:port]` hops (with bracketed IPv6 literals like `[::1]:22`), capped at **5 hops** and **512 characters**. Rejects `none` as a hostname, leading `-`, quotes, `%` tokens, whitespace, and URLs. If a jump list is invalid, iTERMiNAL refuses to connect rather than falling back to a direct connection.
- **SSH Agent forwarding (4 modes):**
  1. **Use ssh_config** — Adds no agent-forwarding flags.
  2. **Never** — Passes `-o ForwardAgent=no`.
  3. **Ask each time** — Prompts before connecting (`-A` if approved, `-o ForwardAgent=no` if declined).
  4. **Always** — Passes `-A`.

---

## `ControlMaster` sign-in sharing and SFTP

When a terminal tab opens an SSH connection, iTERMiNAL can establish an OpenSSH `ControlMaster` socket so SFTP file browsing, listening-port scans, and on-demand tunnels reuse that live sign-in—including on password- or 2FA-authenticated hosts that cannot run unattended `BatchMode=yes` logins.

- **Control socket layout:** Sockets live in `<NSTemporaryDirectory()>/it-ssh` (`0700`, verified owned by your UID). Each socket filename is a 16-hex-character FNV-1a 64-bit hash of `username@host.lowercased():port` (full path capped at 86 bytes). Liveness is checked with `lstat` (`S_IFSOCK`, UID match) and `connect()`, removing stale sockets automatically.
- **SFTP (`SFTPFileSystemProvider`):** Drives `/usr/bin/sftp` with `-o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -b -`, adding `-i <path> -o IdentitiesOnly=yes` when an identity file is set and `-o ControlMaster=no -o ControlPath=<path>` when riding a live terminal tab's sign-in.
  - Timeouts: **30 seconds** for standard directory/metadata operations; **300 seconds** for file downloads and uploads.
  - **Safe uploads:** Stages uploads into `.iterminal-transfer-<UUID>/payload` (`chmod 700`) and publishes via SFTP hard link (`ln`) so collisions fail rather than silently overwriting an existing remote file.
  - Rejects paths containing `"`, `\n`, `\r`, or `\`.

![SFTP sign-in denied before opening a shared SSH session](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-denied.png)

![SFTP browsing via a shared SSH ControlMaster sign-in](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-shared.png)

---

## SSH keys, `ssh-copy-id`, shorthand expansion, and auto-reconnect

### SSH Keys and `ssh-copy-id` helper

- **Never reads private keys:** `SSHKeys` inspects only `.pub` files in `~/.ssh` (excluding `-cert.pub`, up to **50 entries**, **16,384 bytes** per file) and calls `stat` on the matching private key only to check existence and overly open permissions (`0o077`).
- Fingerprints come from `/usr/bin/ssh-keygen -l -f <pub>` and agent state from `/usr/bin/ssh-add -l` (5-second timeout each).
- Actions such as adding a key to the Apple Keychain (`ssh-add --apple-use-keychain`), fixing permissions (`chmod 600`), generating a key (`ssh-keygen -t ed25519` or `-t rsa -b 4096`), or copying a key (`ssh-copy-id`) type the command into a local terminal tab and never press Return automatically.

### `HostShorthand` brace and range expansion

When opening multiple hosts at once, `HostShorthand` parses `user@host:port` (with optional leading `ssh`, `-p PORT`, `-l USER`) and expands numeric ranges like `[1-3]` or zero-padded `[01-10]` (up to 4 digits per bound) and brace lists like `{a,b}` (2+ non-empty choices). Expansion is capped at **32 targets** and **256 characters** across up to 4 passes, validating every resulting hostname.

### Opt-in `AutoReconnect`

Disabled by default (`Settings → Connections`). Applies only to SSH connections whose agent-forwarding mode does not require an interactive prompt.

- **Retry policy:** Up to **6 attempts** with exponential backoff from **2 seconds** to **60 seconds** (±25% jitter) and a 30-second minimum uptime threshold. Unattended retries prepend `-o BatchMode=yes -o ConnectTimeout=15`.
- **Exit-code discipline:** Retries **only** exit status `255` (SSH connection drop). Never retries normal shell exits, signals, user `~.` disconnects, or authentication, host-key, or identity-file failures.
- **Offline and sleep handling:** Pauses retries while the Mac is offline; on network return or wake from sleep, waits a jittered 1–4 second settle period before resuming.

---

## Port forwards and tunnels

All forwarded listening ports are restricted to **`1024–65535`** and bound exclusively to **`127.0.0.1`**.

1. **Per-host forwards:** Local (`-L`), Remote (`-R`), and SOCKS5 Dynamic (`-D`) forwards attached directly to a saved SSH connection.
2. **Background tunnels (`ssh -N`):** Standalone saved tunnels managed in Web Studio › Network › Tunnels (and controllable from macOS Shortcuts). Run `ssh -N` with `BatchMode=yes`, `ConnectTimeout=10`, `ExitOnForwardFailure=yes`, and `ServerAliveInterval=30`, with an optional `autoStart` flag on app launch. Startup waits up to 20 seconds (6 seconds settle for remote `-R` forwards). All background tunnels stop when iTERMiNAL quits.
3. **On-demand tunnels (`TunnelManager`):** Opened automatically when launching a tunneled VNC/RDP/web service. Picks an ephemeral loopback port, prefers `ssh -O forward` over a live `ControlMaster` socket (15-second timeout), or spawns `ssh -N -L 127.0.0.1:<local>:<targetHost>:<targetPort>` (20-second startup timeout). Reuses existing live tunnels for identical `(connectionID, targetHost, targetPort)` tuples and cancels/terminates all tunnels on quit.

---

## Listening Ports scanner and Bonjour discovery

### Listening Ports scanner

Inspects listening TCP ports on a remote host by trying `ss -tlnp`, `netstat -tln`, `netstat -an -p tcp`, and `lsof -nP -iTCP -sTCP:LISTEN` in order, plus `ps` process details (redacting command-line flags matching `pass`, `secret`, `token`, `key`, `auth`, or `credential`) and established connections.

- **Bounds:** Up to **512 ports**, **1,000,000 bytes** of input, **20,000 processes**, and **20,000 connections**.
- Recognizes **60+ well-known services** with default actions (open in Browser, SSH, VNC, RDP, or forward port).

### Bonjour discovery

Uses `NWBrowser` in **browse-only** mode (`includePeerToPeer = false`, advertising nothing) to look for four service types on the local network:

- `_rfb._tcp` (VNC)
- `_ssh._tcp` (SSH)
- `_sftp-ssh._tcp` (SFTP)
- `_http._tcp` (Web)

RDP has no Bonjour service type. Endpoints are resolved on demand (5-second timeout) only when you click **Connect**.

> **Honest caveat (untested on Mac):** Because release builds are ad-hoc signed rather than Developer ID signed, macOS Local Network permission behavior on ad-hoc builds could not be verified in CI. If local discovery returns nothing, check **System Settings → Privacy & Security → Local Network**.

---

## Built-in VNC / RFB viewer

iTERMiNAL includes a native VNC viewer (`Remote Desktop` window, `1024×720`) implementing **RFB 3.3, 3.7, and 3.8**:

- **Authentication:** Supports `None (1)` and classic `VNC Authentication (2)` (DES-ECB per the RFB spec; password truncated to 8 bytes, bit-reversed, used once and never stored). When a server requires an unsupported security type—such as Apple Remote Desktop (`30`), TLS (`18`), VeNCrypt (`19`), Tight (`16`), or RealVNC (`5`)—iTERMiNAL explains which type the server asked for rather than failing silently.
- **Encodings and limits:** Supports `Raw (0)`, `CopyRect (1)`, and `DesktopSize (-223)`. Framebuffers are capped at **16,384 px** per dimension and **33,177,600 pixels** (8K UHD / ~132 MB at 4 bytes per pixel); server cut-text clipboard messages (up to 1 MiB) are skipped.
- **SSH-tunneled VNC:** Services configured with `tunnelThrough` open an on-demand SSH local forward to `127.0.0.1:<localPort>` and connect either the built-in viewer or an external `vnc://` / `rdp://` app through the tunnel.

---

## Proxmox VE

Manage Proxmox VE clusters from Web Studio › Network › Proxmox:

- Connects over HTTPS on default port **`8006`** (`/api2/json/...`) using an ephemeral `URLSession` with a 15-second timeout.
- **Keychain token split:** The API token ID (`user@realm!tokenid`) is saved in the Proxmox host entry; the token secret is stored exclusively in the macOS Keychain under `com.jupiterjvck.iterminal` (`proxmox.<UUID>`).
- **SHA-256 certificate pinning:** Evaluates system TLS trust first; for self-signed Proxmox certificates, compares the leaf certificate's DER SHA-256 fingerprint against the host's pinned fingerprint. The same pinned trust is honored by the Browser panel when opening embedded **noVNC** consoles for **QEMU** VMs and **LXC** containers.

---

## `RemoteProblemView` diagnostics

When SSH or SFTP fails, iTERMiNAL classifies stderr into **13 concrete error kinds**: `signInRefused`, `tooManyAuthFailures`, `hostKeyChanged`, `identityFile`, `connectionRefused`, `timedOut`, `unreachable`, `hostNotFound`, `connectionDropped`, `noSFTP`, `pathNotFound`, `pathDenied`, and `other`.

Instead of dumping raw stderr alone, `RemoteProblemView` shows a plain-English explanation, numbered recovery steps with copyable commands (never auto-executed), action buttons (**Try Again**, **Sign In in a Terminal**, **Set Up Key…**, **Forget Old Key…**, **Connection Settings…**, **Local Network Settings…**), and a collapsible disclosure with the raw `sftp`/`ssh` output.

---

## See also

- [Web Studio](Web-Studio) — Network mode's 13 pages, including `Infrastructure` (`Assets`, `SSH`, `Tunnels`, `Proxmox`)
- [Bytes Toolkit and Developer Panels](Bytes-Toolkit-and-Developer-Panels) — SFTP File Browser, Quick Look, and Browser Proxmox cert trust
- [Automations and Scripting API](Automations-and-Scripting-API) — `host.exec` bounds and exit codes (`124`, `125`, `255`)
- [Security, Privacy, and Backup](Security-Privacy-and-Backup) — Keychain accounts and `.iterminal` import sanitization
