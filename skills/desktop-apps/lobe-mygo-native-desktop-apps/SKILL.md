---
name: lobe-mygo-native-desktop-apps
description: "Build and verify native Go desktop UI with Lobe MyGo + MyGo (headless tester, GPU snapshots, component API lookup, offline module resolution, window icon, themed backgrounds, layered app skeleton with injectable services)"
---

# Native desktop UI with Lobe MyGo (MyGo, pure Go, GPU-drawn)

Building a native (no webview) Go desktop app whose UI is Lobe MyGo components.
Verified working on Windows, Go 1.27, `github.com/lobehub/lobe-mygo` + `github.com/egoist/mygo`.

## 1. Find the component API

Lobe MyGo's own skill entry point is the source of truth:

- `https://mygo.lobehub.com/skills.md` — index of every component, grouped by the source folder (which maps to the import package)
- `https://mygo.lobehub.com/skills/components/<name>.md` — the reference page for one component (usage + props + variants)
- `https://mygo.lobehub.com/llms.txt` — index with outlines

The reference pages are **prose summaries, not API listings**. They tell you
which variants exist but not the exact prop field names. For those, read the Go source
in the module cache:

```
$(go env GOMODCACHE)/github.com/lobehub/lobe-mygo@<version>/pkg/<pkg>/<file>.go
```

Read the `type XProps struct` block — its doc comments are the real spec.
Package → component mapping:

| Package | Components |
| --- | --- |
| `pkg/action` | Button, ActionIcon, ActionIconGroup, CopyButton, Segmented |
| `pkg/field` | Input, TextArea, InputNumber, InputPassword, InputOTP, Select, AutoComplete, SearchBar, HotkeyInput, EditableText, DatePicker, Upload |
| `pkg/choice` | Checkbox, RadioGroup, Switch, Slider, Rate, ToggleGroup, ColorSwatches, ColorPicker, ImageSelect |
| `pkg/display` | Text, Tag, Avatar, GroupAvatar, AgentAvatar, Icon, Hotkey, Image, List, Accordion, Empty, Skeleton |
| `pkg/feedback` | Alert, Badge, Progress, Spin, Result, Modal, Drawer, Toast, FloatingPanel, FloatingSheet |
| `pkg/overlay` | Tooltip, Popover, DropdownMenu, ContextMenu |
| `pkg/nav` | Tabs, Pagination, Breadcrumb, Steps, Burger |
| `pkg/layout` | Block, Grid, Divider, ScrollArea, DraggablePanel, Header, SideNav, Layout, GuideCard, SortableList |
| `pkg/code` | Highlighter, Snippet, QRCode |
| `pkg/markdown` | Markdown |
| `pkg/theme` | Light/dark tokens, sizes, shadows |
| `pkg/motion` | Springs, easings |
| `pkg/lucide` | Lucide icons (`lucide.Save()`, `lucide.Bird()`) — grep `icons_gen.go` for the exact name |

## 2. App skeleton

```go
mygo.App.WhenReady(func() {
    mygo.NewWindow(mygo.WindowOptions{
        Title: "App", Width: 1000, Height: 680,
        BackgroundColor: "light-dark(#f2f3f5, #17181c)",
        Content: ui.View(root),
    })
})
if err := mygo.App.Run(); err != nil { log.Fatal(err) }
```

Inside the view: `theme.Apply(c)` first (picks light/dark from the system),
`theme.TokensOf(c)` for the token struct (`tk.Text`, `tk.BgContainer`,
`tk.BorderRadiusLG`, `tk.PrimaryFillSecondary`, …). Token names are the
Lobe UI token names in CamelCase; read `pkg/theme/tokens_gen.go` for the full list.

Keep app state in your own struct (or package vars), not in the view.

## 3. Verify headlessly — no window needed

This is the part that makes iteration fast. Three tools, all in `ui`:

**`ui.Render(view, width, height, scale) *image.RGBA`** — one frame, no window.
Best for a static snapshot of the initial state.

