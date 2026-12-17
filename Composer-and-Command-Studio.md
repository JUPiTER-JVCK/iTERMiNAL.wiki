# Composer and Command Studio

iTERMiNAL separates drafting a command from running it. The **Floating Composer** gives you a syntax-highlighted, risk-aware command editor floating over your workspace, and **Command Studio** provides a 7-section offline reference, builder, explainer, simulator, and validator backed by curated recipes and option specs.

---

## Floating Composer

Focus the composer anytime with `⇧⌘R`, or minimize and expand it between a floating card and a **32pt pill** with `⇧⌘M`.

- **Draggable card:** Drag anywhere inside the workspace; position is clamped with a 12pt margin so the card never gets lost off-screen.
- **Retractable transcript:** Expand or collapse the composer's transcript area independently.
- **32pt collapsed pill:** Shows the active target icon, `"Run anything"` (or `"Ask anything"` in AI mode), and a live status dot for a running shell or spinner for an active AI request. Drag the pill to move it, or right-click to switch targets without expanding.

### 3 Composer targets

Switch between three targets (`ComposerTarget`):

| Target | Short label | Behavior |
|---|---|---|
| **Active terminal** | Terminals | Sends your command to the currently focused terminal pane when you press Return. |
| **Composer's own shell** | Composer's shell | Runs commands in the composer's own persistent background shell and displays output in the composer transcript. |
| **AI assistant** | AI | Routes your prompt into per-Space Composer Chat (also accessible from shell targets with the `@ai` or `@ai:` prefix). |

### Syntax highlighting (`ShellTokenizer` and `CommandResolver`)

- **`ShellTokenizer`** lexes 6 token kinds (`command`, `flag`, `string`, `variable`, `op`, `comment`) in UTF-16 ranges and recognizes **10 prefix commands** (`sudo`, `doas`, `env`, `time`, `nohup`, `exec`, `command`, `builtin`, `nice`, `xargs`) so the actual command following a prefix is highlighted accurately.
- **`CommandResolver`** colors commands that are `zsh`/`bash` builtins, found on `PATH`, located in `~/.local/bin`, `~/.cargo/bin`, `~/bin`, or `~/go/bin`, or valid local executable paths. Unknown words stay neutral rather than being flagged as errors; misses are cached for 10 seconds.

### Auto-pairing (off by default)

