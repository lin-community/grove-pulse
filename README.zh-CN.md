# grove-pulse · 纯 Lin Dogfood 旗舰示例

**grove-pulse** 是一个纯 Lin 编写的站点健康巡检、960×480 PNG 状态卡渲染、离线 HTML
仪表盘报告生成与 Ed25519 签名归档打包工具。它作为旗舰 Dogfood 示例，让全部 **12 个
`grove` 0.2.1 模块** 都承担真实生产职责——不是拼凑示例、不是单文件巨石，而且内置同进程
回环模拟站点，演示无需任何外网即可跑通。

- 100% 纯 Lin：非测试源码零 `std.ffi`、`@Extern`、`@Link`、`curl`、`stty`、原子自旋锁与
  String 范围切片。
- 使用官方隔离 Lin `0.19.4` 工具链验证（`lin >=0.19.3`）。
- 一条命令即可打印圆角终端仪表盘，并落盘 `status-card.png`、`report.html`、签名归档
  `pulse-bundle.tar.gz` / `.zip` 与 `pubkey.hex`。

## 快速开始

```bash
# 在 showcase/grove-pulse 目录；按需调整 LIN_HOME 到你的 Lin 工具链根目录
export LIN_HOME="$(cd ../.. && pwd)/lin/.lin/toolchains/0.19.4"
LIN="$LIN_HOME/bin/lin"

$LIN fetch .
$LIN run . -- demo --out out --format targz
$LIN run . -- verify out/pulse-bundle.tar.gz --pubkey "$(cat out/pubkey.hex)"
$LIN run . -- seal "hello 纯 Lin"
$LIN run . -- card --out out/status-card.png
```

`demo` 会在 `127.0.0.1:0` 启动同进程回环 HTTP 模拟服务（`/`、`/api/health`、`/degraded`
三个路由），用真实的 `grove.http` 客户端巡检、绘制状态卡、渲染 HTML 报告、打包并
Ed25519 签名、再对自身产物执行 `VerifyBundle`，随后输出终端仪表盘、干净关闭模拟服务并
以退出码 `0` 结束——全程不访问公网。

## 架构

```text
pulse.toml + PULSE_* 环境变量
        │  grove.config  (LoadOptional / WithEnvKeys / WithEnvMap / 强类型访问)
        ▼
  PulseConfig + LimitsConfig ── grove.err（统一错误模型）+ grove.limits（安全预算）
        │
        ├── 内置回环模拟服务（std.net TCP，127.0.0.1:0）
        │       │  grove.http  （Client.New / Request / TimeoutMs / Send + GetText / GetJson）
        │       │  grove.html  （ParseWith / Title / SelectOne meta / Select h1 + a[href]）
        │       │  grove.datetime（NowUtc / Offset.Parse / WithOffset / FormatRfc3339 / Humanize / Span.Between）
        │       ▼
        │   ProbeResult[] ──► Metrics
        │
        ├── grove.img.Canvas ──► 960×480 status-card.png（原地绘制，零拷贝 IntoImage）
        ├── grove.tmpl        ──► report.html（CompileWith + 不可变 Context.With*，自动转义）
        ├── grove.archive     ──► tar.gz / zip（PackBytes / UnpackBytes / ListEntries / ExtractOptions.Default）
        ├── grove.crypto      ──► 清单 SHA-256 + Ed25519 签名 + AEAD seal（ConstantTimeEqual）
        ├── grove.testing     ──► 10 组端到端与对抗测试（Eq/Ne/Contains/StartsWith/ErrKind/Ok/TempWorkspace/AssertSnapshot）
        └── grove.cli         ──► App / 5 个子命令 + 圆角终端仪表盘（Panel/KeyValue/Divider/RenderTable/语义色）
```

## 12 模块职责矩阵

