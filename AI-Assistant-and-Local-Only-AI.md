# AI Assistant and Local-Only AI

iTERMiNAL's AI assistant is strictly opt-in, works with both cloud and local OpenAI-compatible servers, enforces a **mandatory pre-send review window** on every request, and supports per-Space **Local-only AI** policies that refuse any non-loopback destination.

![AI Assistant in the Floating Composer](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/ai-assistant.png)

---

## Provider presets and transport security

Configure providers in `Settings → AI`. iTERMiNAL includes **5 presets**:

| Preset | Default base URL | Default model | Notes |
|---|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o-mini` | Standard `/chat/completions` |
| **Claude** | `https://api.anthropic.com/v1` | `claude-haiku-5-5` | Uses Anthropic's OpenAI-compatible `/chat/completions` endpoint; requires a workspace-scoped API key (no `anthropic-workspace-id` header is sent). Automatically strips `temperature < 1` on `api.anthropic.com` because Anthropic's OpenAI-compatible endpoint returns HTTP 400 for values like `0`. |
| **Ollama** | `http://127.0.0.1:11434/v1` | *(discovered)* | Loopback server |
| **LM Studio** | `http://127.0.0.1:1234/v1` | *(discovered)* | Loopback server |
| **Custom** | *(user-supplied)* | *(user-supplied)* | Works with `llama-server` (llama.cpp) or any OpenAI-compatible server. There is no fixed llama.cpp preset because `llama-server` uses port `9931` in source vs `8080` in Docker documentation. |

![Settings — AI configuration](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-ai.png)

### Loopback `/models` discovery

For loopback hosts (`localhost`, `127.0.0.1`, `::1`), iTERMiNAL can query `/models` without sending an API key (5-second timeout, no caching, no redirects). It parses both OpenAI (`data[].id`) and Ollama (`models[].name` / `model`) formats, capped at **200 models**, **200 characters** per model name, and **2 MB** per response, stripping names containing control characters.

### Transport safeguards

- **No redirects (`AssistantNoRedirects`):** HTTP redirects are rejected outright so an API key or prompt can never be bounced to another host.
- **Ephemeral, direct sessions:** Uses `URLSessionConfiguration.ephemeral` with cookies and credential storage disabled. For loopback endpoints, iTERMiNAL explicitly zeroes out macOS system HTTP, HTTPS, SOCKS, PAC, and WPAD proxy settings so local requests cannot be diverted through a corporate or system proxy.
- **256 KiB payload cap:** Every request body is hard-capped at **256 KiB** (`262,144` bytes), enforced both in the review window and immediately before network dispatch.

---

## Endpoint-scoped Keychain storage and legacy migration

API keys are stored in the macOS Keychain under service `com.jupiterjvck.iterminal` using endpoint-scoped account names:

- **Active key format:** `assistant.endpoint.<baseURL>`
- **Legacy migration:** Earlier versions stored keys under legacy single-provider Keychain accounts (such as `assistant.apiKey` and a provider-specific Claude account). Those legacy accounts are **no longer written**—they are retained strictly as a read-only migration source behind an opt-in **Use Previously Saved Key…** confirmation dialog in `Settings → AI`.

---

## Per-Space AI policies and Local-only AI

Each Space can choose one of three policies in `Settings → AI`:

1. **App default** — Inherits the global provider and model.
2. **Workspace provider** — Uses an explicit base URL and model for that Space.
3. **Local-only AI** — Restricts all AI requests from that Space to a local loopback server.

### Strict Local-only AI enforcement

- **Literal loopback IP only:** When **Local-only AI** is enabled, the endpoint host must be a literal **`127.0.0.1`** or **`[::1]`**—the hostname `localhost` is **not** accepted (avoiding `/etc/hosts` or DNS surprises).
- **Zero remote fallback:** If the endpoint is not a literal loopback IP, the request fails immediately with `.localEndpointRequired`. It never falls back to a cloud provider.
- **Import protection:** Importing a `.iterminal` backup sets `requiresEndpointApproval = true` on imported Local-only policies, refuses to weaken an existing Space's Local-only restriction, and locks legacy archives into Local-only + approval-required until you explicitly re-approve the endpoint in `Settings → AI`.
- **Token usage:** Settings tracks the last request's reported `prompt_tokens` and `completion_tokens` per Space.

---

## Mandatory `AssistantRequestReview` window

Every AI request across all 9 entry points passes through a single app-wide **Review AI Request** panel (`680×560`, min `520×400`) before a single byte leaves the app. Concurrent requests are refused while a review is already open.

The review window shows:

- Provider, model, Space scope (labeled `<Space> · Local-only AI` when restricted), and the exact destination `chatURL`.
- An explicit loopback caveat when targeting local addresses: *"Loopback connection. The server may forward requests upstream."*
- Exact payload byte count (against the 256 KiB ceiling) and estimated input tokens.
- **Per-message include/exclude toggles** (system instructions and the latest user message remain required).
- **Edit Included Text:** Edit any included message inline before sending (re-sanitized on save).
- **Request JSON:** An expandable drawer displaying the **exact serialized UTF-8 JSON bytes** that will be written to the wire.

