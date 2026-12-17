---
name: go-windows-gui-console-icon
description: Go Windows GUI 程序隐藏控制台窗口并嵌入真实 exe/窗口图标：-H windowsgui、手写 COFF .syso（RT_GROUP_ICON/RT_ICON + ADDR32NB 重定位）、ICO 格式规则与 PE/图标验证。
---

# Go Windows GUI：无控制台 + 嵌入图标

适用场景：Go Windows 桌面程序（MyGo/webview/原生 GUI）弹出控制台窗口、exe 或窗口显示空白图标，且机器上没有 windres/rsrc/mingw。

## 1. 隐藏控制台

GUI 入口用 GUI 子系统构建，CLI 保持 Console：

```powershell
go build -ldflags "-H windowsgui" -o bin/app.exe ./cmd/app
```

解析 PE 可选头验证（Subsystem 位于 optHeader+68，2=GUI，3=Console）：

```python
import struct
d=open('app.exe','rb').read(); lfa=struct.unpack_from('<I',d,0x3c)[0]; opt=lfa+24
print(struct.unpack_from('<H',d,opt)[0], struct.unpack_from('<H',d,opt+68)[0])
```

注意：`go run ./cmd/app` 不会应用 `-H windowsgui`，临时 exe 仍会闪控制台；必须运行构建产物。

## 2. 无 windres 嵌入图标

Go 会链接包目录下的 `*.syso`；`foo_windows_amd64.syso` 可按 GOOS/GOARCH 约束。Go 链接器把 `*.syso` 的 `.rsrc` 符号变成 PE 资源节，但**不会修正偏移**：`IMAGE_RESOURCE_DATA_ENTRY.OffsetToData` 必须是对象内节相对偏移，并在该 4 字节字段上带 `IMAGE_REL_AMD64_ADDR32NB`（类型 3）重定位，目标为 `.rsrc` 节符号、加数为 blob 偏移；链接器写入 `sectionRVA + addend`。

可链接的 COFF 布局要点：

- 文件头：Machine 0x8664，1 个节，PointerToSymbolTable，2 个符号，SizeOfOptionalHeader 0。
- 节 `.rsrc`：VirtualSize = SizeOfRawData = len(resources)，PointerToRawData = 60（头之后），原始数据 4 字节对齐。PointerToRelocations 紧跟在 raw data 之后（不是 60），因为加载器分别读取 raw 与重定位。重定位每项 10 字节：VirtualAddress = data-entry 在节内偏移，SymbolTableIndex 0，Type 3。Characteristics 0x40000040（CNT_INITIALIZED_DATA | MEM_READ）；其他组合会导致加载失败 `unexpected flags`。
- 重定位之后是符号表：节符号 `.rsrc`（Value 0、SectionNumber 1、StorageClass 3、1 个 aux）+ 18 字节 aux + 4 字节空字符串表。

资源树三级目录（语言中立 0）：类型目录（RT_ICON=3、RT_GROUP_ICON=14）→ 名称目录（图标 id 1..N、组 id 1）→ 语言目录 → `IMAGE_RESOURCE_DATA_ENTRY {OffsetToData, Size, CodePage 0, Reserved 0}` → 4 字节对齐的 blob。目录头：Characteristics/timestamp/versions 为 0，NumberOfNamedEntries（u16 @+12）、NumberOfIdEntries（u16 @+14）；每项 8 字节，目标是子目录时高位为 1，数据项为 0。

`RT_GROUP_ICON` 载荷为 GRPICONDIR：u16 0、u16 1、u16 count，随后每图标 14 字节：width(0=256)、height、colors 0、reserved 0、planes 1、bitCount 32、bytesInRes、nID。

图像格式：`.syso` 内 PNG 对所有尺寸都可用（Windows Vista+，经 ExtractAssociatedIcon 与 LoadIconW 验证）。独立 `.ico` 文件建议 256px 用 PNG，较小尺寸用 32 位 DIB（BITMAPINFOHEADER，biHeight=2*h，自底向上 BGRA 直通 alpha，1bpp AND mask），以兼容 GDI+/System.Drawing 解码。

建议用脚本/工具并行生成 ICO 与 COFF `.syso`，由同一份内存图像输出，避免两者漂移；生成器与产物一并提交。

窗口资源：注册窗口类时 `LoadIconW(instance, 1)` 使用嵌入的 RT_GROUP_ICON id 1；运行时也可通过 `Window.SetIcon(png)` / `WM_SETICON` 设置 DPI 尺寸图标。自定义无边框标题栏仍需资源图标用于任务栏/Alt-Tab/exe 图标。

## 3. 验证

- PE 可选头：Subsystem=2；数据目录第 2 项（资源）RVA/size 非零。
- exe 图标：`[System.Drawing.Icon]::ExtractAssociatedIcon("app.exe").ToBitmap().Save(...)`，确认尺寸与图案正确。
- 窗口图标：启动后 `SendMessage(hwnd, 0x7F /*WM_GETICON*/, 1 /*ICON_BIG*/, 0)`（回退 `GetClassLongPtr(hwnd, -14)`），`Icon.FromHandle` 保存 PNG。嵌入 `.syso` 后两者非零；无 `.syso` 时类图标为 0。
- `PrintWindow` 截图常只捕获客户区，窗口图标应以 WM_GETICON 断言，不要靠像素。
