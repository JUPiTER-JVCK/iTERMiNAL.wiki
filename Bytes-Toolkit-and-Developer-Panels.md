# Bytes Toolkit and Developer Panels

Beyond the terminal, Composer, Web Studio, and `#HEX`, iTERMiNAL ships a set of focused developer panels for quick encoding conversions, structured data inspection, web browsing, local and remote file management, environment auditing, local container control, and scratch notes.

---

## `Bytes` panel (33 interactive tools)

Open with `⌥⌘K`. Note a minor UI label quirk in the current build: under the `Panels` menu, both `#HEX` and `Bytes` currently display the menu item text `"Toggle #HEX Panel"`, though the `⌥⌘K` shortcut and rail icon open `Bytes`.

All 33 tools run strictly **in memory**—nothing you paste into `Bytes` is ever written to disk, so temporary tokens, hashes, or keys do not linger after you quit. Tool-to-tool carry/piping is capped at **4 KiB** (`4,096` bytes) and checks length compatibility (for example, `UUID` requires 16 bytes, `IP & CIDR` requires 4 or 16 bytes, and `IEEE 754 Float` requires 2, 4, or 8 bytes).

### Complete tool directory (33 tools in 5 groups)

| Group | Count | Tools |
|---|---:|---|
| **Convert** | 1 | `Universal Converter` |
| **Numbers & bits** | 11 | `Binary Converter`, `Decimal Converter`, `Hex Converter`, `Octal Converter`, `Base Converter`, `Two's Complement`, `Bits & Bytes`, `Bitwise Calculator`, `IEEE 754 Float`, `Varint / ZigZag`, `File Permissions` |
| **Text & encodings** | 9 | `Text Converter`, `Text → UTF-8`, `ASCII Table`, `Base64`, `Base32 / 58 / 85`, `URL Encoding`, `URL Anatomy`, `Punycode (IDN)`, `HTML Entities` |
| **Data formats** | 3 | `Hexdump`, `ASN.1 / DER`, `Symbol Demangler` |
| **More tools** | 9 | `Hashes & Checksums`, `Timestamps`, `UUID`, `JWT Decoder`, `XOR & Ciphers`, `Morse Code`, `Byte Order`, `Data Sizes`, `IP & CIDR` |

---

## Data Explorer

Data Explorer inspects structured text in a synchronized **Tree / Source** view with JSONPath querying and format conversion.

- **Supported formats (strictly 4):** **JSON** (`.json`, `.geojson`, `.jsonc`), **JSON Lines / NDJSON** (`.jsonl`, `.ndjson`), **YAML** (`.yaml`, `.yml`), and **TOML** (`.toml`).
  - Data Explorer does **not** support CSV or XML. CSV/TSV and XML parsing live in [Web Studio](Web-Studio) › Extract, and CSV/TSV structure parsing also lives in [`#HEX`](HEX-Binary-Inspector-and-Forensics) (`TableParser`).
- **Limits and safety:**
  - Maximum input size: **50 MB** (`50,000,000` bytes decimal).
  - Alias expansion cap: **1,000,000 expanded nodes** to guard against YAML "billion laughs" expansion bombs.
  - Up to **10 in-memory tabs** (opening an 11th evicts the oldest tab). Nothing is written to disk unless you explicitly run **Save As…** (atomic write).
- **JSONPath queries:** Evaluates JSONPath expressions, displays up to **500 matches**, and offers **Copy All** or **Open as Document**.
- **Lossless-warning conversions:** Converts between JSON, JSONL, YAML, and TOML into a new tab and displays a banner when a conversion drops information (such as comments not carrying over, dates/times becoming strings in JSON, or TOML lacking `null` and requiring a top-level table).
- **Scripting API note:** `data.open` accepts a `path` or inline `text` string (up to 50 MB); `iterminalctl` does not support `text=-` stdin piping for `data.open`.

---

## Browser panel

Open with `⌥⌘B` (or split a pane with `⇧⌘B`). The Browser panel wraps `WKWebView` with developer tools tuned to work alongside terminals and Web Studio.

