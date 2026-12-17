---
name: ipscan-node-inspector
description: "Continue the E:/ip_scan Go desktop subscription checker (UI name 订阅质检): Onevra UI, adaptive sortable table, IP-type filter, probe/geo/Globalping design, flags, anycast detection, single-node recheck, row context menu, native download speed test, README/screenshots, GPL publishing, six-target packaging and GitHub Releases."
x-omp-provenance:
  generator: manage_skill
  updated: 2026-12-09T03:58:42.533Z
  sessions:
    - 01a258ed-867e-70cb-a08e-f47559270052
  projects:
    - E:\ipscan
---

# ipscan — native Go subscription quality inspector (E:/ip_scan)

Onevra + MyGo desktop app: paste a subscription, parse all nodes, measure quality.
UI product name is **订阅质检** (window title `订阅质检 · ipscan`, hero title 订阅质检,
start button 开始质检, empty state 粘贴订阅链接，开始质检); binary/module stay `ipscan`.
Read `skill://lobe-mygo-native-desktop-apps` only for MyGo tester/layout basics.

## Build / test (offline workstation)

```sh
cd /e/ip_scan
GOPROXY=off go test ./...
GOPROXY=off go build -o ipscan.exe ./cmd/ipscan
GOPROXY=off go vet ./...
```

- `third_party/yaml` is a vendored yaml.v3 (local `replace`); `go 1.27.3` toolchain on PATH.
- `github.com/oneo-me/onevra/source` is cached at `v0.2026.19-0.20261107095720-3af36d2c8d0b`.
- `go build` overwrites `ipscan.exe` via `ipscan.exe~`; both are gitignored.
- `-race` is unavailable (needs CGO); concurrency bugs must be reasoned from the
  gen/cancel code, not detected.
- Full suite ≈ 4.3 s, 64 tests; coverage `go test -cover ./internal/...`:
  screen 87.9, scan 76.8, remote 76.0, app 75.3, speedtest 66.7, subscription 64.7,
  probe 64.2, model 36.3, flags 100.
- Snapshots: screen tests write `%TEMP%\ipscan-*.png`; view with the image reader,
  copying to a new filename if a read looks cached. `tt.Advance(300–400ms)` before a
  snapshot, or Onevra badge animations show stale labels (“待检测”).
- Reproduce a user's row layout at their exact size (headless has no DPI scaling, so try
  the screenshot's pixel size and /1.25, e.g. 1568 and 1254): a temp test with their raw
  node names + a scanner that blocks (rows stay unprobed) matches their mid-scan view.
- Real window check (title bar + icon): PowerShell `Start-Process ipscan.exe` →
  `MainWindowHandle` → `GetWindowRect` → `Graphics.CopyFromScreen` → `Stop-Process`.
  For release smoke tests write a `.ps1` file: inline `-Command` with `$p`/`$t` gets
  mangled by bash interpolation.

## Architecture (keep the layers)

```
cmd/ipscan        window + wiring; embeds icon.png and calls Window.SetIcon
internal/model    Node + country-prefix parsing (CountryPrefix/SortName); no UI imports
internal/flags    embedded 249 flag PNGs (flagcdn.com/lipis flag-icons), Image(code)
internal/subscription  Fetch + format detection + URI/Clash/Xray/sing-box parsers
internal/probe    DNS/TCP/TLS measurement, score, IP registry providers
internal/remote   third-party multi-location checks (Globalping) + anycast detection
internal/scan     worker pool, ordered results, geo enrichment, progress
internal/app      state machine + async jobs + app.Summarize(rows); no drawing
internal/screen   drawing only (Onevra), driven by app.Snapshot()
```

Verified invariants (grep, not aspiration): `app/scan/probe` import no mygo/onevra and
`screen` imports no `net/http`; every network call goes through an `app` job.

## Table width: never clip the right edge

- `tableWidth(w)` = `max(960, w - 54 - 12)`: page padding 22×2 + card border, plus a
  12 px gutter. The gutter is required because MyGo paints scroll bars **over** the
  content (`scrollBars` in `ui/paint.go`: thumb sits 3–9 px from the right edge);
  without it the thumb/horiz bar covers the score badge and `100 优秀` looks cut.
