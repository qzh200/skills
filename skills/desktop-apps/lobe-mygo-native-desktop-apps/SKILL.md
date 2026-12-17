---
name: lobe-mygo-native-desktop-apps
description: 用 Lobe MyGo + MyGo 构建纯 Go 原生桌面 UI：组件 API 查找、无头 Tester/快照验证、Painter 自定义绘制、离线模块解析、窗口图标与可注入服务的分层骨架。
---

# Lobe MyGo 原生桌面 UI（纯 Go，GPU 绘制）

适用场景：构建不使用 webview、界面基于 Lobe MyGo 组件的原生 Go 桌面应用（Windows 等）。以下模式在 Go 1.27 + `github.com/lobehub/lobe-mygo` + `github.com/egoist/mygo` 上验证。

## 1. 查找组件 API

在线文档（`https://mygo.lobehub.com/skills.md`、`/skills/components/<name>.md`、`/llms.txt`）只是散文式摘要，不含精确 prop 字段名。准确规格以模块缓存中的源码为准：

```
$(go env GOMODCACHE)/github.com/lobehub/lobe-mygo@<version>/pkg/<pkg>/<file>.go
```

读取 `type XProps struct` 及其注释。包→组件映射：`action`(Button/Segmented/…)、`field`(Input/Select/…)、`choice`、`display`、`feedback`、`overlay`、`nav`、`layout`、`code`、`markdown`、`theme`(tokens/sizes/shadows)、`motion`、`lucide`（图标名从 `icons_gen.go` grep）。

## 2. 应用骨架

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

视图开头调用 `theme.Apply(c)`，用 `theme.TokensOf(c)` 取 `tk.Text`、`tk.BgContainer` 等 token（名称见 `pkg/theme/tokens_gen.go`）。应用状态放在自己的 struct 中，不放视图里。

## 3. 无头验证

- `ui.Render(view, w, h, scale) *image.RGBA`：单帧静态快照。
- `ui.NewTester(view, w, h)`：可交互无头窗口。常用方法：`Advance(d)`、`Key`/`KeyDown`、`Click("文字")`、`ClickAt(x,y)`、`HasText`、`Texts()`、`Image()`、`SetDark(true)`、`Wheel(x,y,dx,dy)`、`Frame()`。
- `Advance` 推进时钟并执行到期帧；测试中在输入事件之外直接改状态后，先 `tt.Frame()` 再断言。
- 快照 PNG 写到 `os.TempDir()`，别写进源码目录。判断视觉变化要看渲染出的图片，不要凭源码想象颜色。

## 4. Painter 自定义绘制

Lobe MyGo 无 canvas，用 `ui.Painter`：`FillGradient`/`FillRadialGradient`、`Shadow`、`Fill`/`Stroke`、`Line`、`Text`、`FillPath`/`StrokePath`、`Clip`、`Transform`；路径用 `(&ui.Path{}).MoveTo(...).LineTo(...).Close()`（指针接收者）。

状态在视图中更新，不要在 `Draw` 回调里改（一帧可能多次绘制）。`Draw` 在子元素之前画，`DrawOver` 之后；全窗口背景用根 `Column(c).Fill().Draw(...)`。窗口 `BackgroundColor` 设为渐变终点色避免 resize 闪烁；`c.Vibrancy()` 开启时跳过自定义背景。

## 5. 高频坑

