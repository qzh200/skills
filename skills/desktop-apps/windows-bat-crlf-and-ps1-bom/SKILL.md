---
name: windows-bat-crlf-and-ps1-bom
description: 诊断并修复 Windows 发布脚本报错：LF-only .bat 破坏 cmd.exe 多行 if() 块、无 BOM 的 UTF-8 .ps1 在 PowerShell 5.1 解析失败，以及用命令 shim 在不动系统的情况下验证 sc/net/pnputil 流程。
---

# Windows 发布脚本报错：BAT 换行与 PS1 编码

适用症状：
- 安装/卸载服务的 bat 双击或以管理员运行时报 `'iver' 不是内部或外部命令`、`'inf" (' 不是内部或外部命令`、半截中文乱码被当成命令。
- `powershell -File package.ps1` 报 `UnexpectedToken`、`字符串缺少终止符`，而文件内容看起来正常。

## 根因

1. **BAT 必须 CRLF**。cmd.exe 按字节偏移读取批处理；LF-only 会让 `if %errorlevel% neq 0 (` 等多行块错位，执行到行中间片段。`.gitattributes` 中的 `* text=auto eol=lf` 会把模板 `.bat` 一并转成 LF，导致发布版复现。
2. **PowerShell 5.1 把无 BOM 的 `.ps1` 当 ANSI（中文系统 GBK）解码**。含中文的 UTF-8-no-BOM 脚本用 `powershell -File` 直接解析失败；`[Parser]::ParseFile` 同样如此（测试脚本应先用 `[IO.File]::ReadAllText($p, [Text.Encoding]::UTF8)` 再 `ParseInput` 才准确）。

## 修复

```gitattributes
* text=auto eol=lf
*.bat text eol=crlf
*.cmd text eol=crlf
```

- 改完属性后重新检出模板目录即可得到 CRLF 工作区；索引仍为 LF，`git status` 干净，`git ls-files --eol` 显示 `i/lf w/crlf`。
- 打包脚本兜底归一化（先删所有 CR 再加 CRLF；顺序反过来会产出空行）：
```powershell
Get-ChildItem $distDir -Filter '*.bat' -File | ForEach-Object {
    $text = [IO.File]::ReadAllText($_.FullName)
    $text = $text.Replace("`r", "").Replace("`n", "`r`n")
    [IO.File]::WriteAllText($_.FullName, $text, (New-Object System.Text.UTF8Encoding($false)))
}
```
- 含中文的 `.ps1` 加 UTF-8 BOM（如 `printf '\xef\xbb\xbf' | cat - x.ps1 > t && mv t x.ps1`），换行保持 LF 即可。
- 不要在 MSYS/Git Bash 里用 `perl -pi -e 's/\r?\n/\r\n/'` 转 BAT：该 perl 带 `:crlf` 层会产出 `\r\r\n`。用 PowerShell 写字节最稳。

## 安全验证（不碰系统）

用 Go 编译一个 shim，并作为 `net.exe/sc.exe/pnputil.exe/powershell.exe` 复制到解压目录；cmd 优先查当前目录，会命中 shim，把 `sc`/`net` 调用只记录到日志。

```go
name := strings.TrimSuffix(filepath.Base(os.Args[0]), ".exe") // cmd 传入 argv[0] 时可能不含 ".exe"
// 写 shim.log；net session → exit 0；sc query → 可配置 exit 1060 以覆盖 create 分支
```

注意：
- MSYS 下通过 `cmd.exe` 传参时引号易被转义破坏；写一个 CRLF 包装 bat `call "%~dp0<中文名>.bat"` 来调用。包装 bat 用 GBK(936) 或 UTF-8 + `chcp 65001` 编码，否则中文文件名会被按 936 解码成 `?` 导致找不到文件。
- 环境变量在 MSYS→cmd→Go shim 链路里可能读不到；用 shim 同目录的标记文件（如 `query_missing.flag`）控制分支，不要依赖 env。
- 批处理里 `%errorlevel%` 必须紧跟被 shim 的命令行；中间插 `echo` 会把它清成 0。
- 只断言出口行为：安装应发出 `pnputil /add-driver ... /install`、`sc create <svc> binPath= "..." start= auto DisplayName= "..."`（已存在则 `sc config`）、`net start <svc>`；卸载发出 `net stop` + `sc delete`。

## 交付检查

- `powershell -File package.ps1` 全流程成功；模板 bat 与产物 bat 逐字节一致（`cmp`）。
- 打包后用 `unzip -p pkg.zip InstallService.bat | od -An -c -N 24` 回读确认为 `\r\n`；`Expand-Archive` 解压后中文文件名完好。
- 旧的 LF 发布包可作为反例回归：同一脚本转 CRLF 后立即正常。
