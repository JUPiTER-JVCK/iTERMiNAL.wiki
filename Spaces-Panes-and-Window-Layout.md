# Spaces, Panes, and Window Layout

iTERMiNAL uses a single main window (`Window("iTERMiNAL")`) because terminal sessions own live AppKit views that cannot be mounted in two places at once. Around that window, you organize work with **Spaces**, **Tabs**, **Recursive Split Panes**, **Pop-Out Windows**, **Side Panels** (with trailing dock tiling), a **Bottom Terminal Dock**, a customizable **Icon Rail**, the **Command Palette**, and the **Task Manager**.

![Main workspace layout](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/workspace.png)

---

## Spaces and tabs

- **Spaces** (internally modeled as `Workspace`) group related tabs, split layouts, panel state, Composer Chat history, and per-Space AI policies.
- New Spaces (`⇧⌘N`) are automatically named `Space 1`, `Space 2`, and so on, always picking the lowest unused number. You can rename any Space and assign it an individual **per-Space accent color** override so different projects or environments are visually distinct at a glance.
- **Tabs** (`⌘T` for a new terminal tab, `⌃⌘W` to close) live inside a Space. Each tab supports a custom name and can be **pinned** (`isPinned`); pinned tabs also appear in the sidebar's **Pinned** section for fast switching.
- Toggle the left sidebar anytime with `⌃⌘S`.

---

## Recursive split panes

Every tab contains a recursive split tree (`PaneNode`) that can split horizontally (side-by-side, `⌘D`) or vertically (stacked, `⇧⌘D`) to arbitrary depth. Close the focused pane with `⇧⌘W`.

A leaf pane can hold any of **4 pane types**:

| Pane type | Internal kind | What it hosts |
|---|---|---|
| Terminal | `.terminal` | Local shell, SSH/Mosh/Custom remote session, or bundled tool (`btop` / `superfile`). |
| Browser | `.browser` | Embedded WebKit browser (`⇧⌘B` splits directly with a browser). |
| Files | `.files` | Local or SFTP file browser. |
| Web Studio | `.http` | Full Web Studio workspace (Requests, Site Explorer, Network). |

Focus indicators for split panes are configurable in **Settings → Appearance** (`Standard`, `Outline`, `Dim other panes`, or `None`, with 9 focus color choices).

![Recursive split panes](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/split-panes.png)

---

## Pop-out panes and pop-out panels

Because live AppKit terminal and web views can only live in one window at a time, popping a pane or side panel out moves the live view into its own frameless window (`820×520` default size):

- **In the main window**, the vacated slot shows a placeholder (`"… is in its own window"`) with a **Bring Back** button.
- **Closing the pop-out window** returns the pane or panel directly back to its original slot in the main window without restarting the shell or reloading the web view.
- **Session-only geometry:** Pop-out window state is intentionally not persisted across app quit and is excluded from `.iterminal` exports. On next launch, panes and panels open back inside the main window.

iTERMiNAL also provides a separate `Remote Desktop` window scene (`1024×720`) for built-in VNC/RFB sessions.

---

## Side panels and trailing dock tiling

iTERMiNAL includes **15 side panels** (`SidePanel`):

| # | Panel | Shortcut | Purpose |
|---:|---|---|---|
| 1 | **Browser** | `⌥⌘B` | Embedded WebKit browser with DevTools, Live DOM, Network Log, and Visit Log. |
| 2 | **Files** | `⌥⌘F` | Local and SFTP file browser with Quick Look and sanitized Markdown preview. |
| 3 | **Notes** | `⌥⌘N` | Multi-tab, Space-independent local scratchpad (`Notes/notes.json`). |
| 4 | **superfile** | `⌥⌘S` (`⌥⇧⌘S` full) | Bundled terminal file manager. |
| 5 | **btop** | `⌥⌘P` (`⌥⇧⌘P` full) | Bundled system resource monitor. |
| 6 | **Web Studio** | `⌥⌘R` | HTTP Requests client, Site Explorer, and 13-page Network inspector. |
| 7 | **`#HEX`** | `⌥⌘Y` | 8-mode binary inspector, structure parser, and forensic evidence workspace. |
| 8 | **Bytes** | `⌥⌘K` | 33-tool in-memory encoding, hashing, number, and format toolkit. |
| 9 | **Tasks** | `⌥⌘T` | Live Task Manager for running shells, tools, and tunnels. |
| 10 | **Automations** | — | Non-executing rules triggered by shell events, attention, output, or schedules. |
| 11 | **Skills** | — | Reusable multi-line command snippets (append-only, never auto-run). |
| 12 | **Command Studio** | — | 7-section offline command reference, builder, explainer, simulator, and validator. |
| 13 | **Environment** | — | Live process environment and `PATH` inspector for local terminals. |
| 14 | **Data** | — | Structured Data Explorer for JSON, JSONL, YAML, and TOML. |
| 15 | **Containers** | — | Local Docker, Podman, and nerdctl container inspector. |

