# grove-pulse · Pure-Lin Dogfood Showcase

**grove-pulse** is a pure-Lin site health prober, 960×480 PNG status-card renderer,
offline HTML dashboard generator, and Ed25519-signed archive bundler. It is the
flagship dogfood showcase that exercises **all 11 core `grove` modules** plus
**`draw2d >= 0.2.0`** and **`image >= 0.2.2`** through **`grove >= 0.5.1`** on
**`Lin 0.21.0`** in real production roles — no demo stubs, no single-file monolith,
and no external network required to run the built-in loopback demo.

- Pure Lin: zero `std.ffi`, `@Extern`, `@Link`, `curl`, `stty`, atomic spinlocks, or String range slicing in non-test source.
- Built and verified with the official isolated Lin `0.21.0` toolchain (`lin >=0.21.0`),
  against the pure-registry `lin-community/grove` (`>= 0.5.1`), `lin-community/draw2d` (`>= 0.2.0`),
  and `lin-community/image` (`>= 0.2.2`) dependencies (`lin.lock` committed with 19 pure-registry dependencies).
- Official Lin blue-cyan visual identity (`#29A8FF → #007ACC` / `#005A9E`) on the status
  card and HTML report, including the official "L" mark and favicon.
- One command prints a rounded terminal dashboard and writes `status-card.png`,
  `report.html`, a signed `pulse-bundle.tar.gz` / `.zip`, and `pubkey.hex`.

## Quick Start

```bash
# From showcase/grove-pulse; adjust LIN_HOME to your Lin toolchain root.
export LIN_HOME="$(cd ../.. && pwd)/lin/.lin/toolchains/0.21.0"
LIN="$LIN_HOME/bin/lin"

$LIN fetch .
$LIN run . -- demo --out out --format targz
$LIN run . -- verify out/pulse-bundle.tar.gz --pubkey "$(cat out/pubkey.hex)"
$LIN run . -- seal "hello 纯 Lin"
$LIN run . -- card --out out/status-card.png
```

`demo` starts an in-process loopback HTTP mock server on `127.0.0.1:0` (routes `/`,
`/api/health`, `/degraded`), probes it with a real `grove.http` client, renders the
status card and HTML report, packs and signs the archive, runs `VerifyBundle` over
its own output, prints the terminal dashboard, closes the mock cleanly, and returns
exit code `0` — without touching the public internet.

## Architecture

```text
pulse.toml + PULSE_* env
        │  grove.config  (LoadOptional / WithEnv / WithEnvMap / IntStrict / BoolStrict)
        ▼
  PulseConfig + LimitsConfig ── grove.err (uniform error kinds) + grove.limits (safe budgets)
        │
        ├── built-in loopback mock (grove.testing.LoopbackServer, 127.0.0.1:0)
        │       │  grove.http  (Client.New / Request / TimeoutMs / Send + GetText / GetJson one-liners)
        │       │  grove.html  (ParseWith RCDATA / Title / SelectOne meta / Select h1 + a[href])
        │       │  grove.datetime (NowUtc / Offset.Parse / WithOffset / FormatRfc3339 / Humanize / Span.Between)
        │       ▼
        │   ProbeResult[] ──► Metrics
        │
        ├── draw2d.CanvasRgba + image.EncodePng ──► 960×480 status-card.png (palette + 5×7 DrawText + official logo)
        ├── grove.tmpl        ──► report.html (CompileWith + Value.FromMap/FromStrMap/FromList + inline SVG + auto-escape)
        ├── grove.archive     ──► tar.gz / zip (ParseFormat / ArchiveFormat.Name / PackBytes / UnpackBytes / ListEntries)
        ├── grove.crypto      ──► manifest SHA-256 + Ed25519 SignHex/VerifyHex/PublicKeyHex + AEAD seal (ConstantTimeEqual)
        ├── grove.testing     ──► 10 end-to-end/adversarial tests + LoopbackServer (Eq/Ne/Contains/ErrKind/Ok/TempWorkspace/AssertSnapshot)
        └── grove.cli         ──► app/5 subcommands + rounded terminal dashboard (RunArgsWithOut / Matches.Provided / Panel / RenderTable)
```

## 12-Module Coverage Matrix

