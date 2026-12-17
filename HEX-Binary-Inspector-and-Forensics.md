# `#HEX` Binary Inspector and Forensics

`#HEX` (`⌥⌘Y`, pinned by default on the icon rail) is iTERMiNAL's binary viewer, piece-table hex editor, file-format analyzer, and digital forensics workbench. It opens regular files (`S_IFREG`) lazily with no file size limit—opening a multi-gigabyte image reads nothing up front and fetches only the rows currently visible on screen.

Directories, named pipes, sockets, character devices, and block devices are refused. Empty files open with a quiet notice rather than an error.

---

## The 8 modes

A scrollable mode bar switches between eight views over the open file:

1. **Hex** — Offset, hex bytes, and ASCII side-by-side, with lazy random-access scrolling, find, selection hashing, and piece-table editing.
2. **Bits** — Bit-level view and decoding for selected bytes.
3. **Structure** — Parsed format tree across 27 registered parsers, magic-signature identification, and PDF caution/notice findings.
4. **Map** — Hilbert-curve 2D byte map, Shannon entropy analysis, and 256×256 digram visualization.
5. **Files** — Embedded file carver scanning for 19 signature patterns across 15 format IDs, showing parent/child nesting and trailing bytes after the outer container's end.
6. **Strings** — Streaming 1 MiB scanner for ASCII, UTF-8, and UTF-16 LE/BE strings (Latin, Greek, Cyrillic). Configurable minimum length (default 4, stepper 2–64), capped at 200,000 extracted strings and 400 characters per string, displaying the first 5,000 matching rows in the list.
7. **Compare** — Synchronized side-by-side paired hex grids comparing two files at matching offsets and scroll position.
8. **Bookmarks** — Saved byte ranges persisted in `UserDefaults` (`bytes.bookmarks`) by full path, with a 6-color palette (`Yellow`, `Green`, `Blue`, `Purple`, `Pink`, `Orange`), capped at 1,000 bookmarks per file across the 200 most recently modified files.

---

## Find, hashing, and sending to `Bytes`

- **Find:** Supports three search modes:
  - **Hex** with `??` byte wildcards
  - **Text** with case-insensitivity toggle and UTF-8, UTF-16, or Latin-1 encoding
  - **Number** for 8- to 64-bit signed/unsigned integers and 32-/64-bit floats, with endianness and alignment options
- **Selection hashing:** Computes hashes over the active selection up to **64 MiB** (displayed as `64 MB` in the limit notice).
- **Send to `Bytes`:** Hands up to **4 KiB** (`4,096` bytes) from the current selection directly into 10 curated tools in the [Bytes](Bytes-Toolkit-and-Developer-Panels) panel (`Universal Converter`, `Hashes & Checksums`, `Hexdump`, `Text Converter`, `Base64`, `IEEE 754 Float`, `Bits & Bytes`, `ASN.1 / DER`, `Timestamps`, `XOR & Ciphers`).

---

## Piece-table editing and atomic save

`#HEX` never loads an entire file into memory to edit it. Edits are stored in a piece-table buffer (`ByteEditBuffer`) as slices referencing the original file, added byte runs, or repeated fill bytes, with grouped undo/redo.

- **Buffer caps:** Up to **100,000 pieces** and **256 MiB** of added bytes.
- **Typing modes:** Overwrite (default) and Insert.
- **Backup file:** Enabled by default (`keepsBackup = true`), leaving a `<name>.bak` copy alongside the saved file.
- **Atomic save (`ByteFileSaver`):** Never edits a file in place. Writes `.name.iterminal-<8hex>.tmp` in the same directory, verifies `st_size` matches the buffer length, calls `fsync`, and swaps via `FileManager.replaceItemAt` (preserving Finder tags, extended attributes, and creation date on macOS).
  - For overwrite-only edits on APFS volumes that support file cloning, iTERMiNAL clones the original file and patches only the modified ranges (`patchedCopy`).
  - For insertions, deletions, or non-APFS volumes, it streams a full rewrite (`rewritten`).
- **Write-protection refusals:** Saving is refused if:
  - The file on disk was modified, replaced, or deleted since it was opened (staleness check)
  - The file has more than one hard link (`st_nlink > 1`)
  - The resulting file would be empty (0 bytes)
  - Available disk space is less than the required bytes plus 1 MiB
  - The file is a packet capture (`pcap` or `pcapng` magic header—even if malformed). Imported packet captures are strictly read-only.

---

## Structure parsers, magic signatures, carving, and PDF findings

### 27 registered structure parsers

`FormatRegistry` registers **27** parsers (capped at `100,000` records per parse):

