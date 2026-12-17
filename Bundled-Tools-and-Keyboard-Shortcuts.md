# Bundled Tools and Keyboard Shortcuts

iTERMiNAL bundles a small set of universal (`arm64` + `x86_64`) terminal tools inside the `.app` package so file management, system monitoring, fast search, syntax-highlighted viewing, inline images, and Nerd Font icons work out of the box without Homebrew. It also maintains a single **147-entry** shortcut catalog and a **24-program** Quick Reference for whatever is running in the focused terminal.

---

## Bundled Tools

### Pinned Versions, Licenses, and Bundle Paths

All tool versions are pinned in `scripts/tools.env` (and `project.yml` for `SwiftTerm`) and recorded in `Contents/Resources/Tools/manifest.json` (viewable in `Settings → Advanced`).

| Component | Pinned Version | License | Verification / Build | Bundle Path |
|---|---|---|---|---|
| `SwiftTerm` | `v1.20.0` (`5d144068`) | MIT | SwiftPM revision pin | Linked into `iTERMiNAL` |
| `superfile` (`spf`) | `1.6.1` | MIT | Upstream `arm64` + `amd64` SHA-256 verified, `lipo` universal | `Contents/Resources/Tools/spf` |
| `btop` | `1.4.8` (`cf1da59`) | Apache-2.0 | Built from source on `arm64` + `x86_64` via Homebrew `gcc@15`, `lipo` universal | `Contents/Resources/Tools/btop` |
| `ripgrep` (`rg`) | `16.0.0` | MIT / Unlicense | Upstream `arm64` + `x86_64` SHA-256 verified, `lipo` universal | `Contents/Resources/Tools/bin/rg` |
| `bat` | `0.27.0` | MIT / Apache-2.0 | Pinned download SHA-256 verified (no upstream checksums), `lipo` universal | `Contents/Resources/Tools/bin/bat` |
| `imgcat` | `1` | MIT | Repo-owned POSIX `sh` script (`scripts/imgcat`), **25 MiB** file size cap | `Contents/Resources/Tools/bin/imgcat` |
| `Symbols Nerd Font Mono` | `3.5.1` | MIT | `NerdFontsSymbolsOnly.tar.xz` SHA-256 verified | `Contents/Resources/Fonts/` |
| `XcodeGen` *(CI build tool only)* | `2.49.0` | MIT | SHA-256 verified in CI; **not bundled** in `.app` | — |

### PATH Precedence and Integration

- **CLI tools (`rg`, `bat`, `imgcat`):** `Contents/Resources/Tools/bin` is **appended** to your local shell's `PATH`, so any version you already installed via Homebrew or Cargo takes precedence.
- **Panel tools (`superfile`, `btop`):** Run inside dedicated side panels (`⌥⌘S` / `⌥⌘P`) or full-view panels (`⌥⇧⌘S` / `⌥⇧⌘P`). Opening the panel starts the tool; closing it stops the process. Both automatically pick up your active terminal theme colors (iTERMiNAL generates a matching `btop` theme dynamically).

![Terminal running bundled imgcat, bat, and rg](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/terminal-tools.png)

![Bundled superfile file manager in a panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/superfile.png)

![Bundled btop resource monitor in a panel](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/btop.png)

### Per-Component Size Breakdown

Each universal binary contains both `arm64` and `x86_64` slices:

- **Base app (without bundled tools):** ~5 MB compressed download.
- **`superfile` + `btop`:** add ~30 MB to the download (`btop` accounts for ~3 MB of that; `superfile` accounts for the rest).
- **`ripgrep` (`rg`) + `bat`:** `rg` is ~8.1 MB and `bat` is ~14.2 MB unpacked as universal binaries (~11.2 MB combined compressed upstream archives).
- **`Symbols Nerd Font Mono`:** ~1.7 MB.

### CI Verification Caveat (`x86_64` Slices)

In GitHub Actions, `btop` is compiled and executed on both `arm64` (`macos-15`) and `x86_64` (`macos-15-intel`). The `arm64` slices of `superfile`, `rg`, and `bat` are executed on the `macos-26` assembly runner, while their `x86_64` slices are SHA-256 verified and checked with `lipo`/`otool -L` but **not executed in CI**.

---

## Keyboard Shortcuts

Press **`⌘/`** (`Help → Keyboard Shortcuts`) to open the searchable shortcut viewer, which covers all **147** entries in `ShortcutCatalog.all` across **11** sections:

- **30 `.bound` menu shortcuts** — all **30** are customizable in `Settings → Shortcuts`.
- **7 `.system` shortcuts** — standard macOS chords (`⌘,`, `⌘C`, `⌘V`, `⌘H`, `⌘M`, `⌘W`, `⌘Q`).
- **26 `.view` shortcuts** — context-specific keys inside the `#HEX` dump (5), Composer (10), Web Studio (8), and Command Palette (3).
- **84 `.tool` shortcuts** — built-in keys inside `btop` (40) and `superfile` (44).

![Keyboard Shortcuts window showing searchable grouped bindings](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/keyboard-shortcuts.png)

### Customizable Menu Shortcuts (30 `.bound` Bindings)

