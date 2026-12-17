# Automations and Scripting API

iTERMiNAL separates unattended automation from scripted control. **Automations** react to terminal events and schedules inside the app, and by design **never execute a command on their own**. The **Local Scripting API** lets local scripts and tools drive the app over a Unix domain socket, stays **disabled by default**, and is gated by Keychain tokens, scoped grants, per-capability toggles, and an Emergency Stop switch.

---

## Automations

Automations live in the **Automations** side panel (`SidePanel.automations`). Every rule pairs one trigger, optional conditions, a cooldown, and one non-executing action.

### Triggers

There are **5** triggers (plus a forward-compatibility `.unsupported` state that keeps rules from newer builds disabled rather than dropping them):

| Trigger | When it fires | Requirements and bounds |
|---|---|---|
| `commandFinished` | A command finishes at the shell prompt | Requires local `zsh` with Shell Integration enabled (128-bit nonce-signed OSC 633 `D` hook). |
| `sessionEnded` | A terminal session's process exits | Reports exit status (`$?`). |
| `attention` | A terminal emits a bell (BEL), OSC 9, or OSC 777 | Requires Pane Attention to be enabled. |
| `outputMatches` | New terminal output matches a plain-text or regex pattern | Case-insensitive by default; single-line pattern capped at **200 characters**. Polls at most once per **1.0 s** per terminal (64 KiB capture, 4,096-char max line), skips bundled tool sessions, and diffs against the prior baseline so pre-existing screen text never triggers. |
| `schedule` | A recurring clock schedule | Either `.daily(hour, minute, weekdays)` or `.every(minutes)` between **5 minutes** and **10,080 minutes (1 week)**. Polled every 15 s (5 s tolerance) and immediately on wake. |

### Conditions

Conditions filter when a trigger fires:

- **Exit status** (`any`, `success`, `failure`) — valid only on `commandFinished` and `sessionEnded`.
- **Minimum duration** (`≥ 1 s`) — valid only on `commandFinished`.
- **Command pattern** — linear-time `*`/`?` glob (max **200 characters**), valid only on `commandFinished`; matches only the nonce-signed command line reported by the shell hook.
- **Place** (`anywhere`, `local`, `remote`, or a specific saved `host`).
- **Only when not looking** — requires the pane to be unfocused or the app inactive.

Schedule triggers cannot use terminal-scoped conditions (`exit`, `minimumSeconds`, `commandPattern`, `place`, `onlyWhenNotLooking`).

### Non-Executing Actions

Automations support **4** actions. None of them press Return or run a command automatically:

1. **`notify`** — raises a Pane Attention alert (respects `AttentionSettings` as the master switch and guards against self-triggering).
2. **`mark`** — quietly marks the tab in the sidebar.
3. **`offerSkill`** *(session triggers only)* — marks the tab and adds an entry to the Automations Activity list with a **Use** button that reveals the tab and appends the skill to the composer without sending Return.
4. **`openTab`** *(schedule trigger only)* — opens a new local tab (optional starting directory must begin with `/` or `~`) with a **single-line** skill pre-typed at the prompt; multi-line skills are refused so nothing can execute by containing a newline.

**Output-match safety guard:** Rules using `outputMatches` are restricted to `notify` and `mark` only (`offerSkill` and `openTab` are rejected) because terminal output can come from untrusted remote hosts or files.

### Cooldowns, Global Rate Limiter, Missed Schedules, and Activity Log

- **Per-rule cooldown:** configurable from **10 seconds** to **86,400 seconds (1 day)**, default **60 seconds**.
- **Global rate limiter:** **20 firings per 60 seconds** across all rules. Exceeding the ceiling pauses **all** rules for a **60-second** hold and records a single entry in the Activity log.
- **Missed schedules:** If a scheduled rule is overdue by more than **120 seconds** (for example, while the Mac was asleep or the app was busy), it is **never run late**. Instead, iTERMiNAL logs `"Missed …: the Mac was asleep or iTERMiNAL was busy. Not run late."` in Activity.
- **Activity log:** In-memory list capped at **50 entries**, recording rule and tab names only — never terminal output or command text.
- **Emergency Stop & API event:** Automations honor the Security page's **Emergency Stop** (pausing all rules and blocking **Use** actions). Every rule firing publishes an `automation.fired` event on the Scripting API event bus.

