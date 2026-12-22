# grove-pulse Dogfood Friction Log

Real cross-module friction encountered while building `showcase/grove-pulse` against
`grove 0.2.1` on the official isolated `Lin 0.19.4` toolchain. Every entry below was
hit in actual source or tests; nothing is speculative. Suggestions target `grove 0.3.0`.

---

## 1. `grove.cli` + `io.Writer` injection: `RunArgsWith` does not hand the writer to the handler

- **Where**: `grove.cli.App.RunArgsWith` / `grove.testing` command-output assertions.
- **What hurt in real code**: `RunArgsWith(argv, var out, handler)` writes parser
  errors, help, and version to `out`, but `handler(matches)` receives no writer.
  Command output therefore cannot reach `out` directly. In `pulse_test.lin` we had to
  allocate a heap-boxed `PulseTestBox` (`box PulseTestBox`) shared by an `io.Writer`
  adapter and a local writer inside a closure, then call `HandleWithWriter(m, var w)`
  so `RunArgsWith`'s own errors and our dashboard go to the same captured sink.
  Production `Main` uses a separate `os.Stdout` branch (`HandleMatches`).
- **Suggestion for 0.3.0**: Add an overload such as
  `RunArgsWithOut[W](argv, var out, handler: (Matches, var W) -> I64 ! GroveError)`
  (or pass the configured writer to the existing handler) so commands never need a
  global sink or a test-only heap box to share output with the runner.

## 2. `grove.config` + `grove.cli`: env-key enumeration and silent typed fallbacks

- **Where**: `grove.config.WithEnvKeys` / `StrOr` / `IntOr` / `BoolOr` and CLI precedence.
- **What hurt in real code**: `WithEnvKeys("PULSE_", dottedPaths)` requires the app to
  hard-code every dotted config path (`output.title`, `probe.timeout_ms`, ...). There
  is no way to enumerate the process environment (`std.os` has no `Environ()`), so
  adding a field means editing the path list in two places. More subtly, `IntOr` and
  `BoolOr` silently return the fallback when an env override has the wrong type:
  `PULSE_PROBE__TIMEOUT_MS=oops` produced the default timeout instead of an error until
  we added `EnsureIntIfPresent`/`EnsureBoolIfPresent` helpers that call `cfg.Int`/
  `cfg.Bool` first and wrap failures as `.InvalidConfig`. CLI flags also always carry
  their default string, so there is no built-in "flag was not provided" signal to let
  `output.format` from config/env act as a default. The showcase resolves this at the
  app layer: `demo`/`check` `--format` now defaults to `""`, and `RunDemo`/`RunCheck`
  fall back to `cfg.format` when the raw flag is empty, yielding CLI > env >
  `pulse.toml` > `targz` (with lowercase normalization and validation); a grove-level
  "was this flag explicitly provided" signal would still make this cleaner.
- **Suggestion for 0.3.0**: Provide `Config.WithEnvPrefix(prefix)` backed by an
  environment snapshot, typed accessors that distinguish missing vs invalid
  (e.g. `IntStrict` returning `.InvalidConfig`), and expose whether a CLI flag was
  explicitly provided (`Matches.Provided(name)`) so config/flag precedence is one line.

## 3. `grove.img` + `grove.cli` / `grove.report`: no text or glyph drawing in `img`

- **Where**: `grove.img.Canvas` 960x480 card vs status labels/numbers.
- **What hurt in real code**: `grove 0.2.1` intentionally ships no font dependency and
  no `LoadFont`/`MeasureText`/`DrawText`. The generated `status-card.png` can only
  paint shapes (gradient, KPI bars, pulse chart, endpoint bars, badge geometry); it
  cannot include the card title, KPI numbers, latency values or endpoint names. All
  readable information had to move into the terminal dashboard and `report.html`, and
  the card uses color/position only. We also could not label axes or chart ticks.
- **Suggestion for 0.3.0**: Ship a small built-in vector/bitmap glyph layer (or a
  `grove.img` text trait decoupled from `font`) with `DrawText`/`MeasureText` and a
  default embedded ASCII+digits palette; even a 5x7 bitmap font would let status cards
  and charts carry real labels without forcing a heavy font dependency on every user.

## 4. `grove.html` + `grove.tmpl`: `<title>` is not treated as RCDATA, complicates XSS fixtures

- **Where**: `grove.html.ParseWith` (`IsRawTextTag` only covers `script`/`style`) and
  the report escaping test.