| # | Parser | Formats covered |
|---:|---|---|
| 1 | `PNGParser` | PNG chunks |
| 2 | `PcapParser` | `pcap` (Ethernet, VLAN, Linux cooked, loopback, raw IP; ARP, IPv4/IPv6, TCP/UDP/ICMP/ICMPv6) |
| 3 | `PcapNGParser` | `pcapng` |
| 4 | `JPEGParser` | JPEG |
| 5 | `MP4Parser` | MP4, QuickTime, HEIC, AVIF, JPEG 2000 (ISO base media boxes) |
| 6 | `PDFParser` | PDF (incremental revisions, stream filter decoding, caution/notice findings) |
| 7 | `GIFParser` | GIF |
| 8 | `BMPParser` | BMP |
| 9 | `ICOParser` | Windows ICO |
| 10 | `WebPParser` | WebP |
| 11 | `TIFFParser` | TIFF (IFD, Exif, GPS, Interop tags) |
| 12 | `JXLParser` | JPEG XL (ISO box or bare codestream) |
| 13 | `ZIPParser` | ZIP (and `.docx`, `.xlsx`, `.jar`, `.apk`) |
| 14 | `ELFParser` | ELF (32/64-bit, little/big endian) |
| 15 | `MachOParser` | Mach-O and Universal/fat binaries |
| 16 | `JavaClassParser` | Java `.class` |
| 17 | `PEParser` | Windows PE (DOS, Rich header, PE sections, imports, certificates) |
| 18 | `CFBParser` | Compound File Binary (`.doc`, `.xls`, `.ppt`, `.msg`, `.msi`) |
| 19 | `GzipParser` | gzip |
| 20 | `TarParser` | POSIX, PAX, and GNU tar |
| 21 | `RIFFParser` | RIFF (WAV, AVI, generic RIFF) |
| 22 | `FLACParser` | FLAC |
| 23 | `BinaryPlistParser` | Apple binary property list (`bplist00`) |
| 24 | `DSStoreParser` | macOS Finder `.DS_Store` |
| 25 | `MP3Parser` | MP3 (ID3, Xing/Info/VBRI, frames) |
| 26 | `TableParser` | CSV, TSV, and delimited tables |
| 27 | `TextParser` | Generic text (UTF-8/16/32, Windows-1252, line endings) |

> **Honest caveat:** Packet and container CRCs and checksums are displayed for inspection, not cryptographically or mathematically verified by `#HEX`.

### Magic signatures and embedded file carving

- **40+ magic signatures (`FormatDetector`):** 44 static signature entries plus 11 compound disambiguation checks (such as distinguishing `CA FE BA BE` Java `.class` files from fat Mach-O binaries, `RIFF` subtypes, ISO `ftyp` brands, QuickTime atoms, JPEG XL boxes/codestreams, BMP, ICO, `MZ` PE/DOS, and HTML) plus text heuristics.
- **19 embedded file carvers (`EmbeddedFileScanner`):** Covers 15 format IDs (`png`, `jpeg`, `gif`, `bmp`, `zip`, `pdf`, `gzip`, `riff`, `sqlite`, `7z`, `elf`, `macho` [5 magic variants including fat Mach-O], `pe`, `mp4`, `pem`). Streams in 1 MiB pieces, caps at 10,000 findings and a 1 GiB measurement/gzip budget, computes parent/child nesting, and flags trailing data after the container's declared end.

### 11 PDF caution and notice rules

`PDFFindingsTally` inspects PDF structures (up to 1,000 locations) and flags:

- **3 caution rules:** `JavaScript`/`JS`, `Launch`, and `RichMedia`/`Flash` (plus a caution when `#`-escaped names disguise keywords).
- **8 notice rules:** `OpenAction`, `AA`, `EmbeddedFile`/`EmbeddedFiles`/`FileAttachment`, `SubmitForm`, `GoToR`/`GoToE`, `URI`, `XFA`, and `JBIG2Decode` (plus a notice when undecodable object streams prevent complete inspection).

---

## Byte Map, Shannon entropy, and Digram

- **Hilbert-curve 2D Byte Map:** Maps file offsets onto a space-filling Hilbert curve (up to order 15, `4^order` cells) colored by 5 byte classes (`0x00` zero, `0xFF` full, printable ASCII text + tab/LF/CR, control bytes, and `0x80–0xFE` high bytes). Files up to **1 GiB** are read whole (using parallel scanning when `>= 16 MiB`); larger files are sampled at **64 KiB** per cell and explicitly marked as sampled.
- **Shannon entropy:** Computes 0–8 bits/byte Shannon entropy with Miller-Madow small-sample correction (requiring at least 64 bytes for prose interpretation).
- **256×256 Digram:** Builds a 256×256 byte-pair frequency matrix (`65,536` pairs), reading up to **1 GiB** whole or sampling 16,384 runs of 64 KiB, rendered logarithmically into an RGBA image.

---

## Digital Forensics and Evidence Packages

`#HEX` includes a dedicated digital forensics subsystem (`Bytes/Evidence/`) for creating, verifying, comparing, and summarizing immutable evidence packages.

### `.iterminal-evidence` capture

Capturing a file creates a read-only `.iterminal-evidence` directory package containing:

- `payload` — The captured file bytes, set to mode `0400` (read-only).
- `record.json` — Structured acquisition metadata and chain-of-custody manifest (capped at 4 MiB).

Capture guarantees:

- **Double-read SHA-256 verification:** Streams the source in 1 MiB chunks into a staging directory (`.iterminal-capture-XXXXXX`) under an exclusive `flock` (`.capture-lock`), hashing as it copies, then independently re-reads and re-hashes the written copy and checks that the source file's `stat` and `ctime` did not change during acquisition.
- **Atomic non-overwriting publish:** Publishes the verified package via `renamex_np(..., RENAME_EXCL)` so an existing package can never be clobbered.
- **No nested capture:** Refuses to capture from inside or into an existing `.iterminal-evidence` package (checking both raw and symlink-resolved paths).
- **Original and derivative captures:** Supports original acquisition (`.acquired`) and derivative captures (`.derived`) that record the parent package's UUID and SHA-256 digest.

### POSIX metadata and extended attributes

`EvidenceMetadata` records `bytes`, `device`, `inode`, `owner` (`st_uid`), `group` (`st_gid`), `permissions` (`st_mode & 0o7777`), `links` (`st_nlink`), BSD `flags` (`st_flags`), `created` (`st_birthtimespec`), `modified` (`st_mtimespec`), `statusChanged` (`st_ctimespec`), and all extended attribute names (`xattrNames`).

Capturing extended attribute **values** (`xattrValues`) is **off by default** for privacy (extended attributes can hold download URLs or Spotlight metadata). When opted in, values are bounded to **64 KiB per attribute** and **256 KiB total**.

### Hash-chained custody log and interrupted capture recovery

- **Chain of custody (`EvidenceManifest`):** Version 1 manifests hash the canonicalized `record` JSON (`.sortedKeys`, `.withoutEscapingSlashes`) as the initial `previousHash`. Each subsequent transfer event chains to the previous event's hash, serialized under `.record-lock` (`flock`) and re-verified before appending. Validation checks all digests, unique UUIDs, timestamps, actors, recipients, and the full hash chain.
- **Interrupted capture recovery:** Scans a directory for `.iterminal-capture-XXXXXX` (and legacy `.iterminal-incomplete-XXXXXX`) staging directories owned by the current UID with private permissions (`0o077 == 0`) and an unlocked `.capture-lock`. Classifies them as `needsVerification`, `incomplete`, or `legacy`, and recovers verified captures as `Recovered-<UUID>.iterminal-evidence` via `renamex_np(..., RENAME_EXCL)`.

### Signature mismatch check

`EvidenceSignature` inspects the first 4,096 bytes with `FormatDetector` against ~50 format extension alias sets. When a file is at least 16 bytes and its extension conflicts with a non-ambiguous magic signature, it flags **Possible mismatch**. Generic containers (`zip`, `cfb`, `ar`, `matroska`, `ogg`, `mp4`) and ambiguous formats (`macho`, `class`, `dos`, `pe`, `mp3`, `text`, `xml`, `script`) are honestly marked inconclusive rather than producing false alarms.

### Synchronized Compare

Compare mode displays two paired hex grids locked to the same byte offset and scroll position, highlighting differing bytes in red, unmatched tail bytes in orange (`--`), and unreadable bytes as `??`. `ByteComparer` scans 1 MiB at a time, recording up to **100,000 diff runs** while still counting every differing byte across the full file.

### Local log timeline (`EvidenceTimeline`)

Correlates up to **8** local log files or verified `.iterminal-evidence` packages (up to **2 MiB** and **20,000 lines** per file). Parses ISO-8601 timestamps with explicit timezone offsets (flagging `-00:00` as missing a timezone and preserving non-UTF-8 lines as Base64) and sorts entries stably in UTC.

### AI Evidence Summary (`EvidenceSummary`)

Extracts up to **6 excerpts** of up to **8,192 bytes** each from verified `.iterminal-evidence` payloads and routes them through the standard [AI Assistant](AI-Assistant-and-Local-Only-AI) pipeline and mandatory request review window.

- **Review integrity:** When editing excerpts in the review window, `EvidenceSummary` allows only verbatim payload text or explicit `[redacted]` placeholders—it refuses arbitrary rewrites that could misrepresent evidence.
- **Citations and export guard:** Maps `[e-<uuid>]` citations in the model's reply back to exact byte ranges in the payload, and refuses to save exported summaries inside any `.iterminal-evidence` package directory.

---

## See also

- [Bytes Toolkit and Developer Panels](Bytes-Toolkit-and-Developer-Panels) — The 33 interactive `Bytes` tools, Data Explorer, and File Browser
- [Web Studio](Web-Studio) — Opening X.509 certificates directly in `#HEX` ASN.1 structure view
- [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI) — Mandatory request review and Local-only AI controls for Evidence Summaries
- [Security, Privacy, and Backup](Security-Privacy-and-Backup) — How local data and backups are handled