- Column widths come from `tableColumnsFor(w)` (ratio + min/max, surplus to name/geo);
  each `ui.TableColumn` carries `MinWidth`, and the sum is exactly `tableWidth`.
- Onevra's `TableState.Columns.Widths` remembers user-dragged widths and **wins over**
  the layout, so a widened column used to push the last columns out of the card.
  `fitTableWidths(state, cols, content)` runs before every build: scale all widths to
  the card width, clamp to each column's `MinWidth`, spread the remainder over columns
  with slack. `TestFitTableWidthsKeepsTableInsideCard` pins it.
- The table ScrollView is `ScrollVertical` only; horizontal scrolling is never needed.
- Symptom: last column’s badge ending at the card edge, or a grey rounded square over
  the header — width overflow / scrollbar overlay.

## Window chrome

- Title: `订阅质检 · ipscan`; `MinWidth 1180, MinHeight 640`, 1280×840 default.
- `cmd/ipscan/icon.png` (256×256, terracotta rounded square + white pulse) is
  `//go:embed`-ed and passed to `win.SetIcon(iconPNG)` right after `NewWindow`.
  Regenerate with a throwaway Go program drawing supersampled; commit the PNG.
- `main.go` starts with `// SPDX-License-Identifier: GPL-3.0-or-later` and the
  copyright line; project license is GPL-3.0-or-later with official text in `LICENSE`.

## Flag names (do not use emoji flags)

- Windows Segoe UI Emoji has **no flag glyphs**: `🇦🇲` renders as the letters `AM`
  (verified in a headless snapshot). Never rely on emoji flags.
- Subscription names carry a prefix instead: `amArmenia`, `gb|UK London`,
  `hkHong Kong`, `KR 韩国 01`, `KR\u00a0韩国 01`, `🇭🇰Hong Kong`, and real generators
  emit `\u200B🇰🇷 韩国 02 …` (leading zero-width space + flag emoji + space).
  `model.CountryPrefix` returns (ISO code, name without prefix, ok): first strip
  **leading `unicode.Cf`** (ZWSP U+200B, BOM U+FEFF, …) — without that a hidden
  character defeats the emoji/code match and Windows draws the emoji as the letters
  `KR`; then 2 ASCII letters (or a regional-indicator pair), then separators —
  `unicode.IsSpace` (plain/NBSP/full-width), `unicode.Cf` (ZWSP and other zero-width),
  `| - / ｜ · : _ ~ , 、` — then a remainder starting with a capital or a non-Latin
  script. Rejects `ss02 香港`, `is really slow`, `zzTest`; `uk` maps to `gb`.
  On failure it still returns the cleaned name, which `screen.nodeName` renders.
- `screen.nodeName` must size the flag on **both axes**:
  `w, h := ui.ImageSize(src); width := height * w/h; ui.Image(c, src).Size(width, height)`,
  inside a `.Shrink(0).Width(width+2).Height(height+2)` border frame (`Border` on a Row +
  `Clip`). `.Height()` alone makes the image fill the row's free width — a white-field
  flag (JP, KR) then looks like a blank stretched bar, which users report as “no flag”
  or “icon too long”. Height ≈ `size * 1.15` (≈14 px in the list); keep the frame border
  at full `c.Theme().Border` so white-field flags don't read as a stray dot.
- The list’s name cell has **no status dot**: protocol badge + flag + name only.
- Sort with `model.SortName` (prefix stripped); search still matches the raw name.
- Regenerating pictures: extract codes from `isoCountryCodes`, then
  `curl -sfL https://flagcdn.com/w40/{code}.png -o internal/flags/png/{code}.png`
  (~300 bytes each, 74 KB total). `flags.Image` caches decoded bitmaps.

## Globalping latency: anycast makes 1 ms numbers

- Ping a CDN/anycast-hosted node and every probe answers from its local edge:
  Tokyo 1 ms, LA 2 ms, Helsinki 17 ms, 0% loss — physically impossible for one host.
- Fix in `remote.markSharedEdges`: probes carry `latitude`/`longitude` from the API.
  For every probe pair with great-circle distance ≥ 2500 km, RTT floor = 2·km/200 ms
  (fibre ≈ 200 km/ms). If `RTT_i + RTT_j < 0.8 × floor`, both probes hit a shared
  edge: `Probe.Shared`, counted in `Report.Shared`, excluded from Median/Min/Max.
  All-shared → Median 0, `Summary()` says “全部命中就近边缘（Anycast/CDN）”, the table
  shows `全球 边缘` instead of a fake ms.