---

## Local Scripting API

The Local Scripting API is **off by default**. Enable it in `Settings → Security`.

![Settings Security page showing the Local Scripting API controls](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-security.png)

### Socket, Lockfile, and Wire Limits

- **Directory:** `~/Library/Application Support/iTERMiNAL/` (created and verified as mode `0700`, owned by the current UID).
- **Lockfile:** `api.lock` (`0600`, `O_NOFOLLOW`, `flock(LOCK_EX | LOCK_NB)`) prevents a second instance from taking over or unlinking the socket.
- **Socket:** `api.sock` (`AF_UNIX`, `SOCK_STREAM`, `chmod 0600`, non-blocking, `FD_CLOEXEC`).
- **Protocol:** Newline-delimited JSON (NDJSON), one request object per line.
- **Line cap:** **1 MiB** (`1,048,576` bytes excluding `\n`). An oversized line receives an error response and the connection is closed.
- **Connection cap:** **32 concurrent connections** (event subscriptions included). A **33rd connection is closed immediately** (`close()`) with **no error reply** written.
- **Reply timeout:** **150 seconds** (`ScriptedCommand.maxTimeout` 120 s + 30 s margin). Socket writes use a 3-second send timeout with a 16-slot write queue.

### Authentication: Shared Token vs. Scoped `APIGrant`s

All tokens are 256-bit random values (`SecRandomCopyBytes(32)`, base64-encoded), stored in the macOS Keychain under service `com.jupiterjvck.iterminal`, capped at 128 UTF-8 bytes, and compared in constant time.

- **Shared token (`local-api-token`):** By default, the shared token can run **discovery commands only** (`help`, `ping`, `app.info`). Enabling **Allow shared token to control the app** grants it broader control. An optional mode-`0600` file mirror at `~/Library/Application Support/iTERMiNAL/api.token` can be enabled for scripts that cannot read Keychain; the file is written atomically and removed when disabled or stopped, and the UI warns that any process running as your user can read it.
- **Scoped client grants (`local-api-client.<UUID>`):** Up to **64** active `APIGrant`s. Each grant has a 1–64 character label, an explicit capability set, a TTL between **60 seconds and 30 days** (UI presets: 1 h, 24 h, 7 d, 30 d — checked against both wall clock and a monotonic `ContinuousClock` deadline, swept every second plus on clock change and wake), and an optional **Space (`workspace`) scope**.
- **Workspace-scoped grant restrictions:** **8 `globalOnly` commands** cannot be granted to a workspace-scoped token: `workspace.create`, `connection.list`, `host.exec`, `browser.newTab`, `files.list`, `automation.list`, `automation.setEnabled`, and `data.open`. In addition, workspace-scoped `browser.screenshot` cannot write to a filesystem `path` (it can only return base64 PNG data).

### Emergency Stop and Activity Log

- **Emergency Stop** (`Settings → Security`) sets a persistent flag, immediately closes all active API connections, pauses all automation rules, and reports how many in-flight operations were already dispatched.
- **Activity log** keeps the last **500 entries** in memory: timestamp, client label, public command name (or `"Unknown request"`), and decision (`Allowed`, `Failed`, `Denied`, `Unauthorized`, `Malformed`). It never records parameters, IDs, or credentials.

---

## Command Reference (33 Commands)

All **33** commands registered in `APIRouter.commands`:

