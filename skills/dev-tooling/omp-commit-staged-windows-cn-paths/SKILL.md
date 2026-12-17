---
name: omp-commit-staged-windows-cn-paths
description: 在混合工作树（大量未跟踪目录、Windows 中文路径、osh 下路径被转义）中按主题分阶段提交，仅通过 eval commit 命名空间选择性暂存与提交。
---

# 混合工作树分阶段提交

## 适用场景
- 用户要求“分阶段提交 / 按主题分组提交”，或工作树同时有已修改文件和大量未跟踪目录（含中文路径）。
- Windows 上 `git status` 把非 ASCII/特殊路径显示为八进制转义，逐个手输路径容易出错。
- 需要通过 eval `commit` 命名空间只提交本主题文件，避免夹带其他 agent 或用户正在进行的改动。

## 步骤
1. 盘点状态：`git status --porcelain=v1`、`git log --oneline -5`、`git diff --stat`，并检查 `.gitignore` 是否已排除构建产物（`.venv/`、`__pycache__/`、构建目录等）。
2. 审查可疑的既有改动（例如被截断成 1 字节的文档、意外删除）：用 `git diff -- <path> | head -40` 确认来源。不要静默吞并，必要时单独作为一个 `docs:`/`fix:` 阶段并告知用户恢复命令 `git show <old-sha>:<path>`。
3. 起草提交（Python eval 环境）：

```python
d = await commit.draft()
await d.take("**")                 # 先纳入未记录的新增目录
await d.only("<阶段主题>/**")      # 再收窄到本阶段，only() 会取消其余选择
await d.commit("feat: <主题>", ["- 变更要点", "- 验证方式"], silent=True)
```

   - 脚本/heredoc 创建的文件不会被逐行记录，`draft()` 默认不会选中它们，需先 `take()`；`only()` 单独调用时对未记录文件无效。
   - 每次 `commit()` 后 draft 会重新预选剩余文件，按阶段循环 `take(g) -> only(g) -> commit`。
4. 用独立命令验证结果，而非仅相信返回值：`git status --porcelain`（应为空或只剩有意保留的改动）与 `git log --oneline -5`。`commit()` 返回的 `paths` 仅是该次提交的路径，不代表剩余内容。
5. 提交信息遵循 Conventional Commits，中文标题一行即可；正文用 `- ` 列表说明动机与行为变化。一个阶段只覆盖一个主题；纯文档改动单独用 `docs:`。

## 关键检查
- 全程不使用 `git add` / `git commit` / `git stash` / `git reset` / `git checkout --`，统一走 eval `commit` 命名空间，避免影响其他并发改动。
- 提交前确认没有构建产物、临时脚本、日志或截图被纳入。
- 提交后 `git status` 与 `git log --stat` 核对每个阶段包含的文件集合正确。

## 常见坑
- 只调用 `only()` 而没先 `take()`：未跟踪的新目录不会被提交，表现为“提交为空”或漏文件。
- 直接依赖 `draft()` 的默认选择：未记录的新增文件可能全部显示为 `[unrecorded]` / `Not yours`。
- 路径含中文或空格时在 shell 中手动拼路径易错，用 glob 通配或工具选择。
- 把既有但与本主题无关的用户改动扫进同一提交：应单独成阶段并说明。
