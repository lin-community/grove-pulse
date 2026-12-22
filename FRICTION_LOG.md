# grove-pulse Dogfood Friction Log — 7/7 Resolved

Real cross-module friction encountered while building `showcase/grove-pulse` against
`grove 0.2.1` on the isolated `Lin 0.19.4` toolchain, and how the **`grove 0.3.0`-quality**
APIs on `Lin 0.20.2` resolve every entry. Each original friction below was hit in real
source or tests during the initial build; resolutions are verified by the showcase
source, tests, and smoke artifacts. Status: **7/7 resolved**.

---

## 1. `grove.cli` + `io.Writer` injection — RESOLVED

- **Original friction**: `RunArgsWith(argv, var out, handler)` wrote parser errors, help,
  and version to `out`, but `handler(matches)` received no writer. The showcase needed a
  heap-boxed `PulseTestBox` shared by an `io.Writer` adapter and a closure so command
  output and runner diagnostics reached the same sink.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.cli` now provides `App.RunArgsWithOut(argv, var out, handler: (Matches, var W) -> I64 ! GroveError)`,
    handing the same injected writer to the handler.
  - `Matches.Provided(name)` now distinguishes explicit CLI flags from defaults.
  - `src/pulse_test.lin` uses `RunArgsWithOut` with a single `PulseCapture` writer and
    `DispatchWith` checks `m.Provided("format")` for `CLI > env > config > default`
    precedence. The heap-boxed `PulseTestBox` / dual-writer closure is gone.
- **Remaining grove-level suggestion**: none; the new runner overload covers the shared-sink
  pattern without a global writer.

## 2. `grove.config` + `grove.cli` — RESOLVED

- **Original friction**: `WithEnvKeys("PULSE_", dottedPaths)` required hard-coding every
  dotted config path, and `IntOr`/`BoolOr` silently returned their fallback when an env
  override had the wrong type (`PULSE_PROBE__TIMEOUT_MS=oops`); CLI flags also had no
  "explicitly provided" signal.
- **Resolution in grove 0.3.0 / showcase**:
  - `Config.IntStrict` / `BoolStrict` (and `FloatStrict` for future float keys) return
    `?T ! GroveError` and map malformed present values to `.InvalidConfig` instead of
    falling back silently.
  - `Matches.Provided("format")` drives explicit CLI format precedence.
  - `src/cfg.lin` now merges `pulse.toml` over one built-in `DEFAULT_PULSE_TOML` schema and
    applies all `PULSE_*` process overrides through `Config.WithEnv("PULSE_")`, removing
    the duplicated hard-coded path list (`PulseEnvPaths`) and the `Ensure*IfPresent`
    wrappers. Invalid TOML/env values still fail with `.InvalidConfig` in tests.
  - `ParseConfigText(src, envMap)` keeps using `WithEnvMap` for map-based tests.
- **Remaining grove-level suggestion**: `Config.WithEnv` still overrides only existing leaf
  paths because `std.os` has no environment enumeration; the showcase resolves this by
  materializing the default schema first. If `std.os` later exposes an env snapshot,
  `WithEnv` could also infer keys absent from the schema.

## 3. `grove.img` + `grove.cli` / `grove.report` text rendering — RESOLVED

- **Original friction**: `grove.img` had no font/text layer, so the 960x480 card could paint
  shapes only — no title, KPI values, latency numbers, or endpoint labels.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.img` now ships a zero-dependency 5x7 ASCII bitmap layer
    (`Canvas.DrawAsciiText` / `MeasureAsciiText`) and optional TrueType rendering through
    `font` (`img.LoadFont` / `LoadFontBytes` / `MeasureText` / `Canvas.DrawText`) with
    smooth Alpha-coverage anti-aliasing.
  - `src/card.lin` renders a dark modern 960x480 card with the official Lin blue-cyan
    palette (`#29A8FF` -> `#007ACC`, `#005A9E`), gradient top bar, rounded KPI blocks,
    semantic green/amber/red status dots and `UP`/`WARN`/`DOWN` badges, crisp ASCII title,
    KPI numbers, latency values, endpoint labels, and a Canvas-drawn scaled official
    `L` logo + `Powered by Lin & Grove` corner badge. The default smoke has no external
    font-file dependency; TrueType remains available when a font is supplied.
- **Remaining grove-level suggestion**: none for the default zero-dependency path.

## 4. `grove.html` + `grove.tmpl` `<title>` RCDATA — RESOLVED

