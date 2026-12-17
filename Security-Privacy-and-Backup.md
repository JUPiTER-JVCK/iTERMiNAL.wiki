# Security, Privacy, and Backup

iTERMiNAL is designed around a small set of strict invariants, paired with plain-spoken honesty about where defenses are best-effort and where macOS signing trade-offs apply.

![Settings Security page](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-security.png)

---

## Core Security Invariants

1. **Nothing executes automatically without you pressing Return.**
   - `@ai` suggestions, Error Help fixes (`"Review Change…"`), Command Studio **Insert**, Composer Skills, Automations (`offerSkill` and `openTab`), macOS Shortcuts (`NewTabWithTextIntent`), and Finder Open With / Services never send Return to a terminal.
   - AI `Save…` scripts are written as plain text without setting the executable bit (`chmod +x`).
2. **Hardened Runtime ON, App Sandbox OFF.**
   - Both `iTERMiNAL` and `iterminalctl` are built with `ENABLE_HARDENED_RUNTIME = YES` and `ENABLE_APP_SANDBOX = NO` (verified in CI by `scripts/verify-bundle.py` checking `CS_RUNTIME` on both `arm64` and `x86_64` slices).
   - **Why App Sandbox is off:** Under macOS App Sandbox, child processes inherit the sandbox container, which would block your shell, `ssh`, `sftp`, `git`, and Homebrew tools from accessing `~/.ssh`, repositories, and system binaries outside the container. Hardened Runtime protects the app process itself (and is what Apple notarization requires) without crippling spawned shells.
3. **Ad-hoc signing and Gatekeeper.**
   - Releases are currently ad-hoc signed (`codesign --sign - --options runtime`) rather than Developer ID signed and notarized, so macOS Gatekeeper quarantines downloaded zips until you clear the quarantine attribute (`xattr -dr com.apple.quarantine iTERMiNAL.app`) or use Right-click → Open.
4. **Narrow App Transport Security (ATS).**
   - ATS remains enforced for all routable hosts. Only two narrow exceptions are declared in `Info.plist`:
     - `NSAllowsArbitraryLoadsInWebContent: true` — allows `WKWebView` in the Browser panel to load plain-HTTP local development servers.
     - `NSAllowsLocalNetworking: true` — allows `URLSession` to reach loopback/link-local services (such as Ollama or LM Studio on `127.0.0.1`) without `-1022` ATS errors.
5. **No telemetry, no background network traffic on fresh install.**
   - Home page weather (Open-Meteo) makes zero requests until you configure a city.
   - Bonjour discovery (`_rfb`, `_ssh`, `_sftp-ssh`, `_http`) is browse-only and advertises nothing; endpoints resolve only when you click Connect.
   - Site Explorer is non-brute-forcing, and its Crawl honors RFC 9309 `robots.txt` with sequential concurrency of 1.
   - There is no Sparkle auto-updater and no custom URL scheme (`CFBundleURLTypes`).

---

## Complete Keychain Inventory

All secrets are stored in the macOS Keychain as `kSecClassGenericPassword` items with `kSecAttrAccessibleAfterFirstUnlock` under service **`com.jupiterjvck.iterminal`**. Secrets are never written to `UserDefaults`, workspace state files, or `.iterminal` exports.

| Keychain Account Key / Prefix | What It Stores |
|---|---|
| `local-api-token` | Shared Local Scripting API token (256-bit random, discovery-only by default). |
| `local-api-client.<UUID>` | Per-client scoped `APIGrant` token (up to 64 active grants). |
| `assistant.endpoint.<baseURL>` | Endpoint-scoped AI assistant API key. |
| Legacy single-provider AI keys | Read-only migration source from earlier versions (never written by current builds; migrated only when you confirm `"Use Previously Saved Key…"` in `Settings → AI`). |
| `proxmox.<UUID>` | Proxmox VE API token secret (`user@realm!tokenid` stays in host metadata). |
| `http.env.<collectionUUID>.<environment>.<name>` | Web Studio HTTP environment secret variable (host-pinned to allowed hosts). |
| `ipinfoToken` | Optional IPinfo lookup token in Web Studio › Network. |

*(SSH private keys are never read by iTERMiNAL; `SSHKeys` inspects `.pub` files only and delegates all SSH/SFTP authentication to system `/usr/bin/ssh` and `/usr/bin/sftp`. VNC passwords are used once per connection and never stored.)*

---

## Secure Keyboard Entry

`Settings → Security` includes an opt-in **Secure Keyboard Entry** toggle (off by default).

