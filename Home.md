# iTERMiNAL Wiki

iTERMiNAL is a native macOS terminal application built with SwiftUI, AppKit, and `SwiftTerm` (`v1.20.0`). There is no Electron runtime, no web wrapper for the terminal, and no cloud account required. It runs as a Universal binary (`arm64` and `x86_64`) on macOS 14.0 and later.

This Wiki documents the current `main` codebase (latest stable release: `v7.0.4`). Every feature, limit, Keychain key, and caveat described here is verified directly against the Swift source tree.

![iTERMiNAL main workspace](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/workspace.png)

## Where to start

Pick the path that matches what you are doing:

- **Using iTERMiNAL daily** — Start with [Installation and Getting Started](Installation-and-Getting-Started) to install a build and clear Gatekeeper, then read [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout), [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History), and [Composer and Command Studio](Composer-and-Command-Studio).
- **HTTP and network work** — Read [Web Studio](Web-Studio) for the Requests client, Site Explorer, and 13-page Network inspector, plus [Remote Sessions, SSH, SFTP, VNC, and Proxmox](Remote-Sessions-SSH-SFTP-VNC-and-Proxmox) for SSH hosts, tunnels, and Proxmox VE.
- **Binary and forensic analysis** — Read [`#HEX` Binary Inspector and Forensics](HEX-Binary-Inspector-and-Forensics) for the 8-mode hex inspector, 27 structure parsers, and `.iterminal-evidence` capture workflow, alongside [Bytes Toolkit and Developer Panels](Bytes-Toolkit-and-Developer-Panels) for the 33-tool `Bytes` panel and Data Explorer.
- **Scripting and automation** — Read [Automations and Scripting API](Automations-and-Scripting-API) for non-executing triggers, scoped Keychain grants, the local Unix socket API, and `iterminalctl`, plus [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI) for per-Space AI policies and mandatory request review.
- **Building and contributing** — Read [Installation and Getting Started](Installation-and-Getting-Started) for source builds with Xcode 26 and `XcodeGen 2.49.0`, then [Architecture, Development, and Roadmap](Architecture-Development-and-Roadmap) for the source map, CI pipeline, test suites, and design boundaries.

## Complete Wiki directory

| # | Page | Covers |
|---:|---|---|
| 01 | [Home](Home) | Landing hub, role-based entry paths, and Wiki index. |
| 02 | [Installation and Getting Started](Installation-and-Getting-Started) | Downloads, Gatekeeper/ad-hoc signing, source builds, Finder integration, Dock icon, Menu Bar Extra, macOS Shortcuts, and Settings overview. |
| 03 | [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout) | Spaces, tabs, recursive split panes, pop-out windows, 15 side panels, trailing and bottom docks, icon rail, Command Palette, Task Manager, and Home weather. |
| 04 | [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History) | SwiftTerm engine, Metal GPU opt-in, HDR cursor glow, opacity, `TERM`/terminfo, profiles, zsh OSC 633 integration, colored output, links/drops, active program detection, attention, and Terminal Session History. |
| 05 | [Composer and Command Studio](Composer-and-Command-Studio) | Floating Composer (3 targets, syntax highlighting, history, log retention, Skills, Chat) and 7-section Command Studio (224 programs, 1,626 recipes, 223 specs, offline simulator, variant comparison). |
| 06 | [Web Studio](Web-Studio) | Requests client (Params, Authorization, Collections, Extract, Connection), 3-page Site Explorer, and 13-page Network inspector. |
| 07 | [`#HEX` Binary Inspector and Forensics](HEX-Binary-Inspector-and-Forensics) | 8-mode `#HEX` inspector, piece-table editing, 27 structure parsers, 19 carvers, Hilbert Byte Map, and `.iterminal-evidence` forensic capture packages. |
| 08 | [Bytes Toolkit and Developer Panels](Bytes-Toolkit-and-Developer-Panels) | 33-tool `Bytes` panel, Data Explorer (JSON/JSONL/YAML/TOML), Browser panel, File Browser, Environment Inspector, local Containers, and Notes. |
| 09 | [Remote Sessions, SSH, SFTP, VNC, and Proxmox](Remote-Sessions-SSH-SFTP-VNC-and-Proxmox) | SSH/Mosh/Custom transports, `ControlMaster`, SFTP, SSH keys, host shorthand, auto-reconnect, tunnels, listening ports, Bonjour, built-in VNC/RFB viewer, and Proxmox VE. |
| 10 | [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI) | 5 provider presets, loopback `/models` discovery, endpoint-scoped Keychain keys, per-Space Local-only AI, mandatory request review, 9 AI entry points, and best-effort redaction. |
| 11 | [Automations and Scripting API](Automations-and-Scripting-API) | 5 triggers, 4 non-executing actions, rate limiting, local Unix socket NDJSON API (33 commands, 27 events), scoped `APIGrant` tokens, Emergency Stop, and `iterminalctl`. |
| 12 | [Appearance, Themes, Fonts, and Ghostty](Appearance-Themes-Fonts-and-Ghostty) | 10 WCAG-checked App Themes, 12 accents, 34 Terminal Themes, Theme Editor, Workspace Frame controls, Nerd Font cascade, app-local font import, Ghostty theme import, and `contrib/ghostty/`. |
| 13 | [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts) | Pinned bundled tools (`superfile`, `btop`, `ripgrep`, `bat`, `imgcat`, Symbols Nerd Font Mono), 147-entry `ShortcutCatalog`, 30 editable menu bindings, and 24 Quick Reference sections. |
| 14 | [Security, Privacy, and Backup](Security-Privacy-and-Backup) | Threat model, Hardened Runtime vs. App Sandbox rationale, narrow ATS, full Keychain inventory, Secure Keyboard Entry, and `.iterminal` v2 snapshot format with import sanitization. |
| 15 | [Architecture, Development, and Roadmap](Architecture-Development-and-Roadmap) | 512-file `Sources/` map, `TerminalEngine` and `FileSystemProvider` seams, 8-job CI pipeline, test suites, Roadmap, and *Considered and left out*. |
| 16 | [Screenshot Tour](Screenshot-Tour) | All 34 canonical screenshots grouped by product area. |

## See also

- [Installation and Getting Started](Installation-and-Getting-Started)
- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Screenshot Tour](Screenshot-Tour)
- [Security, Privacy, and Backup](Security-Privacy-and-Backup)
