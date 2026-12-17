# Screenshot Tour

All **34** canonical screenshots of iTERMiNAL, organized across six product areas and published to `docs/images/`.

> **Capture provenance:** **31 of 34** captures were refreshed from `HEAD` (`8ca5e14`) via the automated `screenshots.yml` workflow on `macos-26` (Run `50130202808`). **3 captures** (`ai-assistant.png`, `extract-ask.png`, and `terminal-context-menu.png`) retain their prior valid captures because headless capture was intercepted by the mandatory `AssistantRequestReview` window (for the two AI scenes) and blank popup menu rendering (for `terminal-context-menu.png`).

---

## 1. Window, Spaces, and Panes

### Main Workspace Window
Icon rail, Spaces sidebar with a pinned tab, git history terminal, and the floating syntax-highlighted composer showing a live `CommandRisk` warning (`Overwrites the file it writes to.`).
![Main workspace window](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/workspace.png)

### Recursive Split Panes
A single tab split into three panes—git history terminal, request log terminal, and an embedded Files pane—with the minimized composer pill at the bottom.
![Split panes](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/split-panes.png)

### Bottom Terminal Dock
The collapsible bottom terminal dock running two shell tabs underneath the main terminal and composer.
![Bottom terminal dock](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/dock.png)

### Task Manager (`⌥⌘T`)
Task manager listing running shells across Spaces with command, location, live uptime, and Go to / Stop controls.
![Task manager panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/tasks.png)

### Command Palette (`⌘K`)
Searchable action list with fuzzy subsequence matching and keyboard shortcut hints.
![Command palette](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/command-palette.png)

---

## 2. Terminal and Bundled Tools

### Terminal Context Menu
Right-click menu with Copy, Paste, Select All, Find, Clear Scrollback, Split Right/Down, New Tab, and Close Pane *(prior valid capture retained — headless popup menu rendered blank in Run `50130202808`)*.
![Terminal context menu](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-context-menu.png)

### Colored `ls` Output
Theme-aware ANSI colors for folders, symlinks, and executables (`ls -AF`).
![Colored ls output](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-colors.png)

### Colored `man` Pages
The `ls` manual page rendered in `less` with colored headings, options, and arguments.
![Colored man page](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-colors-man.png)

### Bundled CLI Tools (`imgcat`, `bat`, `rg`)
Inline image rendering with `imgcat`, syntax-highlighted source viewing with `bat`, and fast search matches with `rg`.
![Bundled CLI tools](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-tools.png)

### Bundled `superfile` Panel (`⌥⌘S`)
Terminal file manager running in a panel using the active terminal theme and bundled Nerd Font icons.
![superfile panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/superfile.png)

### Bundled `btop` Panel (`⌥⌘P`)
System resource monitor running in a panel with dynamically matched terminal theme colors.
![btop panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/btop.png)

---

## 3. Composer and AI

### Composer History Search (`⌃R`)
Fuzzy history search inside the floating composer matching `"git"`.
![Composer fuzzy history search](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/composer-history.png)

### `@ai` Assistant Reply
Inline assistant response above the composer with explanation, risky command warning (`Throws away uncommitted changes.`), and Insert / Copy / Save actions (never auto-executed) *(prior valid capture retained — headless capture intercepted by mandatory `AssistantRequestReview` window in Run `50130202808`)*.
![AI assistant reply](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/ai-assistant.png)

### Error Help Prompt
After a failed `make` command, the composer offers **Explain** and **Fix it** actions.
![Error help prompt](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/error-help.png)

### Settings → AI
AI provider configuration showing the local Ollama preset, base URL, model discovery (`List Models`), endpoint-scoped Keychain key settings, and per-Space policy selector (`AI in hello-api`).
![Settings AI page](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-ai.png)

---

## 4. Web Studio (Requests, Site Explorer, and Extract)

### Web Studio — Requests
Web Studio in `Requests` mode (`Requests | Site Explorer | Network`), showing the Library drawer (`Collections | History | Visits`), `Headers | Params` segmented control, `Authorization` picker, `200` status timing and size (`41 ms`, `319 bytes`), and `Body | Headers | Extract | Connection` response tabs with formatted JSON.
![Web Studio Requests mode](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/http-client.png)