| `grove` module | Real responsibility in grove-pulse | Key APIs used |
| :--- | :--- | :--- |
| `grove.err` | One error model across config, probe, bundle, CLI; tamper failures are `.InvalidInput` | `GroveError`, `GroveErrorKind`, `New`, `Wrap`, `ToString` |
| `grove.limits` | Validated probe budgets, bounded archive read for `verify`, image decode limits | `Limits.Default`, `Limits.Validate`, `ReadFileBounded` |
| `grove.config` | `pulse.toml` over default schema + `PULSE_*` env overrides and strict typing | `Config.LoadOptional`, `Config.Parse`, `WithEnv`, `WithEnvMap`, `StrOr`, `IntStrict`/`BoolStrict`, `Has`, `Get` |
| `grove.cli` | Declarative app + 5 subcommands + terminal UI dashboard | `App.New`, `Subcommand`, `Flag`, `Arg`, `RunArgsWithOut`, `Matches.Provided`, `Run`, `Panel`, `PanelWith`, `KeyValue`, `Divider`, `RenderTable`, `Success`/`Warn`/`Error`/`Info`/`Muted`/`Bold`, `ColorEnabled`, `NewBar` |
| `grove.http` | Real loopback HTTP probing and one-liner preflight | `Client.New(ClientOptions)`, `Request`, `TimeoutMs`, `Send`, `GetText`, `GetJson` |
| `grove.html` | SEO audit with RCDATA title/textarea: title, meta description, h1, links | `ParseWith`, `Document.Title`, `SelectOne("meta[name=description]")`, `Select("h1")`, `Select("a[href]")` |
| `grove.datetime` | RFC 3339 timestamps, fixed timezone offsets, relative humanize, duration span | `NowUtc`, `Offset.Parse`, `WithOffset`, `FormatRfc3339`, `Format`, `Humanize`, `Span.Between` |
| `draw2d` + `image` | 960×480 branded status card rendered on `draw2d.CanvasRgba` and PNG-encoded/decoded via `image` | `CanvasRgba.NewFilled`, `FillRoundedRectAA`, `BlendRect`, `DrawLineAA`, `FillCircleAA`, `DrawText`, `TextWidth`, `Pixels`, `Image.FromPixels`, `EncodePng`, `DecodePng` |
| `grove.tmpl` | Responsive offline dark HTML report with inline SVG badge/favicon and auto-escaping | `Template.CompileWith`, `Value.FromMap`, `Value.FromStrMap`, `Value.FromList`, `Context.New().WithStr/WithInt/WithFloat/WithBool/WithValue`, `Render` |
| `grove.crypto` | SHA-256 manifest, Ed25519 signing/verify, AEAD seal round-trip | `Sha256Hex`, `Sha256Text`, `GenerateSigningKey`, `SignHex`, `VerifyHex`, `PublicKeyHex`, `HexEncode`, `HexDecode`, `GenerateKey`, `EncryptText`, `DecryptText`, `ConstantTimeEqual` |
| `grove.archive` | Safe `.tar.gz`/`.zip` packing, unpacking, entry listing, format parsing | `ParseFormat`, `ArchiveFormat.Name`, `PackBytes`, `UnpackBytes`, `ListEntries`, `ExtractOptions.Default`, `DetectFormat`, `ArchiveEntry` |
| `grove.testing` | Loopback demo server + end-to-end and adversarial regression tests | `LoopbackServer.Start/BaseUrl/Port/RequestCount/Close`, `MockRequest`/`MockResponse`, `Eq`, `Ne`, `Contains`, `StartsWith`, `ErrKind`, `Ok`, `TempWorkspace`, `AssertSnapshot` |

## Demo Terminal Output

Captured with `NO_COLOR=1` so it is copy-paste friendly (without `NO_COLOR` the same
panel and semantic status lines are colorized; setting `NO_COLOR` disables all ANSI
cleanly). The same suppression applies via config `[ui] color = false` or
`PULSE_UI__COLOR=false`:

```text
$LIN run . -- demo --out out --format targz
```

