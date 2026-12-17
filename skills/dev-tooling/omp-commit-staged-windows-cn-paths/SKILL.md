---
name: omp-commit-staged-windows-cn-paths
description: "Use when committing changes by stage/phase in a repo with many untracked dirs (Windows, Chinese paths); via eval commit namespace only."
---

## When
User asks for 分阶段提交 / staged/grouped commits, or committing a mix of modified + untracked (often Chinese-named) directories — especially on Windows where `git status` shows octal-escaped paths.

## Rules
- Use the eval `commit` namespace only. NEVER `git add`/`git commit`/`git stash`/`git reset`/`git checkout --`.
- Scripts/heredocs I wrote via `bash` are NOT journaled → `draft()` preselects nothing and shows `[unrecorded]` / `Not yours: N paths`.

## Procedure
1. Survey: `git status --porcelain=v1`, `git log --oneline -5`, `find <dir> -type f`, and `git diff --stat`. Check `.gitignore` already excludes `.venv/`, `__pycache__/`.
2. Inspect suspicious pre-existing modifications (`git diff -- <path> | head -40`, `wc -c`) before committing them — e.g. a doc truncated to 1 byte. Commit them as their own `docs:` phase and flag to the user with a recovery command (`git show <old-sha>:<path>`), never silently.
3. Draft:
   ```python
   d = await commit.draft()
   await d.take("**")                # include unrecorded untracked dirs
   await d.only("<实验N-...>/**")    # split: only() deselects the rest
   await d.commit("feat: …", ["- bullet", "- bullet"], silent=True)
   ```
   `only()` alone selects nothing for unrecorded files → always `take()` first.
   After each commit the draft re-preselects the remainder; loop `take(g)` → `only(g)` → `commit` per phase.
4. `commit()` result dict keys: `sha`, `subject`, `paths` (that commit's paths, not remaining). Verify with fresh `git status --porcelain` (must be empty) + `git log --oneline -5`, not from the return value.
5. Chinese subjects in one line are fine; bodies as a list of `- ` bullets. Keep each phase one experiment/topic; doc-only changes get their own `docs:` commit.
