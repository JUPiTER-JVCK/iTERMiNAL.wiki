# Terminal, Shell Integration, and History

iTERMiNAL's terminal emulator is built on `SwiftTerm` (`v1.20.0`, commit `5d14406844143538cd8f8851d2d8a67c1fe443e5`) behind an internal `TerminalEngine` protocol seam. `SwiftTermEngine` is the sole shipping engine.

---

## Rendering, GPU Metal, HDR cursor, and opacity

### Experimental Metal GPU rendering (opt-in)

By default, iTERMiNAL uses SwiftTerm's CoreGraphics CPU renderer (`useGPURendering = false`). You can opt into Metal GPU rendering in **Settings → Terminal** (**GPU rendering (experimental)**) or from the Command Palette (**Enable GPU Rendering** / **Disable GPU Rendering**).

- Calls `terminalView.setUseMetal(enabled)`.
- If Metal initialization fails, iTERMiNAL logs the error and falls back cleanly to CoreGraphics.
- While Metal is active, HDR cursor glow stands down because Metal draws its own cursor.

### HDR cursor glow

On HDR-capable displays (such as Liquid Retina XDR MacBook Pros), iTERMiNAL can draw the focused terminal's steady block cursor brighter than SDR white (`peak = 2.0`). The `HDRGlowView` sits underneath SwiftTerm's caret view so the character inside the block remains legible. The glow never blinks, pulses, or fades.

HDR cursor glow engages only when **all** of these conditions hold:

1. Enabled (`hdrCursorGlow` defaults to `true`).
2. Not suppressed by a running program's OSC 12 custom cursor color.
3. The current display reports HDR headroom greater than `1.0`.
4. The cursor is visible (DECTCEM enabled) and set to **Block** (`steadyBlock`).
5. The window is present, the terminal has keyboard focus, and the terminal is scrolled to the bottom.
6. Experimental Metal GPU rendering is **off**.

To disable HDR cursor glow globally:

```sh
defaults write com.jupiterjvck.iterminal hdrCursorGlow -bool NO
```

### Background opacity and cursor styles

- **Background opacity:** Adjustable from **`20%` to `100%`** (default `100%` opaque). At `100%`, no `NSVisualEffectView` frost backdrop is created. Below `100%`, iTERMiNAL chooses a dark or light frost backdrop based on the **terminal theme's background luminance** (not the system appearance), while text, cursor, and explicitly colored cells remain solid.
- **6 cursor styles:** **Block** (`steadyBlock`, default), **Blinking Block** (`blinkBlock`), **Bar** (`steadyBar`), **Blinking Bar** (`blinkBar`), **Underline** (`steadyUnderline`), and **Blinking Underline** (`blinkUnderline`).

---

## `TERM` types, terminfo checks, and Terminal Profiles

### 9 `TerminalType` choices

Default `TERM` is `xterm-256color`. You can choose from **9** `TerminalType` options in **Settings → Terminal**:

| `TERM` value | Advertises `COLORTERM=truecolor` | Notes |
|---|---|---|
| `xterm-256color` | Yes | Default. |
| `xterm-ghostty` | Yes | Warns that iTERMiNAL is not Ghostty; shows `infocmp -x xterm-ghostty \| ssh HOST tic -x -` for remote hosts. |
| `screen-256color` | Yes | Multiplexer compatibility. |
| `tmux-256color` | Yes | Multiplexer compatibility. |
| `xterm` | No | Basic xterm. |
| `xterm-color` | No | Legacy color xterm. |
| `vt220` | No | DEC VT220. |
| `vt100` | No | DEC VT100. |
| `linux` | No | Linux console. |

iTERMiNAL checks your **local Mac's** terminfo databases (`$TERMINFO`, `~/.terminfo`, `/usr/share/terminfo`, `/usr/share/lib/terminfo`, `/opt/homebrew/share/terminfo`, `/opt/homebrew/opt/ncurses/share/terminfo`, `/usr/local/share/terminfo`, `/usr/local/opt/ncurses/share/terminfo`, and `/Applications/Ghostty.app/Contents/Resources/terminfo`), handling both standard `<letter>/<name>` and macOS hex-directory `<hex>/<name>` layouts. Because it only inspects the local Mac, it cannot verify whether a remote SSH host has that terminfo entry installed.

### Terminal Profiles (local-only)

Create reusable local shell profiles in **Settings → General**. Each `TerminalProfile` can configure:

- Name, custom shell path, and shell arguments
- Environment variables (validated identifier names; rejects NUL, CR, and LF)
- Starting directory (`~` expanded)
- Optional **startup command** (single line, no control characters, maximum **500 characters** — typed only when you explicitly open a tab with that profile, never on workspace restore or pane split)
- Optional appearance overrides: terminal theme, font name, and font size (`9`–`24` pt)

For security, `TerminalProfile`s are **local-only** and deliberately excluded from `.iterminal` backup archives so an imported snapshot cannot smuggle shell paths, environment variables, or startup commands.

---