| Command | Parameters | Guards & Notes |
|---|---|---|
| `help` | — | Discovery; lists commands permitted for the caller's credential. |
| `ping` | — | Discovery; returns `{"pong": true}`. |
| `app.info` | — | Discovery; returns app name, version, Space/tab counts, and `gpuRendering` state. |
| `subscribe` | `events` (`[String]`, optional; empty or `["*"]` = all in scope) | Streams NDJSON events on the connection. |
| `unsubscribe` | — | Stops streaming events on the connection. |
| `connection.list` | — | `globalOnly`; lists saved SSH/remote connections (no secrets). |
| `workspace.list` | — | Lists Spaces; filtered to the grant's Space when scoped. |
| `workspace.create` | `name` (optional) | `globalOnly`; creates a new Space. |
| `tab.list` | — | Lists tabs; filtered to the grant's Space when scoped. |
| `tab.create` | `workspace`, `directory`, `connection` (or `kind="ssh"` + `host`) | Scoped grants are restricted to their own Space UUID. |
| `tab.select` | `id` (tab UUID) | Selects the given tab. |
| `tab.close` | `id` (optional; defaults to selected tab) | Closes a tab. |
| `pane.list` | — | Lists panes in the selected tab. |
| `pane.split` | `direction` (`horizontal` / `vertical`), `kind` (`terminal` / `browser` / `files` / `http`), `connection` | Splits the focused pane. |
| `pane.close` | — | Closes the focused pane. |
| `terminal.send` | `text` (required), `newline` (bool, default `false`), `session` (optional UUID) | Requires **Allow terminal input** (`apiAllowTerminalInput`). |
| `terminal.capture` | `session` (optional UUID) | Returns the visible terminal screen text. |
| `terminal.reconnect` | `session` (optional UUID) | Reconnects a disconnected remote terminal session. |
| `host.exec` | `host` (required), `command` OR `argv` (`[String]`), `timeout` (optional seconds) | `globalOnly`; requires per-host **Allow scripted commands** (`allowScriptedCommands`). See bounds below. |
| `browser.open` | `direction` (`horizontal` / `vertical`), `url` (optional) | Requires **Allow browser control** (`apiAllowBrowserControl`). |
| `browser.newTab` | `url` (optional) | `globalOnly`; requires `apiAllowBrowserControl`. |
| `browser.navigate` | `url` (required), `pane` (optional ID or `"panel"`) | Requires `apiAllowBrowserControl`. |
| `browser.eval` | `script` (required), `pane` | Requires `apiAllowBrowserControl`. |
| `browser.click` | `selector` (required), `pane` | Requires `apiAllowBrowserControl`. |
| `browser.fill` | `selector` (required), `value` (required), `pane` | Requires `apiAllowBrowserControl`. |
| `browser.text` | `selector` (optional), `pane` | Requires `apiAllowBrowserControl`. |
| `browser.html` | `pane` | Requires `apiAllowBrowserControl`. |
| `browser.wait` | `selector` (required), `timeout` (default `10`, max `120`), `pane` | Requires `apiAllowBrowserControl`. |
| `browser.screenshot` | `path` (optional; forbidden for workspace-scoped grants), `pane` | Requires `apiAllowBrowserControl`; returns base64 `png` when `path` is omitted. |
| `files.list` | `path` (optional), `connection` (optional), `hidden` (bool, default `false`) | `globalOnly`; lists local or remote SFTP directory entries. |
| `automation.list` | — | `globalOnly`; lists configured automation rules. |
| `automation.setEnabled` | `id` (rule UUID), `enabled` (bool, default `true`) | `globalOnly`; enables or disables a rule. |
| `data.open` | `text` (≤ 50 MB) OR `path`, `format` (`json` / `jsonLines` / `yaml` / `toml`), `title` | `globalOnly`; opens data in Data Explorer. |

### `host.exec` Bounds and Exit Codes

`host.exec` runs non-interactive `ssh` (`BatchMode=yes`, `ConnectTimeout=10`, no agent forwarding, no port forwards, no PTY, riding an existing `ControlMaster` socket if open) against a saved host where `allowScriptedCommands` is explicitly turned on (never exported, always cleared on `.iterminal` import).

- **Command limits:** max **4,000 characters** or **100 arguments**.
- **Timeout:** **30 seconds** default, clamped to **1–120 seconds**.
- **Output cap:** **200,000 characters** each for `stdout` and `stderr` (with `stdoutTruncated` / `stderrTruncated` booleans).
- **Concurrency:** max **3** concurrent `host.exec` calls.
- **Special exit codes:**
  - **`124`** — command timed out.
  - **`125`** — `iterminalctl exec` could not run the command (API error, refusal, or missing exit code).
  - **`255`** — reported as an `ssh` connection or authentication failure (cannot distinguish a remote command that exits `255`).

