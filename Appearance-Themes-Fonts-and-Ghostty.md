# Appearance, Themes, Fonts, and Ghostty

iTERMiNAL separates **App Themes** (window chrome, sidebar, panels, contrast) from **Terminal Themes** (the 16-color ANSI palette plus foreground and background), lets you edit or import Ghostty color palettes, bundles *Symbols Nerd Font Mono* process-only, and ships a standalone `contrib/ghostty/` package if you also use Ghostty.

![Settings Appearance page showing themes, accents, opacity, and workspace frame controls](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/settings-appearance.png)

---

## App Themes and Accent Colors

### 10 WCAG-Checked App Themes

iTERMiNAL ships **10** built-in App Themes, each with both Dark and Light palettes and a paired terminal color scheme (`iTERMiNAL` is the default):

`iTERMiNAL`, `Midnight`, `Nord`, `Solarized`, `Catppuccin`, `Gruvbox`, `Tokyo Night`, `Rosé Pine`, `GitHub`, `Everforest`.

Every App Theme palette is checked in CI (`input-logic-check`) against strict WCAG contrast floors:

- **Primary text:** minimum contrast **7.0:1** (WCAG AAA)
- **Secondary text:** minimum contrast **4.5:1** (WCAG AA)
- **Pane well step:** minimum luminance separation **1.02**

![Main window in light appearance](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/light-theme.png)

### 12 Accent Colors + Custom

Choose from **12** built-in accents (`Red`, `Orange`, `Amber`, `Lime`, `Green` [default], `Teal`, `Sky`, `Blue`, `Indigo`, `Purple`, `Pink`, `Graphite`) or a **Custom** hex color. Individual Spaces can also override the global accent color so production, staging, and local Spaces stand apart at a glance.

---

## Workspace Frame and Layout Chrome

`Settings → Appearance` exposes granular frame controls (`FrameStyle`):