## Shell integration (zsh-only OSC 633, OSC 7, and kernel CWD)

iTERMiNAL provides zero-dotfile shell integration for **zsh only** (`bash` and `fish` are left untouched):

- **How it hooks zsh without touching `~`:** iTERMiNAL writes a wrapper `.zshenv` atomically (`0600`) inside `~/Library/Application Support/iTERMiNAL/ShellIntegration/zsh` (`0700`, verified as a real directory owned by your UID, never a symlink) and launches zsh with `ZDOTDIR` pointing there. The wrapper immediately restores your original `ZDOTDIR` (saved in `ITERMINAL_ZDOTDIR_ORIG`) and sources your real `.zshenv`.
- **128-bit nonce signing:** Each launch generates a fresh 128-bit (32 hex character) nonce (`ITERMINAL_NONCE`) and unsets it before child commands execute so untrusted programs cannot inherit it and forge prompt boundaries.
- **OSC 633 signals parsed:**
  - `A` — prompt start (nonce-verified)
  - `C` — command start (nonce-verified)
  - `D;<exitCode>` — command finished, exit code `0`–`255` (nonce-verified)
  - `E;<nonce>;<line>` — first line of the typed command (capped at **1,000 characters** in zsh / `16,500` wire bytes, non-ASCII escaped as `\xHH`)
  - `P;<nonce>;Path=<PATH>` — live `PATH` reported when it changes (capped at **4,000 characters** / `64,100` wire bytes), used by the Environment Inspector and Command Studio prerequisites
- **Working directory tracking:** Supports standard **OSC 7** (`hostCurrentDirectoryUpdate`) plus a **kernel PID fallback** (`shellPID`) for shells or sessions that do not emit OSC 7.

---

## Colored `ls` and `man` output

Colored output works in **any** shell (`zsh`, `bash`, `fish`) by injecting ANSI-indexed environment variables (never hardcoded RGB values, so colors automatically follow your active terminal theme):

- Respects `NO_COLOR` (any non-empty value disables all injections) and never overwrites environment variables you have already set.
- **Directory listings (`listings`):** Sets `CLICOLOR=1`, BSD `LSCOLORS` (11 pairs), and GNU `LS_COLORS` (11 file kinds plus archives, images/video, and audio). An optional **More file types** toggle (`moreFileTypes`, off by default) adds extensions for source code, config/data, documents, and logs/temp/lock files to `LS_COLORS`.
- **Manual pages (`manPages`):** Sets `LESS_TERMCAP_mb`, `md`, `me`, `so`, `se`, `us`, `ue`, and `GROFF_NO_SGR=1`.

![Colored ls output in terminal](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-colors.png)

![Colored man page output in terminal](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-colors-man.png)

---

## Clickable links, selection actions, and context menu

Right-clicking in a terminal opens a custom context menu (with macOS AutoFill context-menu plugins disabled via `allowsContextMenuPlugIns = false`):