> **Minor UI quirk:** Under the **Panels** menu bar item (`CommandMenu("Panels")`), both `#HEX` (`⌥⌘Y`) and `Bytes` (`⌥⌘K`) currently display the menu text `"Toggle #HEX Panel"`. The shortcuts and rail icons still toggle their respective panels, and `Help → Keyboard Shortcuts` (`⌘/`) labels them distinctly.

### Trailing dock tiling

Side panels do not have to sit one at a time. The trailing dock uses a recursive weighted split tree (`DockLayout`) supporting left, right, top, and bottom edge docking:

- Drag a panel to an edge of the trailing dock to **tile** it beside or above/below another open panel.
- Drag onto another panel to **swap** positions, and drag dividers to resize weights.
- The dock layout persists in workspace state using a lenient schema that falls back safely if a layout cannot be decoded, rather than failing to load your workspace.

---

## Bottom Terminal Dock

Toggle the **Bottom Terminal Dock** with `⌘J`. It runs independent terminal tabs anchored beneath the main workspace area and persists its open state, height, and tab list (`bottomDockOpen`, `bottomDockHeight`, `dockTabs`).

Bottom dock tabs support both:

- **Local shells** (remembering their working directory), and
- **Remote SSH sessions** (linked to a saved `connectionID`).

![Bottom terminal dock](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/dock.png)

---

## Icon Rail customization

The far-left **Icon Rail** (`RailItem`) has:

- **2 fixed items** that are always present: **Home** and **Spaces**.
- **15 pinnable items** (one for each `SidePanel`), available alphabetically from the `···` overflow menu.
- **7 default pinned items** on a fresh install: **Tasks**, **Browser**, **Files**, **Notes**, **Web Studio**, **`#HEX`**, and **Command Studio**.

You can pin or unpin any of the 15 side panels from the `···` menu to keep the rail minimal.

---

## Command Palette (`⌘K`)

Press `⌘K` to open the **Command Palette**:

- **Fuzzy matching:** Case-insensitive subsequence matching (for example, typing `sb` matches **Split with Browser**).
- **File search:** Type `/` as the first character to search files under the focused local terminal's current working directory.
- **Legacy search aliases:** Renamed panels still answer to their older names in the palette so muscle memory keeps working:
  - **Web Studio** matches `"HTTP Client"`, `"REST Client"`, `"Network Inspector"`, `"Endpoint"`, and `"IP / CIDR"`.
  - **Command Studio** matches `"Command Center"`.

![Command Palette](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/command-palette.png)

---

## Task Manager (`⌥⌘T`)

The **Task Manager** panel (`⌥⌘T`) lists running local shells, remote sessions, bundled tool sessions, and active tunnels with a 1-second live uptime clock. When more than 3 tasks are active, a filter field appears automatically so you can narrow the list and jump to or stop any task.

![Task Manager panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/tasks.png)

---

## Home page and opt-in weather

Selecting **Home** in the icon rail opens the Home overview page, which includes an optional weather widget powered by **Open-Meteo** (`geocoding-api.open-meteo.com` and `api.open-meteo.com`):

- **Strictly opt-in:** When no city is configured, iTERMiNAL builds and sends **zero** network requests.
- **No API key and no disk cache:** Requests use HTTPS over an ephemeral `URLSession` (`urlCache = nil`, 10-second request / 20-second resource timeout, 64 KiB response cap, 80-character city cap) and cache results in memory only for **15 minutes**.
- **Disambiguation and units:** You can enter `"City, Region"` or `"City, Country"` (iTERMiNAL fetches up to 10 geocoding candidates and requires an exact region, country, or country code match when a qualifier is provided) and switch between Metric (`°C`, `km/h`) and Imperial (`°F`, `mph`).

## See also

- [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History)
- [Composer and Command Studio](Composer-and-Command-Studio)
- [Web Studio](Web-Studio)
- [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts)