**`ui.NewTester(view, width, height) *Tester`** — a headless window you can
drive. This is the important one:

```go
tt := ui.NewTester(root, 1000, 680)
tt.Advance(500 * time.Millisecond)   // runs the frames due in that time
tt.Key(0, ui.KeySpace)              // press+release
tt.KeyDown(ui.KeySpace)             // hold
tt.Click("按钮文字")                 // click by label
tt.ClickAt(300, 400)                // click by coordinates
tt.HasText("摔了个跟头！")            // assert on rendered text
tt.Texts()                          // every string on screen
tt.Image()                          // *image.RGBA of the current frame
tt.SetDark(true)                    // also SetSize, SetScale, SetPreferences
tt.Wheel(x, y, 0, 600)              // positive dy scrolls down
tt.Frame()                          // force a rebuild+paint now
```

`Advance` moves the clock and runs the frames due meanwhile, so time-based
logic (game loops, animations) advances exactly as it would live. It does
**not** rebuild the view after out-of-band state changes: when a test mutates
app state directly (or calls a handler) outside an input event, call
`tt.Frame()` before asserting on the rebuilt UI.

**Write the PNG to `os.TempDir()`,** not the package directory — snapshot
files in the source tree are litter and end up committed. To judge a visual
change, render the snapshot and look at the image; do not reason about colors
from source alone.

## 4. Custom GPU drawing (games, charts, custom scenes)

Lobe MyGo has no canvas; draw with MyGo's own painter:

```go
ui.Box(c).Grow(1).Basis(0).Clip().
    Draw(func(p *ui.Painter, r ui.Rect) {
        p.FillGradient(r, ui.LinearGradient{From: sky, To: haze, Angle: 180}, 0)
        p.FillRadialGradient(r, ui.RadialGradient{Stops: ..., Center: ui.Point{X: 0.5, Y: 0.4}, Radius: r.W * 0.6}, 0)
        p.Shadow(r, radius, 0, 8, 24, 0, cast) // r, radius, dx, dy, blur, spread, color
        p.Fill(ui.Rect{X: r.X, Y: r.Y, W: 100, H: 50}, color, 8) // rounded rect
        p.Stroke(rect, color, radius, width)
        p.Line(x0, y0, x1, y1, width, color)
        p.Text(x, y, "hello", 14, color)
        p.FillPath(&ui.Path{}.MoveTo(...).LineTo(...).Close(), color)
        p.StrokePath(path, width, color)
        p.Clip(r, radius, func() { /* ... */ })
        p.Transform(ui.Rotation(45), cx, cy, func() { /* ... */ })
    })
```

`ui.Path` has `MoveTo/LineTo/QuadTo/CubeTo/Close/Circle`; `Painter` has
`FillPath/StrokePath`. Draw with the painter, keep the state in your own
struct, and update the state in the view (not in the `Draw` callback — it may
run more than once per frame).

`Element.Draw(fn)` paints **before** the children, `DrawOver` after — so a
root `mygo.Column(c).Fill().Draw(paintBackdrop)` is the idiomatic full-window
backdrop (gradient + one wide radial glow), and `p.Shadow` on a floating
element gives it depth. Keep the window `BackgroundColor` equal to the
gradient's end color so a resize does not flash a different surface; skip the
backdrop entirely when `c.Vibrancy()` is on.

## 5. Gotchas that cost real time

- **`layout.Block` variants differ more than the name suggests.** `BlockFilled`
  (zero value) is `Background(tk.FillTertiary)` — a translucent tint; `BlockOutlined`
  is `Background(tk.BgContainer)` **plus a 1px border**; `BlockBorderless` has no
  surface. `BlockProps{Shadow: true}` stacks border-colored shadows and reads well
  only on the outlined (container) variant.
- **The outlined border steals 2px of content width.** A fixed-width side panel
  whose children were tuned to exactly fit under `BlockFilled` truncates its
  `Segmented` labels (`人机对...`) once it becomes `BlockOutlined`. Size the panel
  for the outlined case (`sidebarWidth` +2) or leave slack.
