# Architecture, Development, and Roadmap

iTERMiNAL is a native macOS application written in Swift (SwiftUI + AppKit) with a single SwiftPM dependency (`SwiftTerm v1.20.0`, pinned to commit `5d14406844143538cd8f8851d2d8a67c1fe443e5`). The project is generated from `project.yml` using `XcodeGen 2.49.0` and builds as a Universal (`arm64` + `x86_64`) binary for macOS 14.0+.

---

## Source Tree (`Sources/`)

`Sources/` contains **512 Swift files**: **511** files in `Sources/iTERMiNAL/` across **19 top-level directories** (**30 total directories** including nested subsystems under `Bytes/` and `Panels/WebStudio/`) plus **1** file in `Sources/iterminalctl/`.

```text
Sources/
├── iTERMiNAL/
│   ├── AI/               # Provider presets, Local-only AI, AssistantRequestReview, SecretRedactor, LogAnalysis
│   ├── API/              # LocalAPIServer (api.sock), APIRouter (33 commands), EventBus (27 events), APIGrant
│   ├── App/              # 6 SwiftUI scenes, MenuBarExtra, FinderIntegration, DockIcon, 8 AppIntents
│   ├── Automations/      # AutomationRule (5 triggers, 4 actions), AutomationMatching, AutomationEngine
│   ├── Backup/           # .iterminal v2 WorkspaceArchive, import sanitization, recovery checkpoints
│   ├── ByteTools/        # Bytes panel: 33 interactive converters and bit/encoding/hash tools
│   ├── Bytes/            # #HEX binary inspector: lazy random-access, piece-table edits, atomic save, search
│   │   ├── Evidence/     # Digital forensics: .iterminal-evidence packages, custody log, timeline, AI summary
│   │   ├── Map/          # Hilbert-curve Byte Map, Shannon entropy (Miller-Madow), 256x256 Digram
│   │   └── Structure/    # 27 structure parsers, 40+ magic signatures, 19 embedded carvers, 11 PDF rules
│   ├── Chrome/           # AppThemes, TerminalTheme, FrameStyle, ShortcutCatalog (147), Quick Reference (24), Composer UI
│   ├── CommandCenter/    # Command Studio: 224 programs, 1,626 recipes, BM25 search, Workbench, BSD/GNU/BusyBox diff
│   ├── Data/             # Data Explorer: JSON, JSONL, YAML, TOML (50 MB cap)
│   ├── Files/            # FileSystemProvider, local + SFTP providers, SSHConnection, ControlMaster, SSHKeys, RemoteProblem
│   ├── HTTP/             # HTTP client core, byte-preserving Params, Keychain Auth, Collections, Environments, TLS
│   ├── Input/            # ShellTokenizer, CommandSpecs (223 tools / 4,060 options), CommandSimulator, CommandSamples (1,175)
│   ├── Panels/           # Browser, Files, Notes, Environment, Containers, Tasks, MarkdownPreview, EvidenceSummarySheet
│   │   └── WebStudio/    # Unified Web Studio views: Requests, Response, Explorer (Console/Crawl/Site Map), Network (13 pages)
│   ├── Remote/           # RFB/VNC 3.3–3.8 client, Proxmox VE client, ListeningPorts, Bonjour, HostShorthand, host.exec
│   ├── Security/         # KeychainStore (com.jupiterjvck.iterminal), SecureKeyboardEntry
│   ├── Settings/         # AppSettings, 14 Settings pages across 3 rail groups, WorkspaceAISettingsView
│   ├── Terminal/         # TerminalEngine, SwiftTermEngine, HDRCursor, ShellIntegration (OSC 633), TerminalHistory, AutoReconnect
│   └── Workspace/        # Spaces, Tabs, recursive Split Panes, Pop-out Panes/Panels, DockLayout, WorkspaceStore
└── iterminalctl/
    └── main.swift        # Bundled CLI client for api.sock
```

### Key Architectural Seams

- **`TerminalEngine` (`Sources/iTERMiNAL/Terminal/TerminalEngine.swift`):** Isolates the terminal emulator behind a protocol seam. `SwiftTermEngine` (wrapping `InstrumentedTerminalView` on `SwiftTerm v1.20.0`) is the sole shipping implementation.
- **`FileSystemProvider` (`Sources/iTERMiNAL/Files/`):** Abstracts local filesystem operations and `/usr/bin/sftp` (`SFTPFileSystemProvider`) behind a shared interface so the File Browser, Quick Look staging, and `files.list` API work uniformly.

---

## Test Suites and Verification

iTERMiNAL combines native XCTests, a large Foundation-only pure-logic test harness, an isolated UI layout/snapshot QA suite, and standalone verification scripts:

### 1. Native XCTest Suites (`Tests/` — 165 Test Methods)

Registered in `project.yml` and run on `macos-26` in CI (`xctest` job), totaling **165** test methods (**958** `XCTAssert*` calls) across **20** `XCTestCase` classes:

- **`EvidenceTests` (`Tests/Evidence/`):** **22** test methods across 3 classes (`EvidenceTests`, `DataPreservationTests`, `EvidenceSummaryTests`; 143 assertions) covering `.iterminal-evidence` capture, double-read SHA-256 verification, custody chains, interrupted capture recovery, and AI summary bounds.
- **`NetworkingTests` (`Tests/Networking/`):** **143** test methods across 17 classes (815 assertions) plus local HTTP/SSH test fixtures covering Web Studio Requests/Params/Auth/Response/Extraction/Site Map/Overview/Navigation/Cancellation/Keyboard/Layout, `AssistantPolicyTests`, and core networking.

### 2. Pure Logic Harness (`scripts/input-logic-check/`)

- Driven by **`scripts/input-logic-check/sources.txt`**, the single source of truth listing **255** Swift files (**253** production files from `Sources/iTERMiNAL/` + `CommandExampleAudit.swift` + `main.swift`).
- `main.swift` contains **6,424** static `check(` sites expanding to **~41,942+ runtime assertions** covering shell tokenization, `CommandSpecs`, `CommandSimulator`, App Theme WCAG contrast floors, `ShortcutCatalog` parity with `README.md`, `#HEX` parsers/carvers, HTTP/SSH routing, AI policies, and Automations.
- **Foundation-only rule:** Every production file in `sources.txt` must import Foundation only (with one macOS-only exception: `Sources/iTERMiNAL/Remote/RFBAuth.swift` imports `CommonCrypto` for DES).
- Also provides CI utility modes: `--write-shell-integration <dir>`, `--report-metadata` (diffed against `docs/design/command-metadata-coverage.md`), and `--example-fixtures`.

### 3. UI Snapshot & Layout QA (`ui-qa/` — 9 Test Methods)

`ui-qa/Snapshots.swift` defines **9** test methods (`testCapture`, `testThemes`, `testResizeKeepsState`, `testPaletteRunsTheMarkedRow`, `testKeyboardAndShortPane`, `testUnsentWork`, `testFilesListHoldsStill`, `testRequestIntent`, `testTabsAndPanels`). It runs in an isolated scratch mirror (`ui-qa/mirror.sh`, `.uiqa` bundle suffix) against `ui-qa/fixture.py` on `127.0.0.1:8799`, and `ui-qa/check_frames.py` asserts zero clipped, overlapping, or unnamed controls.

*(Honest scope disclosure from `ui-qa/REPORT.md`: motion traces, VoiceOver, Full Keyboard Access, Increase Contrast, Reduce Transparency, live Reduce Motion, macOS 14 runtime, and full-window chrome with two splits/detached panels were not verified in that automated QA pass.)*

### 4. Standalone Verification Scripts (`scripts/`)

- `scripts/api-lists-check.py` — Lexes `Sources/` to verify `EventBus.allEvents` (27), `APIRouter.commands` (33), and `README.md` tables.
- `scripts/explainer-clauses-check.py` — Enforces the closed 20-tool `LENSES` allowlist in `CommandExplainer.phrase`.
- `scripts/imgcat-check.py` — Tests bundled `scripts/imgcat` OSC 1337 output.
- `scripts/shell-integration-check/check.py` — Runs generated `ZDOTDIR` `zsh` files on a real macOS PTY.
- `scripts/command-metadata/check-examples.py` & `check-variants.sh` — Checks curated examples and BSD/GNU/BusyBox command variants.
- `scripts/font-fallback-check/main.swift` — Verifies CoreText resolves Nerd Font icons to bundled `SymbolsNerdFontMono-Regular.ttf`.
- `scripts/verify-bundle.py` — Verifies Mach-O fat headers, `CS_ADHOC` + `CS_RUNTIME` flags, `Info.plist`, and bundled tools.
- `scripts/local-api-check/` — Manual macOS desktop integration test for the real `api.sock` protocol and bundled `iterminalctl` CLI using a disposable profile and Keychain service (not run in CI).

---

## CI/CD Pipeline (`.github/workflows/build.yml`)

The main workflow runs **8 jobs**:

1. **`btop`** (`macos-15` `arm64` + `macos-15-intel` `x86_64`) — Builds `btop 1.4.8` from source with Homebrew `gcc@15`.
2. **`checks`** (`macos-15`) — Runs `input-logic-check`, `diff -u` on `docs/design/command-metadata-coverage.md`, `check-examples.py`, `check-variants.sh bsd`, `shell-integration-check`, `imgcat-check.py`, `api-lists-check.py`, and `explainer-clauses-check.py`.
3. **`command-variants`** (`ubuntu-24.04`) — Runs `check-variants.sh gnu` in `debian:bookworm-slim` and `check-variants.sh busybox` in `busybox:1.37.0` (`--network none`).
4. **`xctest`** (`macos-26`) — Generates the Xcode project with `XcodeGen 2.49.0` and runs `EvidenceTests` and `NetworkingTests`.
5. **`version`** (`ubuntu-latest`) — Resolves `short_version` and monotonically increasing `bundle_version` (`git rev-list --count HEAD`).
6. **`build-slice`** (`macos-26`, parallel `arm64` & `x86_64`) — Compiles Release WMO slices using Xcode 26 (required for `Resources/AppIcon.icon`).
7. **`build`** (`macos-26`) — Restores cached upstream tools, `lipo`-merges `iTERMiNAL`, `iterminalctl`, and `btop` into universal binaries, writes `Tools/manifest.json`, ad-hoc signs inside-out with Hardened Runtime, runs `verify-bundle.py` and `font-fallback-check`, and packages `iTERMiNAL.zip`.
8. **`release`** (`ubuntu-latest`, non-PR runs only) — Publishes immutable `v*` releases or `build-<run_id>.<attempt>` prereleases (respecting GitHub immutable releases).

### Development Notes

- **Single source list rule:** Whenever you add or rename a Foundation-only source file tested by `input-logic-check`, update `scripts/input-logic-check/sources.txt`.
- **Never hand-edit `docs/design/command-metadata-coverage.md`:** Regenerate it via `input-logic-check --report-metadata` if `CommandSpecs` changes.
- **Screenshots workflow:** `.github/workflows/screenshots.yml` is a manual `workflow_dispatch` job on `macos-26` that builds with the `SCREENSHOTS` compilation condition against demo fixtures and produces the 34 canonical PNGs published by `scripts/screenshots/publish.py`.

---

## Roadmap

Two major items remain unshipped:

1. **Optional `libghostty` terminal engine behind `TerminalEngine`:** Design proposal only (`docs/design/libghostty-engine.md`); not yet built. `SwiftTermEngine` remains the sole shipping engine.
2. **Apple Developer ID signed and notarized releases:** Would remove the Gatekeeper quarantine step (`xattr -dr com.apple.quarantine`) and allow verifying macOS Shortcuts and Local Network prompts on notarized builds.

---

## Considered and Left Out

Some capabilities were evaluated and deliberately omitted rather than half-built:

- **CloudKit / iCloud Sync:** Previously implemented (PR #22) and **removed in PR #27** because CloudKit requires an Apple Developer iCloud container. Replaced by account-free `.iterminal` v2 snapshot files.
- **Native Swift SSH client:** iTERMiNAL deliberately delegates to macOS's `/usr/bin/ssh` and `/usr/bin/sftp` so your existing `~/.ssh/config`, `known_hosts`, `ssh-agent`, jump hosts, and Kerberos/hardware-key setups work identically inside and outside the app. `TerminalEngine` and `FileSystemProvider` remain the clean abstraction seams.
- **Secure Enclave SSH keys / per-use key approval:** Requires a custom `ssh-agent` and a signed build; iTERMiNAL instead gives you explicit per-host agent forwarding policies (`sshConfig`, `never`, `ask`, `always`).
- **`mtr`:** Requires raw ICMP sockets (root). iTERMiNAL refuses to ship a setuid-root binary; macOS already ships `ping` and `traceroute`.
- **Bundling `croc`, Helix, Vim, or `curl`:** `croc` and Helix would add ~50 MB of bundle weight; macOS already ships Vim, Nano, and `curl`; Web Studio uses system URL loading with HTTP/2 and provides Copy as cURL.
- **Claiming `bsdtar` and `unzip` archive format lists:** Both ship with macOS, and supported formats vary by macOS release, so iTERMiNAL does not over-promise a fixed list.
- **Bundling additional Nerd Fonts:** Bundling *Symbols Nerd Font Mono* as a process-only CoreText fallback covers every monospace font without bloating the download; users can import any font family locally in `Settings → Terminal`.
- **Custom shell:** iTERMiNAL is intentionally a terminal for your existing `sh`, `bash`, `zsh`, or `fish` shell rather than a replacement shell language.

---

## See also

- [Installation and Getting Started](Installation-and-Getting-Started)
- [Security, Privacy, and Backup](Security-Privacy-and-Backup)
- [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts)
- [Screenshot Tour](Screenshot-Tour)
