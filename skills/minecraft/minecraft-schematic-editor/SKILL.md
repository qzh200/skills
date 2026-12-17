---
name: minecraft-schematic-editor
description: 维护 Go 编写的 Minecraft 投影/原理图编辑器工程：分层架构、离线构建测试、格式编解码、实体支持、压缩风格与发布流程
---

# 原理图编辑器工程工作流（Go 桌面应用）

## 适用场景
在 Go 实现的 Minecraft 原理图编辑器中做功能开发、压缩重构、构建测试或发布。核心约束：单向分层、无死代码/兼容垫片、按主题提交。

## 常用命令（离线安全）
```bash
gofmt -w internal cmd
GOPROXY=off GOFLAGS=-mod=mod go vet ./...
GOPROXY=off GOFLAGS=-mod=mod go test ./...
GOPROXY=off GOFLAGS=-mod=mod go build -ldflags "-H windowsgui" -o bin/<app>.exe ./cmd/<app>
timeout 5s ./bin/<app>.exe samples/<sample>.litematic   # 退出码 124 = 窗口存活
```
- 忽略构建产物目录，保留用户放置的运行期资源（`bin/mods`、`bin/versions` 等）。
- 可能被并发编辑：改文件前重读。临时脚手架结束即删。

## 典型分层
- `model`：`Document`/`Region`/`BlockState`/`BlockEntity`/`Entity`（规范命名空间 ID、区域内坐标、旋转、保留原始 NBT 字节）；`Flatten` 偏移实体坐标；方块状态解析与格式化。
- `nbt`：纯 NBT 编解码与压缩（raw/gzip/zlib），深度与集合上限，`DecodeAny`/`EncodeAny`/`Sniff`。
- `formats`：litematic/schem/schematic/nbt 编解码；实体编解码统一辅助函数；告警/问题收集；旧版 ID/meta 表。冒烟测试覆盖往返、实体与错误。
- `editor`：工具、选区、填充、替换、撤销/重做（批处理变更含实体变更）、实体增删改、存储。
- `modres`：运行时模组扫描与官方资源目录加载、blockstate/模型解析（builtin 模板、multipart、旋转、UV）、语言名查找、实体目录与纹理缓存。官方 store 通过原子指针注入，nil 回退内嵌资源。
- `gamedata`：下载指定 MC 版本的 blockstates/models/textures/lang 到 `<root>/<version>/assets/minecraft`；镜像与官方源回退、清单缓存、大文件分块下载与限流；校验版本 ID 与路径穿越；仅 1.13+ 有 blockstates。
- `mcnames`：优先运行时 `zh_cn`/`zh_tw` 名称，回退内嵌压缩表；提示纯英文 lang 的情况。
- `render`：模型构建（运行时 store → 特例模型 → 回退）、实体/特例方块模型、纹理与着色、场景剔除/AO/层级、CPU 光栅化、相机/拾取。
- `screen`：桌面 UI；`Host` 接口只暴露文件对话框、确认、主题切换等；调色板统一方块/实体项。

## 工程约定
- 分层单向依赖：UI 不反向被下层依赖；IO/存储/主题通过接口注入，禁止包级可变全局状态。
- 压缩代码时用表驱动/打包复合字面量、共享几何与 UI 辅助、去重编解码与校验；不要依赖超长单行函数（gofmt 会展开），不要滥用压缩工具。可以把互不相交的包并行压缩，但合并后必须统一构建测试。
- 测试用夹具资源放在 `internal/testdata/...`，测试辅助函数保持局部；测试间不要泄漏全局 store（`defer` 复位）。
- 临时全局状态（如注入的 store）测试后必须还原，避免污染其他包测试。

## 实体支持要点
- 所有格式解析并保留实体；可编辑 ID/世界坐标/朝向/俯仰并纳入撤销重做；自定义 NBT 原样保留。
- 官方实体目录来自语言文件 `entity.minecraft.*` + `textures/entity`；模组补充 `entity.<ns>.<id>` 与纹理。
- 无官方 Java 实体几何 JSON（客户端 jar 只有纹理/语言与编译后的模型类），视口用标记/线框显示。

## Git / 发布约定
- 提交按逻辑主题分阶段，Conventional Commits，仅暂存本主题文件。
- 打包：Windows 用 `tar -a -c -f <name>-<ver>-windows-amd64.zip <dir>`（若无 zip CLI）并用 `tar -tf` 验证；发布资产包含可执行文件、README、LICENSE。
- 若 git 直连推送因 TLS 失败而 GitHub API 可用，可用 Git Data API 建 blob/tree/commit 更新远端 ref，并在本地创建相同 commit 对象 `git update-ref` 保持同步；注意行尾（`core.autocrlf`）与 message 尾换行差异，验证远端 tree SHA 与本地 `HEAD^{tree}` 一致。
- 仓库 README：图标、徽章、截图（浅/深色）、目录、功能表、构建与下载、键位表、架构 Mermaid（与实际 import 一致）、已知限制、许可证与素材免责声明。

## 常见坑
- 离线环境用 `GOPROXY=off GOFLAGS=-mod=mod`。
- 从客户端 jar 复制内嵌资源时只取需要的 JSON/PNG，避免重复打包；模型 `parent` 引用与纹理命名空间需在拷贝后自洽。
- 资源路径校验防穿越，下载失败自动切换另一源。