- **`Clicked()` needs the element flagged clickable in a *prior* frame.** For a
  plain `ui.Box`, use `.OnClick(func(){...})` instead of checking `Clicked()`.
- **A click/button action runs after the frame's build.** If you want the
  frame's *result* (e.g. "did the button change state?") reflected in the same
  frame, read it in the next frame.
- **Requesting frames:** `c.AnimationFrame()` asks for another frame; call it
  at the *end* of the view if the next frame depends on what a button did this
  frame. `Painter.AnimationFrame()` only repaints without rebuilding the view.
- **The ground clamp eats jumps.** If you apply gravity to `update` and clamp
  `if y <= 0 { y = 0; vy = 0 }`, a jump triggered *between* updates is killed,
  because the first update sees `y == 0`. Guard the clamp with `vy <= 0`.
- **Mutating a slice while ranging over it** panics. Filter into a new slice
  instead of `append(s[:i], s[i+1:]...)` inside a `range`.
- **Global app state leaks between tests.** Reset it at the top of each test.
- **`Border` takes (width, color), not four sides.** `el.Border(1, color)` is a
  uniform border; per-side widths are `el.BorderWidth(t, r, b, l)` (four
  floats, CSS order top/right/bottom/left) followed by `el.BorderColor(c)`.
  Calling `Border(0,0,1,0)` does not compile.
- **A table needs fixed column widths.** `display.Text(c, s, props)` returns a
  `ui.Element`, so `.Width(w)` chains on it. Give each cell a fixed width and
  use the same widths in the header and in every row, or the columns drift.
- **`layout.Divider(c, layout.DividerProps{})`** draws the hairline between a
  table header and its rows (it stretches to the column width).
- **`action.Segmented(c, &index, options, props)` mutates the `*int` index** —
  pass a local copy and copy it back into your state after the call.
- **Narrow panes wrap titles.** A row like `title + Spacer + controls` wraps
  the title when the controls are wide. Stack the controls on their own row
  under the title instead of relying on `Spacer`.
- **Long sidebars overflow.** `AlignSelf(Start)` sizes a column to its content
  and clips the rest. For many stacked panels use
  `layout.ScrollArea(c, ScrollAreaProps{Direction: layout.Vertical}, …)` with
  `.Grow(1).Basis(0)` and a content column at `panelWidth - 8` (scroll bar room).
- **`Grow` inside a `ScrollArea` collapses.** A scroll area's content is
  unbounded, so the last panel only fills to the window bottom when the content
  column gets a definite height: `.MinHeight(windowHeight - toolbarHeight - pagePadding)`
  on the content column, then `panel.Grow(1).Basis(0).MinHeight(160)` and an
  inner list `.Grow(1).Basis(0)`. Short windows then overflow into the scroll
  area instead of squashing the panel.
- **`display.Tag` ignores `Size` for the font.** `Size` only changes height and
  padding; the label stays `tk.FontSizeSM`. Chain `.FontSize(15)` on the
  returned element to enlarge the text.
- **`field.Input` / `field.SearchBar` return the inner text input, not the
  field row.** `.Grow(1)` on the return value grows the input *inside* a row
  that hugs its content. To stretch the whole field, wrap it:
  `ui.Column(c).Grow(1).Basis(0).AlignItems(ui.Stretch).Children(func(){ field.Input(...) })`.
- **`feedback.Spin` takes content:** `feedback.Spin(c, props, func(){...})` —
  pass `nil` for a bare loader. **Alert enums are `feedback.Error`,
  `feedback.Warning`, `feedback.Soft`, `feedback.Outlined`, `feedback.Plain`**
  (not `AlertError`/`AlertSoft`).
- **`tt.Find(label)` is not a visibility check.** It also finds rows clipped
  by a `ScrollArea`; assert scrolling from the image or by what `Texts()`
  shows, not `Find`.