---

## Event Stream Reference (27 Events)

All **27** events published on `EventBus.allEvents`. **16** of them are workspace-scoped (workspace-scoped grants receive only those 16 events for their own Space):

| Event | Workspace-Scoped? | Fires when |
|---|---|---|
| `session.started` | Yes | A terminal session process launches. |
| `session.exited` | Yes | A terminal session process exits. |
| `session.directory` | Yes | A shell reports a new working directory (OSC 7). |
| `session.title` | Yes | A shell reports a new terminal title. |
| `session.activity` | Yes | A terminal session repaints (debounced). |
| `session.attention` | Yes | A bell, OSC 9, or OSC 777 attention signal arrives. |
| `session.link` | Yes | The user clicks a link in a terminal. |
| `session.command.finished` | Yes | A shell-integrated command finishes (`exitCode`, `seconds`). |
| `tab.created` | Yes | A tab is created. |
| `tab.closed` | Yes | A tab is closed. |
| `tab.selected` | Yes | The selected tab changes. |
| `workspace.created` | Yes | A Space is created. |
| `pane.split` | Yes | A pane is split. |
| `pane.closed` | Yes | A pane is closed. |
| `browser.navigated` | Yes | A Browser pane finishes loading a page. |
| `http.sent` | Yes | A Web Studio HTTP request finishes (`pane`, `method`, redacted `url`, optional `status`, optional `error`). |
| `browser.tab.created` | No | A Browser panel tab is created. |
| `browser.tab.closed` | No | A Browser panel tab is closed. |
| `dock.session.created` | No | A bottom terminal dock session is created. |
| `dock.session.closed` | No | A bottom terminal dock session is closed. |
| `dock.session.moved` | No | A running shell moves from a pane to the dock. |
| `composer.session.created` | No | The floating composer starts its own shell. |
| `tool.started` | No | A bundled tool (`btop` or `superfile`) starts. |
| `tool.stopped` | No | A bundled tool leaves the layout and stops. |
| `host.exec` | No | A `host.exec` command finishes (`host`, optional `exit`). |
| `remote.service.opened` | No | A VNC or RDP service opens (built-in or external). |
| `automation.fired` | No | An automation rule fires. |

---

## `iterminalctl` CLI Reference

`iterminalctl` is bundled inside `Contents/Resources/iterminalctl` and can be installed to **`~/.local/bin/iterminalctl`** (`chmod 0755`) from `Settings → Security`.

### Flags and Subcommands

```bash
iterminalctl [options] <command> [key=value ...]
iterminalctl [options] exec [--timeout SECONDS] HOST COMMAND [ARG ...]
```

| Flag | Purpose |
|---|---|
| `--help`, `-h` | Print usage and exit. |
| `--raw` | Print raw JSON response without pretty-printing. |
| `--follow` | Keep reading NDJSON events after `subscribe`. |
| `--socket PATH` | Connect to a custom Unix domain socket path. |
| `--client UUID` | Authenticate using a scoped `APIGrant` token from Keychain (`local-api-client.<UUID>`). |
| `--keychain` | Read the shared token directly from Keychain (`local-api-token`). |
| `--token-stdin` | Read the token from `stdin` (up to 128 bytes). |
| `--token VALUE` | Pass the token directly on the command line (visible in process lists; prefer `--client`, `--keychain`, or `--token-stdin`). |
| `--no-keychain-prompt` | Fail rather than triggering a macOS Keychain prompt. |

When no credential flag is passed (and no custom `--socket` is specified), `iterminalctl` tries `~/Library/Application Support/iTERMiNAL/api.token` first and falls back to the Keychain `local-api-token` entry.

---

## See also

- [Security, Privacy, and Backup](Security-Privacy-and-Backup)
- [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History)
- [Composer and Command Studio](Composer-and-Command-Studio)
- [Remote Sessions: SSH, SFTP, VNC, and Proxmox](Remote-Sessions-SSH-SFTP-VNC-and-Proxmox)
