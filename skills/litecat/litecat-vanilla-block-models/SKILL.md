---
name: litecat-vanilla-block-models
description: "LiteCat embedded + runtime Minecraft version blockstate/model/texture pipeline: gamedata downloads, modres LoadOfficialDir, render/mcnames integration and verification."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-16T00:51:54.805Z
  updated: 2026-12-16T05:55:36.319Z
  sessions:
    - 01a27a1e-0451-77e4-9a94-fc8436c7c8e2
    - 01a27d4b-282e-76fa-b54f-11ed2917f747
  projects:
    - E:\Lite_cat
---

# LiteCat vanilla block models (mcmodels + modres.LoadModelFS)

Use together with `litecat-schematic-editor` when changing or extending vanilla block geometry/texture resolution in `E:/Lite_cat`.

## Embedded data

- Copy ONLY `assets/minecraft/blockstates/*.json` and `assets/minecraft/models/block/*.json` from the game version jar (e.g. `D:\software\hmcl\.minecraft\versions\机械动力空岛3.1.0b\*.jar`) into `internal/assets/mcmodels/` (`blockstates/`, `models/block/`, ~1005 + 2016 files, ~1.5 MB).
- Embed with `//go:embed mcmodels` as `assets.MCModels` in `internal/assets/mcmodels.go`. Texts stay in `internal/assets/mctex/block/*.png` (`assets.MCTextures`); do NOT duplicate PNGs into mcmodels.
- All block model `parent` refs stay inside `block/`; texture refs are `minecraft:block/...`. Embedded 26.1.2 texture set lacks `chain`/`grass` used by the older modpack jar: alias `block/chain -> iron_chain`, `block/grass -> short_grass`.
- Some newer blocks referenced by example schematics (`leaf_litter`, `waxed_copper_bulb`) have no blockstate/model in that jar; they must keep falling through to old shape/texture fallbacks. Entity/builtin models (chest, signs, bed, banner, head, shulker, water, lava, conduit) contain only particle textures and no elements: return false from `ResolveBlock` when `s.vanilla && !hasElements && template == "" && hasModel`.

## Runtime Minecraft version folders (internal/gamedata + modres)

- `gamedata.Manager` (`internal/gamedata/gamedata.go`) fetches `version_manifest_v2.json`, version JSON and `client.jar` from BMCLAPI mirror base `https://bmclapi2.bangbang93.com` (endpoints `/version/<id>/json`, `/version/<id>/client`) or official Mojang (manifest `piston-meta.mojang.com`, client URL from version JSON `downloads.client.url`).
- `Install(ctx, id, source, progress)` extracts only `assets/minecraft/{blockstates,models}/**.json`, `textures/{block,entity}/**.png`, `lang/{zh_cn,en_us}.json` into `versions/<id>/assets/minecraft/...`; temp dir then rename; rejects missing blockstates (1.13+ only) and path traversal. Manifest cache files live in `versions/manifest-<source>.json`; current version in `versions/current.txt`. Default dir `LITECAT_VERSIONS` or cwd/`versions`.
- On mirror failure UI retries the other source automatically. From this box BMCLAPI download is very slow (~50KB/s); official is ~1MB/s.
- `modres.LoadOfficialDir(dir)` builds a `vanilla=true` Store by walking `dir/assets/minecraft` (`textures` keys `minecraft:block/x`, `minecraft:entity/...`; `states`/`models` keys `minecraft:...`; langs). It requires blockstates and returns error otherwise.
- `modres.SetVanillaStore(store)` / `VanillaStore()` / `VanillaGeneration()` hold the active runtime store (atomic pointer). `nil` => embedded fallback. `UseVersionManager`/`selectVersion` reset or swap it.
- `Store.BlockIDs()`, `Store.DefaultProps(ns, block)` build the palette: variants pick the lowest `defaultVariantScore` (prefers north/bottom/straight/y/false); multipart takes first `when` props. Palette merges vanilla + mods by full block ID, excludes air; `mcnames.BlockNameByID` only overrides hardcoded Chinese with runtime `zh_cn`/`zh_tw` names (`BlockNameLocale`), because many client jars ship English-only lang.

## modres loader/model rules

- `modres.LoadModelFS(fsys, root, ns) *Store` builds a model-only store (`vanilla=true`) without textures/lang. In render, create it once with `sync.OnceValue` (`internal/render/vanilla.go`).
- Embedded model files must be checked BEFORE `builtinTemplate(ref)`; only fall back to builtin templates when the model file is absent (otherwise `block/cube_all`, `block/rail_flat`, `block/fence_post`, ... short-circuit and lose elements).
- `ResolveBlock` must accept `ns == "minecraft"` (no namespace rejection; callers choose the store).
- Vanilla semantics gated by `s.vanilla` so mod behavior/tests stay stable:
  - implicit default face UV from element bounds when model face omits `uv`; mod quads without uv keep `HasUV=false` (mod test expects one shared texture).
  - `defaultFaceUV`: down `[x0,16-z1,x1,16-z0]`, up `[x0,z0,x1,z1]`, north `[16-x1,16-y1,16-x0,16-y0]`, south/west/east analogous.
  - element rotation `rescale`: scale the two axes perpendicular to the rotation axis by `1/cos(angle)` around origin before rotating.