- Calls Carbon `EnableSecureEventInput()` / `DisableSecureEventInput()` through a balanced state tracker (`SecureInputState`) so enable/disable counts never leak.
- Active only while enabled **and** `iTERMiNAL` is the active application; automatically released when you switch apps or quit.

---

## Best-Effort Secret Redaction and Honest Limits

`SecretRedactor` runs **14** regex patterns (PEM private keys including truncated blocks, `scheme://user:pass@host` URLs, `Authorization` headers, `Bearer` tokens, AWS keys, GitHub tokens, Slack tokens, OpenAI/Anthropic `sk-` keys, Google `AIza` keys, Stripe keys, JWTs, CLI secret flags like `--password`/`--token`/`--api-key`, and same-line key/value assignments) and fails closed if any regex fails to compile.

- **It is explicitly best-effort, not a guarantee.** Custom token formats, hex strings, or opaque secrets without recognizable prefixes will still pass through.
- That is why **every** AI request goes through the mandatory **`AssistantRequestReview`** window showing the exact serialized UTF-8 wire JSON before anything is sent, and why **Terminal Session History** recording displays an explicit warning that displayed screen text can contain echoed input or secrets.

---

## Web Studio and AI Network Guards

- **Web Studio Requests:** Blocks plain `http://` to non-loopback hosts; refuses Authorization header conflicts; pins Authorization headers and Keychain secret variables to the original host/scheme/port across redirects; quarantines downloaded assets; requires explicit confirmation before crawling, downloading, or sending extracted text to AI.
- **AI Assistant:** Disables HTTP redirects (`AssistantNoRedirects`); uses an ephemeral `URLSession` with cookies/credentials disabled and system proxies zeroed on loopback; enforces a hard **256 KiB** payload cap; and in **Local-only AI** mode requires literal `127.0.0.1` or `[::1]` (not `localhost`) with zero remote fallback.

---

## `.iterminal` v2 Backup Format

iTERMiNAL uses account-free local `.iterminal` snapshot files (pretty-printed JSON with sorted keys and ISO-8601 dates, `currentVersion = 2`) instead of CloudKit/iCloud Sync. Archives from newer format versions (`version > 2`) are rejected cleanly.

### What Is Included

- **Workspace layout (`state`):** Spaces, tabs, pinned flags, recursive split layouts, recents, side-panel dock layout, bottom terminal dock tabs, and panel widths.
- **Per-Space AI policies (`assistantPolicies`):** Explicit workspace AI policy records.
- **Preferences (`preferences`):** Appearance (themes, accent, opacity, frame style, density, UI font design), shell path/login/default directory (adopted on import only if the path exists locally), terminal font/cursor/scrollback/theme/GPU/output-color settings, validated shortcut overrides, Browser and Files preferences, Composer appearance/history toggles, non-secret AI settings (base URL, model, context toggles), Web Studio timeouts/caps/crawl presets, and saved SSH connection metadata (no secrets).

### What Is Deliberately Excluded

- **All Keychain secrets** (API tokens, AI keys, HTTP secret variables, Proxmox tokens, IPinfo token).
- **Executable / machine-local definitions:** `TerminalProfile`s (shell paths, `ZDOTDIR`, startup commands), `composerShell`, launch-at-login, HTTP download folder, and imported app-local fonts.
- **Local history and scratch data:** `Notes` (`Notes/notes.json`), `ComposerLog`, Composer Chats (`Chats/<space-id>.json`), Web Studio Request History and Browser Visits, and transient pop-out window geometry.

### Import Sanitization and Recovery Checkpoint

Importing a `.iterminal` file is treated as untrusted input:

1. **SSH `allowScriptedCommands`** is forced `false` on both export and import — a snapshot can never enable `host.exec` on any host.
2. **SSH `confirmBeforeConnecting`** is forced `true` on import for every saved host so restored remote tabs prompt before dialing.
3. **AI policies** run through `AssistantWorkspacePolicy.afterImport(...)`: imported Local-only AI policies require endpoint re-approval, imports cannot weaken an existing Local-only restriction, and legacy archives are locked to Local-only + re-approval until reviewed in `Settings → AI`.
4. **Bounds and allow-list clamping:** Frame values, download/crawl limits, and shortcut overrides are clamped or validated against legal ranges.
5. **Automatic recovery checkpoint:** Before replacing live state, iTERMiNAL refuses to overwrite an already-unreadable state file and writes the previous valid state atomically to **`state.before-import-<UUID>.json`** beside `state.json`.

---

## See also

- [Automations and Scripting API](Automations-and-Scripting-API)
- [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI)
- [Web Studio](Web-Studio)
- [Architecture, Development, and Roadmap](Architecture-Development-and-Roadmap)