Enable **Auto-pairing** in **Settings → Composer**. When enabled, `AutoPairing` pairs `(`, `[`, `{`, `"`, `'`, and `` ` ``, steps over existing closing delimiters, and removes both characters when you press Backspace immediately after an opener. Its shell-aware scanner skips pairing inside other quotes, inside comments, after backslashes, and for apostrophes immediately following letters.

### Ghost text, `⌃R` fuzzy history, and `⇥` completion

- **`CommandHistoryIndex`** holds up to **5,000** deduplicated single-line commands in memory (newest-first), combining composer history with an optional tail read of `~/.zsh_history` and `~/.bash_history` (up to **512 KiB**).
- **Ghost text & `⌃R`:** Inline ghost text offers the top match as you type; `⌃R` opens and steps through fuzzy history search (up to 8 suggestion rows).
- **`⇥` completion (local only):** Completes local file paths plus options and subcommands from `CommandSpecs` (**223 tools**). Tab completion never runs against remote SSH sessions.

![Composer history search](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/composer-history.png)

### `ComposerLog` disk retention

`ComposerLog` is the **only** place composer input is written to disk:

- Stored in `~/Library/Application Support/iTERMiNAL/ComposerLog/` (`0700` directory, `0600` files) and **excluded from `.iterminal` exports**.
- Records three session kinds: `.shell`, `.terminals`, and `.assistant`.
- **Caps:** 400 sessions, 1,000 events per session, 4,000 characters per event, and 128 KiB of captured output per session.
- **Retention:** Enabled by default with **30 days** (`A month`) retention. Configurable in **Settings → Composer** to `7` days (A week), `30` days (A month), `90` days (Three months), `365` days (A year), or `0` (Until I delete them).
- Runs best-effort `SecretRedactor.redact` before writing to disk.

### Inline `CommandNotes` and `CommandRisk` (advisory only)

As you draft a command (lines up to **2,000 UTF-16 code units**), `CommandNotes` surfaces inline warnings without ever blocking Return:

- **Syntax checks:** Unclosed single/double/backtick quotes, unclosed brackets, and trailing backslashes.
- **Effect summaries:** Live `CommandExplainer.reviewEffects` preview.
- **`CommandRisk` warnings:** Flags `sudo`/`doas`, file-truncating `>` redirections (non-`/dev/`), recursive or broad `rm`, `dd of=`, `mkfs*`/`newfs*`, destructive `diskutil`, recursive `chmod`/`chown`/`chgrp`, destructive `git` commands (`push -f`/`+`, `reset --hard`, `clean -f`, `checkout`/`restore .`, `branch -D`, skipping dry-runs), `find -delete`, `shutdown`/`reboot`/`halt`, piping `curl`/`wget`/`fetch` or stdin into a shell, and `:(){` fork bombs.

### Skills

**Skills** are reusable single-line or multi-line command templates (maximum **4,000 characters**; rejects control characters other than `\n` and `\t`), each with a name and optional note. Inserting a skill **appends** it after any existing composer draft — it never overwrites your draft and never presses Return.

### Per-Space Composer Chat

When the composer targets **AI assistant**, each Space maintains its own local chat history in `~/Library/Application Support/iTERMiNAL/Chats/<space-id>.json` (excluded from `.iterminal` exports):

- **Caps:** Up to **200 stored messages**, up to **30 context messages**, and **24,000 context characters** per Space.
- **Privacy:** Never sends terminal output automatically; only sends your typed text, prior turns, and optional Space/cwd/branch metadata toggles — always through the mandatory `AssistantRequestReview` window. See [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI).

---

## Command Studio

Open **Command Studio** from the Icon Rail (one of the 7 default pinned items) or the Command Palette (matches both `"Command Studio"` and its legacy alias `"Command Center"`).

### Offline catalog and verified data counts

Command Studio ships with an entirely offline, hand-curated library compiled directly into the app:

- **224 curated programs** and **1,626 curated recipes** (`CommandCenterCuratedData`)
- **223 tools** in `CommandSpecs`, containing **3,621 top-level options (`opt`)** and **439 subcommand options (`sopt`)** (**4,060 total option definitions**), **271 subcommands (`sub`)**, and **447 OS/implementation variants (`variant`)** across 8 typed value kinds (`text`, `number`, `signedNumber`, `file`, `folder`, `glob`, `regex`, `choice`)
- **1,175 sample outputs** in `CommandSamples`

### Dual-mode offline search (`Auto`, `Letters`, `Words`)

Search works 100% offline with three selectable modes (persisted in `commandCenter.searchMode`):

- **`Auto`** (default): Automatically picks `Words` when your query looks like a sentence (3+ words, or 2 words containing stopwords or known synonyms) unless shell tokens like flags, paths, or variables (`- / . ~ = $ _ { } \`) appear; otherwise uses `Letters`.
- **`Letters`** (`.fuzzy`): `fzf`-style character subsequence matching for fast command/flag lookup.
- **`Words`** (`.natural`): Offline **BM25** ranking (`k1 = 1.2`, `b = 0.6`) with stemming, synonym expansion (`synonymWeight = 0.5`), 1-typo tolerance (`typoWeight = 0.8`), coverage weighting (`1.5`), a `0.2` relevance floor, and up to 32 query terms.

### `/usr/bin/man` reader and Ask AI candidate picker

- **Manual reader (`ManPageReader`):** Loads local man pages lazily via `/usr/bin/man <name>` only when you open the Manual section, with a **4-second timeout**, safe-name validation, **6,000-character** default excerpt limit, and caching for `.found`/`.missing` results (retrying `.failed`).
- **Ask AI candidate picker (`CommandCenterAskRequest`):** Strictly opt-in via an explicit button. Sends your redacted question (maximum **300 characters**) plus up to **40** closest offline Command Studio candidates (160 characters per field) and **zero** terminal output. The model returns a JSON array of up to **8** candidate numbers; invalid numbers are discarded. Routed through the mandatory `AssistantRequestReview` window.

### The 7 Command Studio sections

All sections share a live workbench draft (`WorkbenchModel`, 100-level undo stack) and a top command bar (`StudioCommandBar`) with Undo/Redo, Copy, **Insert** (inserts into the Floating Composer — never runs), Expand, live risk (`StudioRisk`), issue count (`StudioCheck`), and an explanation depth picker (`Guided`, `Concise`, `Detailed`):

1. **Reference** — Browse and search the 224 curated programs, 1,626 recipes, typed option tables, and lazy `/usr/bin/man` excerpts. Star any example to save it to Favorites.
2. **Build** — Interactive flag and subcommand workbench (`build` / `explain` / `preview` modes) driven by `CommandSpecs`, with typed inputs and live command assembly.
3. **Explain** — Full-width **Blueprint** breakdown of a command or pipeline. When the window is wide enough, the `380pt` Blueprint side column also stays visible alongside other sections.
   - **Stream routing (`StudioStreams` / `StreamRoutes`):** Visualizes per-stage `stdin`, `stdout`, and `stderr` routing across pipes (`|`, `|&`) and redirections (`<`, `>`, `>>`, `2>`, `2>>`, `&>`, `&>>`, `2>&1`), explicitly marking multiple sources/sinks or ambiguous `|&` order as unresolved (accounting for zsh `multios` vs. other shells).
4. **Validate** — Inspects your draft before you run it:
   - **BSD / GNU / BusyBox variant comparison (`StudioComparison`):** Compares **macOS · BSD / system tools** side-by-side against **Linux · GNU / Debian tools** or **Linux · BusyBox**, displaying tested release, min/max documented versions, verification date, source revision, per-flag compatibility findings, and stream/effect/access differences.
   - **Local session prerequisites (`StudioPrerequisites`):** Resolves each pipeline stage's executable against the focused **local** terminal's reported `currentDirectory` and `livePath` (noting zsh builtins and bundled tool versions). Remote sessions, shell aliases, functions, and system package prerequisites are explicitly marked as unchecked/unknown rather than guessed.
   - **Offline dry-run simulator (`CommandSimulator`):** A 100% offline Foundation-only simulator running against synthetic files, processes, and packets — never executes commands. Provides **3 preview tiers**:
     1. Computed text and file pipeline output (`ls`, `cat`, `grep`, `sort`, `sed`, `awk`, `jq`, and others) with line provenance and dimmed dropped lines.
     2. Before-and-after state diffs for mutating commands (`rm`, `mv`, `cp`, `chmod`, `kill`, and others).
     3. Labeled example outputs from `CommandSamples` for host and network commands.
5. **Learn** — **2 offline simulated lessons** powered by `CommandSimulator`:
   - **Find errors in a log** (`grep` against a simulated `server.log`)
   - **Count matching files** (`find . -type f -name '*.txt' | wc -l`, with a **Load Example** button and an explicit note about filenames containing newlines)
6. **History** — Displays the focused terminal session's OSC 633 shell-integration command blocks (`TerminalBlockList`).
7. **Saved** — Two sub-tabs:
   - **Skills** (`SkillsView`) — Create, edit, and insert your saved multi-line command templates.
   - **Favorites** (`StudioFavorites`) — Starred Reference examples (keyed by SHA-256 of the command template) organized with user-defined **Collections** and **Notes**.

## See also

- [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History)
- [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI)
- [Automations and Scripting API](Automations-and-Scripting-API)
- [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts)