- Multipart: collect ALL matching `apply` defs. If any resolved part has quads, merge all parts into one `Template:"quads"` model (convert cube parts to 6 quads); if all parts are cube templates return first (mod `lamp` test contract). `matchWhen` object string values must accept `a|b` alternatives (redstone wire needs this).
- Full-cube optimization: single element from `[0,0,0]` to `[16,16,16]`, no rotation/rescale, 6 faces, plain full UV (or omitted) → `Template:"cube"` with `Faces` + `FaceTint` (tintindex per face, -1 none), so renderer uses box path with face culling and AO. Grass block has 2 elements → stays quads (base + overlay).
- `Quad` carries `Face` (0:+X,1:-X,2:+Y,3:-Y,4:+Z,5:-Z, -1 cross), `TintIndex` (-1 none), `Closed` (element defines all 6 faces). Mod contract keeps `TwoSided:true`; vanilla render uses `TwoSided && !Closed` to backface-cull closed boxes.
- `BlockModel.FaceTint [6]int` must be initialized to -1 (`noFaceTints()`), and rotate together with faces when blockstate `x`/`y` rotation applies (`rotateFaceTints`).

## Render integration (internal/render)

- Runtime store first: `vanillaStore()` returns `modres.VanillaStore()` if non-nil else `embeddedVanillaStore` (`sync.OnceValue` around `LoadModelFS(assets.MCModels, "mcmodels", "minecraft")`). `buildBlockModel` tries active store, then embedded store when active was non-nil, then specials/fallback.
- `officialImage(name)` / `officialRaw(name)` / `entityImage(path)` read active runtime store textures first (`minecraft:block/x`, `minecraft:entity/...`) and fall back to embedded `assets.MCTextures`.
- Cache keys MUST include `assetPrefix()` = `modres.Generation() + ":" + modres.VanillaGeneration() + "|"`: `loadOfficial` key, `officialRaw`/rawCache, `entityImage`/sampleEntityRect, `iconCache`, `textureCache`, `stateCache`, `quadTexture` vq/mq keys, water flow. Missing a prefix leaves stale textures after version switch (e.g. old stone overrides).
- `buildBlockModel` order for `minecraft`: `specialFirstVanilla` (only `lever`, `repeater`, `comparator`, `ladder` to keep tested icon internals) → `vanillaBlockModel` → `specialBlockModel` → generic shape/TexturesForState.
- `vanillaBlockModel`: resolve via `vanillaModels().ResolveBlock`; quads path resolves each `q.Tex` through the embedded `mctex` store (`officialRaw`/`loadOfficialTexture`) with UV crop (`cropResample`) + `rotateTexCW`, computing shade via `modQuadShade` (0.96 for open/two-sided sheets); cube path builds `[]Box{{0,0,0,1,1,1}}` with 6 face textures and `fullOpaque: opaqueFullCube(st, base, boxes)`.
- Texture key must include texture name + tintkind + alpha + UV rect + UV rotation (`vanillaQuadKey`). Tint follows `tintindex` (grass family→tintGrass, leaves/vines→`leafTint`, redstone_wire→tintRedstone, leaf_litter→dry, water_cauldron→water) while alpha/other rules come from `officialCandidates`. `chain`/`grass` alias mapping lives in `vanillaTextureName`.
- Don't wire cube textures into old `officialCandidates`/`TextureForFace`; palette/icons get official textures through `buildBlockModel`/`TextureForIcon`.

## Verification

- `go vet ./...`, `go test ./...`, rebuild `bin/litecat.exe`.
- Audit script over `example/` palettes: resolve every `minecraft:*` state via `LoadModelFS`, check all quad/cube texture refs exist in `assets.MCTextures`; expected unresolved bases are only entity/builtin/missing-jar blocks (~chest/sign/bed/water/lava/bubble_column/leaf_litter/waxed_copper_bulb).
- Runtime version test: temp version dir -> `modres.LoadOfficialDir` -> `SetVanillaStore` -> `TextureForIcon`/`buildBlockModel` override; then `SetVanillaStore(nil)` must return embedded texture (catches missing cache prefix). Real official 1.20.1 jar -> 1005 blocks; ~31s.
- Contact-sheet visual check via `render.BuildScene` + `render.Render` (grass side overlay, leaf tints, stairs/slabs/fences/walls/panes, doors/trapdoors, piston/hopper/observer, redstone/rails, crops/cross plants). Clean `.scratch*`/`out_*.png`, regenerate `docs/images` with `tools/genscreenshots`.