- **Theme/color transitions need time.** After `tt.SetDark(true)` (or opening
  a `Drawer`), call `tt.Advance(400 * time.Millisecond)` before asserting or
  snapshotting; otherwise inputs/buttons/segmented controls still render the
  *old* theme colors for one frame while non-animated surfaces already switched.
- **A fixed-width table absorbs slack in one column.** Compute the flexible
  column from `c.Size()` minus a fixed budget and clamp a minimum; otherwise
  narrow windows clip the last column instead of shrinking the name column.

### 5a. Coordinate spaces (verified in the source)

- `Draw(fn func(p *ui.Painter, r ui.Rect))` gets `r` in **window DIPs**
  (absolute). The same `r` is the element's border box, so `r.X`/`r.Y` are
  where the element sits on screen.
- `Element.PointerPosition() (x, y float32, over bool)` is **element-local**
  (0,0 = the element's top-left), not window-absolute. To hit-test inside a
  `Draw` callback, convert: `windowX = r.X + localX`.
- `Element.HandleInput(func(ev ui.InputEvent) bool)` gives raw pointer events
  with `ev.X`/`ev.Y` **relative to the element** — the cleanest way to map a
  click to a grid cell.
- `HitTest(fn func(x, y float32, r Rect) bool)` receives coordinates in the
  **same space as `Draw`'s `r`**.
- **Nearest-intersection rounding maps margins to edge cells.** With
  `round((x-origin)/cell)` any gutter point closer than half a cell to the
  first line lands on row/col 0. Clamp hit-testing to the grid rect
  (`origin <= x <= size-origin`), or clicks on the labels place stones on the
  outer intersections.

### 5b. Painter details that bite

- `Painter.Line` draws **horizontal or vertical lines only**. A slanted line
  needs `StrokePolyline` or `StrokePath`.
- `Painter.Text` has **no font-family parameter** — system UI font only. For a
  custom family use `ui.Shape(s, ui.Font{...})` + `Painter.Glyphs`.
- Path builders have pointer receivers: `(&ui.Path{}).Circle(cx, cy, r)`
  returns a `*Path`; `ui.Path{}.Circle(...)` does not compile.
- `ui.RegisterFont(data []byte, family string) error` is the only font loader.
- `LinearGradient{Angle}` is degrees clockwise from **upwards**: 180 = top→bottom,
  90 = left→right. Prefer `Stops` over `From/To` for more than two colors, and
  `Oklab: true` when a midpoint would otherwise go muddy.
- `RadialGradient.Center` is fractional (0–1) *inside the box*; the zero Point
  means the box's middle, not the top-left. `Radius: 0` means farthest corner.

### 5c. Lobe MyGo buttons: the label is added for you

`action.Button(c, label, props)` **already inserts a text child** for `label`
(`pkg/action/button.go`: `if label != "" { b.Children(func() { ui.Text(c, label).SingleLine() }) }`).
Calling `.Children(...)` on the returned element *appends* a second child set,
so a button ends up rendering its label **twice** ("暂停 ⏸ 暂停").

To put an icon before the label, build the button without a label and add the
children yourself:

```go
button := action.StyleButton(c, ui.ButtonBase(c), "", action.ButtonProps{Variant: action.Primary})
button.Children(func() {
    ui.Row(c).Gap(6).AlignItems(ui.Center).Children(func() {
        display.Icon(c, lucide.Plus(), display.IconProps{Size: display.IconSmall})
        ui.Text(c, "开始新棋局")   // ui.Text, NOT display.Text
    })
})
```

Use **`ui.Text`, not `display.Text`,** inside a button: `display.Text` forces
its own theme color (`tk.Text`) onto the label, which overrides the button's
inherited `TextColor` and makes the label unreadable on a `Primary` button.

`action.Segmented(c, &index, options, props)` mutates the `*int` index itself —
pass a local copy and copy it back into your state after the call.

### 5d. Window icon

`WindowOptions` has **no Icon field**. Set the icon after creating the window:
`Window.SetIcon(png []byte) error` (title bar and taskbar on Linux/Windows;
macOS windows show none — the Dock icon is `mygo.App.Dock.SetIcon(png)`).
Embed a PNG asset generated once (e.g. stdlib `image/png` with 4× supersample
downscale), then:

```go
//go:embed assets/icon.png
var appIcon []byte

win := mygo.NewWindow(mygo.WindowOptions{...})
if err := win.SetIcon(appIcon); err != nil {
    log.Printf("设置窗口图标失败: %v", err)
}
```

A binary asset is not selected by the selective `commit` flow automatically;
`d.take("cmd/app/assets/icon.png")` it explicitly (intended for an amend or the
same commit) or it stays untracked.

Also remove in-app titles that repeat the window title bar: the OS already
draws the icon and app name, and a second `icon + title` row reads as a bug.

**One icon for window and header.** When the in-app header keeps a brand mark
(the user asked for it), do not hand-draw a lookalike — it drifts from the
title-bar icon and gets reported as "图标与窗口不一致". Put the PNG in a tiny
package both can import:

```go
package assets

import _ "embed"

//go:embed icon.png
var IconPNG []byte
```

`cmd` uses `assets.IconPNG` for `SetIcon`; the view reuses the bytes:
`src, _ := ui.DecodeImage(assets.IconPNG)` once (`sync.Once`), then
`ui.Image(c, src).Size(30, 30).Shrink(0).Fit(ui.Contain)`. `ui.Image` also takes
a `*Bitmap`/`*SVG`; `ui.DecodeImage` sniffs PNG/JPEG/SVG. Moving the file out of
`cmd/...` leaves a staged deletion behind — commit it in the same change, or the
old copy survives in HEAD.

### 5e. A custom palette on top of Lobe MyGo

Lobe's token presets (`theme.Light()/Dark()`) are global values that
`theme.TokensOf(c)` returns fresh each call — you cannot override them for a
custom brand palette. Build your own palette struct instead and paint the
surfaces yourself, keeping Lobe for layout, icons and the widget bases:

- `paletteOf(tk)` keyed on `tk.Dark` returns the brand colors; every helper
  takes a `*ui.Context`, reads `theme.TokensOf(c)`, and applies
  `Background/TextColor/Border` per element. `ui.Box(c).Padding(16).Radius(13)
  .Background(p.surface).Border(1, p.border)` replaces `layout.Block` for cards.
- Rebuild controls with the widget bases so behavior (hover, press, focus,
  accessibility) stays: `ui.ButtonBase(c)` + overridden colors for buttons,
  `ui.SegmentedBase(c, &index, n)` + `Segment(i)` for a segmented control
  (`Parts.Track` is the row; style the chosen segment yourself).
- `display.Text`/`display.Tag`/`display.Alert` force Lobe theme colors; use
  `ui.Text(...).FontSize().FontWeight().TextColor()` and hand-built pills
  (`Radius(999)`, tinted `Color.Alpha(0.12)`) instead when the palette differs.
- Keep one accent hue for every state that used to be `tk.Error`/`tk.Success`
  (last move, win line, primary button) so custom colors stay coherent.
- `p.Shadow(r, radius, 0, 10, 30, 0, cast)` under a board/card is what stops a
  custom palette from looking flat; the light-mode cast is the wood/ink color at
  ~0.2 alpha, not black.
- Reference for a warm, paper-like native look: the Onevra gallery
  (`docs/images/gallery.png` in the module cache) — off-white canvas, raised
  white cards, hairline warm borders, terracotta accent. shadcn-style (uix) is
  the neutral-gray alternative.

## 6. Reference examples in the module cache

`$(go env GOMODCACHE)/github.com/lobehub/lobe-mygo@<v>/examples/desktop/` —
a full multi-route app (sidebar, tabs, forms, routing, i18n).

`$(go env GOMODCACHE)/github.com/egoist/mygo@<v>/examples/farm/` — a complete
game: `plugins/game` for the fixed-step loop and camera, `ui.Painter` for the
world, pixel-art sprites via `Painter.ImageRegion`. Also `examples/confetti`,
`examples/piano`, `examples/effort-slider` for other painter patterns.

`plugins/game` gives `Game` (Update/Draw), `game.View(c, g)`, `game.Input`
(Down/Pressed/Pointer), `game.Camera`, `game.IntegerFit` for pixel-perfect
scaling. Use it when the whole window is the game; hand-roll the loop when UI
chrome must coexist with continuous animation (a focused element steals keys).

## 7. Offline builds (this workstation has no module proxy)

`goproxy.cn` and the web-search providers are unreachable here. Everything
needed is already in the module cache, so:

```sh
GOPROXY=off go build ./...
GOPROXY=off go mod tidy     # resolves from the cache only
```

- If `go.sum` complains about a missing entry, run
  `GOPROXY=off GOFLAGS=-mod=mod go mod download <module>` for that module
  before rebuilding — `go mod tidy` alone sometimes refuses to add it.
- `go mod tidy` rewrites `go.mod`; commit the result so the pinned versions
  stay reproducible.
- **A cached module can still fail tidy on a *test-only* dependency that was
  never cached.** Example: `gopkg.in/yaml.v3@v3.0.1` requires
  `gopkg.in/check.v1`, which is absent, so `go mod tidy` fails with
  `module lookup disabled by GOPROXY=off`. Vendor that module locally:
  copy its non-test `*.go` plus `LICENSE`/`NOTICE` into
  `third_party/<name>/`, add `module gopkg.in/yaml.v3` + `go 1.27.3` as its
  `go.mod` (no requires), and add `replace gopkg.in/yaml.v3 => ./third_party/yaml`
  to the app's `go.mod`, then tidy again. Import paths stay unchanged.
  Vendored code: do not `gofmt` it into the repo diff; `gofmt -l` will list it.
- Versions confirmed present in the cache: `github.com/egoist/mygo`
  `v0.8.4-0.20261108082913-9233663736ca` (and `v0.9.1`), `github.com/lobehub/lobe-mygo`
  `v0.0.0-20261109101238-5b3ecde8b184` (pseudo-version — lobe-mygo has no semver tags). lobe-mygo's
  `go.mod` requires `go 1.27.3`.
- Read source from `$(go env GOMODCACHE)/github.com/...` directly; the docs
  sites are unreachable, so the cache is the only API reference.

## 8. Layered skeleton for a data-driven app (verified pattern)

Keep drawing out of the state, and inject the I/O so the whole pipeline can be
tested headlessly:

```
cmd/<app>              window + wiring (real fetcher/scanner)
internal/model         shared records
internal/<ingest>      fetch/decode/parse, pure functions
internal/<measure>     network work, one result per record
internal/<pipeline>    bounded concurrency + progress callbacks, returns input order
internal/app           App{mu, rows, status, cancel}; Snapshot() copies state
internal/screen        View(c, a, st) draws only; UI controls in a small State
```

- `app.App` takes interfaces:
  `Fetcher { Fetch(ctx, link) ([]byte, error) }` and
  `Scanner { Scan(ctx, []model.Node, func(p Progress)) []Result }`.
  Tests pass fakes; the real main passes the network implementations.
- Background work: bump a generation counter under a mutex, cancel the old
  `context`, and drop results whose generation is stale. A `notify func()` set
  by the view to `c.Invalidate` wakes the window from any goroutine.
- `Snapshot()` must copy rows and compute stats under the lock; the view never
  reads a live slice.
- Headless tests of the screen can then cover empty → loading → probing →
  done/error, filtering, scrolling, row click → drawer, and a final end-to-end
  test that uses the *real* fetcher/parser/prober against a
  `net.Listen("tcp", "127.0.0.1:0")` loopback server.
- A GUI binary check without asserting pixels: build, run under a shell
  `timeout 6 ./app.exe`, and accept exit 124 (still running when killed) as
  "window opened, no immediate crash".