- **Clickable links:** Only `http://` and `https://` URLs with a non-empty host are offered to open (**Open Link** in iTERMiNAL's Browser panel or **Open in Default Browser**). Non-web schemes such as `file:` or custom app schemes are never opened to prevent spoofed hyperlink execution, though **Copy Link** remains available for any link.
- **Sanitized preview header:** Before you click a link, the menu header displays a sanitized destination preview — control, format, bidi, and private-use characters are replaced with `·`, and long URLs are middle-truncated to **64 characters**.
- **Selection classification:** Single-line selections up to **2,000 UTF-16 code units** are automatically classified as a URL, a local file path (local sessions only — strips surrounding punctuation and compiler `:line:col` suffixes, expands `~`, and verifies the file exists), or plain text.
- **Standard actions:** Copy, Paste, Select All, Find… (`NSTextFinder`), Clear Scrollback, Session History, AI explain actions, and pane split/pop-out controls.

![Terminal context menu](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-context-menu.png)

---

## Drag-and-drop and bracketed paste protection

Dropping files or text onto a terminal follows **3 strict policies**:

| Session type | Drop policy | Allowed drops |
|---|---|---|
| Local shell | `.filesAndText` | Local file paths and text. |
| Remote session | `.textOnly` | Text only (local file paths are not dropped into remote shells). |
| Bundled tool (`btop`, `superfile`) | `.nothing` | Drops disabled. |

Safety rules and caps:

- **Caps:** At most **100 paths** (`maxPaths = 100`) and **64 KiB** of text (`maxTextBytes = 65,536`).
- **Path quoting:** Every dropped path must be absolute and free of control characters; paths are shell-quoted, space-separated, and followed by a trailing space. If any single path in a drop is unsafe, the entire drop is refused.
- **Text sanitization:** Strips all control characters except Tab and line breaks (preventing embedded `ESC [ 201 ~` bracketed-paste breakouts) and refuses bare UUID strings (so accidental sidebar tab drags never paste raw UUIDs).
- **Bracketed paste guard:** When bracketed paste mode is active in the terminal, dropped text is wrapped in `ESC [ 200 ~` … `ESC [ 201 ~`. When bracketed paste is **off**, trailing carriage returns are stripped and **multi-line text drops are refused** so dropped text cannot auto-execute commands.

---

## Active program detection and Pane Attention

### Active program detection (for Quick Reference `⌥⌘/`)

- **Local shells:** Inspects the kernel foreground process group (`ForegroundProcess`) and `KERN_PROCARGS2` arguments without background polling, distinguishing `man` wrapper scripts, interactive `python3`/`node` prompts vs. running scripts, and `tmux` `-L`/`-S` socket arguments.
- **Inside `tmux` and GNU `screen`:** When `tmux` is in front, iTERMiNAL runs the local `tmux` binary with its `-L`/`-S` socket arguments (`display-message -p -c <tty> #{pane_current_command} ; show-options -gv prefix`) on a utility queue with a **1-second timeout** to identify the active program inside tmux and your configured prefix key. For GNU `screen`, iTERMiNAL reads your prefix from `~/.screenrc`.
- **Remote SSH shells:** Uses alternate-screen state and the last typed command line; uncataloged typed words are never displayed so passwords typed at prompts cannot leak into UI labels.

### Pane Attention (BEL / OSC 9 / OSC 777)

iTERMiNAL recognizes three terminal attention signals: **BEL** (`\a`), **OSC 9** (`message`), and **OSC 777** (`title`, `body`).

- Sets an in-app attention indicator (`needsAttention`) on the tab, Space, and Menu Bar icon.
- Optional macOS system notifications fire when **Settings → Connections → Pane Attention** is set to **In-app and system** and either the app is inactive or the pane is not focused.
- System notifications coalesce per pane (`attention-<sessionUUID>`) and truncate titles and bodies to **200 characters**.

---

## Terminal Session History (`TerminalHistoryWindow`)

Open **Terminal Session History** from **Terminal → Terminal Session History…** or the terminal right-click menu (**Session History**). The window (`760×570`, minimum `550×360`) is available for non-tool terminal sessions and contains three tabs — **Commands**, **Compare**, and **Recording** — plus a **Session budget** picker in the header.

### Commands and bookmarks

Requires a local zsh session with Shell Integration enabled:

- Lists captured command blocks with search across command previews and retained outputs.
- Supports up to **100 bookmarks** per session. If a bookmarked command's output is later evicted by the session's retention budget, the bookmark remains visible under the **Bookmarks** filter labeled `"This command is no longer retained."` with a **Remove** button.

### Block AI (`Inspect Command Block…`)

Expand any command block and choose **Inspect Command Block…** (`TerminalBlockAISheet`):

- Immediately shows an offline local explanation (`CommandExplainer.explain`) and detected command effects — no network call required.
- Lets you pick an explicit line range (`First line`–`Last line`) of retained output and optionally include exit status and duration, then click **Review AI Request** to open the mandatory `AssistantRequestReview` window.
- Before sending, iTERMiNAL verifies that the block ID, truncation flag, and exact text still match (preventing stale-block mismatches), strips ANSI sequences, applies best-effort `SecretRedactor`, and renders cited `[source-…]` references in the reply.

### Compare (with eviction preservation)

- Compare two retained command outputs from the same session, or against a non-tool peer session in the same tab.
- Includes a **Link scroll** toggle (enabled by default).
- **Eviction preservation:** If a selected left or right command block is evicted while you are comparing, iTERMiNAL preserves its selection UUID rather than silently switching to another block, and displays `"Selected command output is no longer retained"`.

### Opt-in 4 Hz plain-text Recording

- **Explicit opt-in warning:** Starting a recording displays a confirmation dialog warning that displayed terminal text can include echoed input and secrets.
- **In-memory plain text only:** Frames are held strictly in memory (never written to disk), and playback renders plain text only (never replayed into a terminal emulator).
- **Sampling and hard caps:** Samples at **4 Hz** (`0.25s` interval), capturing up to the last **64 displayed rows** capped at **8,192 bytes per frame**, deduplicating identical consecutive frames. Recording stops automatically when it hits either **600 seconds** (10 minutes) or **2 MiB** (`2,097,152` bytes).
- **Playback controls:** Play/Pause, seek slider, speed selector (`½×`, `1×`, `2×`, `4×`), live red **Stop Recording** badge in the window header, and **Delete Recording** with confirmation.

### Per-session resource budgets

Choose a retention budget per session from the **Session budget** picker:

| Budget | Scrollback lines | Retained command blocks | Retained output memory |
|---|---:|---:|---:|
| **Compact** (`Compact (2,000 lines)`) | 2,000 | 25 | 32 KiB |
| **Standard** (`Use Global Setting`) | Global setting | 100 | 256 KiB |
| **Expanded** (`Expanded (30,000 lines)`) | 30,000 | 200 | 768 KiB |

## See also

- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Composer and Command Studio](Composer-and-Command-Studio)
- [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI)
- [Appearance, Themes, Fonts, and Ghostty](Appearance-Themes-Fonts-and-Ghostty)
