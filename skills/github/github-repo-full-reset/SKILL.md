---
name: github-repo-full-reset
description: "Completely wipe and recreate a GitHub repo (history included): delete_repo scope via device flow, gh repo delete/create, local .git reset, empty first push."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-14T13:22:02.910Z
  updated: 2026-12-14T13:22:02.910Z
  sessions:
    - 01a274aa-c7a0-7584-a94b-37fda501120a
  projects:
    - E:\qzh200
---

# GitHub repo full reset

Use when the user explicitly asks to clear a repo completely and start over, including history.

## 1. Check token scope

```bash
gh api user -i | grep -i '^x-oauth-scopes:'
```

`gh repo delete` needs `delete_repo`. Default `gh` token (`gho_`) usually has only `gist, read:org, repo, workflow`; deletion then returns:

```
HTTP 403: Must have admin rights to Repository.
```

Do not substitute a force-push empty branch when the user chose repo deletion — ask/complete the scope grant.

## 2. Grant delete_repo (device flow)

```bash
BROWSER=echo nohup gh auth refresh -h github.com -s delete_repo </dev/null >/tmp/gh-auth.log 2>&1 &
sleep 3; cat /tmp/gh-auth.log
```

gh prints a one-time code (also copied to the clipboard) and `https://github.com/login/device`. The code is valid ~15 min. Open the URL with `powershell.exe -NoProfile -Command "Start-Process 'https://github.com/login/device'"`, have the user paste the code and authorize **GitHub CLI**, then re-check scopes. The background job keeps waiting; `proc://gh-auth` shows whether it is still running.

## 3. Delete and recreate

```bash
gh repo delete <owner>/<repo> --yes
gh repo create <owner>/<repo> --public
```

A profile README repo must stay named exactly `<username>`.

## 4. Reset local history

```bash
rm -rf .git <tracked files/dirs>
git init -q -b main
git remote add origin https://github.com/<owner>/<repo>.git
git commit -q --allow-empty -m "chore: init empty profile repository"
git push -u origin main
```

An empty commit is what makes the wiped repo pushable and leaves zero tracked files.

## Pitfalls

- No undo: repo settings, branches, workflows, releases and issues disappear.
- GitAscii profiles live on the `gitascii` branch (`gitascii.json`, `profiles/`). Deleting the repo deletes that config; the hourly action then fails with `Branch 'gitascii' not found` until the user re-onboards at gitascii.com. The README banner URLs 404 meanwhile.
- Without a backup, local `.git` objects are the only remaining copy; confirm before wiping when the user did not request a backup.
- `browser` relay may be unavailable (`No omp browser relay found`), and headless Edge uses a logged-out profile — verify gh scopes, don't assume a browser session can authorize.

## Verify

```bash
gh repo view <owner>/<repo> --json isEmpty,defaultBranchRef
git status --short
git ls-files | wc -l
```