- **What hurt in real code**: The spec-style fixture
  `<title>A & <script>x</script></title>` does not yield `Document.Title() ==
  "A & <script>x</script>"`; the tolerant parser sees `<script>` as a child element of
  `<title>`, so the extracted title loses the script markup and the test cannot place
  the XSS payload in the title via raw `<script>`. We had to entity-encode the
  fixture (`<title>A &amp; &lt;script&gt;x&lt;/script&gt;</title>`); the parser
  unescapes text, so `Document.Title()` still returns the dangerous decoded string
  `A & <script>x</script>`, which `grove.tmpl` then escapes to
  `A &amp; &lt;script&gt;x&lt;/script&gt;`. This works, but real-world malformed pages
  with a literal `<script>` in `<title>` will not round-trip as RCDATA.
- **Suggestion for 0.3.0**: Handle `title`/`textarea` as RCDATA in the parser (decode
  entities, do not parse child tags), and document the tolerant-parser differences in
  `llms.txt` so XSS test fixtures are unambiguous.

## 5. `grove.crypto` + `grove.archive`: raw-byte key/signature APIs and missing format names

- **Where**: `grove.crypto.GenerateSigningKey`/`Sign`/`Verify` +
  `grove.archive.ArchiveFormat` and `UnpackBytes`.
- **What hurt in real code**: Ed25519 APIs speak `List[U8]` (32-byte public key,
  64-byte signature) while `manifest.sig` and `--pubkey` are 128/64-char lowercase
  hex. `grove.crypto` exports no signing-key hex helper or strict hex decoder, so
  `bundle.lin` had to implement `PulseHexEncode` / `PulseHexDecodeStrict` with exact
  length and lowercase-only validation, then use `ConstantTimeEqual` on re-computed
  digests. Likewise `archive.ArchiveFormat` has no `Name()`/`FromName()`, so the CLI's
  `targz|zip` strings need a manual mapping, and `VerifyBundle` must wrap every
  `archive.UnpackBytes` failure (parse/unsupported/etc.) into `.InvalidInput` to keep
  the "any tamper -> InvalidInput" contract.
- **Suggestion for 0.3.0**: Add hex/encode helpers on crypto key/signature types
  (`SigningKey.PublicKeyHex`, `SignHex`, `VerifyHex`, strict `HexDecode`) and
  `ArchiveFormat.Name()`/`ParseArchiveFormat(name)`. Consider a `VerifyBundle`-style
  error-mapping option or consistent `.InvalidInput` for extraction parses.

## 6. `grove.http` + `grove.testing`: no loopback server / mock fixture

- **Where**: demo loopback mock and HTTP tests.
- **What hurt in real code**: `grove.http` is client-only; to run an offline demo with
  3 routes (`/`, `/api/health`, `/degraded`) we used `std.net.TcpListener` directly
  and hand-wrote HTTP/1.1 wire responses (`Content-Length`, `Connection: close`,
  reason phrases), request-line parsing and route dispatch. `TcpListener.Accept` has
  no timeout and no cancellable close from another coroutine, so clean shutdown is
  coupled to a fixed request count; any early client error leaves the accept task
  blocked. Tests then had to reason about exact request counts (5 = 3 probes + 2
  one-liner preflight calls). No `grove.http` server or `grove.testing` loopback
  fixture exists to share this plumbing.
- **Suggestion for 0.3.0**: Add a tiny `grove.http.Server` (or
  `grove.testing.LoopbackServer(handler)`) built on `std.net` with route handler,
  bounded body read, and a stop/join primitive, and optionally a small
  `grove.http` mock fixture for `grove.testing`.

## 7. `grove.tmpl` + report model: manually boxing every record field

- **Where**: `grove.tmpl.Context.WithList` / `Value.Obj` and `report.lin`.
- **What hurt in real code**: `Context.WithList` takes `List[tmpl.Value]`, and each
  table row must be a `tmpl.Value.Obj(Map[String, ^tmpl.Value])`; there is no helper
  to convert an app record/struct or a `Map[String, String]` into a template value.
  `ReportTargetValue` therefore manually boxes 16 fields (`box tmpl.Value.Str(...)`,
  `box tmpl.Value.Int(...)`, `box tmpl.Value.Bool(...)`), and changing a struct field
  means updating both the model and the boxing function. Map iteration is also not
  supported by templates, so every collection must be normalized into an array of
  object values by hand.
- **Suggestion for 0.3.0**: Add convenience constructors such as
  `Value.FromStrMap(map)`, `Value.FromMap(map)`/`Value.FromList`, and
  `Context.WithRecords(key, records)` or a documented `ToValue` trait, plus map
  key/value iteration (or a `keys`/`entries` filter) in templates.