![Browser panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/browser.png)

- **Pinned tabs:** Right-click a tab or use the `…` menu to pin or unpin it. Pinned tabs group at the left of the tab strip with a pin glyph, narrower width, and no close button. Tabs and pins are session-only and are not restored across app relaunches.
- **8 User-Agent presets:** `Default` (WebKit default), `Safari — macOS`, `Chrome — macOS`, `Firefox — macOS`, `Safari — iPhone`, `Safari — iPad`, `Chrome — Android`, and `Googlebot`.
- **WebKit DevTools and actions:** Right-click **Inspect Element** (or use the menu shortcut) to open WebKit Web Inspector, trigger a hard reload (`reloadFromOrigin`), or copy a page screenshot to the clipboard.
- **Live DOM source:** Opens a copyable sheet containing `document.documentElement.outerHTML` so you can inspect the script-mutated DOM rather than only the initial HTTP response.
- **Per-tab Network Log:** In-memory only (never written to disk; cleared when the tab closes or when you clear browsing data). Toggleable recording captures JS `fetch`/XHR and navigation responses up to **500 entries**. Each entry offers **Send to Web Studio** (populates the shared Web Studio side panel via `BuilderReplacementGate`), **Copy as cURL**, and **Type in Terminal** (never presses Return).
- **Shared Visit Log:** Records up to **200** `http`/`https` visits across all Browser tabs in `BrowserVisits.json` (`0600`, URLs redacted on disk, excluded from `.iterminal` exports) and surfaces them in Web Studio › Requests › Library › Browser Visits.
- **Proxmox pinned certificates:** The Browser web view honors SHA-256 certificates pinned for saved Proxmox VE hosts (exact host and port match only), allowing embedded noVNC consoles to load without weakening global TLS trust.

---

## File Browser

Open with `⌥⌘F` (or as a split-pane leaf). File Browser uses a unified view for both local directories and remote SFTP hosts.

![File Browser panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files.png)

- **Local and SFTP browsing:** Remote directories run over `SFTPFileSystemProvider` and display a shared sign-in indicator when riding an open terminal tab's SSH `ControlMaster` socket.

![SFTP sign-in denied](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-denied.png)

![SFTP using shared SSH sign-in](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-shared.png)

- **Quick Look:** Local regular files (`S_IFREG`) preview in place regardless of size. Remote SFTP files are staged into a temporary scratch folder (cleaned up on panel close or replacement), capped at **50 MB** (`50,000,000` bytes decimal) with sanitized filenames.
- **Sanitized Markdown preview:** Works on both local and remote SFTP Markdown files (`.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`, `.mdwn`) up to **5 MB** (`5,000,000` bytes decimal), with three defense layers:
  1. Custom `MarkdownHTML` converter: zero raw HTML pass-through, no `<img>` tags (images render as text captions), links restricted to `http`, `https`, `mailto`, and `#fragment`, and strict input/nesting/table caps (`1,000,000` chars, depth `10`, `20,000` inline items, `2,000` table rows, `50` table columns).
  2. Strict Content Security Policy: `default-src 'none'; style-src 'unsafe-inline'`.
  3. Non-persistent `WKWebView` with JavaScript disabled (`allowsContentJavaScript = false`), opening external links via `NSWorkspace` and scrolling internal `#` fragments.
- **Local context menu actions:** `Quick Look`, `Analyze Log…` (local only, reads up to 200 KB tail, cleaned and masked for [AI log analysis](AI-Assistant-and-Local-Only-AI)), `Open in Web Studio` (`.http`), `Open in Data`, `Preview Markdown`, `Open in #HEX`, `Send to Bytes` (when size `<= 4 KiB`), `Open in Terminal`, `Edit in Terminal`, `Reveal in Finder`, `Copy File`, and `Copy Name`.

---

## Environment Inspector

