---
name: github-repo-full-reset
description: 彻底清空并重建任意 GitHub 仓库（含历史）：通过设备流获取 delete_repo 权限、gh 删除重建、本地 .git 重置、空提交首次推送
---

# GitHub 仓库彻底重置（含历史）

## 适用场景
- 用户明确要求把某个仓库完全清空并从头开始，包括提交历史与所有分支。

## 1. 检查 token scope
```bash
gh auth status
gh api user -i | grep -i '^x-oauth-scopes:'
```
`gh repo delete` 需要 `delete_repo`。默认 token 常只有 `gist, read:org, repo, workflow`，删除时返回：

```
HTTP 403: Must have admin rights to Repository.
```

若用户选择的是删除仓库，不要用"强推空分支"替代；应完成权限授权或明确告知。

## 2. 设备流授权 delete_repo
```bash
BROWSER=echo nohup gh auth refresh -h github.com -s delete_repo </dev/null >/tmp/gh-auth.log 2>&1 &
sleep 3; cat /tmp/gh-auth.log
```
`gh` 会输出一次性代码与 `https://github.com/login/device`（代码约 15 分钟有效）。打开 URL 让用户输入代码并授权 GitHub CLI，然后重新检查 scope。后台任务会等待授权完成，可查其状态确认。

## 3. 删除并重建
```bash
gh repo delete <owner>/<repo> --yes
gh repo create <owner>/<repo> --public   # 按用户要求选 public/private
```
Profile 仓库必须保持名为 `<username>`。

## 4. 重置本地历史
```bash
rm -rf .git <受跟踪文件/目录>
git init -q -b main
git remote add origin https://github.com/<owner>/<repo>.git
git commit -q --allow-empty -m "chore: init empty repository"
git push -u origin main
```
空提交使重建后的仓库可推送且零跟踪文件。

## 关键检查
```bash
gh repo view <owner>/<repo> --json isEmpty,defaultBranchRef
git status --short
git ls-files | wc -l
```
预期 `isEmpty=true`、默认分支存在、工作区干净、跟踪文件数为 0。

## 常见坑
- 不可撤销：仓库设置、分支、workflows、releases、issues 全部消失。
- 依赖特定分支/配置的第三方集成（例如 Profile 卡片服务）会在删除后失效，需用户重新接入。
- 未要求备份时，本地 `.git` 可能是唯一历史副本，删除前确认。
- 无头浏览器通常是未登录 profile，不能假定可自动完成设备流授权；以 `gh` scope 核验为准。
