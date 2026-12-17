---
name: litecat-schematic-editor
description: "Work on E:/Lite_cat (LiteCat Minecraft schematic editor): architecture after full-project code-size reduction, offline build/test commands, runtime version/mod asset pipeline, entity support, compressed UI/render/formats code, compact tests, commit flow, GitHub publishing/README conventions"
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-15T07:35:09.226Z
  updated: 2026-12-16T13:33:59.315Z
  sessions:
    - 01a27878-de5a-74c5-b918-7bd7c2b31e7b
    - 01a278bb-d682-73cb-a01f-4e10cd87f99f
    - 01a2796b-5ac5-741c-8668-84bb52bbfe64
    - 01a27969-c8e6-71df-8fee-4ce77afac22e
    - 01a2796e-ffe3-7593-b11e-64e56873a86a
    - 01a279a7-4089-716e-88d1-4ebb91531380
    - 01a279de-80f6-725d-a8c0-06c87d16c0d1
    - 01a27c54-2588-761f-b975-043e65d38982
    - 01a27c5b-00b5-7708-8d20-ba539c3cbd74
    - 01a27cb7-d323-75ae-ae8e-e53448b434c6
    - 01a27d4b-282e-76fa-b54f-11ed2917f747
    - 01a27e47-6db1-71f1-9dee-f19ff2ca53d5
    - 01a27efc-391a-759e-83d6-cdb1350116c6
  projects:
    - E:\Lite_cat
---

LiteCat repo guide for E:/Lite_cat (module litecat, Go 1.27.3, Lobe MyGo + MyGo). Follow AGENTS.md: one-way layers, clean cutover (no dead/shim code), logical Conventional Commits via eval `commit.draft()` only.

## Commands (offline-safe)
```bash
cd E:/Lite_cat
gofmt -w internal cmd
GOPROXY=off GOFLAGS=-mod=mod go vet ./...
GOPROXY=off GOFLAGS=-mod=mod go test ./...
GOPROXY=off GOFLAGS=-mod=mod go build -ldflags "-H windowsgui" -o bin/litecat.exe ./cmd/litecat
timeout 5s ./bin/litecat.exe samples/cottage.litematic   # exit 124 = window alive
```
Repo may be edited concurrently: re-read before editing. `bin/` ignored; preserve user's `bin/mods`/`bin/versions`. `tools/`, `internal/sample`, `internal/analysis` were removed during code-size reduction; README commands updated. Tests were consolidated to compact suites: `internal/formats/formats_test.go`, `internal/editor/editor_test.go`, `internal/screen/screen_test.go` (other packages have no test files now).

## Current size after full-project reduction
- ~10.9k raw Go lines (~31.6% smaller than 15,914 baseline); production ~10.7k.
- Compression style used successfully: table-driven/packed composite literals, shared geometry/UI helpers, deduplicated codecs/validators, removed unused packages/tools, minimal smoke tests. Avoid abusing gofmt (it expands lines/blocks over ~100 chars); do NOT rely on minified long one-line functions.
- Gofmt-safe collapse only works for short control-flow-free funcs/closures; tool abandoned.
- Subagents (`task`) can compress disjoint packages in parallel, but they leave uncommitted edits and transient build failures; verify integrated build/tests after.

## Layering
- `internal/model`: `Document`/`Region`/`BlockState`/`BlockEntity` (signs only) + `Entity` (canonical namespaced `ID`, region-local `Pos [3]float64`, `Rotation [2]float32`, `RotationSet bool`, canonical unnamed-root NBT `Data []byte`). `CanonicalEntityID`, `Region.BlockEntities map[Vec3]*BlockEntity`, `Region.Entities []*Entity`, `Document.EntityCount`, `Flatten` shifts entity Pos. `ParseState`, `Format*`, `AllFormats`, `SortedKeys`, `AirState`.
- `internal/nbt`: pure NBT encode/decode/compression (raw/gzip/zlib), depth/collection limits, `DecodeAny`, `EncodeAny`, `Sniff`, `parseContentRange` lives in gamedata.
- `internal/formats`: litematic/schem/schematic/nbt codecs; entity codecs unified via `decodeEntities`/`entityPayload`/legacy helpers; signs; warnings/issues; legacy ID/meta tables. `TestFormatsSmoke` covers round-trip/entities/errors.
- `internal/editor`: `App` tools, selection, fill, replace, undo/redo (`Batch{Changes, EntityChanges}`, `slices.Insert/Delete`), entity add/update/delete, stores. `TestEditorCore`.
- `internal/modres`: runtime mods scan + `LoadOfficialDir(versionDir)`; official store global via `SetVanillaStore`/`VanillaStore`/`VanillaGeneration`; blockstate/model resolver (`ResolveBlock`, builtin templates, multipart, rotations, UVs, `DefaultProps`), lang lookups (`BlockName*`, `EntityName*`), entity catalog (`EntityIDs`, `EntityTexture`, `EntityIcon`, texture cache/aliases). `Store` no longer holds unused fields; `builtinTemplate` table-driven.
- `internal/gamedata`: downloads MC client assets (blockstates/models/textures block+entity/lang) into `<root>/<version>/assets/minecraft`; manifest mirror→official fallback + cache; client jar parallel Range chunks 1MB with probe, redirect reuse, adaptive limiter (start 8/max 16, observe/raise/noteRetry), single-stream fallback; `keepAsset`; `Install`, `VersionDir`, `IsInstalled`, `Current/SetCurrent`. `ValidVersionID`, `parseContentRange`; tests trimmed to helper smoke.
- `internal/mcnames`: Chinese block/entity names from runtime lang then built-in compressed tables, warnings about English-only runtime lang.
- `internal/render`: `blocks.go` buildBlockModel (runtime store → specialModel → fallbackModel), `entity.go` ModelPart-style special block models (chest/bed/banner/skull/shulker/signs/dragon/conduit/pot/end portal), `textures.go` textures/tint/fallback/icon, `shapes.go` box shapes, `scene.go` BuildScene culling/AO/layers/entities, `raster.go` CPU z-buffer+blend, `camera.go` projection/spectator, `pick.go` DDA pick, `quads.go` sign quads, `faces.go` wire cube, `color.go` state colors.
- `internal/screen`: Lobe MyGo UI; `view.go`, `viewport.go`, `version.go`, `state.go`, `theme.go`, `blockedit.go`, `entity.go`, `palette.go`, `scene_draw.go`, `spectator.go`, `tools.go`. `Host` interface methods only: OpenFileDialog, SaveFileDialog, Confirm, ToggleTheme (+ optional PointerLockHost). Palette unifies block/entity cache (`paletteItem`), tabs 方块库/实体库; entity card+modal; version popover; block/entity editing; entity placement tool.

