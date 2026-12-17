---
name: go-windows-gui-console-icon
description: "Hide the console of a Go Windows GUI app and give it a real exe/window icon: -H windowsgui, a hand-built COFF .syso with RT_GROUP_ICON/RT_ICON plus ADDR32NB relocations, ICO DIB/PNG rules, and verification via PE subsystem, ExtractAssociatedIcon and WM_GETICON."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-11T06:20:45.754Z
  updated: 2026-12-15T11:25:32.808Z
  sessions:
    - 01a263ac-e599-7536-8aa4-7b4e72e0e208
    - 01a2796b-5ac5-741c-8668-84bb52bbfe64
  projects:
    - E:\Viper
    - E:\Lite_cat
---

# Go Windows GUI: no console + embedded icon

Use when a Go Windows GUI (MyGo/webview/native) opens a console window or shows a blank icon, and no windres/rsrc/mingw is installed.

## 1. No console window

Build the GUI package with a GUI subsystem; keep CLIs on console:

```powershell
go build -ldflags "-H windowsgui" -o bin/app.exe ./cmd/app
```

Verify by parsing the PE optional header (Subsystem at optHeader+68, 2=GUI, 3=Console):

```python
import struct
d=open('app.exe','rb').read(); lfa=struct.unpack_from('<I',d,0x3c)[0]; opt=lfa+24
print(struct.unpack_from('<H',d,opt)[0], struct.unpack_from('<H',d,opt+68)[0])
```

Note: `go run ./cmd/app` does NOT apply `-H windowsgui`, so its temp exe still flashes a console; run the built exe.

## 2. Embed an icon without windres

Go links `*.syso` objects found in the package directory; `foo_windows_amd64.syso` is GOOS/GOARCH constrained. `cmd/link/internal/ld/pe.go:addpersrc` turns the object's `.rsrc` symbol into a PE section and sets the resource data directory, but it does **not** fix offsets: `IMAGE_RESOURCE_DATA_ENTRY.OffsetToData` must be section-relative in the object **and** have an `IMAGE_REL_AMD64_ADDR32NB` (type 3) relocation on that 4-byte field, target = the `.rsrc` section symbol with addend = blob offset. The linker then writes `sectionRVA + addend`.

COFF layout that links:

- File header: Machine 0x8664, NumberOfSections 1, PointerToSymbolTable, NumberOfSymbols 2, SizeOfOptionalHeader 0, Characteristics 0.
- Section `.rsrc`: VirtualSize = SizeOfRawData = len(resources), PointerToRawData = 60, SizeOfRawData padded to 4. PointerToRelocations = 60 + SizeOfRawData (right after raw data, not 60; Go's loader reads raw data and relocs independently). Relocs 10 bytes each: VirtualAddress = data-entry offset in section, SymbolTableIndex 0, Type 3. Characteristics 0x40000040 (CNT_INITIALIZED_DATA | MEM_READ). Other flag combos make Go's loader fail with `unexpected flags`.
- Symbol table after relocations: section symbol `.rsrc` (Value 0, SectionNumber 1, Type 0, StorageClass 3, 1 aux) + 18-byte aux (Length=rawSize, relocs, linenums, checksum, Number=1, Selection=0, 3 unused) + 4-byte empty string table.

Resource tree (3 directory levels, language neutral 0):
`type dir (RT_ICON=3, RT_GROUP_ICON=14)` → `name dir (icon ids 1..N, group id 1)` → `language dir` → `IMAGE_RESOURCE_DATA_ENTRY {OffsetToData, Size, CodePage 0, Reserved 0}` → blobs aligned 4.
Directory header: Characteristics 0, timestamp 0, versions 0, NumberOfNamedEntries 0 (u16 @+12), NumberOfIdEntries (u16 @+14); entries 8 bytes, target high bit set for subdirectories, clear for data entries.

`RT_GROUP_ICON` payload = GRPICONDIR: u16 0, u16 1, u16 count, then per icon 14 bytes: width(0=256), height, colors 0, reserved 0, planes 1, bitCount 32, bytesInRes, nID.

Images may be PNG (Vista+ supports PNG entries at all sizes); in the `.syso` PNG works for every size (verified with ExtractAssociatedIcon + LoadIconW). For a standalone `.ico` file, emit PNG only for 256px and 32-bit DIB (`BITMAPINFOHEADER` biHeight=2*h, bottom-up BGRA straight alpha, 1bpp AND mask) for smaller sizes so GDI+/System.Drawing can decode it.

Working reference implementation: `E:/Lite_cat/tools/genicon/main.go` (vector source via `golang.org/x/image/vector`, area-average downsampling, PNG + ICO + COFF syso in one run; `go run ./tools/genicon`).

MyGo Windows backend: `internal/windows/app.go` registerClasses does `LoadIconW(instance, 1)` for the window class (uses the embedded RT_GROUP_ICON id 1), and `Window.SetIcon(png)` also applies DPI-sized icons via WM_SETICON from a PNG. A custom hidden titlebar still needs the resource icon for taskbar/Alt-Tab/exe icon.

## 3. Verify

- PE optional header: subsystem 2 (GUI); data directory entry 2 (resource) RVA/size non-zero.
- Explorer/exe icon: `[System.Drawing.Icon]::ExtractAssociatedIcon("app.exe").ToBitmap().Save(...)` → expect the right size and artwork.
- Live window icon: launch, then `SendMessage(hwnd, 0x7F /*WM_GETICON*/, 1 /*ICON_BIG*/, 0)` (fallback `GetClassLongPtr(hwnd, -14)`), `Icon.FromHandle` → save PNG. Both non-zero with resource embedded; class icon is 0 without the `.syso`.
- Title-bar screenshots via `PrintWindow(hwnd, hdc, 2)` often capture only the client area, so use WM_GETICON rather than pixels for the window icon.

## Keeping it reproducible

Commit the generator (`//go:build ignore` or tools/ command, run `go run`), the `.ico`, and the generated `.syso`. The generator must write the ICO and the syso from the same in-memory images so they cannot drift.