| `grove` 模块 | 在 grove-pulse 中的真实职责 | 关键 API |
| :--- | :--- | :--- |
| `grove.err` | 全应用统一错误模型；验签/篡改统一返回 `.InvalidInput` | `GroveError`, `GroveErrorKind`, `New`, `Wrap`, `ToString` |
| `grove.limits` | 巡检预算校验、`verify` 限流读取归档、图像解码限制 | `Limits.Default`, `Limits.Validate`, `ReadFileBounded` |
| `grove.config` | 加载 `pulse.toml` + `PULSE_*` 环境覆盖并严格校验类型 | `Config.LoadOptional`, `Config.Parse`, `WithEnvMap`, `WithEnvKeys`, `StrOr`/`IntOr`/`BoolOr`, `Int`/`Bool` |
| `grove.cli` | 声明式 CLI 应用、5 个子命令与终端仪表盘 | `App.New`, `Subcommand`, `Flag`, `Arg`, `RunArgsWith`, `Run`, `Panel`, `PanelWith`, `KeyValue`, `Divider`, `RenderTable`, `Success`/`Warn`/`Error`/`Info`/`Muted`/`Bold`, `ColorEnabled`, `NewBar` |
| `grove.http` | 真实回环 HTTP 巡检与一行式预检 | `Client.New(ClientOptions)`, `Request`, `TimeoutMs`, `Send`, `GetText`, `GetJson` |
| `grove.html` | HTML SEO 审计：标题、meta 描述、h1、链接清单 | `ParseWith`, `Document.Title`, `SelectOne("meta[name=description]")`, `Select("h1")`, `Select("a[href]")` |
| `grove.datetime` | RFC 3339 时间戳、固定时区偏移、相对时间与耗时 Span | `NowUtc`, `Offset.Parse`, `WithOffset`, `FormatRfc3339`, `Format`, `Humanize`, `Span.Between` |
| `grove.img` | 全程 Canvas 原地绘制 960×480 深色状态卡 | `Canvas.NewWith`, `FillLinearGradient`, `FillRoundedRect`, `DrawRect`, `DrawLine`, `DrawLineAA`, `DrawCircleAA`, `Overlay`, `IntoImage`, `Encode(.Png)`, `DecodeWith` |
| `grove.tmpl` | 响应式离线暗色 HTML 报告，默认自动转义防 XSS | `Template.CompileWith`, `Context.New().WithStr/WithInt/WithFloat/WithBool/WithList`, `Render` |
| `grove.crypto` | SHA-256 清单、Ed25519 签名验签、AEAD 往返封装 | `Sha256Hex`, `Sha256Text`, `GenerateSigningKey`, `Sign`, `Verify`, `GenerateKey`, `EncryptText`, `DecryptText`, `ConstantTimeEqual` |
| `grove.archive` | 安全打包/解包/列目 `.tar.gz` 与 `.zip` | `PackBytes`, `UnpackBytes`, `ListEntries`, `ExtractOptions.Default`, `DetectFormat`, `ArchiveEntry` |
| `grove.testing` | 端到端与对抗回归测试 | `Eq`, `Ne`, `Contains`, `StartsWith`, `ErrKind`, `Ok`, `TempWorkspace`, `AssertSnapshot` |

## 终端演示输出

以下为 `NO_COLOR=1` 下的实测输出（不设置时同一面板与语义状态会自动着色；设置
`NO_COLOR` 后所有 ANSI 干净降级）。同样可通过配置 `[ui] color = false` 或
`PULSE_UI__COLOR=false` 关闭全部 ANSI：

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

## 产物说明

`demo` / `check` 写入 `--out`（默认 `out/`）：

| 文件 | 内容 |
| :--- | :--- |
| `status-card.png` | 960×480 RGBA PNG：深石板蓝纵向渐变背景、圆角顶部导航条 + 预渲染 24×24 几何脉搏徽章 + 3 颗状态灯、3 张带强调条/光晕的 KPI 圆角卡片、左下 Xiaolin Wu 抗锯齿延迟折线图、右下每端点健康进度条。0.2.1 无字体，故卡片仅用形状/颜色表达。 |
| `report.html` | 自包含暗色响应式仪表盘：无 CDN、内联 CSS、`status-card.png` data URL 与 SHA-256 指纹、端点审计明细（标题/meta/h1/链接或健康 JSON），经 `grove.tmpl` 自动转义防 XSS。 |
| `pulse-bundle.tar.gz` / `pulse-bundle.zip` | 4 个安全相对路径条目的签名归档：`report.html`、`status-card.png`、`manifest.txt`（确定性元数据 + 每文件 `sha256  <filename>  <hex>` 行）、`manifest.sig`（对 manifest 字节的 64B Ed25519 签名，128 字符小写 hex）。 |
| `pubkey.hex` | 本次打包生成的 64 字符小写 Ed25519 公钥，供 `verify --pubkey` 使用。 |

## 验签与加密封装

```bash
# 独立验包：检查归档结构、必备文件、Ed25519 签名与逐文件重算 SHA-256（ConstantTimeEqual）。
# 通过输出 Panel 报告并退出 0；篡改/验签失败退出 1；缺参数/解析错误退出 2。
$LIN run . -- verify out/pulse-bundle.tar.gz --pubkey "$(cat out/pubkey.hex)"

# XChaCha20-Poly1305 AEAD 往返：省略 --key 自动生成；或传入 64 字符小写 key hex
$LIN run . -- seal "secret text"
$LIN run . -- seal --key 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff "same key"
```