Inspects the launch environment and live `PATH` of the focused **local** terminal session (remote sessions cannot be inspected because this Mac's kernel cannot read processes on another machine).

- **Launch environment (`KERN_PROCARGS2`):** Reads the shell's start environment from the kernel, tagging variables set by iTERMiNAL (`TERM`, `COLORTERM`, `TERM_PROGRAM`, color/shell-integration vars) versus inherited at launch. Masks secret-like variable names (`TOKEN`, `SECRET`, `PASSWORD`, `PASSWD`, `CREDENTIAL`, `PRIVATE`, `API_KEY`, `APIKEY`, `AUTH`, `*_KEY`, `KEY`, or `SecretRedactor` matches) and permanently strips `ITERMINAL_NONCE`. Also inspects the foreground child process's launch environment when a program is running in front of the shell.
- **macOS SIP caveat:** System Integrity Protection withholds `KERN_PROCARGS2` for Apple-signed shells such as `/bin/zsh`. The panel discloses this plainly when it happens; non-Apple shells such as Homebrew `zsh` remain readable.
- **Live `PATH` audit:** When zsh shell integration is active, the shell reports its current `PATH` via nonce-signed OSC 633 `P`. Environment Inspector audits every entry, flagging missing directories, non-directories, duplicates, relative paths (`.`, empty, non-`/`), unexpanded `~`, and world-writable or unowned writable ancestors without the sticky bit (ignoring group-writable Homebrew `/usr/local/bin`), while annotating entries added by iTERMiNAL or `/etc/paths` + `/etc/paths.d/*`.
- **Homebrew Cellar `which`:** Resolves every matching executable along `PATH` in order, marks which one wins, follows symlinks, flags bundled tools, and extracts Homebrew formula names from `Cellar/<formula>/`.

---

## Containers

A **local-only** container panel supporting **Docker**, **Podman**, and **nerdctl**.

- **Discovery:** Finds binaries on `PATH` plus known locations for OrbStack (`~/.orbstack/bin/docker`), Docker Desktop, Rancher Desktop (`~/.rd/bin/docker`, `~/.rd/bin/nerdctl`), and Podman (`/opt/podman/bin/podman`). Never starts a stopped daemon automatically.
- **Live updates:** Streams `<engine> events --filter type=container` while the panel is visible (debounced by 0.5 seconds), falls back to a 5-second polling timer if the event stream ends or fails, and terminates the watcher process when the panel closes.
- **Compose grouping and actions:** Groups containers by `com.docker.compose.project` (`Compose: <project>` vs `Other containers`). Provides per-project **Start All / Stop All / Restart All** and per-container **Start / Stop / Restart / Pause / Resume**, **Inspect** (opens container JSON in Data Explorer), **Logs** (`logs -f` in a new terminal tab), **Shell** (`exec -it … sh` in a new terminal tab), and **Remove** (stopped containers only, with confirmation).
- **Published port chips:** Clickable `hostPort → containerPort/proto` chips open `http://localhost:<hostPort>` in the Browser panel; the context menu also loads the URL into Web Studio or copies it.
- **Explicit scope:** Containers does **not** connect to remote SSH container hosts and does **not** run `docker stats` or display live CPU/memory metrics.

---

## Notes

Open with `⌥⌘N` (pinned by default on the icon rail). Notes is a multi-tab, Space-independent scratchpad persisted in `~/Library/Application Support/iTERMiNAL/Notes/notes.json`.

- Closing a non-empty tab archives it in the Notes sidebar; closing an empty tab drops it.
- Notes are **excluded from `.iterminal` backup exports** because free-form scratch text often holds snippets or credentials you did not intend to package into a portable snapshot.

---

## See also

- [HEX Binary Inspector and Forensics](HEX-Binary-Inspector-and-Forensics) — Sending up to 4 KiB selections from `#HEX` into `Bytes`
- [Web Studio](Web-Studio) — Browser Visit Log, Network Log handoff, and CSV/XML extraction
- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout) — Rail pinning, pop-out panels, and Task Manager (`⌥⌘T`)
- [Security, Privacy, and Backup](Security-Privacy-and-Backup) — Backup exclusions and privacy boundaries