- `TestGlobalpingMarksAnycast` covers API JSON → edge flag; `remote_test.go` covers the
  physics with real Helsinki/LA/Singapore numbers.

## Single-node recheck and row context menu

- `app.ReprobeNode(index)` re-measures one row: set `Row.Probing`, then
  `a.start(...)` → `probeOne` calls `Scanner.Scan(ctx, []model.Node{node}, noopProgress)`
  and writes only that row. It shares the main `gen`, so a later `Load`/`Reprobe` wins;
  `ReprobeNode` is ignored while `StatusLoading/StatusProbing`, and starting a check for
  another row cancels the previous one (clear every `Probing` flag first).
  `Load`, `Reprobe`, and `Stop` must all clear `Probing`.
- Pass a no-op progress callback, not nil: test scanners call `progress(...)`
  unconditionally even though `scan.Scanner` tolerates nil.
- Detail page header shows 重新检测 / 检测中… + spinner, disabled while busy; the table
  score cell shows `检测中…` while `Row.Probing` (old result stays until replaced).
- Row right-click: after `components.TableRow`, call
  `components.ContextMenu(c, rowEl, func(m *components.Menu){...})`. Items: 查看详情,
  重新检测此节点, 全球 Ping（8 个探测点）, 复制节点名称/服务器地址/解析 IP/节点链接.
  Disable by `snap.Status`/`Row.Probing`/`RemoteBusy` and empty IP/Raw (Clash YAML has no
  `Raw`, so 复制节点链接 shows greyed). ContextMenu needs the row keyed by `item.index`;
  it leaves normal clicks to the row.
- Tester: `tt.RightClick("node name")` opens the row menu, `tt.Click("item")` chooses,
  `tt.Clipboard()` verifies copies; snapshot `ipscan-context-menu.png`.
- Footer hint: “点击行查看全部参数 · 右键更多操作”.

## Download speed test

- Off by default: `app.Speed` (wired to `speedtest.New()`), never run by `Load`/`Reprobe`.
  `TestSpeed(index)`, `TestAllSpeeds()` (4 workers) and `CancelSpeed()` share one
  `speedGen` + cancel; starting a test cancels the previous one. `Load`, `Reprobe` and
  `Stop` call `clearSpeedsLocked`. Row state: `Speed`, `SpeedBusy`, `SpeedErr`.
- Native minimal clients in `internal/speedtest`: Trojan, Shadowsocks AEAD
  (`aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`), VLESS (`encryption=none`,
  no `flow`); transport tcp/ws, security none/tls. VMess, REALITY, gRPC, HTTPUpgrade,
  SSR/SS2022, Hysteria2/TUIC return a clear “测速暂不支持 …” error; never fake a number.
- Measurement: open a proxy stream to `speed.cloudflare.com:443`, TLS to the target,
  HTTP/1.1 `GET /__down?bytes=10485760`, MB/s = MiB ÷ body-read seconds; connect time
  reported separately. `Options.URL` supports http so tests use a local httptest target.
- Pitfalls: Shadowsocks `ssConn` is symmetric (the tests reuse it as the fake server);
  never `Seal` with `dst == plaintext` (use nil dst); VLESS sends the port *before* the
  address, unlike SOCKS; after the 101 response do NOT close `resp.Body` (it is the
  upgraded connection); set the stream deadline from the measurement context.
- The VLESS `encryption` guard reads `n.Extra["encryption"]` (set by the URI parser).
  The Xray-JSON path stores it in `n.Cipher` instead, so a non-none value there is NOT
  rejected and handshakes as none — affects only config-JSON subscriptions.
- Tests: in-process fake nodes relay to an httptest server, covering Trojan, VLESS, SS,
  and the WS frame layer. Behind a corporate proxy, a live Cloudflare check bypasses it
  and looks slow — judge protocol correctness with the in-process tests.

## UI facts (Onevra)

- `theme.Apply(c)` then `t := c.Theme()`; warm white/charcoal + terracotta accent.
- Components used: `Button` (Primary/Ghost), `TextBox`, `Badge`, `Tabs`,
  `Select` (IP-type filter), `Table/TableRow`, `ScrollView`, `Progress`, `Spinner`,
  `Icon` (icons/lucide), `ui.Image` for flags, `ContextMenu` for row menus.