| Control | Range / Options | Default |
|---|---|---|
| Sidebar translucency | On / Off | Off |
| Frame tint source | **10 options:** `None`, `Accent`, `Blue`, `Violet`, `Green`, `Orange`, `Pink`, `Teal`, `Amber`, `Custom` hex | `None` |
| Frame tint strength | `0%`–`35%` (`0.0`–`0.35`) | `12%` (`0.12`) |
| Corner radius | `0`–`20 pt` | `10 pt` |
| Edge gap | `0`–`16 pt` | `8 pt` |
| Frame border outline | On / Off | On |
| Interface density | `Regular`, `Compact` | `Regular` |
| UI font design | **4 options:** `System`, `Rounded`, `Serif`, `Mono` (UI chrome only; terminal font stays independent) | `System` |
| Split focus indicator | **4 styles:** `Standard`, `Outline`, `Dim other panes`, `None` | `Standard` |
| Split focus color | **9 options:** `Accent`, `Blue`, `Violet`, `Green`, `Orange`, `Pink`, `Teal`, `Amber`, `White` | `Accent` |
| Terminal padding | `0`–`40 pt` (horizontal and vertical) | `8 pt` / `8 pt` |
| Line spacing | `0.8`–`1.6` | `1.0` |
| Animation speed | `0.5×`–`2.0×` | `1.0×` |
| Terminal background opacity | `20%`–`100%` (at `100%`, no `NSVisualEffectView` backdrop is built; below `100%`, frost picks dark or light from the terminal theme's background luminance) | `100%` |

![Customized look with Catppuccin Mocha, purple accent, rounder frame, and rounded UI font](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/custom-look.png)

---

## Terminal Themes and the Theme Editor

### 34 Built-In Terminal Themes

iTERMiNAL includes **34** built-in Terminal Themes, plus **`"Match app theme"`** (`auto`), which tracks the active App Theme's paired scheme:

- **3 iTERMiNAL originals:** `iTERMiNAL Dark`, `iTERMiNAL Light`, `iTERMiNAL Midnight`.
- **31 open-source palettes:** `Solarized Dark`, `Solarized Light`, `Nord`, `Nord Light`, `Dracula`, `Catppuccin Mocha`, `Catppuccin Macchiato`, `Catppuccin Frappé`, `Catppuccin Latte`, `Gruvbox Dark`, `Gruvbox Light`, `Tokyo Night`, `Tokyo Night Storm`, `Tokyo Night Moon`, `Tokyo Night Day`, `One Dark`, `One Light`, `Everforest Dark`, `Everforest Light`, `Rosé Pine`, `Rosé Pine Moon`, `Rosé Pine Dawn`, `Kanagawa`, `Kanagawa Lotus`, `Monokai`, `GitHub Dark`, `GitHub Light`, `Ayu Dark`, `Ayu Mirage`, `Ayu Light`, `Night Owl`.

### Built-In 16-Color Theme Editor

Built-in themes are immutable. Editing any theme creates an editable copy (`ImportedTerminalTheme`) where you can customize the background, foreground, and all 16 ANSI palette colors.

### Importing Ghostty Themes

You can import any Ghostty theme file directly in `Settings → Terminal`:

- **Size cap:** **64 KiB** (`65,536` bytes).
- **Color keys only:** Reads only `background`, `foreground`, and `palette = 0..15=#rrggbb` (6-digit hex, `#` optional). Palette entries above 15 and every non-color Ghostty directive (fonts, keybinds, commands, shell settings) are ignored so importing a theme can never alter terminal behavior.
- **Dark/light classification:** Automatically determined from background relative luminance (`< 0.4` = dark).

---

## Fonts

### Bundled Symbols Nerd Font Mono Cascade

iTERMiNAL bundles **`Symbols Nerd Font Mono 3.5.1`** (`Contents/Resources/Fonts/SymbolsNerdFontMono-Regular.ttf`, MIT license) and registers it **process-only** via `CTFontManagerRegisterFontsForURL(..., .process, nil)`. It never installs into Font Book or affects other apps, and is prepended to your chosen terminal font's CoreText cascade list so Powerline, Starship, `btop`, `superfile`, and git glyphs render cleanly without requiring a patched Nerd Font.

**SF Mono workaround:** macOS's system UI `SF Mono` (`.AppleSystemUIFontMonospaced`) falls back to `LastResort` before checking CoreText cascade lists, turning Private Use Area icons (`U+E000–U+F8FF`) into boxes. When SF Mono is selected, iTERMiNAL registers Terminal.app's standalone `SF-Mono` font faces from `/System/Applications/Utilities/Terminal.app/Contents/Resources/Fonts` process-only and substitutes the matching face when cell metrics align within 2% width and 10% height.

### App-Local Font Import

To use a custom font without installing it system-wide, import it in `Settings → Terminal`:

- **Storage:** Copied into `~/Library/Application Support/iTERMiNAL/Fonts` and registered process-only (excluded from `.iterminal` backups).
- **Allowed formats:** `.ttf`, `.otf`, `.ttc`, `.otc`.
- **File size limit:** **50 MiB** (`52,428,800` bytes). Filenames are sanitized (path traversal, leading dots, and non-ASCII/special characters stripped; stem capped at 80 characters).

### 20 Recommended Fonts

`Settings → Terminal` lists **20** curated monospace fonts (installed or imported ones become selectable immediately; missing ones show download links — iTERMiNAL never downloads fonts automatically):

`JetBrains Mono`, `Fira Code`, `Fira Mono`, `MesloLGS NF`, `Meslo LG S`, `Cascadia Code`, `Hack`, `Iosevka`, `IBM Plex Mono`, `Source Code Pro`, `Victor Mono`, `Inconsolata`, `Roboto Mono`, `Ubuntu Mono`, `Space Mono`, `Anonymous Pro`, `DejaVu Sans Mono`, `Monaspace Neon`, `Geist Mono`, `CommitMono`.

---

## Using iTERMiNAL's Themes in Ghostty (`contrib/ghostty/`)

The repository includes a standalone [`contrib/ghostty/`](https://github.com/JUPiTER-JVCK/iTERMiNAL/tree/main/contrib/ghostty) package that exports all **34** built-in terminal themes as `iterminal-*` Ghostty theme files (default `iterminal-everforest-dark`), generated from `TerminalTheme.swift` by `export-themes.py` (with `--check` drift detection).

### Installing with `install.sh`

```bash
./contrib/ghostty/install.sh [options]
```

- `--theme <name>` — select a specific `iterminal-*` theme.
- `--extras` — also install matching companion configs.
- `--config-dir <path>` — override the target Ghostty config directory.
- `--dry-run` / `-n` — print planned changes without writing files.

The installer installs `config.ghostty` with a `config-file = ?config.local` override hook, backs up any existing files with timestamped `.bak` suffixes, warns about macOS `Application Support` vs. XDG config directory precedence, and runs `ghostty +validate-config` if `ghostty` is on `PATH`.

### 5 Companion Extras

With `--extras`, `contrib/ghostty/extras/` provides matching configs for:

1. `starship.toml` (Starship prompt)
2. `btop.theme` (`btop`)
3. `theme.toml` (`yazi`)
4. `fzf.sh` (`fzf`)
5. `fastfetch.jsonc` (`fastfetch`, palette-agnostic)

*(Caveat: `export-themes.py` also includes an optional `NEOHTOP_THEME_MAP` mapping 9 palettes to `neohtop-cli` built-in themes; those identifiers have not been confirmed against a running `neohtop-cli`.)*

---

## See also

- [Terminal, Shell Integration, and History](Terminal-Shell-Integration-and-History)
- [Spaces, Panes, and Window Layout](Spaces-Panes-and-Window-Layout)
- [Bundled Tools and Keyboard Shortcuts](Bundled-Tools-and-Keyboard-Shortcuts)
- [Screenshot Tour](Screenshot-Tour)