- **Original friction**: `<title>` was not treated as RCDATA; `<title>A & <script>x</script></title>`
  parsed `<script>` as a child element, so the XSS fixture had to entity-encode the title.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.html` parses `title` and `textarea` as RCDATA (no child tags; entities decode),
    closing only on the matching end tag.
  - `TestHtmlAuditExtractsSeoAndEscapesXssInReport` now uses the raw markup fixture
    `<title>A &amp; <script>x</script></title>`, asserts `Document.Title()` is
    `A & <script>x</script>`, and verifies the template still escapes it to
    `A &amp; &lt;script&gt;x&lt;/script&gt;` with no raw `<script>` in `report.html`.
- **Remaining grove-level suggestion**: none; tolerant-parser behavior is covered by
  `grove`'s RCDATA boundary tests.

## 5. `grove.crypto` + `grove.archive` hex helpers and format names — RESOLVED

- **Original friction**: Ed25519 APIs spoke raw bytes while `manifest.sig` and `--pubkey`
  are lowercase hex, forcing hand-written `PulseHexEncode` / `PulseHexDecodeStrict` helpers;
  `ArchiveFormat` had no `Name()` / `ParseFormat()`, so `targz|zip` was manually mapped.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.crypto` now provides `HexEncode` / `HexDecode` / `SignHex` / `VerifyHex` and
    `SigningKey.PublicKeyHex()`.
  - `grove.archive` now provides `ArchiveFormat.Name()` and `archive.ParseFormat(name)`
    (accepts `targz`, `tar.gz`, `tgz`, `zip`, `tar`, `gz` with case-insensitive matching).
  - `src/bundle.lin` uses `crypto.SignHex`, `PublicKeyHex`, `crypto.HexEncode`,
    `crypto.HexDecode`, and `crypto.VerifyHex`; the only remaining app helper is a small
    `PulseDecodeHexExact` wrapper that calls `crypto.HexDecode` and enforces exact byte
    length + canonical lowercase for the 32-byte AEAD key. `src/cfg.lin` and `src/main.lin`
    use `archive.ParseFormat` / `fmt.Name()` instead of manual `targz|zip` branching;
    `VerifyBundle` still maps every archive/tamper failure to `.InvalidInput` at the app
    boundary.
- **Remaining grove-level suggestion**: none blocking. A future grove-level
  `VerifyBundle`-style helper could standardize extraction error mapping, but the
  showcase's single wrapper is already deterministic.

## 6. `grove.http` + `grove.testing` loopback server — RESOLVED

- **Original friction**: the offline demo hand-wrote a `std.net.TcpListener` HTTP/1.1 mock
  (reason phrases, `Content-Length`, request parsing, fixed request counts) with no
  cancellable accept loop.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.testing` now provides `LoopbackServer.Start(handler)` built on the official
    `std.http.Server` handle, with `BaseUrl()`, `Port()`, `RequestCount()`, and an
    idempotent `Close()` that unblocks accept loops well under 500 ms.
  - `src/probe.lin` replaces all raw TCP/HTTP wire code with `LoopbackServer`; `MockRoute`
    handles `/`, `/api/health`, `/degraded`, and 404 via `MockRequest` -> `MockResponse`.
    `src/main.lin` closes the server after probing and verifies `RequestCount()` matches the
    expected 3 probes + 2 preflight requests.
- **Remaining grove-level suggestion**: none; `grove.testing.LoopbackServer` covers the
  demo/test fixture, and `grove.web` covers production server apps in 0.3.0.

## 7. `grove.tmpl` value boxing and helpers — RESOLVED

- **Original friction**: `Context.WithList` took `List[tmpl.Value]`, and each report row
  manually boxed 16 fields into `Map[String, ^tmpl.Value]`; there were no constructors to
  convert maps/lists into template values.
- **Resolution in grove 0.3.0 / showcase**:
  - `grove.tmpl` now provides `Value.FromStrMap(map)`, `Value.FromMap(map)` and
    `Value.FromList(list)`.
  - `src/report.lin` builds each endpoint row with `Value.FromMap` (typed bool/int/string
    fields), nests the SEO strings via `Value.FromStrMap` (title/meta/h1/links), and passes
    the rows with `Value.FromList`; manual `box tmpl.Value.*` calls are eliminated. The
    report now also embeds an inline official 19-line Lin SVG badge, a
    `data:image/svg+xml` favicon, modern inline CSS/status badges, and the PNG card data URI.
- **Remaining grove-level suggestion**: templates still do not iterate maps directly, so
  collections are normalized with `Value.FromList`; an optional `keys`/`entries` map
  helper would be a future convenience.
