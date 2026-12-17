---
name: gh-private-repo-push
description: "Push a local git repo to a new private GitHub repo with gh CLI, working around blocked direct github.com:443 via a local SOCKS/HTTP proxy"
---

# Push a local repo to a new private GitHub repo via gh CLI

Use when the user says "提交到私人仓库" / "push to a private repo" and the working dir has a git repo without a remote.

## Steps

1. Inspect state: `git status --short`, `git remote -v`, `git branch --show-current`, `gh auth status`, `gh repo list <owner> --limit 50`.
2. Check the target repo exists: `gh repo view <owner>/<name>`. If 404, create it:
   `gh repo create <owner>/<name> --private --source=. --remote=origin --description "..."`
   (this also adds the `origin` remote even if the push that follows fails)
3. Commit first — do not push uncommitted work. Use the eval `commit` namespace (never `git add`/`git commit`), and use `d.take("**")` when the changes were made outside this session's journal (they show as "Not yours" / "no edit record" and must be explicitly selected). Confirm "Not yours: 0 path(s)" before committing.
4. Verify before pushing: run the project's narrow tests (python `python -m unittest discover -s <pkg>/tests -t .`, go `go test ./tests/contracts/...`).
5. Push: `git push -u origin <branch>`.

## Network workaround (important)

`api.github.com` often works while `github.com:443` (the git HTTPS endpoint) times out. Symptom:

```
fatal: unable to access 'https://github.com/<owner>/<repo>.git/': Failed to connect to github.com:443 after 21054 ms
```

Fix by pointing git at the user's local proxy (ask for the port if unknown; user supplied 10808):

```bash
git config http.proxy http://127.0.0.1:10808
git config https.proxy http://127.0.0.1:10808
git push -u origin master
```

Verify with `curl -sS -o /dev/null -w "%{http_code}" https://github.com/ --max-time 30` (exit code 23 on write is a harmless curl artifact when `-o /dev/null` and the body is large — check the printed status code instead).

Note: `git config http.proxy` is repo-local (`.git/config`) and travels with the clone; mention it and offer `git config --unset http.proxy` if unwanted.

## Verify

- `gh repo view <owner>/<name> --json isPrivate,defaultBranchRef,url`
- `git ls-remote origin refs/heads/<branch>` must equal `git rev-parse HEAD`
- `git status --short` empty

## Notes

- Keep the repo private by default when the user says "私人仓库"; never use `--public`.
- If the git protocol keeps failing but `api.github.com` works, fall back to the Git Data API (blobs → tree → commit → ref) to publish the tree.