- `layout.Block`：`BlockFilled` 为半透明底；`BlockOutlined` 为容器色 + 1px 边框（会吃掉 2px 内容宽度）；`BlockBorderless` 无底。`Shadow: true` 适合 outlined。
- `Clicked()` 需要元素在前一帧已标记可点击；普通 `ui.Box` 用 `.OnClick(fn)`。点击动作在当帧构建后执行，结果在下一帧反映。
- 需要下一帧时，在视图末尾调用 `c.AnimationFrame()`；`Painter.AnimationFrame()` 只重绘不重建。
- `Border` 参数是 `(width, color)`；分边用 `BorderWidth(t,r,b,l)` + `BorderColor(c)`。
- `action.Button(c, label, props)` 已自动添加文字子节点，再 `.Children(...)` 会重复渲染 label；带图标时用 `StyleButton(c, ui.ButtonBase(c), "", props)` 并在 `Children` 里用 `ui.Text`（不是 `display.Text`，后者强制主题色导致对比度问题）。
- `action.Segmented(c, &index, options, props)` 直接修改 `*int`，传局部副本再写回状态。
- 表格列需要固定宽度（header 与每行一致），灵活列按 `c.Size()` 计算并设最小值；窄面板标题与控制项分行而非依赖 `Spacer`。
- 侧栏内容高时用 `ScrollArea`，内容列给明确 `MinHeight`，内部可伸缩块 `.Grow(1).Basis(0)` 才能撑到底。
- `display.Tag` 的 `Size` 不改字号，需链式 `.FontSize()`；`field.Input`/`SearchBar` 返回内部输入框，横向撑满需外包 `Column(...).AlignItems(ui.Stretch)`。
- `feedback.Spin(c, props, content)` 可传 `nil`；Alert 枚举为 `Error/Warning/Soft/Outlined/Plain`。
- `tt.Find(label)` 不是可见性检查（会找到被滚动区裁剪的元素），用 `Texts()` 或截图判断。
- `SetDark`/打开 Drawer 后 `Advance(约400ms)` 再断言，否则部分控件仍显示旧主题。
- 坐标：`Draw` 的 `r` 是窗口 DIP 绝对坐标；`PointerPosition()` 与 `HandleInput` 的 `ev.X/Y` 是元素局部坐标；`HitTest` 与 `Draw` 同空间。网格命中需限制在网格矩形内，避免边缘单元格被误点。
- `Painter.Line` 仅支持水平/垂直，斜线用 `StrokePolyline`/`StrokePath`；`Painter.Text` 只用系统 UI 字体，自定义字体用 `ui.RegisterFont` + `Painter.Glyphs`。`LinearGradient.Angle` 从向上顺时针计（180=上到下，90=左到右）；`RadialGradient.Center` 为盒内 0–1 比例，零值表示中心。
- 循环中边遍历边删切片会 panic，过滤到新切片；全局状态在测试间会泄漏，每个测试先重置。

## 6. 窗口图标与自定义调色板

`WindowOptions` 无 Icon 字段。用 `//go:embed` 内嵌 PNG，创建窗口后 `win.SetIcon(png)`；macOS Dock 图标用 `mygo.App.Dock.SetIcon(png)`。把 PNG 放进独立小包供标题栏与界面头部共用，避免两处图标不一致。

Lobe 的 token 预设是全局值，不能按应用覆盖。需要品牌色板时自建 palette struct（按 `tk.Dark` 返回颜色），用 `ui.Box/Background/TextColor/Render` 自绘卡片，用 `ui.ButtonBase`/`ui.SegmentedBase` 保留交互行为；自定义色板下用 `ui.Text` 而非强制主题色的 `display.*`。

## 7. 离线构建与分层骨架

离线环境用 `GOPROXY=off go build ./...` 与 `GOPROXY=off go mod tidy`；`go.sum` 缺条目时用 `GOPROXY=off GOFLAGS=-mod=mod go mod download <module>`。若仅测试依赖未缓存，可将其非测试源码 vendor 到 `third_party/` 并用 `replace` 指向，保留原 import 路径。

数据驱动应用分层：

```
cmd/<app>          窗口与装配（真实 fetcher/scanner）
internal/model     共享记录
internal/<ingest>  抓取/解码/解析（纯函数）
internal/<pipeline> 有界并发 + 进度回调，保持输入顺序
internal/app       App{mu, rows, status, cancel}; Snapshot() 复制状态
internal/screen    仅绘制，控件状态放小型 State
```

- `App` 依赖接口（如 `Fetcher`、`Scanner`），测试注入 fake。
- 后台任务用互斥的 generation 计数器 + context 取消，丢弃过期结果；视图传入 `c.Invalidate` 作为唤醒回调。
- `Snapshot()` 在锁内复制行与统计，视图不读活切片。
- 无头测试覆盖空/加载/完成/错误、筛选、滚动、点击抽屉；端到端测试可用 `net.Listen("tcp", "127.0.0.1:0")` 起本地服务配合真实解析器。
- 不依赖像素的 GUI 冒烟：构建后以 shell `timeout 6 ./app.exe` 启动，退出码 124（到时仍在运行）表示窗口正常打开。
