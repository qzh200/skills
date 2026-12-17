---
name: gh-private-repo-push
description: 用 gh CLI 把本地 git 仓库推送为新建的 GitHub 私有/公开仓库，并处理 github.com:443 直连失败时的代理绕行
---

# 用 gh CLI 创建并推送 GitHub 仓库

## 适用场景
- 用户要求把当前目录的 git 仓库"提交到私人仓库 / 推到 GitHub"。
- 本地已有仓库但无 remote，或需要新建私有/公开远程仓库后推送。

## 步骤

1. 检查现状：
   ```bash
   git status --short
   git remote -v
   git branch --show-current
   gh auth status
   gh repo list <owner> --limit 50
   ```
2. 确认目标仓库是否存在：`gh repo view <owner>/<name>`；若为 404 则创建：
   ```bash
   gh repo create <owner>/<name> --private --source=. --remote=origin --description "..."
   ```
   `--source=.` 会添加 `origin` 远程，即使后续推送失败也已生效。
   仅当用户明确要求公开时才使用 `--public`。
3. 先提交再推送，不推未提交工作。使用会话的 `commit` 命名空间而非裸 `git add/commit`；对会话外产生的改动需显式选取并确认没有遗漏路径。
4. 推送前跑项目的最小相关检查（如 `python -m unittest ...`、`go test ./...` 指定包）。
5. 推送：`git push -u origin <branch>`。

## 网络绕行

常见现象：`api.github.com` 正常，但 `github.com:443`（git HTTPS）超时：

```
fatal: unable to access 'https://github.com/<owner>/<repo>.git/': Failed to connect to github.com:443 after 21054 ms
```

- 让 git 走用户本地的 SOCKS/HTTP 代理。端口以用户环境为准（示例 `http://127.0.0.1:<port>`，向用户确认）：
  ```bash
  git config http.proxy http://127.0.0.1:<port>
  git config https.proxy http://127.0.0.1:<port>
  git push -u origin <branch>
  ```
- 可用 `curl -sS -o /dev/null -w "%{http_code}" https://github.com/ --max-time 30` 验证连通性；搭配 `-o /dev/null` 时退出码 23 可能是 curl 写空设备的小瑕疵，以打印的状态码为准。
- `git config http.proxy` 是仓库本地配置（写入 `.git/config`），会随仓库克隆传播；告知用户，必要时 `git config --unset http.proxy`。
- 若 git 协议始终失败但 `api.github.com` 可用，可退回 GitHub Git Data API（blobs → tree → commit → ref）发布文件树。

## 关键检查
- `gh repo view <owner>/<name> --json isPrivate,defaultBranchRef,url`
- `git ls-remote origin refs/heads/<branch>` 与 `git rev-parse HEAD` 一致
- `git status --short` 为空

## 常见坑
- 用户说"私人仓库"时保持 `--private`，绝不用 `--public`。
- 不要用 `git add -A` 扫入无关文件或构建产物；按主题选择性提交。
- 远程仓库初始化后可能已有提交（如 LICENSE/README），首次推送被拒时应先 fetch/rebase 而不是强推。