### Web Studio — Site Explorer Console
Non-brute-forcing Site Explorer (`Console | Crawl | Site Map`) opening a local site, listing discovered paths with declaration sources, and printing the `/docs` tree.
![Web Studio Site Explorer Console](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/site-explorer.png)

### Extract — Images
Opt-in image preview list with thumbnails, filter box, selection controls, Download, and Export.
![Web Studio Extract images](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-images.png)

### Extract — Query
Running a CSS selector query (`img::attr(src)`) directly against the fetched response body.
![Web Studio Extract query](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-query.png)

### Site Explorer — Crawl Confirmation
Explicit confirmation sheet before crawling, showing page cap (25), depth (2), 1 s delay, folder scope, and policy lines.
![Site Explorer crawl confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl-confirm.png)

### Site Explorer — Crawl Results
Sequential crawl results listing HTTP status, page title, depth, category pills (`Pages`, `Links`, `Images`, `Video & audio`, `Files`), and paths excluded by `robots.txt`.
![Site Explorer crawl results](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl.png)

### Site Explorer — Deduplicated Crawl Links
Deduplicated link inventory with occurrence counts and first-seen page.
![Site Explorer crawl links](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl-links.png)

### Extract — Ask AI Confirmation
Confirmation sheet before sending extracted content to the AI assistant, showing destination, question, and full outgoing payload disclosure.
![Web Studio Extract Ask confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-ask-confirm.png)

### Extract — Ask AI Result
Assistant-extracted table of regions, revenue, and costs clearly labeled as written by the assistant *(prior valid capture retained — headless capture intercepted by mandatory `AssistantRequestReview` window in Run `50130202808`; shows the previous `HTTP Client` tab header)*.
![Web Studio Extract Ask result](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-ask.png)

### Extract — Asset Download Confirmation
Confirmation sheet before downloading extracted assets, listing target hosts, destination folder, size limit, and skipped files.
![Web Studio Extract download confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-download-confirm.png)

---

## 5. Browser and Files (Local and SFTP)

### Browser Panel (`⌥⌘B`)
Built-in WebKit browser panel beside a terminal with multiple tabs and an address bar.
![Browser panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/browser.png)

### Local Files Panel (`⌥⌘F`)
File browser panel beside a terminal listing local project files, previewing `README.md`, and showing modification times.
![Local Files panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files.png)

### SFTP Troubleshooting Card (`RemoteProblemView`)
Plain-English diagnosis for a refused SFTP sign-in with five numbered steps and copyable/guided recovery actions.
![SFTP sign-in refused troubleshooting card](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-denied.png)

### SFTP Shared Sign-In (`ControlMaster`)
Remote file browser sharing an open terminal tab's SSH sign-in, indicated by the link icon beside the path.
![SFTP sharing a terminal SSH sign-in](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/files-sftp-shared.png)

---

## 6. Appearance, Shortcuts, and Security

### Light Theme
Main window using the built-in light appearance.
![Main window in light theme](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/light-theme.png)

### Custom Look
Catppuccin Mocha terminal theme, purple accent, rounder workspace frame, and rounded UI font design.
![Customized workspace appearance](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/custom-look.png)

### Keyboard Shortcuts Viewer (`⌘/`)
Searchable shortcut reference showing grouped bindings across the app and bundled tools.
![Keyboard shortcuts viewer](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/keyboard-shortcuts.png)

### Settings → Appearance
Theme, accent color, terminal opacity, and workspace frame controls with live preview.
![Settings Appearance page](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-appearance.png)

### Settings → Security
Local Scripting API (disabled by default), Emergency Stop, searchable `API activity` log with decision filter, and Secure Keyboard Entry.
![Settings Security page](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-security.png)

---

## See also

- [Home](Home)
- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Web Studio](Web-Studio)
- [Appearance, Themes, Fonts, and Ghostty](Appearance-Themes-Fonts-and-Ghostty)