任何 1 字节篡改（`report.html`、`status-card.png`、`manifest.txt`、`manifest.sig`
或公钥）均严格返回 `.InvalidInput`；不安全/重复条目与缺少必备文件同样拒绝。

## 配置说明

复制 `pulse.example.toml` 为 `pulse.toml`，按需编辑 `[output]`、`[probe]`、`[ui]` 与
`[[targets]]`。优先级：内置默认值 < `pulse.toml` < `PULSE_*` 环境变量 < 显式 CLI 参数
（`demo`/`check` 的 `--format`）。嵌套路径使用 `PULSE_` 前缀 + 大写路径段以 `__` 连接
（兼容单 `_` 回退），例如：

```bash
PULSE_PROBE__TIMEOUT_MS=1500 \
PULSE_OUTPUT__FORMAT=zip \
$LIN run . -- check --out out-check
```

`output.format` 仅接受 `targz`/`zip`，会先去除空白、转小写并校验合法性；设置
`PULSE_OUTPUT__FORMAT=zip` 且不传 `--format` 时，`demo`/`check` 会写出
`pulse-bundle.zip`（不会生成 `.tar.gz`），而显式 `--format targz` 仍可覆盖环境变量与
TOML。`[ui] color = false` 或 `PULSE_UI__COLOR=false` 会像 `NO_COLOR=1` 一样关闭全部
终端 ANSI 样式（未设置 `NO_COLOR` 时默认保持彩色）。

`check` 按配置巡检目标；`card` 使用默认示例指标渲染 960×480 PNG。非法 TOML 或语义值
（超界 timeout、非法 format、非法目标 URL/kind、错误类型环境变量）统一返回
`.InvalidConfig`。

## 测试命令

全部测试确定性、仅走回环、使用 `grove.testing` 与 `TempWorkspace`，不污染仓库：

```bash
$LIN fetch .
$LIN fmt --check .
$LIN check --deny-warnings .
$LIN test --no-cache .
$LIN test --no-cache --race .
```

`src/pulse_test.lin` 覆盖 10 组测试：

1. `TestDemoEndToEndAll12GroveModules` — 通过 `BuildApp().RunArgsWith` 跑通全部 12 模块、终端圆角面板/表格、960×480 PNG、转义报告、tar.gz 验签。
2. `TestDemoZipFormatAndTamperDetection` — `.zip` 归档及 `report.html`/`manifest.sig` 1 字节篡改拒绝。
3. `TestHtmlAuditExtractsSeoAndEscapesXssInReport` — SEO 提取与报告 XSS 转义。
4. `TestConfigPrecedenceTomlAndPulseEnvOverrides` — TOML 与 `PULSE_*` 覆盖优先级及非法配置映射。
5. `TestTerminalDashboardNoColorAndCjkAlignment` — `NO_COLOR=1` 无 ANSI 与中文面板对齐。
6. `TestCardRender960x480ZeroCopyCanvas` — 0 目标、正常、全失败、极端延迟均安全输出 960×480 PNG。
7. `TestSealSubcommandAeadRoundTripAndVerifyCliExitCodes` — AEAD 往返/篡改与 `verify` 退出码 0/1/2。
8. `TestSnapshotReportSummaryStability` — 固定时间戳/指标，通过 `gt.AssertSnapshot` 验证摘要确定性。
9. `TestEnvOutputFormatZipProducesZipBundle` — 仅设置 `PULSE_OUTPUT__FORMAT=zip` 且不传 `--format` 时写出并验签 `pulse-bundle.zip`；显式 `--format targz` 可覆盖环境变量。
10. `TestConfigUiColorFalseDisablesAnsi` — `PULSE_UI__COLOR=false` 与 `[ui] color = false` 在 demo/verify/seal 中关闭全部 ANSI，同时默认彩色行为保持不变。

## 已知说明与真实摩擦

- `grove 0.2.1` 的 `grove.img` 尚不支持文字/字体绘制，因此状态卡以形状与颜色表达层级，
  可读文字信息集中在终端仪表盘与 HTML 报告。
- 开发过程中真实踩到的跨模块摩擦记录在 [`FRICTION_LOG.md`](FRICTION_LOG.md)（7 条，
  含 `grove 0.3.0` 改进建议）。
- 测试时遇到的 Lin 编译/工具链问题（别名导入 `std.testing as stdtest` 且使用
  `^stdtest.Test` 时 `lin test` 发现 0 个测试）已按规范记录到工作区 `LIN_ISSUES.md`
  的 `ISSUE-045`，并通过保留原导入/签名的兼容写法绕过。
- `lin.lock` 已提交以锁定本地 path 依赖 `../../grove`；待索引注册后将依赖切换为
  `lin-community/grove`。
- 许可证：Apache-2.0（见 `LICENSE`）。