Every binding below can be remapped in `Settings → Shortcuts`. Custom bindings must include `⌘` and cannot collide with protected macOS/editing chords (`⌘A`, `⌘C`, `⌘V`, `⌘X`, `⌘Z`, `⇧⌘Z`, `⌘F`, `` ⌘` ``, `⌘,`, `⌥⌘H`, `⌥⌘W`, `⌥⌘Q`, `⇧⌘3–6`, `⌃⇧⌘3–6`) or another catalog binding. Overrides are validated on `.iterminal` import.

| Section | Shortcut | Action |
|---|---|---|
| **General** | `⌘K` | Command palette |
| | `⌘/` | Keyboard shortcuts |
| | `⌥⌘/` | Keys for the program in front (Quick Reference) |
| | `⌥⌘T` | Task manager |
| | `⌃⌘S` | Show or hide the sidebar |
| **Tools** | `⌥⌘P` | btop |
| | `⌥⇧⌘P` | btop in full view |
| | `⌥⌘S` | superfile |
| | `⌥⇧⌘S` | superfile in full view |
| **Tabs and panes** | `⌘T` | New terminal tab |
| | `⇧⌘N` | New Space |
| | `⌘D` | Split right |
| | `⇧⌘D` | Split down |
| | `⇧⌘B` | Split with browser |
| | `⇧⌘W` | Close pane |
| | `⌃⌘W` | Close tab |
| **Panels** | `⌘J` | Terminal dock |
| | `⌥⌘B` | Browser panel |
| | `⌥⌘F` | Files panel |
| | `⌥⌘N` | Notes panel |
| | `⌥⌘R` | Web Studio panel |
| | `⌥⌘Y` | `#HEX` panel |
| | `⌥⌘K` | Bytes panel |
| **Terminal** | `⌘+` | Bigger text |
| | `⌘-` | Smaller text |
| | `⌘0` | Actual size |
| **Composer** | `⇧⌘R` | Focus the composer |
| | `⇧⌘M` | Minimize or expand the composer |
| | `⌥⌘E` | Explain the last output |
| | `⌥⌘X` | Suggest a fix |

*(Note: Under the `Panels` menu bar item, both `#HEX` and `Bytes` currently share the menu text `"Toggle #HEX Panel"` due to a minor label copy quirk in `iTERMiNALApp.swift`; their shortcuts `⌥⌘Y` and `⌥⌘K` and `ShortcutCatalog` labels are distinct.)*

### View-Handled Shortcuts (26 `.view` Bindings)

- **`#HEX` panel (5):** `⌘F` (find), `⌘G` / `⇧⌘G` (next/previous match), `⌘S` (save), `⌘Z` / `⇧⌘Z` (undo/redo) — active while the hex dump has keyboard focus.
- **Composer (10):** `↩` (run), `⇧↩` / `⌥↩` (newline), `↑` / `↓` (history recall or move through suggestions), `→` / `⇥` (accept the gray suggestion), `⇥` (complete filename/options), `⌃R` (fuzzy history search), `⎋` (dismiss suggestion or list), `↩` / `⇥` (insert selected suggestion without running).
- **Web Studio (8):** `⌘↩` (send request from anywhere in Web Studio), `↩` (send from address field, load selected history item, or run Site Explorer prompt), `⌘S` (save request to collection), `↑` / `↓` (Site Explorer prompt history), `⇥` (Site Explorer completion), `⎋` (cancel running command or clear line).
- **Command Palette (3):** `↑` / `↓` (move), `↩` (run selected action), `⎋` (close).

### System Shortcuts (7 `.system` Bindings)

Standard macOS bindings listed in `⌘/`: `⌘,` (Settings), `⌘C` (Copy), `⌘V` (Paste), `⌘H` (Hide iTERMiNAL), `⌘M` (Minimize the window), `⌘W` (Close the window), `⌘Q` (Quit iTERMiNAL).

### Tool Shortcuts (84 `.tool` Bindings)

`⌘/` includes **40** built-in keys for `btop 1.4.8` (matching `btop`'s `F1` help: menu `m`/`⎋`, boxes `1`–`5`, process filter `f`/`/`, tree view `e`, signals `t`/`k`/`s`, pause `u`, quit `q`/`⌃C`, and more) and **44** default hotkeys for `superfile 1.6.1` (navigation `j`/`k`/`h`/`l`, search `/`, dotfiles `.`, panels `n`/`N`/`w`/`⇥`, selection mode `v`, file operations `⌃N`/`⌃R`/`⌃C`/`⌃X`/`⌃V`/`⌃D`, editor `e`/`E`, prompts `:`/`>`, zoxide `z`, quit `q`/`⎋`).

---

## Quick Reference (`⌥⌘/`)

Press **`⌥⌘/`** to open the **Quick Reference** for whatever program is currently running in the focused terminal (detected via local foreground process inspection, `tmux` client query, `~/.screenrc`, or remote alternate-screen state). It covers **24** program sections:

| Category | Sections |
|---|---|
| **Editors (5)** | `vim` (Vim and Neovim), `helix`, `nano`, `emacs` (terminal), `micro` |
| **Pagers & Manuals (2)** | `pager` (`less` and `more`), `man` |
| **Multiplexers (2)** | `tmux` (reads live prefix), `screen` (reads `~/.screenrc` prefix) |
| **Monitors & File Managers (4)** | `top`, `htop`, `btop`, `superfile` |
| **REPLs (3)** | `python`, `node`, `irb` (Ruby) |
| **Databases (3)** | `psql` (PostgreSQL), `mysql` (MySQL and MariaDB), `sqlite` (`sqlite3`) |
| **Search & Git (3)** | `fzf`, `lazygit`, `gitPatch` (`git add -p`) |
| **Remote & Shell (2)** | `ssh` (escape keys), `shell` (the command line) |

---

## See also

- [Appearance, Themes, Fonts, and Ghostty](Appearance-Themes-Fonts-and-Ghostty)
- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History)
- [Composer and Command Studio](Composer-and-Command-Studio)
