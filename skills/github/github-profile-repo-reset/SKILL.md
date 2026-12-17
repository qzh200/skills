---
name: github-profile-repo-reset
description: "Fully wipe and recreate a GitHub profile repo (E:/qzh200/qzh200): grant delete_repo via gh device flow, delete/recreate the repo, re-init the local git repo as an empty tree, and verify the empty state."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-14T13:23:30.682Z
  updated: 2026-12-14T13:23:30.682Z
  sessions:
    - 01a274aa-c7a0-7584-a94b-37fda501120a
  projects:
    - E:\qzh200
---

# GitHub profile repo full reset

Use when the user asks to start over and empty both the GitHub repo and the local clone (e.g. profile repo `qzh200/qzh200`). Destructive: confirm delete-vs-empty and backup choice first.

## 1. Check delete_repo scope

```bash
gh auth status
gh api user -i | grep -i '^x-oauth-scopes:'
```

Default `gh` scopes: `gist, read:org, repo, workflow` — no `delete_repo`, so `gh repo delete` returns HTTP 403 ("Must have admin rights"). The stored git HTTPS credential is usually the same token.

## 2. Grant delete_repo without blocking the turn

Run the refresh backgrounded with a log and no real browser launch:

```bash
(BROWSER=echo nohup gh auth refresh -h github.com -s delete_repo </dev/null >/tmp/gh-auth.log 2>&1 &)
sleep 5; cat /tmp/gh-auth.log
```

It prints a one-time code and `https://github.com/login/device`; code is copied to clipboard. Open the page for the user (`powershell.exe -NoProfile -Command "Start-Process 'https://github.com/login/device'"`) and ask them to authorize GitHub CLI. The job finishes with exit 0 after authorization; verify the scope now includes `delete_repo`.

Do NOT yield expecting the user to authorize if a browser relay is available and authorized; but the relay is typically not installed on this box, and CDP ports (9222/9223/9333/9444) are closed.

## 3. Delete, recreate, push empty

```bash
gh repo delete qzh200/qzh200 --yes
gh repo create qzh200/qzh200 --public
```

Local wipe and re-init (only if the user asked to clear local too):

```bash
cd /e/qzh200
rm -rf .git .github assets README.md github-contribution-grid-snake*.svg
git init -q -b main
git remote add origin https://github.com/qzh200/qzh200.git
git commit -q --allow-empty -m "chore: init empty profile repository"
git push -u origin main
```

An empty commit gives a pushable branch with no files.

## 4. Verify

```bash
gh api repos/qzh200/qzh200 --jq '[.default_branch,(.size|tostring)]|@tsv'   # main  0
gh api repos/qzh200/qzh200/contents                                         # []
gh api repos/qzh200/qzh200/commits/main --jq '.commit.tree.sha'             # 4b825dc642cb6eb9a060e54bf8d69288fbee4904
```

`git ls-remote origin` shows only `refs/heads/main`. A transient 404 on the git-trees endpoint right after push is propagation; use the contents endpoint.

## Pitfalls

- `git pull origin gitascii` while on `main` merges that branch into main; never use it for inspection — use `git show origin/gitascii:<path>`.
- Deleting the repo kills `gitascii`/`output` branches, so the GitAscii action will fail until re-onboarding (Studio or a hand-built `gitascii.json` + workflow).
- The `delete_repo` scope persists on the token; mention it, re-login to drop it.
