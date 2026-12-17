---
name: github-profile-repo-reset
description: 清空并重建 GitHub Profile 仓库（授权 delete_repo 设备流、删除/重建远程仓库、本地重置为空提交树并验证空状态）
---

# GitHub Profile 仓库彻底重置

## 适用场景
- 用户明确要求把 Profile 仓库 `<user>/<user>`（或指定仓库）完全清空并重建，包括远程与本地。
- 属破坏性操作：先确认是"删除重建"还是"清空内容"，是否需要备份。

## 1. 检查 delete_repo 权限
```bash
gh auth status
gh api user -i | grep -i '^x-oauth-scopes:'
```
默认 `gh` token 通常只有 `gist, read:org, repo, workflow`，删除仓库会返回 HTTP 403 "Must have admin rights to Repository"。存储的 git HTTPS 凭据往往是同一个 token。

## 2. 通过设备流授权 delete_repo
```bash
BROWSER=echo nohup gh auth refresh -h github.com -s delete_repo </dev/null >/tmp/gh-auth.log 2>&1 &
sleep 5; cat /tmp/gh-auth.log
```
命令会打印一次性代码与 `https://github.com/login/device`（代码通常也会复制到剪贴板，约 15 分钟内有效）。打开该 URL 让用户在页面上授权 **GitHub CLI**，然后重新检查 scope 是否包含 `delete_repo`。授权后后台任务退出，可用进程工具查看状态。

> 若无浏览器中继可用，不要无故假设无头浏览器或已有 session 能完成授权；以 `gh auth refresh` 输出与 scope 核验为准。

## 3. 删除、重建、推送空提交
```bash
gh repo delete <owner>/<repo> --yes
gh repo create <owner>/<repo> --public   # 或 --private，按用户要求
```
仅当用户也要求清空本地时：
```bash
rm -rf .git .github assets README.md <其他受跟踪文件>
git init -q -b main
git remote add origin https://github.com/<owner>/<repo>.git
git commit -q --allow-empty -m "chore: init empty profile repository"
git push -u origin main
```
一个空提交即可得到可推送分支且不含任何文件。

## 4. 验证
```bash
gh api repos/<owner>/<repo> --jq '[.default_branch,(.size|tostring)]|@tsv'   # 如 main 与 0
gh api repos/<owner>/<repo>/contents                                         # []
gh api repos/<owner>/<repo>/commits/main --jq '.commit.tree.sha'             # 空树 SHA
```
`git ls-remote origin` 应只显示 `refs/heads/main`。刚推送后某些 endpoint 短暂 404 属传播延迟，优先用 contents 接口确认。

## 常见坑
- 删除仓库会丢失设置、分支、工作流、release、issues，以及依赖特定分支的第三方配置（如自动卡片服务）；相关 action 会失败直到重新接入。
- 不要用 `git pull origin <其他分支>` 来"查看"分支内容，在 `main` 上会误合并；改用 `git show origin/<branch>:<path>`。
- `delete_repo` scope 会保留在 token 上；提醒用户如需收回可重新登录授权去掉该 scope。
- 备份：未要求备份时，删除前应确认；本地 `.git` 可能是最后一份历史。