```text
╭─ Grove Pulse 巡检仪表盘 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│   title      : Grove Pulse                                                                                                           │
│   version    : 0.1.0                                                                                                                 │
│   status     : ⚠ 1 of 3 endpoints unhealthy                                                                                          │
│   generated  : 2026-12-22 12:07:24 · +08:00                                                                                          │
│   rfc3339    : 2026-12-22T12:07:24.327425+08:00                                                                                      │
│   relative   : just now                                                                                                              │
│   targets    : 3 total · 2 healthy · 1 failed                                                                                        │
│   health     : 67%  ████████████████░░░░░░░░                                                                                         │
│   avg_latency: ℹ 13 ms  (max 21 ms)                                                                                                  │
│   fingerprint: d8bbb76f2cdc58af3d1b38b80b95f4cae361a72d5ae24c4021917b0646cd70fb                                                      │
│                                                                                                                                      │
│ ── Endpoints ───────────────────────────────────────────────────────────                                                             │
│ ╭──────────────────┬───────────────┬──────┬─────────┬───────────────────────────────────────────────────────────────────────────╮    │
│ │ Endpoint         │ Health        │ HTTP │ Latency │ Audit / Error                                                             │    │
│ ├──────────────────┼───────────────┼──────┼─────────┼───────────────────────────────────────────────────────────────────────────┤    │
│ │ Grove 首页       │ ✔ ● Healthy   │ 200  │ 13 ms   │ Grove Pulse <script>alert(1)</script> · h1=Grove Pulse 健康巡检 · links=3 │    │
│ │ Grove API        │ ✔ ● Healthy   │ 200  │ 6 ms    │ service=grove-api version=0.2.1                                           │    │
│ │ Degraded Service │ ✘ ● Unhealthy │ 503  │ 21 ms   │ HTTP 503 Service Unavailable                                              │    │
│ ╰──────────────────┴───────────────┴──────┴─────────┴───────────────────────────────────────────────────────────────────────────╯    │
│                                                                                                                                      │
│ ✔ bundle verified: entries + SHA-256 + Ed25519 signature valid                                                                       │
│ ℹ loopback mock http://127.0.0.1:50641 · preflight home=ok(515B) api=grove-api ok=true version=0.2.1                                 │
│                                                                                                                                      │
│ Artifacts                                                                                                                            │
│   out_dir: out                                                                                                                       │
│   card   : out/status-card.png                                                                                                       │
│   report : out/report.html                                                                                                           │
│   bundle : out/pulse-bundle.tar.gz                                                                                                   │
│   pubkey : a8b791257dafd58d836ce8116fe4b9ded2b3f6bb1818b2d30bf4bde310683d0c                                                          │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
✔ Grove Pulse completed: 2/3 healthy · 67%
```

## Generated Artifacts

`demo` / `check` write into `--out` (default `out/`):

| File | Contents |
| :--- | :--- |
| `status-card.png` | 960×480 RGBA PNG. Dark modern base with official Lin blue-cyan top bar gradient (`#29A8FF → #007ACC`), three rounded KPI blocks with semantic green/amber/red dots and `UP`/`WARN`/`DOWN` badges, crisp `DrawAsciiText` title/KPI/latency/endpoint labels, AA latency chart, endpoint status rows, and a Canvas-drawn scaled official Lin "L" logo + `Powered by Lin & Grove` corner badge (official geometry: vertical bar x=14,y=10,w=12,h=44 + horizontal bar x=30,y=42,w=20,h=12 from the 64×64 viewBox). |
| `report.html` | Self-contained modern dark report: no CDN, minimal inline CSS/typography, inline 19-line official Lin SVG `Powered by Lin` header badge, `data:image/svg+xml` favicon, embedded `status-card.png` data URL (byte-identical), card SHA-256 fingerprint, status badges, endpoint audit table (title/meta/h1/links or health JSON), auto-escaped against XSS via `grove.tmpl`. |
| `pulse-bundle.tar.gz` / `pulse-bundle.zip` | Signed archive with exactly 4 safe entries: `report.html`, `status-card.png`, `manifest.txt` (deterministic metadata + per-file `sha256  <filename>  <hex>` lines), `manifest.sig` (128-char lowercase hex Ed25519 signature over manifest bytes). |
| `pubkey.hex` | 64-char lowercase Ed25519 public key generated for this bundle; pass it to `verify`. |

## Verify & Seal

```bash
# Verify archive layout, required entries, Ed25519 signature, and recomputed SHA-256
# (using ConstantTimeEqual). Prints a Panel report; valid exits 0, tamper exits 1,
# usage/parse errors exit 2.
$LIN run . -- verify out/pulse-bundle.tar.gz --pubkey "$(cat out/pubkey.hex)"

# XChaCha20-Poly1305 round-trip with a fresh key or an explicit 64-char lowercase key hex
$LIN run . -- seal "secret text"
$LIN run . -- seal --key 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff "same key"
```

`VerifyBundle` rejects any 1-byte tamper of `report.html`, `status-card.png`,
`manifest.txt`, `manifest.sig`, or the public key with `.InvalidInput`; unsafe or
duplicate archive entries and missing required files are rejected too.

## Configuration

Copy `pulse.example.toml` to `pulse.toml` and edit `[output]`, `[probe]`, `[ui]`, and
`[[targets]]`. Precedence is: built-in defaults < `pulse.toml` < `PULSE_*`
environment < explicit CLI flags (`demo`/`check` `--format`, detected with
`Matches.Provided`). The built-in default schema is merged with `pulse.toml` before
`Config.WithEnv("PULSE_")` overrides every existing leaf; `IntStrict`/`BoolStrict`
reject malformed values instead of silently falling back. Nested paths use
`PULSE_` + uppercase segments joined by `__` (single `_` fallback), for example:

```bash
PULSE_PROBE__TIMEOUT_MS=1500 \
PULSE_OUTPUT__FORMAT=zip \
$LIN run . -- check --out out-check
```

`output.format` accepts `targz` or `zip`, is trimmed/lowercased, and is validated;
with `PULSE_OUTPUT__FORMAT=zip` and no `--format` flag, `demo`/`check` write
`pulse-bundle.zip` (not `.tar.gz`), while an explicit `--format targz` still overrides
environment and TOML. `[ui] color = false` or `PULSE_UI__COLOR=false` disables all
ANSI terminal styling exactly like `NO_COLOR=1` (default remains colored when
`NO_COLOR` is unset).

`check` probes the configured targets; `card` renders a 960×480 PNG from sample
metrics. Invalid TOML or semantic values (bad timeout, format, target URL/kind, bad
env type) fail with `.InvalidConfig`.

## Tests

All tests are deterministic, loopback-only, use `grove.testing` with `TempWorkspace`
and leave no repository artifacts behind:

```bash
$LIN fetch .
$LIN fmt --check .
$LIN check --deny-warnings .
$LIN test --no-cache .
$LIN test --no-cache --race .
```

Coverage groups in `src/pulse_test.lin`:

1. `TestDemoEndToEndAll12GroveModules` — full `BuildApp().RunArgsWithOut` demo, terminal box/table, 960×480 PNG decode, inline SVG/favicon report, escaped report, embedded PNG byte-identical to `status-card.png`, signed tar.gz verify.
2. `TestDemoZipFormatAndTamperDetection` — `.zip` bundle plus 1-byte `report.html` and `manifest.sig` tamper rejection.
3. `TestHtmlAuditExtractsSeoAndEscapesXssInReport` — RCDATA raw `<script>` title fixture, SEO extraction, and XSS-safe report escaping.
4. `TestConfigPrecedenceTomlAndPulseEnvOverrides` — TOML vs `PULSE_*` env precedence, strict `IntStrict`/`BoolStrict` invalid config mapping.
5. `TestTerminalDashboardNoColorAndCjkAlignment` — `NO_COLOR=1` no ANSI and CJK panel/table alignment.
6. `TestCardRender960x480ZeroCopyCanvas` — 0 targets, normal, all-failed, extreme latency safely render 960×480 PNGs; verifies official blue-cyan top-bar gradient, amber `WARN` badge, green semantic dot, and blue official logo pixels.
7. `TestSealSubcommandAeadRoundTripAndVerifyCliExitCodes` — AEAD round-trip/tamper and `verify` exit codes 0/1/2.
8. `TestSnapshotReportSummaryStability` — fixed timestamp/metrics deterministic report summary via `gt.AssertSnapshot`.
9. `TestEnvOutputFormatZipProducesZipBundle` — `PULSE_OUTPUT__FORMAT=zip` without `--format` writes and verifies `pulse-bundle.zip`; explicit `--format targz` overrides env.
10. `TestConfigUiColorFalseDisablesAnsi` — `PULSE_UI__COLOR=false` and `[ui] color = false` remove all ANSI across demo/verify/seal while default color stays enabled.

## Known Notes & Friction

- All 7 cross-module friction items from the original build are resolved against the
  `grove >= 0.5.1` APIs (`cli.RunArgsWithOut`/`Matches.Provided`, `config.*Strict`,
  `draw2d` 5×7 bitmap text + `image` PNG codec, `html` RCDATA, `crypto` hex helpers,
  `archive.ParseFormat`/`Name`, `testing.LoopbackServer`, `tmpl.Value.FromMap/FromStrMap/FromList`);
  see [`FRICTION_LOG.md`](FRICTION_LOG.md) for the 7/7 resolution ledger and remaining
  grove-level suggestions.
- `ISSUE-045` (aliased `stdtest.Test` discovery) was fixed in Lin `0.20.0`; the showcase
  now imports only `import std.testing as stdtest` and all 10 tests are discovered and pass
  (both normal and `--race`) with no duplicate-import workaround.
- `lin.lock` is committed with 19 pure-registry packages (including `lin-community/grove >= 0.5.1`,
  `lin-community/draw2d >= 0.2.0`, and `lin-community/image >= 0.2.2`; zero local `path` dependencies).
- License: Apache-2.0 (see `LICENSE`).