After you click Send, iTERMiNAL re-validates the route and Space policy one more time before dispatching.

---

## All 9 AI entry points

Every entry point routes through `AssistantServiceProvider` and the mandatory review window:

1. **`@ai` composer submit:** Prefix a Floating Composer line with `@ai` or `@ai:` to ask a one-off question.
2. **Composer multi-turn AI Chat:** Switch the Composer target to **AI assistant** for a per-Space conversation stored locally in `~/Library/Application Support/iTERMiNAL/Chats/<space-id>.json` (up to 200 stored messages, 30 messages / 24,000 characters of context, excluded from `.iterminal` exports). Never attaches terminal output automatically—only your typed text, prior turns, and optional Space/cwd/branch toggles.
3. **Explain / Fix it / Explain selection / Explain what I typed:** Triggered via `⌥⌘E` (Explain the last output), `⌥⌘X` (Suggest a fix), or selection/composer actions. Uses `CommandOutcomeWatcher` (1-second quiet period, 120-second deadline, 64 KiB capture) and 10 failure-signature markers; recent terminal output is sanitized and capped at **6,000 characters**.

![AI error help and fix suggestion](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/error-help.png)

4. **Command Comparison (`"Review Change…"`):** When the AI suggests an edited command, clicking **Review Change…** opens `AssistantCommandComparisonSheet` to inspect the diff between your current draft and the suggested change before inserting it into the composer (never runs automatically).
5. **Terminal Block AI (`TerminalBlockAISheet`):** Opened from [Terminal Session History](Terminal-Shell-Integration-and-History) to inspect a specific shell-integrated command block with line-range selection, optional exit status and duration, `[source-N]` citations, and stale-block detection.
6. **Log Analysis (`LogAnalysisSheet`):** Triggered via **Analyze Log…** on local files in File Browser. Reads up to the last **200 KB** (`200,000` bytes), rejects non-regular or NUL-containing binary files, splits into 12,000-character chunks (question up to 500 chars, note up to 1,500 chars, reply up to 20,000 chars), and runs multi-round map-reduce summarization.
7. **Web Studio AI Extraction:** Summarizes or extracts structured answers from up to **12,000 characters** of an HTTP response (masked before truncation, wrapped in untrusted-data framing). See [Web Studio](Web-Studio).
8. **Command Studio Ask AI:** Sends a redacted question (up to 300 characters) plus up to **40** closest offline Command Studio candidates—zero terminal output—and returns up to **8** validated candidate picks. See [Composer and Command Studio](Composer-and-Command-Studio).
9. **`#HEX` Evidence Summary AI:** Extracts up to **6 excerpts** of up to **8,192 bytes** from verified `.iterminal-evidence` packages, enforcing verbatim or `[redacted]` edits during review and mapping `[e-<uuid>]` citations back to byte ranges. See [`#HEX` Binary Inspector and Forensics](HEX-Binary-Inspector-and-Forensics).

---

## Secret redaction, command risk, and non-executable saved scripts

- **`SecretRedactor` (best-effort only):** Applies 14 compiled regular expressions covering PEM private keys (including truncated blocks), `scheme://user:password@host` URLs, `Authorization` headers, `Bearer` tokens, AWS keys (`AKIA`/`ASIA`/etc.), GitHub tokens (`gh[pousr]_`, `github_pat_`), Slack tokens (`xox[abprs]-`), OpenAI/Anthropic keys (`sk-`), Google API keys (`AIza`), Stripe keys (`[rs]k_(live|test)_`), JWTs (`eyJ…`), CLI secret flags (`--password`, `--token`, `--secret`, `--api-key`, etc.), and same-line key/value assignments (`PASSWORD=`, `"api_key":`, etc.). Fails closed if any regex fails to compile.
  - **Honest limitation:** Redaction is explicitly **best-effort only**. Custom or unknown secret formats can still pass through, which is why the mandatory `AssistantRequestReview` window lets you inspect and edit the exact wire JSON before sending.
- **`CommandRisk`:** Advisory inline warnings in the Composer and AI suggestion cards flag destructive patterns (`sudo`/`doas`, truncating `>`, broad `rm`, `dd of=`, `mkfs*`/`newfs*`, destructive `diskutil`, recursive `chmod`/`chown`/`chgrp`, destructive `git`, `find -delete`, `shutdown`/`reboot`/`halt`, piping `curl`/`wget`/`fetch` into a shell, fork bombs). Warnings are advisory and never block Return.
- **Non-executable `Save…` scripts:** Saving a fenced code block from an AI reply writes plain text with a trailing newline (`script.<ext>` across 24 language mappings, defaulting to `.sh` when untagged or `.txt` when unknown) and **never sets the executable bit (`chmod +x`)**.

---

## See also

- [Composer and Command Studio](Composer-and-Command-Studio) — Floating Composer targets, Skills, and Command Studio Ask AI
- [Web Studio](Web-Studio) — AI Extraction details and consent sheet
- [HEX Binary Inspector and Forensics](HEX-Binary-Inspector-and-Forensics) — AI Evidence Summary integrity rules
- [Security, Privacy, and Backup](Security-Privacy-and-Backup) — Complete Keychain inventory and `.iterminal` backup exclusions
