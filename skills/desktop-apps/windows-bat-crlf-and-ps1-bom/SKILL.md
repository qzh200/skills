---
name: windows-bat-crlf-and-ps1-bom
description: "Diagnose and fix Windows release scripts that error on install/uninstall: LF-only .bat breaking cmd.exe multi-line if() blocks, and UTF-8-without-BOM .ps1 failing under Windows PowerShell 5.1; includes a safe command-shim harness to verify sc/net/pnputil flows without touching the system."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-11T06:04:55.485Z
  updated: 2026-12-11T06:09:06.361Z
  sessions:
    - 01a263ac-e599-7536-8aa4-7b4e72e0e208
  projects:
    - E:\Viper
---

# Windows 发布脚本报错：BAT 换行与 PS1 编码

适用症状：
- 发行包里「安装/卸载服务」bat 双击或管理员运行时报 `'iver' 不是内部或外部命令`、`'inf" (' 不是内部或外部命令`、半截中文乱码被当命令执行。
- `powershell -File package.ps1` 报 `UnexpectedToken`、`字符串缺少终止符`，而文件看起来完全正常。

## 根因

1. **BAT 必须是 CRLF**。cmd.exe 按字节偏移读批处理；LF-only 会让 `if %errorlevel% neq 0 (` 多行块错位，执行到行中间片段。`.gitattributes` 里 `* text=auto eol=lf` 会把 `dist_template/*.bat` 一起规整成 LF，于是发布版复现。
2. **PS 5.1 把无 BOM 的 .ps1 当 ANSI（中文系统 GBK）解码**。含中文的 UTF-8-no-BOM 脚本 `powershell -File x.ps1` 直接解析失败；`[Parser]::ParseFile` 也一样（测试脚本本身要用 `[IO.File]::ReadAllText($p, [Text.Encoding]::UTF8)` 再 `ParseInput` 才准）。

## 修复

```gitattributes
* text=auto eol=lf
*.bat text eol=crlf
*.cmd text eol=crlf
```
- 改完属性后 `git checkout -- dist_template` 即得到 CRLF 工作区；索引仍是 LF，`git status` 干净，`git ls-files --eol` 显示 `i/lf w/crlf`。
- 打包脚本兜底归一化（LF/CRLF/CRCRLF 输入都安全；先删 CR 再加 CRLF，反过来会产出空行）：
```powershell
Get-ChildItem $distDir -Filter '*.bat' -File | ForEach-Object {
    $text = [IO.File]::ReadAllText($_.FullName)
    $text = $text.Replace("`r", "").Replace("`n", "`r`n")
    [IO.File]::WriteAllText($_.FullName, $text, (New-Object System.Text.UTF8Encoding($false)))
}
```
- 含中文的 .ps1 加 UTF-8 BOM（`printf '\xef\xbb\xbf' | cat - x.ps1 > t && mv t x.ps1`），保留 LF 无所谓。
- 不要在 MSYS/Git Bash 里用 `perl -pi -e 's/\r?\n/\r\n/'` 转 BAT：该 perl 带 :crlf 层，会产出 `\r\r\n`。用 PowerShell 写字节最稳。

## 安全验证（不碰系统）

用 Go 造一个 shim，导出为 `net.exe/sc.exe/pnputil.exe/powershell.exe` 放进解压目录；cmd 先查当前目录，会命中它，脚本的 `sc`/`net` 全部只记日志。

```go
name := strings.TrimSuffix(filepath.Base(os.Args[0]), ".exe") // 关键：cmd 传给 argv[0] 的是 "sc"，不是 "sc.exe" 时必须先截断
// 写 shim.log；net session → exit 0；sc query → 可配置 exit 1060 以覆盖 create 分支
```

坑：
- `cmd.exe` 用 shell 直接调用时，参数引号在 MSYS 下会被转义坏；写一个 CRLF 包装 bat `call "%~dp0<中文名>.bat"`，包装 bat 用 **GBK(936)** 或 UTF-8+`chcp 65001` 编码，否则中文文件名被按 936 解码成 `?` 而找不到文件。
- 环境变量在 MSYS→cmd→Go shim 链路里可能读不到；用 shim 同目录的标记文件（如 `query_missing.flag`）控制分支，别用 env。
- 批处理里 `%errorlevel%` 紧跟在被 shim 的命令行之后才有效；中间插 `echo` 会把它清成 0。
- 只验证出口：安装应发出 `pnputil /add-driver ... /install`、`sc create AASSvc binPath= "..." start= auto DisplayName= "..."`（已存在则 `sc config`）、`net start AASSvc`；卸载发出两条 `net stop` + 两条 `sc delete`。
- 打包后用 `unzip -p pkg.zip InstallService.bat | od -An -c -N 24` 回读确认为 `\r\n`；`Expand-Archive` 解压后中文文件名应完好。

## 交付检查

- `powershell -File package.ps1` 全流程成功；`cmp dist_template/x.bat dist/Viper/x.bat` 逐字节一致。
- 旧发布包（LF）本身可作为反例回归：同一脚本转 CRLF 后立刻正常。
