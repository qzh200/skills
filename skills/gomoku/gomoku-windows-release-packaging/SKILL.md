---
name: gomoku-windows-release-packaging
description: "Build and verify the Gomoku/MyGo Windows release bundle: Go launcher + PyInstaller-frozen Python workers (CPU torch), neutral artifact names, weight trimming, PowerShell BOM pitfalls, hidden worker consoles, and publishing the zip to GitHub Releases"
---

Build `dist/Gomoku/` + `dist/Gomoku-win64.zip` for the Gomoku/MyGo repo (`E:/Gomoku`, Go 1.27, Python 3.12, no module proxy).

## Artifact names — neutral, no implementation language

| File | Role |
| --- | --- |
| `Gomoku.exe` | launcher (double-click entry) |
| `GomokuApp.exe` | main program: HTTP API + native UI |
| `runtime/GomokuWorkers.exe` + `runtime/_internal/` | frozen engine runtime (onedir) |
| `models/az/run_last.pt` | trimmed policy/value weights |
| `configs/engines.json` | registry, tokens empty |
| `classical_worker/.env`, `llm_worker/.env`, `az_worker/.env` | per-engine params |
| `logs/{classical,llm,az}.log` | engine output, created at runtime |
| zip | `Gomoku-win64.zip` |

The user rejected `MyGo` (contains "Go"), `mygo.exe`, and `workers/` as language giveaways. `runtime/_internal/` still ships `python312.dll` and torch DLLs — unfixable at the file-name level; say so instead of pretending it is hidden.

**Never name the launcher `MyGo.exe` while the main binary is `mygo.exe`:** NTFS is case-insensitive, so the launcher overwrote the main program and then spawned itself as "the app" — a fork bomb (~428 processes, freezing the desktop). The launcher now guards with `sameFile(os.Executable(), app)` and a fatal MessageBox.

## Build (one shot)

```powershell
powershell -ExecutionPolicy Bypass -File packaging/build.ps1
```

Steps: `go build ./cmd/app` → `go build ./packaging/launcher` → PyInstaller onedir → `export_model.py` + `pack.ps1`.

Packaging venv is `.venv-pack` (gitignored) with **CPU** torch:

```powershell
D:/python/python.exe -m venv .venv-pack
.venv-pack/Scripts/python.exe -m pip install pyinstaller numpy
.venv-pack/Scripts/python.exe -m pip install torch --index-url https://download.pytorch.org/whl/cpu
```

GPU torch in the dev `.venv` is 4.2 GB → a 2.8 GB onefile exe that unpacks on every launch. CPU torch yields ~461 MB onedir / ~166 MB zip; a 2 s per-move budget is fine for the 64×6 net.

PyInstaller needs `--collect-submodules` for the four packages (the entry dispatches dynamically via `--worker`) and `--exclude-module az_worker.train/selfplay/dataset/benchmark, classical_worker.benchmark, matplotlib, pandas, IPython, tensorboard`.

## Launcher behaviour

- Waits for `configs/engines.runtime.json` written **after** its own `startTime` (a stale file would hand out dead tokens), then starts the three engines.
- Hidden consoles: `--console` build of the runtime is required (windowed mode makes `sys.stdout` `None` and `print` fails), so hide with `SysProcAttr{CreationFlags: 0x08000000}` (`CREATE_NO_WINDOW`) in `startWorker`.
- Output prefixing: `prefixed(name)`; if `stdoutUsable()` is false (double-click, no console) write to `logs/<name>.log`. Detect by handle validity only — `GetConsoleMode` fails for redirected files, which silently discarded logs.
- Killing the main program cascades: `parent.Wait()` → `terminate(cmd)` for each engine → `flushAll()`.

## PowerShell pitfalls (cost hours)

- Windows PowerShell 5.1 parses `.ps1` as ANSI: write scripts as **UTF-8 with BOM** or Chinese comments break the parser (`意外的标记`).
- `Set-Content -Encoding UTF8` writes a BOM → Go's `json.Unmarshal` fails with `invalid character '\ufeff'`. Use `[System.IO.File]::WriteAllText(path, text, (New-Object System.Text.UTF8Encoding $false))`.
- Never leave a backtick line-continuation followed by a blank line; avoid continuations entirely in generated scripts.
- `New-Item -ItemType Directory` on `$out/$dir` where `$dir` has no trailing separator fails with `DirectoryNotFoundException`; `Join-Path` first.
- `rm -rf dist/<dir>` can fail while a shell's cwd sits in it; `Remove-Item -LiteralPath -Recurse -Force` in PowerShell clears it.

## Config shipped

`configs/engines.json` with `"token": ""` and `"local_client_token": ""` for all three engines — `auth.NewRegistry` calls `RandomToken()` for empty values, so no placeholder string leaks into runtime config. `AZ_MODEL_PATH=models/az/run_last.pt` (template says `current.pt`, which is not shipped). `export_model.py` drops the `extra` replay tensor and full training config, keeping `state` + net shape + `step/games` meta.

## Verify (do all four)

```powershell
Start-Process 'E:\Gomoku\dist\Gomoku\Gomoku.exe' -WorkingDirectory 'E:\Gomoku\dist\Gomoku'
# after ~22 s
Get-Process | ? { $_.Path -like 'E:\Gomoku\dist\Gomoku\*' } | Select Id,ProcessName,MainWindowTitle
curl -s http://127.0.0.1:8080/api/v1/engines
```

- processes: 1 `Gomoku`, 1 `GomokuApp` (only window titled 五子棋), 3 `GomokuWorkers` with empty `MainWindowTitle`;
- all three engines `available=true` with `last_active_at`, and `logs/az.log` has `开始轮询`;
- create an AI-vs-AI game (header `X-Local-Client-Token`, body `{"mode":"ai_vs_ai","players":{...}}`), then `GET /games/{id}/moves`: ~29 moves in 10 s proves both AZ (CPU) and classical are playing;
- `Stop-Process GomokuApp` → within ~6 s `<dist>` process count is 0.

## Publish

```bash
git push origin master                      # repo-local proxy already set: http://127.0.0.1:10808
gh release create v1.0.0 dist/Gomoku-win64.zip \
  --title "v1.0.0 · Windows 发行包" --notes-file build/release-notes.md
```

Upload of 174 MB takes ~3 min. Confirm with `gh release view v1.0.0 --json isDraft,assets` (must be `isDraft: false`, asset present).
