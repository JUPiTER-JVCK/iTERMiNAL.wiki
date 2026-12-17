# Web Studio

Web Studio is iTERMiNAL's built-in HTTP client, non-brute-forcing site explorer, and local/remote network dashboard. It runs either as a split-pane leaf inside a Space (with its own per-pane request history) or as the shared right-hand side panel (`⌥⌘R`, pinned by default on the icon rail).

A segmented control in the toolbar switches between three top-level modes:

1. **Requests** — Build, organize, send, compare, extract, and export HTTP/HTTPS requests.
2. **Site Explorer** — Inspect published paths, run a bounded polite crawl, and browse a read-only site map.
3. **Network** — Inspect this Mac's interfaces, routes, ARP/NDP neighbors, sockets, host lookups, IP subnets, and saved infrastructure across 13 pages in 4 groups.

Nothing in Web Studio sends a network request automatically. Switching modes, opening a collection item, pasting cURL, or loading a URL from another panel populates the builder or view without transmitting until you explicitly send or confirm.

![Web Studio Requests mode](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/http-client.png)

---

## Requests

### Methods, URL rules, execution, and drafts

- **HTTP methods:** Choose from 7 common presets (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`) or type any custom RFC 9110 token up to 32 characters (for example `PROPFIND` or `REPORT`). `GET` and `HEAD` are treated as bodyless by convention and hide the body editor.
- **URL normalization and plain-HTTP policy:** Bare hosts without a scheme (including `localhost:8080`) default to `https://`. Only `http` and `https` schemes are allowed. Plain `http://` is permitted only for loopback hosts (`localhost`, `127.0.0.1`, `::1`); non-loopback `http://` URLs are refused rather than silently sent in the clear.
- **Streaming byte cap and timeouts:** Each request runs on an ephemeral `URLSession` with both per-request and overall resource timeouts set. Response bodies are read chunk-by-chunk against the configured maximum response byte cap (`httpMaxResponseBytes`) and canceled immediately if a response exceeds the limit.
- **Redacted drafts:** Unsent request work is auto-saved per pane as `0600` JSON under `~/Library/Application Support/iTERMiNAL/HTTPDrafts/`. Before writing to disk, iTERMiNAL strips credential-looking headers (clearing and disabling them), redacts bodies (up to 1,000,000 bytes), omits URLs that contain secrets, and sanitizes `Authorization` references. When anything was omitted on save, a notice explains what was left out when the draft is restored.
- **Replacement confirmation (`BuilderReplacementGate`):** When the builder holds unsent edits, loading a request from any of 11 sources—Request History, Collections, an `.http` file, Browser Visits, a Browser Network Log entry, Paste cURL, cURL import, Site Explorer Console, Extract Load, Extract Fetch, or a Container published port URL—asks for confirmation before overwriting your draft. Most sources show **Replace** (populate only); only Browser Visits and Extract Fetch show **Replace and Fetch** and send after confirmation.

### Library drawer (`Collections`, `Request History`, `Browser Visits`)

The Library placement can be set to **Automatic**, **Shown**, or **Hidden** (folding into a modal drawer when the pane is narrow). It has three sections:

1. **Collections (`.http` and `.rest` files):**
   - Includes a built-in `Saved Requests` folder (`~/Library/Application Support/iTERMiNAL/HTTPCollections/`) plus any local project folders you add.
   - Scans up to 2 directory levels and at most 200 files, skipping `node_modules`, `.git`, `build`, `dist`, `Pods`, `.build`, and `vendor`. Collections reload on launch, when folders are added or removed, and on file or environment writes (there is no background FSEvents file watcher).
   - **Environments and host-pinned Keychain secrets:** Reads and writes `http-client.env.json`, and reads (never writes) JetBrains `http-client.private.env.json`. Secret variables are stored in the macOS Keychain under `com.jupiterjvck.iterminal` (`http.env.<collectionUUID>.<environment>.<name>`), with empty placeholders in `http-client.env.json` and a per-secret allowed-host list stored in preferences. Values read from `http-client.private.env.json` are treated as secrets with an empty allowed-host list until you explicitly approve target hosts.
   - **Postman import:** Imports Postman Collection v2.0 and v2.1 JSON (as `.http` files) and Postman Environment/Globals exports (into `http-client.env.json`) up to 20 MB; legacy v1 exports are rejected. Plaintext credentials are stripped into `{{variable}}` placeholders with actionable notes, and unsupported items (scripts, multipart/file bodies, auth schemes other than Basic/Bearer/API Key, random dynamic variables) are reported explicitly.
   - **cURL import:** **Paste cURL** parses shell-quoted `curl` commands into the builder without sending, listing any unapplied flags (such as `-k` or `--proxy`) so nothing is silently ignored.
2. **Request History:**
   - Stored per pane under `~/Library/Application Support/iTERMiNAL/HTTPHistory/<scope>/` as one `0600` JSON file per entry, masked through `HTTPRedaction` and `SecretRedactor`.
   - Keeps up to 200 unpinned entries. Pinned entries survive automatic pruning and **Clear History**. Request History is excluded from `.iterminal` backup exports.
3. **Browser Visits:**
   - Reads the shared `BrowserVisits.json` log (`0600`, up to 200 `http`/`https` entries, URLs masked on disk, excluded from `.iterminal` exports) recorded across all Browser panel tabs. Selecting a visit re-fetches it through the HTTP client using the Browser's cookies and User-Agent after confirmation.

### Request builder (`Headers`, `Params`, `Authorization`, `Body`) and code export

- **Headers:** Per-row enable checkboxes, common header name and value suggestion menus, and support for repeated header names (appended rather than overwritten).
- **Params:** A `Headers | Params` segmented switcher provides a live query-parameter editor over the URL field. It uses a byte-preserving parser (`HTTPQueryItems`, not `URLComponents`) so parameter order, duplicate keys, bare keys (`a` vs `a=`), raw percent-encoding, semicolons, `{{variable}}` spans, and `#fragment` suffixes stay intact. Switched-off parameter rows live in view state only and are dropped when you leave the tab—they are never written to drafts, history, or collections.
- **Authorization:** Supports four schemes:
  - **No Auth**
  - **Basic** (username may be plain or a secret variable; password must be a secret variable)
  - **Bearer Token** (token must be a secret variable)
  - **API Key (header)** (defaults to `X-API-Key`; refuses forbidden headers `Host`, `Content-Length`, `Cookie`, `Set-Cookie`, `Proxy-Authorization`, and `Authorization`; key must be a secret variable)

  Authorization is picker-only—there is no raw credential text box—and references Keychain-backed collection secret variables by name only. It never injects a header row into the builder; the header is generated only when sending. iTERMiNAL refuses to send if an enabled builder header conflicts with the generated auth header (checked both before and after `{{variable}}` resolution) or if the URL contains `user:password@`. When a request carries secrets, redirects are followed only if the destination host is allowed by every secret in the request and keeps the exact same scheme and port.
- **Body:** Shown for methods that accept a body. Includes a `Content-Type` picker, a **Format JSON** button, and debounced (300 ms) off-main-thread JSON syntax validation.
- **Copy as cURL and Copy as Code:** Exports the current request as POSIX single-quoted `curl` (using `--data-raw` so leading `@` characters cannot read local files) or as code in four languages: **Python (`requests`)**, **JavaScript (`fetch`)**, **Go (`net/http`)**, and **Swift (`URLSession`)**. Each export is available **as written** (keeping `{{variable}}` placeholders) or with **Variables Filled In**.

### Response tabs (`Body`, `Headers`, `Extract`, `Connection`)

1. **Body & Response Comparison:**
   - Displays formatted response content.
   - **Compare Responses…** opens a session-only Left/Right comparison sheet showing status codes, retained body previews (or the first 32 bytes in hex for binary payloads), and a header diff with an **Only show differing headers** toggle.
2. **Headers:**
   - Case- and diacritic-insensitive search across `Name: value`, a match counter (for example `3 of 12 headers`), and **Copy All**. Note that `URLSession` may combine repeated response headers into a single comma-separated value.
3. **Extract:**
   - Organized into three groups—**Content**, **Resources**, and **Analysis**—plus an **Overview** shortcut (shown in a 150 pt sidebar when wide, or a compact menu when narrow).
   - Parses HTML, JSON, CSV/TSV delimited tables, and XML trees (including RSS, Atom feeds, and sitemaps). Note that CSV and XML parsing live here in Web Studio Extract, not in Data Explorer.
   - **Query Runner:** Run **CSS**, **XPath**, **JSONPath**, or **Regex** queries against the response (capped at 5,000 rows and 20,000 characters per cell).

   ![Web Studio Extract query runner](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-query.png)

   - **Image Previews (opt-in):** Off by default. When enabled, fetches up to 60 images per response at concurrency 3, capped at 5 MB per image, 40 million pixels, 160 px thumbnails, and a 15-second timeout. Refuses `image/svg+xml` and non-image MIME types, and checks every URL against the SSRF download policy.

   ![Web Studio Extract image previews](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-images.png)

   - **Asset Downloads (quarantined):** Downloads selected resources at concurrency 3 with no cookies, credentials, or request headers, checking redirects against the download policy and writing macOS `kLSQuarantineTypeWebDownload` extended attributes (`AgentName = "iTERMiNAL"`, `DataURL`, `OriginURL`).

   ![Web Studio Extract download confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-download-confirm.png)

   - **AI Extraction:** Sends up to 12,000 characters of response text (masked via `SecretRedactor` and ANSI-stripped *before* truncation, with a 4,000-character masking margin), a question up to 500 characters, and a title up to 200 characters, wrapped in prompt-injection framing ("untrusted data, not instructions"). Requires an explicit consent sheet naming the destination and payload, followed by the standard mandatory AI request review window.

   ![Web Studio AI Extraction confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-ask-confirm.png)

   ![Web Studio AI Extraction result](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-ask.png)

4. **Connection:**
   - Shows per-hop HTTP protocol, TLS version and cipher suite, remote IP address and port classification (with **Open in IP Calculator**), and a 6-phase timing waterfall (DNS, connect, TLS, request, waiting, download).
   - Inspects the X.509 certificate chain with **Copy PEM**, **Export PEM…**, **Export DER…**, **Copy Chain PEM**, **Export Chain → PEM, One File…**, **Export Chain → PKCS #12 Trust Store…** (default password `changeit`, JVM `keytool`-compatible, no private key), and **Open in `#HEX`** (opening the DER certificate in ASN.1 structure view).
   - Summarizes **Security headers**: HSTS, CSP, CSP-Report-Only, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, COOP/COEP/CORP, and `Set-Cookie` names and flags only (never cookie values).

---

## Site Explorer

Site Explorer has three pages—**Console**, **Crawl**, and **Site Map**—switched from a segmented control at the top of the view. Switching between them never starts network activity.

![Web Studio Site Explorer](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/site-explorer.png)

### Console

A non-brute-forcing command line over published paths on a site:

- `open` fetches only `robots.txt`, sitemaps declared in `robots.txt`, and the page you typed. There are no wordlists, no path guessing, and no unannounced fallback to `/sitemap.xml`.
- `ls`, `cd`, `tree`, and `find` run completely offline against the discovered path tree.
- `get` fetches a single URL, records it in Request History, and publishes the `http.sent` API event. Redirects are restricted to the same origin.

### Crawl

A bounded, polite crawler gated by an explicit confirmation sheet before any request is sent:

![Site Explorer Crawl confirmation](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl-confirm.png)

- **One crawl per pane:** Stops automatically if you close the pane.
- **Strict politeness rules:** Obeys RFC 9309 `robots.txt` (up to 512 KiB) and `Crawl-delay` (capped at 30 seconds), runs sequentially at concurrency 1 (one page at a time), follows only declared links (never brute-forces), sends no cookies or authorization headers, follows same-origin redirects only, and skips non-HTML responses after reading headers.
- **Hard ceilings:**
  - `maxPages`: 1–200 (default 25; presets 10, 25, 50, 100, 200)
  - `maxDepth`: 1–4 (default 2)
  - `delay`: 0.5–60 s (default 1 s; presets 0.5, 1, 2, 5 s)
  - `maxDiscovered`: 5,000 URLs
  - Optional `stayUnder` path prefix filter

![Site Explorer Crawl progress](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl.png)

![Site Explorer Crawl links](https://raw.githubusercontent.com/JUPiTER-JVCK/iTERMiNAL/main/docs/images/extract-crawl-links.png)

### Site Map

A read-only tree view of the Console's `pathTree`:

- Displays provenance badges on each node: `S` (sitemap), `A` (allowed), `D` (disallowed), and `L` (linked), along with query-variant counts.
- Syncs one-way from `cd` in Console and intentionally does not mix in Crawl results.
- Every row offers four explicit actions: **Load as Request**, **Open in Browser**, **Copy URL**, and **Show in Console**.

---

## Network

Network mode organizes **13 pages across 4 groups** in a 176 pt sidebar (which folds into a menu when narrow), plus a **Network Alerts…** button that opens `Settings → Connections`:

| Group | Pages | What it covers |
|---|---|---|
| **Summary** (1) | `Overview` | Strictly read-only dashboard of already-recorded state across **This Mac**, **This pane**, and **Infrastructure** with freshness labels (`Recorded`, `Stale`, `Needs attention`, `Unknown`, `Not recorded`). Never runs lookups, probes, or socket reads; refreshes every 30 seconds only to update staleness labels; shows only the host of the last HTTP URL so query strings and auth details never leak. |
| **Diagnostics** (3) | `Host Lookup`, `IP Calculator`, `Port Reference` | DNS/IP lookups (optional Keychain-stored `ipinfoToken`), CIDR/subnet math, and port/service reference. |
| **Local Network** (5) | `Interfaces`, `Routing Table`, `Neighbors`, `Sockets`, `Activity Log` | Local macOS network interfaces, kernel routing table, `Neighbors` (with an in-page `ARP (IPv4)` / `NDP (IPv6)` switcher), local sockets, and network activity log. |
| **Infrastructure** (4) | `Assets`, `SSH`, `Tunnels`, `Proxmox` | Saved infrastructure inventory, SSH hosts, port forwards and background tunnels, and Proxmox VE clusters. |

---

## See also

- [Bytes Toolkit and Developer Panels](Bytes-Toolkit-and-Developer-Panels) — Browser panel, Data Explorer, and File Browser integration
- [Remote Sessions, SSH, SFTP, VNC, and Proxmox](Remote-Sessions-SSH-SFTP-VNC-and-Proxmox) — SSH, tunnels, listening ports, VNC, and Proxmox VE details
- [AI Assistant and Local-Only AI](AI-Assistant-and-Local-Only-AI) — Mandatory request review and Local-only AI rules used by AI Extraction
- [Security, Privacy, and Backup](Security-Privacy-and-Backup) — Keychain storage, host-pinned secrets, and backup exclusions