- **No in-app title bar**: the OS window title already names the app.
- List page: hero → subscription card → status line → 4 stat cards → toolbar/table → footer.
  Selecting a row swaps to a full-page detail (no drawer); “返回列表” clears selection.
- Detail: back row → title/badges/address → global test → quality + IP cards → TLS →
  params.
- Sorting: default `ui.SortOrder{Column:"name"}` in `screen.NewState()`; pinyin via
  `collate.New(language.SimplifiedChinese)`. Missing values always sort last.
- IP-type filter: `components.Select` bound to `State.IPType`; geo==nil only matches “all”.
- Counts: tab labels/stat cards use `baseRows(rows, ipType, query)` (status independent);
  stats via `app.Summarize`; footer shows `显示 X / Y 个节点` when filtered.

## Onevra / MyGo pitfalls

- Immediate mode: elements built before a helper call attach to the current parent. Pass
  closures (`stack(c, func(){...})`), never pre-built Elements.
- `Grow(1).Basis(0)` in a **column** sets zero height → cards collapse/overlap.
- `ScrollView` measures content at max-content width: give the detail page and the table
  wrapper explicit widths or content overflows to the window edge (use `tableWidth`).
- `ui.Image` sized by one axis fills the other: always give both when the aspect matters
  (see flags). A `Row` wrapper with only `Shrink(0)` still accepts the stretched child.
- Onevra `Table`: `ui.TableColumn{ID, Title, Width/MinWidth, Align, Sortable}` and
  `TableRow(c,key,label,selected,func(col int))`; cells are `Clip()`ed, so an under-wide
  column cuts a badge instead of overflowing.
- Row hover is not built in: `if el.Hovered() { el.Background(t.SurfaceHover) }`.
- Don’t mix Lobe MyGo and Onevra; Lobe was removed.

## Per-frame cost (measured 2026-12-09, 1000 rows, 20 iterations)

`BenchmarkFilterPass` 297 885 ns/op, 1 371 984 B/op, 177 allocs/op;
`BenchmarkSortPass` 997 850 ns/op, 840 844 B/op, 7 552 allocs/op.

One `View()` rebuild does: full `Summarize` inside `Snapshot()` (result
`Snapshot.Stats` is read only by tests — dead for the UI), `baseRows`+`Summarize`
again for the stat cards, `filterRows` twice, `countRows` ×3, and a `sortFiltered`
that copies every `filteredRow`. ≈1.3 ms + 1.4 MB garbage per frame, amplified because
every finished node wakes/invalidates. Fix shape: drop `Snapshot.Stats`, share one
`baseRows` result across tab counts and stat cards, cache filter+sort on
`(rows version, filter, query, ipType, sort)`.

## Known defects (verified by temp programs, not yet fixed)

1. **`file://` subscription fails on Windows.** `subscription.Fetch` passes
   `url.Parse(...).Path` to `readLimited`, which keeps the leading slash:
   `file:///E:/ipscan/README.md` → `CreateFile \E:\ipscan\README.md: … syntax is
   incorrect`; `file://E:/…` → `invalid port ":\…"` from `url.Parse`. Bare path and
   Windows path work. README Quick Start advertises exactly the broken form.
   Fix: `p := u.Path; if len(p) > 2 && p[0] == '/' && p[2] == ':' { p = p[1:] }` then
   `filepath.FromSlash(p)` (also unescape).
2. **Stop during fetch shows a red error.** `Stop()` sets `StatusDone`/「已停止」 but
   does not bump `gen`; the in-flight `load()` then hits `update(gen, failLocked("下载
   订阅失败: context canceled"))` and wins. `probe()` guards with `ctx.Err()`, `load()`
   does not. Fix: bump `gen` in `Stop`, or return early on `ctx.Err()` in `load`.
3. **README vs code:** “DNS：解析域名的全部地址，优先选择可连通的地址” — `pickIP` takes
   the first IPv4 and a TCP failure is final; no other address is tried.
