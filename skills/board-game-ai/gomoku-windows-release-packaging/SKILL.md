---
name: gomoku-windows-release-packaging
description: 打包并验证 Windows 发行包：Go 启动器 + PyInstaller 冻结的 Python worker（CPU 版 torch）、中性产物命名、权重裁剪、PowerShell 编码陷阱、隐藏 worker 控制台与发布校验。
---

# Windows 发行包：Go 启动器 + 冻结 Python worker

适用场景：为 Go 主程序 + 多个 Python worker 的桌面应用制作 Windows 发行 zip（`dist/<App>/` + zip），隐藏运行时细节并验证端到端可运行。

## 产物命名（不暴露实现语言）

- 启动器 `<App>.exe`、主程序 `<App>App.exe`、冻结运行时 `runtime/<App>Workers.exe` + `runtime/_internal/`、裁剪后的模型权重、`configs/engines.json`（token 留空）、各 worker 的 `.env`、运行时创建的 `logs/*.log`、发布 zip。
- 避免把语言名放进用户可见文件名（用户会反感）；但 `_internal/` 里仍会有解释器 DLL 等文件，做不到完全隐藏，说明即可。

## 关键安全约束：启动器不能与主程序同名/仅大小写不同

Windows 文件系统不区分大小写，若启动器与主程序同名，构建会覆盖主程序，启动器随后把自己当作主程序反复启动，造成进程风暴。启动器必须校验自身可执行文件与主程序不是同一文件，否则报错退出。

## 构建流程

1. 用独立打包 venv（不污染开发环境），安装 PyInstaller 与 **CPU 版** torch（GPU 版体积巨大且每次启动解包）。
2. `go build` 主程序与启动器；PyInstaller 以 **onedir** 模式冻结 worker 入口，入口按 `--worker <name>` 动态分发，因此需要 `--collect-submodules` 收集各 worker 包；排除训练/基准/绘图/笔记本等运行时不用的模块。
3. 导出裁剪模型（去掉回放缓冲等训练专用字段，只留状态与网络形状、少量元数据）。
4. 生成默认 `configs/engines.json`：token 留空，由程序启动时随机生成，不要放入示例中的非空占位 token。
5. 写脚本生成 `dist/<App>/` 与 zip。

## 启动器行为

- 等运行时配置（含新生成的 token）在本次启动之后写出后再拉起 worker（旧文件会带来已失效 token）。
- 隐藏控制台：运行时需用控制台子系统构建（窗口子系统下 `sys.stdout` 为 `None` 导致 `print` 崩溃），再用 Windows 创建标志 `CREATE_NO_WINDOW` 隐藏子进程窗口。
- 输出重定向：给子进程输出加名称前缀；判断标准输出是否可用只看句柄有效性（控制台 API 对重定向文件也会失败，会误丢日志），不可用时写 `logs/<name>.log`。
- 主程序退出时级联终止全部 worker 并刷新日志。

## PowerShell 常见坑

- Windows PowerShell 5.1 按 ANSI 读 `.ps1`：含中文注释的脚本需存为 **UTF-8 with BOM**。
- `Set-Content -Encoding UTF8` 会写 BOM，Go 的 JSON 解析遇到 `\ufeff` 失败；用 .NET `WriteAllText` 配无 BOM 的 `UTF8Encoding`。
- 行连接反引号后不能接空行；生成的脚本里尽量不用续行。
- `New-Item -ItemType Directory` 目标路径需先 `Join-Path`；删除目录被当前工作目录占用时用 PowerShell `Remove-Item -LiteralPath -Recurse -Force`。

## 验证（端到端四项）

1. 启动 `<App>.exe`，等初始化完成后检查进程：启动器、主程序（唯一窗口标题）、每个 worker（无窗口标题）数量正确。
2. 调 API 列引擎：全部 `available=true` 且有活动时间；worker 日志有开始轮询记录。
3. 创建 AI 对 AI 对局并查走子记录：短时间产生多手，证明各引擎（含 CPU 推理）实际在下。
4. 结束主程序，数秒内所有子进程退出。

## 发布

- 提交并按项目约定推送后，用 `gh release create <tag> <zip> --title ... --notes-file ...` 创建发行版。
- 上传完成后用 `gh release view <tag> --json isDraft,assets` 确认非草稿且附件存在。
