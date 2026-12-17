---
name: strip-comments-docs
description: "Strip all comments, docstrings and markdown docs from the MyGo repo (Go + Python) safely, keeping functional directives, then verify with go build/test and python unittest and commit"
---

# Stripping all comments and docs from the MyGo repo

The repo is Go + Python (`aiworker/`, `az_worker/`, `classical_worker/`,
`llm_worker/`, `mock_worker/`, `internal/`, `ui/`, `tests/contracts/`).
Goal: remove every `#`/`//` comment, every Python docstring and every
markdown doc, without breaking the build.

Check first what is actually left — a later run may already be nearly clean:

```sh
git ls-files '*.md'                       # docs usually already gone
git ls-files '*.go' | xargs grep -c '//' | grep -v ':0$'
git ls-files '*.py' | xargs grep -c '#'  | grep -v ':0$'
```

Grep hits on `#`/`//` are mostly string literals (`"http://..."`,
`"#a comment"`, `mygo.Hex("#171512")`) — inspect the lines, do not script
blindly. Docstrings need the AST scan below; they are invisible to grep.

## What to delete vs. keep

Delete:
- all `*.md` (README.md, need.md, `docs/**`) — `git rm` them and `rmdir` the
  empty dirs
- all `#` comments and all docstrings in `*.py`
- all `//` and `/* */` comments in `*.go`
- all `#` comment lines in `*.env.example` (keep the `KEY=VALUE` lines)

Keep (functional, deleting them breaks something):
- shebangs (`#!/usr/bin/env python3` in `mock_worker/mock_worker.py`)
- lint directives: `# noqa:`, `# type:`, `# ruff:`, `# pylint:`, `# pragma:`
- `//go:embed` (assets/assets.go; without it `import _ "embed"` becomes an
  unused import and the build fails — a free check that the directive survived)
- `api/openapi.yaml` — the live API contract asserted by
  `tests/contracts/openapi_test.go`, not documentation
- `configs/engines.example.json` — runtime config template

## Python: docstrings (ast), comments (tokenize), then tidy

Docstrings — walk the AST; for every `Module`/`ClassDef`/`FunctionDef`
whose `body[0]` is a string constant, delete lines `lineno..end_lineno`.
If that scope had *only* the docstring, insert `pass` at the docstring's
indent, otherwise the block becomes a syntax error. Detect with `body[0]`
being a string constant — do **not** additionally require `len(body) == 1`,
or you skip every docstring in a class/function that has other members.

Comments — `tokenize.generate_tokens`; drop every `COMMENT` token except
`#\s*(noqa|type:|ruff:|pylint:|pragma:|fmt:|isort:)`; truncate from the
token column to end of line. Tokenize, not regex, so `#` in strings survives.

Tidy — drop a blank line directly after a line ending in `:` (left by a
removed class/function docstring), collapse 3+ blank lines to 2, strip
leading blanks, one trailing newline.

Re-running is idempotent: the docstring is gone, the AST no longer sees it.

**Line endings are per file.** `core.autocrlf=true` here and the index
stores mixed endings: `cmd/app/main.go`, `az_worker/{arena,config,engine,
features,mcts,network,selfplay,train,warmstart,__main__}.py`,
`az_worker/tests/test_az_worker.py`, `llm_worker/{board,engine}.py`,
`llm_worker/tests/test_llm_worker.py` are CRLF in HEAD; the rest are LF.
A script that writes `\n` unconditionally replaces the whole file in the
diff (hundreds of lines) instead of just the comments. Detect per file:

```python
raw = open(path, encoding="utf-8", newline="").read()
nl = "\r\n" if "\r\n" in raw else "\n"
... transform on raw.replace("\r\n", "\n") ...
open(path, "w", encoding="utf-8", newline="").write(new.replace("\n", nl))
```

## Go: parse with comments, keep only directives, print, gofmt

Parsing *without* `parser.ParseComments` drops `//go:embed` too, so filter
instead: parse with `ParseComments|SkipObjectResolution`, nil every
`Doc`/`Comment` field (`File`, `FuncDecl`, `GenDecl`, `TypeSpec`,
`ValueSpec`, `Field`, `ImportSpec`), keep only comment groups whose
comments start with `//go:`, `//line `, `//nolint`, `//export `, then
`format.Node` into a buffer and `gofmt -w`. Verify `grep -n '^\s*//'`
leaves just `assets/assets.go:5://go:embed icon.png`.

Check first for lost-functionality comments:
`git ls-files '*.go' | xargs grep -n '//go:\|//nolint\|//line \|//export\|+build\|import "C"'`
— this repo has only the one `//go:embed`.

Run the throwaway programs from a scratch dir (`tmpstrip/`) inside the repo
(no `/tmp` on this Windows box) and `rm -rf` it before committing.

## Verify (all must pass before reporting)

```sh
go build ./... && go vet ./... && go test ./...
.venv/Scripts/python.exe -m compileall -q aiworker az_worker classical_worker llm_worker mock_worker tests
.venv/Scripts/python.exe -m unittest discover -s az_worker/tests -t .
.venv/Scripts/python.exe -m unittest discover -s classical_worker/tests -t .
.venv/Scripts/python.exe -m unittest discover -s llm_worker/tests -t .
```

Diff must be **deletions only** (`git diff --stat`: `N deletions(-)`, no
insertions) unless a `pass` was needed. `git ls-files -z | xargs -0 grep -n
"docs/\|README\|need\.md"` must be empty.

## Commit

Script edits are not journalled per line, so `commit.draft()` lists every
touched file under **Review** ("no edit record") and markdown deletions as
"staged by others". Select them all, or the commit silently contains only
part of the change:

```python
d = await commit.draft()
await d.take("**")
await d.commit("chore: strip remaining docstrings and comments",
               ["Remove comments in Go files, docstrings and comments in Python files.",
                "Keep //go:embed and # noqa directives."])
```

Check with `git show --name-status HEAD | grep '^D'` (markdown deletions must
be listed) and `git status` (must be clean).

## Afterwards

`tests/contracts/openapi_test.go` and the Go contract tests read the spec and
the workers, so they stay green on their own. The design/measurement record
lives only in the managed skill `gomoku-az-engine` once `docs/` is gone —
keep it current.