4. Minor: after `Stop()` the footer prints 耗时 `0`/`<1 ms` (elapsed never set);
   `probeOne` success leaves a stale `geoNote`; `Prober.options()` and
   `Client.options()` have two identical branches; `firstNonEmpty` is duplicated in
   4 packages; `wsConn.Read` double-copies each frame and `ssConn` allocates per chunk;
   README says 「状态分页」 but it is tab filtering; no `.github/workflows` CI.

## Data / network facts

- Detection: JSON → Clash YAML (`proxies:`) → base64 (whitespace allowed, 76-col wraps) → URIs.
- Local probe: 3 TCP samples, TLS handshake/cert, score 1–100; QUIC nodes `UDPOnly`/未探测.
- Geo: ip-api batch (**`query` must be in `fields`**) → ipwho.is HTTPS.
- Globalping: POST `/v1/measurements` with `locations:[{magic:"World"}]` and top-level
  `limit`; poll until `finished`; loss=(total-rcv)/total; 429 = 500/hour.
  A live measurement is the fastest way to check response fields (`curl` + `jq`).
- ping.pe has no public API.

## Packaging / GitHub release (v1.2.0 shipped)

- MyGo supports windows/linux/darwin × amd64/arm64, pure Go, no CGO. Cross-compile:
  `GOOS=$os GOARCH=$arch CGO_ENABLED=0 GOPROXY=off go build -trimpath -buildvcs=false -ldflags="-s -w" -o dist/bin/ipscan-$os-$arch[.exe] ./cmd/ipscan`.
- Do **not** use `/tmp/...` as `-o` path from this shell: go silently writes where MSYS
  maps it and `ls /tmp` shows nothing. Build into repo `dist/`.
- Package with Python (`zipfile` for Windows, `tarfile` with mode 0o755 for Unix),
  include `README.md` + `LICENSE`, names `ipscan_<ver>_<os>_<arch>`; generate
  `SHA256SUMS`. `dist/` is gitignored.
- Windows smoke test via a `.ps1`: `Start-Process` → check `MainWindowHandle`/`MainWindowTitle`
  → screenshot → `Stop-Process`.
- Linux binaries `dlopen` `libgtk-3.so.0` + `libwebkit2gtk-4.1.so.0` (4.0 fallback);
  document `libgtk-3-0 libwebkit2gtk-4.1-0` / `gtk3 webkit2gtk4.1`. macOS binaries are
  unsigned → `xattr -d com.apple.quarantine ./ipscan`.
- **Push master before creating the tag**: `gh release create` without `--target` tags the
  remote default-branch HEAD, which may be behind local commits. Symptom: the assets are
  built from new code but the tag points at an old commit. Push first, or pass
  `--target <sha>`; verify `gh api repos/qzh200/ipscan/git/ref/tags/vX.Y.Z -q .object.sha`
  equals HEAD. Fix with `git tag -f vX.Y.Z <sha> && git push -f origin vX.Y.Z`.
- Publish: `gh release create vX.Y.Z dist/pkg/* dist/SHA256SUMS --title ... --notes-file dist/RELEASE_NOTES.md`.
  `dist/pkg/*` does **not** include `SHA256SUMS` (it lives in `dist/`), so pass it
  explicitly or `gh release upload vX.Y.Z dist/SHA256SUMS`; otherwise downloads cannot be
  verified. Generate it with bare filenames (`cd dist/pkg && sha256sum ipscan_* > ../SHA256SUMS`).
- Verify: `gh release view --json assets`, then `gh release download vX.Y.Z --dir <clean dir>`
  and `sha256sum -c SHA256SUMS`; all six archives must report OK.
- README keeps a platform badge, dynamic release badge
  `img.shields.io/github/v/release/qzh200/ipscan`, download table and run instructions.
- Windows x64 is the only target actually run on this host; state that honestly for
  Linux/macOS releases.

## Committing

- Edits made by bash/sed/python are “unrecorded” for the selective commit tool. Use the
  edit tool, or `d.take(path)` the whole file before committing (binary assets too).
- A partial README rewrite leaves old/pre-existing lines uncommitted: after committing
  your additions, `d.take("README.md")` and commit again, or HEAD keeps a hybrid file.
- After committing, verify HEAD with a throwaway worktree:
  `git worktree add --detach "$TEMP/ipscan-head" HEAD`, `go build ./... && go test ./...`,
  then `git worktree remove --force`.
