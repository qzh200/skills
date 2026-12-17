---
name: strip-comments-docs
description: 安全地从 Go + Python 仓库中剥离所有注释、docstring 与 Markdown 文档，保留功能指令，并用构建/测试与仅删除 diff 验证后提交。
---

# 剥离注释与文档

## 适用场景
- 需要把仓库中的 `#`/`//` 注释、Python docstring、Markdown 文档全部清除，同时不破坏构建、测试与运行时配置。
- 仓库为 Go + Python 混合，可能是多模块/多 worker 目录结构；重复执行应当幂等。

## 预检
```sh
git ls-files '*.md'
git ls-files '*.go' | xargs grep -c '//' | grep -v ':0$'
git ls-files '*.py' | xargs grep -c '#'  | grep -v ':0$'
```
grep 命中大多来自字符串字面量（URL 中的 `//`、含 `#` 的字符串等），需逐行判断，不能盲目正则替换。docstring 对 grep 不可见，依赖 AST 扫描。

## 删除与保留
删除：全部 `*.md`（`git rm` 后清理空目录）、Python 所有注释和 docstring、Go 所有 `//` 与 `/* */` 注释、`.env.example` 中的纯注释行（保留 `KEY=VALUE`）。

保留（功能必需，删除会破坏构建或契约）：
- shebang（`#!/usr/bin/env python3` 等）
- 指令注释：`# noqa:`、`# type:`、`# ruff:`、`# pylint:`、`# pragma:`、`# fmt:`、`# isort:`
- Go 指令：`//go:embed`、`//go:generate`、`//line`、`//nolint`、`//export`（缺 `//go:embed` 会导致 `embed` 导入未使用）
- 作为运行时契约或配置模板的文件：OpenAPI/YAML 规范、示例配置 JSON 等，它们属于代码契约而非文档
- CGO 相关的 `import "C"` 及其前置注释

先盘点仓库里实际存在的 Go 指令与特殊注释：
```sh
git ls-files '*.go' | xargs grep -n '//go:\|//nolint\|//line \|//export\|+build\|import "C"'
```

## Python 处理
1. Docstring：用 `ast` 遍历 `Module`/`ClassDef`/`FunctionDef`，若 `body[0]` 是字符串常量则删除其 `lineno..end_lineno`。判断条件只看 `body[0]` 类型，不要附加 `len(body) == 1`（否则会漏掉带其他成员的 docstring）。若该作用域只剩 docstring，需在原缩进插入 `pass`，否则语法错误。
2. 注释：用 `tokenize.generate_tokens` 处理，丢弃所有 `COMMENT` token（保留指令白名单），从 token 列截断到行尾。tokenize 能正确保留字符串内的 `#`。
3. 整理：删除冒号行后残留的空行，3 个以上连续空行压成 2 个，去掉文件开头空行，保留单一结尾换行。重复执行幂等。

**按文件保留换行符**：仓库可能混用 CRLF/LF。无条件写 `\n` 会把整个文件改写进 diff。逐文件检测：
```python
raw = open(path, encoding="utf-8", newline="").read()
nl = "\r\n" if "\r\n" in raw else "\n"
# 在 raw.replace("\r\n", "\n") 上变换，再写回时 new.replace("\n", nl)
```

## Go 处理
用 `go/parser` 配合 `parser.ParseComments|parser.SkipObjectResolution` 解析（不能用无注释模式，否则会丢失 `//go:embed`）。把各语法节点的 `Doc`/`Comment` 置空，只保留前缀匹配 `//go:`、`//line `、`//nolint`、`//export ` 的注释组，再 `format.Node` 输出并 `gofmt -w`。校验：`grep -n '^\s*//'` 只剩下保留的指令。

临时脚本放在仓库内可写的 scratch 目录并在提交前删除（Windows Git Bash 可能没有可用的 `/tmp`）。

## 验证
- `go build ./... && go vet ./... && go test ./...`
- Python：`python -m compileall -q <packages>` 和各测试目录的 `unittest discover`（按仓库实际解释器路径替换）。
- `git diff --stat` 应只有删除（除非为 docstring 补了 `pass`）。
- `git ls-files -z | xargs -0 grep -n "docs/\|README"` 应为空。

## 提交
脚本编辑不会被逐行记录，`commit.draft()` 会把所有改动文件列在 Review（无编辑记录）中，需要显式全部选中：
```python
d = await commit.draft()
await d.take("**")
await d.commit("chore: strip remaining docstrings and comments",
               ["Remove comments/docstrings; keep functional directives."])
```
提交后检查 `git show --name-status HEAD | grep '^D'`（确认 Markdown 删除进入提交）与 `git status`（干净）。

## 常见坑
- 正则删 `#`/`//` 误伤字符串与 URL；必须用 tokenize/parser。
- 判断 docstring 时加 `len(body) == 1` 导致大量类/函数内 docstring 漏删。
- 忽略换行符导致整文件重写，审查困难。
- 删除文档前，确认有价值的设计/测量记录已被迁移到仓库外或管理文档中，避免信息丢失。