## Key behaviors / tests
- Entities: parsed in all 4 formats and preserved; editable ID/world pos/yaw/pitch with undo/redo; custom NBT preserved; official catalog from lang `entity.minecraft.*` + `textures/entity`; mods supplement `entity.<ns>.<id>` + textures; viewport shows markers/wire box (no official Java entity geometry JSON exists; verified 26.4 client jar has only textures/lang + compiled model classes).
- `internal/testdata/mc/assets/minecraft`: non-embedded fixture (blockstates/models/textures incl entity textures, lang/zh_cn.json with 4 entity names) used by tests and prior screenshot generation.
- Test helpers: screen tests define fakeHost/newTestState/smallCubeDoc; render tests TestMain loads testdata store and restore nil; formats/editor smoke tests self-contained. Avoid leaving `modres.VanillaStore` set between tests.

## Git / GitHub publishing
- Public repo: https://github.com/qzh200/LiteCat (owner qzh200, branch `master`, remote `origin`). License: GPL-3.0 (`LICENSE` fetched from `gh api licenses/gpl-3.0 --jq .body`; GitHub detects `GPL-3.0`). Latest release: `v0.0.1` at https://github.com/qzh200/LiteCat/releases/tag/v0.0.1 with asset `LiteCat-v0.0.1-windows-amd64.zip` (contains `litecat.exe`, `README.md`, `LICENSE`). Topics (14): minecraft, golang, go, litematica, litematic, schematic, schem, schematic-editor, nbt, 3d-editor, desktop-app, windows, lobe-mygo, mygo. Description in Chinese with keywords/formats/features; keep topics synced.
- Direct `git push` often fails on this box with schannel/TLS handshake errors even through repo-local proxy `http://127.0.0.1:7890` (env `http_proxy`/`proxy_port`); retries may work. `gh api` (api.github.com) still works. If git protocol keeps failing, publish via GitHub Git Data API:
  1. Read parent tree via `gh api repos/qzh200/LiteCat/commits/master --jq .commit.tree.sha`.
  2. Create blobs from the **git-normalized** content (`git cat-file blob HEAD:README.md | base64 -w0 | jq -Rs '{content: ., encoding: "base64"}' | gh api .../git/blobs --input -`); worktree README is CRLF under `core.autocrlf=true`, which produces the wrong blob/tree. Pipe payloads (`--input -`); gh on Windows cannot open Git-Bash `/tmp` paths.
  3. Create tree with `base_tree` and exact local tree SHA should result; verify against `git rev-parse HEAD^{tree}`.
  4. Create commit with exact `author`/`committer` name/email/date and message; note API stores message with **no trailing newline** while local `git log %B` adds one; local `git hash-object` testing found GitHub preserves the supplied `+0800` timezone. Match the returned SHA or accept and sync.
  5. `PATCH repos/qzh200/LiteCat/git/refs/heads/master` with new SHA (force=false), then create the same local commit object (`git hash-object -t commit -w --stdin` with exact raw content) and `git update-ref refs/heads/master <sha>` so local HEAD == remote; `git reset --hard HEAD` and verify clean status. Note the fetch/push protocol is unavailable; don't leave local/remote diverged.
- Releases: `gh release create vX.Y.Z dist/<zip> --target master --title "LiteCat vX.Y.Z" --notes-file dist/RELEASE_NOTES.md --latest` works even when git TLS fails. Create local tag `git tag -f vX.Y.Z <sha>`. Verify `gh release view --json tagName,isDraft,isPrerelease,assets,targetCommitish` and `gh api repos/.../releases/latest`; `isLatest` is not a valid `gh release view --json` field.
- Packaging: `zip` CLI absent; use Windows `tar -a -c -f LiteCat-vX.Y.Z-windows-amd64.zip <dir>` then `tar -tf` to verify. `dist/` is ignored; smoke test `timeout 5s ./bin/litecat.exe samples/cottage.litematic` → exit 124.
- README showcase convention: centered icon (`internal/assets/icon.png`), shields.io badges (Go/platform/UI/MC/formats/license/release/stars/last-commit), hero `docs/images/ui-light.png`, TOC with plain Chinese headings (reliable anchors), feature tables, 2x2 screenshot table (ui-select/ui-dark-export/ui-empty/ui-light), download + build quick start, controls table, env config table, Mermaid architecture reflecting actual imports, known limits, license section (GPL-3.0), disclaimer (no bundled MC assets). Verify `gh repo view --json visibility,repositoryTopics,licenseInfo` and remote master via API == local HEAD.
- Use eval `commit.draft()`/`d.commit`; `d.only("README.md")` etc. Binary docs/images and `LICENSE` created outside edit tool may need `d.take`. `.gitignore` ignores `/versions/`, `example/`, `mods/`, `bin/`, `dist/`.
