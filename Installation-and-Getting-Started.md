# Installation and Getting Started

iTERMiNAL is a native macOS application requiring **macOS 14.0 or later** on Apple Silicon (`arm64`) or Intel (`x86_64`). There is no built-in auto-updater and no custom URL scheme. Updates are installed by downloading a new build or building from source.

---

## Downloading a build (no Xcode needed)

Prebuilt Universal binaries are published under [GitHub Releases](https://github.com/JUPiTER-JVCK/iTERMiNAL/releases):

- **Stable version releases** (for example `v7.0.4`) are the only releases not marked as prereleases. [`releases/latest`](https://github.com/JUPiTER-JVCK/iTERMiNAL/releases/latest) always points to the newest stable version release and includes a generated changelog.
- **Per-build prereleases** (`Build <n> — <sha>`, tagged `build-*`) are published automatically from every green build of `main`. They are full Release builds with the same configuration as a version release, but because this repository has immutable releases enabled, each build receives its own permanent tag rather than a rolling link.
- **Branch CI artifacts**: To test an unmerged pull request or branch, download the `iTERMiNAL-app` artifact from the [Actions tab](https://github.com/JUPiTER-JVCK/iTERMiNAL/actions). Artifacts require a GitHub account to download and expire after 90 days.

### Gatekeeper and ad-hoc signing

Published builds are **ad-hoc signed** with Hardened Runtime enabled. They are **not** signed with an Apple Developer ID certificate and are **not** notarized.

When you download a zip file through a browser, macOS attaches the `com.apple.quarantine` extended attribute. Because the app is not notarized, Gatekeeper will refuse to open it ("damaged or can't be verified") until you clear quarantine or explicitly approve it:

```sh
unzip iTERMiNAL-*.zip
xattr -dr com.apple.quarantine iTERMiNAL.app
open iTERMiNAL.app
```

Right-clicking `iTERMiNAL.app` and choosing **Open** also works.

Every release build is signed before publication and verified by CI before upload. Running an unsigned copy is not supported because macOS ties per-app permissions — such as Local Network access — to a bundle signature.

> **Caveat (untested on a real Mac):** Local Network permission behavior on ad-hoc signed builds cannot be verified by CI signing checks alone. If macOS prompts for Local Network access when using Bonjour discovery or local LAN inspection, approve it in **System Settings → Privacy & Security → Local Network**.

---

## Building from source

Source builds require:

- **macOS 14.0+** to run
- **Xcode 26** (required to compile `Resources/AppIcon.icon`, the Icon Composer app icon)
- **XcodeGen** (`2.49.0` is pinned in `scripts/tools.env` and proven in CI; Homebrew's version may be newer)

Generate the Xcode project and open it:

```sh
brew install xcodegen
xcodegen generate
open iTERMiNAL.xcodeproj
```

Select the `iTERMiNAL` scheme and build/run. No `Package.resolved` is committed; Xcode resolves `SwiftTerm` (`v1.20.0`, commit `5d14406844143538cd8f8851d2d8a67c1fe443e5`) from `project.yml`.

### Optional `Vendor/` bundled tools and `manifest.json`

A plain source build compiles and runs without the `Vendor/` directory. When `Vendor/Tools` or `Vendor/Fonts` is absent, the post-build copy phase logs a note and skips them, and the app states where a bundled tool or icon font is missing.

To include the bundled tools (`superfile`, `btop`, `ripgrep`, `bat`, `imgcat`) and `Symbols Nerd Font Mono` in a local build, populate `Vendor/` before building:

```sh
scripts/fetch-superfile.sh                                      # needs curl, lipo, codesign
brew install gcc@15 make && scripts/build-btop.sh Vendor/Tools  # builds for this Mac's arch
scripts/fetch-symbols-font.sh                                   # writes Vendor/Fonts/ and Vendor/Fonts/manifest.json
scripts/fetch-cli-tools.sh                                      # rg, bat, imgcat; needs curl, lipo, codesign

# Optional: write Vendor/Tools/manifest.json so Settings → Advanced shows exact versions
# (without it, the tools still run and Settings displays "version unknown")
( . scripts/tools.env && printf '{"btop":"%s","superfile":"%s","ripgrep":"%s","bat":"%s"}\n' \
    "$BTOP_VERSION" "$SUPERFILE_VERSION" "$RIPGREP_VERSION" "$BAT_VERSION" > Vendor/Tools/manifest.json )
```

For exact tool versions, licenses, SHA-256 verification, and bundle sizes, see [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts).

---

## Finder integration

iTERMiNAL registers two Finder entry points in `Info.plist`:

- **Open With / Dock drop / `open -a`**: Registered via `CFBundleDocumentTypes` for `public.folder` with `LSHandlerRank: Alternate`. Using `Alternate` places iTERMiNAL in Finder's **Open With** submenu without taking over as the default handler for folders. You can also drop folders onto the Dock icon or run `open -a iTERMiNAL /path/to/dir`.
- **Finder Services menu**: Registered via `NSServices` as **"New iTERMiNAL Tab at Folder"** (`openTabAtFolder`), accepting both folder items and plain-text file paths.

Folder-opening rules and safety caps:

- At most **8 tabs** (`OpenFolders.limit = 8`) are opened per request; passing more triggers an alert instead of flooding the window with tabs.
- When invoked on plain-text paths through Services, at most **50 lines** (`OpenFolders.maxLines = 50`) are read.
- Opening a folder opens a tab in that folder; opening a file opens its parent folder.
- Relative paths, strings containing control characters, and nonexistent paths are ignored. Duplicate folders are collapsed to one tab.
- Nothing is ever executed automatically when opening a folder.

> **Caveat (untested on a real Mac):** The folder-parsing and cap logic is tested in CI, but the macOS Finder `NSServices` ("New iTERMiNAL Tab at Folder") menu and Dock-drop `Info.plist` wiring have not been manually checked on a physical Mac.

---

## Dock icon behavior

The app icon is compiled from `Resources/AppIcon.icon` (an Xcode 26 Icon Composer asset):

- **macOS 26 and later:** The operating system handles dynamic light and dark icon switching natively across the Dock, Finder, Launchpad, and app switcher. `DockIcon` does nothing at runtime on macOS 26+.
- **macOS 14–15:** While iTERMiNAL is running, `DockIcon` observes `NSApp.effectiveAppearance` and swaps `NSApp.applicationIconImage` between `DockIconDark` and `DockIconLight`. Finder, Launchpad, and the app switcher continue to show the bundle's light icon on macOS 14–15.

---

## Menu Bar Extra and "Keep running with no window"

Enable the menu bar item in **Settings → General**. When enabled, iTERMiNAL adds a window-style `MenuBarExtra` displaying the `terminal` SF Symbol (or `terminal.fill` when any terminal needs attention).

Nothing polls while the menu bar popover is closed. The popover mounts only when opened and ticks its 1-second uptime clock only while visible. Inside the popover you get:

- **Needs attention**: Terminals flagged by BEL / OSC 9 / OSC 777; clicking brings the main window forward and reveals that session.
- **Running**: Active shell sessions with uptime, **Go to**, and **Stop** actions.
- **Tunnels**: Saved background tunnels with status dots and toggle switches, plus ad-hoc tunnels with a **Close** action.
- **Connect**: Saved SSH hosts (up to 12 shown; a search field appears automatically when you have more than 8 saved hosts).
- **Footer**: **New Tab**, **New Tab at Folder…**, **Open iTERMiNAL**, **Settings…**, and **Quit iTERMiNAL**.

### Keep running with no window

When both **Show menu bar item** and **Keep running with no window** are enabled, closing the main window switches the app's activation policy to `.accessory` — hiding the Dock icon while keeping your shells, tunnels, and automations running in the background. Reopening the window from the menu bar restores `.regular` activation policy and the Dock icon.

---

## macOS Shortcuts (`AppIntents`)

iTERMiNAL exposes **8 App Intents**, **3 App Entities** (`Saved Host`, `Workspace`, `Saved Tunnel`), and **3 default App Shortcuts** (`Open iTERMiNAL`, `New Tab`, `Connect to Host`):

| Intent | Title in Shortcuts | Parameters / Return |
|---|---|---|
| `OpenITerminalIntent` | Open iTERMiNAL | Brings the app to the front. |
| `NewTabIntent` | New Tab | Optional `Folder` (`IntentFile`). |
| `NewTabWithTextIntent` | New Tab with Text | `Text` (`String`), optional `Folder`. Types the text at the prompt (converting line breaks to spaces) and **never presses Return**. |
| `ConnectToHostIntent` | Connect to Host | `Host` (`Saved Host` entity). |
| `OpenWorkspaceIntent` | Open Workspace | `Workspace` (`Workspace` entity). *(Note: this intent is still titled "Open Workspace" in code, even though the UI uses "Spaces".)* |
| `StartSavedTunnelIntent` | Start Saved Tunnel | `Tunnel` (`Saved Tunnel` entity). |
| `StopSavedTunnelIntent` | Stop Saved Tunnel | `Tunnel` (`Saved Tunnel` entity). |
| `GetRunningTasksIntent` | Get Running Tasks | Returns `[String]` of running tasks. |

**Security invariant:** No App Intent can execute a command or press Return in a terminal.

> **Caveat (untested on a real Mac):** Whether macOS Shortcuts indexes and displays App Intents reliably from an ad-hoc signed Release build has not been checked on a physical Mac.

---

## Settings overview

Press `⌘,` (or choose **iTERMiNAL → Settings…**) to open the `940×640` Settings window. The left navigation rail includes a search box that matches page titles, subtitles, and legacy panel names (such as `"HTTP Client"` or `"Network Inspector"` for Web Studio).

Settings are organized into **14 pages across 3 groups** (panels without their own settings — such as Notes, Bytes, and Tasks — do not have empty placeholder pages):

### Workspace (4 pages)
1. **General** — Startup behavior, default shell, login shell, default directory, Terminal Profiles, menu bar item, "Keep running with no window", and external editor.
2. **Appearance** — App theme (10 WCAG-checked themes), accent color, Spaces density, Workspace Frame controls (translucency, tint, corner radius, gap, border, UI font design, split focus style, animation speed).
3. **Terminal** — Terminal theme (34 built-in + custom/Ghostty import), font and app-local font import, cursor style, background opacity, scrollback, `TERM` type, colored `ls`/`man`, experimental Metal GPU rendering, and shell integration.
4. **Composer** — Floating composer toggle, width, opacity, vibrancy, transcript height, shell target, auto-pairing, shell history suggestions, and `ComposerLog` retention.

### Panels (4 pages)
5. **Browser** — Browser panel homepage.
6. **Command Studio** — Default search mode (`Auto` / `Letters` / `Words`), draft behavior, Ask AI toggle, and rail pinning.
7. **Files** — Hidden files visibility, follow-terminal-directory toggle, and default folder.
8. **Web Studio** — Request timeout, redirect handling, response size limits, link discovery, download folder/size caps, image previews, crawl defaults, and optional `ipinfo.io` token.

### System (6 pages)
9. **Connections** — Saved SSH hosts, SSH keys (`~/.ssh/*.pub` + `ssh-copy-id`), background tunnels, Proxmox VE servers, Pane Attention settings, and Bonjour discovery.
10. **Security** — Local Scripting API toggle, shared token, scoped `APIGrant` tokens, Emergency Stop, Activity log, Secure Keyboard Entry, and data-handling disclosures.
11. **AI** — Provider presets, base URL, model, endpoint-scoped Keychain keys, per-Space AI policies (including Local-only AI), context toggles, and per-Space token usage.
12. **Backup** — Local storage location, `.iterminal` v2 snapshot export/import, and recovery checkpoints.
13. **Shortcuts** — Full viewer and customizer for all 30 editable menu shortcuts.
14. **Advanced** — Preference reset, version info, and bundled tool version status.

![Appearance settings](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-appearance.png)

## See also

- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Appearance, Themes, Fonts, and Ghostty](Appearance-Themes-Fonts-and-Ghostty)
- [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts)
- [Security, Privacy, and Backup](Security-Privacy-and-Backup)
