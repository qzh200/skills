---
name: minecraft-modpack-feature-audit
description: "Read-only audit of an installed Minecraft modpack (Forge/NeoForge/Fabric): identify whether a feature or mod exists and explain exact in-game usage from jar metadata, lang files, config JSON (including keybinds), world serverconfig, and bytecode, without touching the save or mods."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-06T04:06:32.980Z
  updated: 2026-12-12T10:55:12.972Z
  sessions:
    - 01a24924-1f2c-7794-a272-95161a57340d
    - 01a263ee-d2a4-7762-904d-89d70779ed1d
    - 01a269bf-56c4-757c-bd00-95c22de554bd
  projects:
    - D:\software\hmcl\.minecraft\versions\PoopSky 2026
    - D:\software\hmcl\.minecraft\versions\XPlus PerioTable based on Minecraft 26.1.2 (Fabric)
    - D:\software\hmcl\.minecraft\versions\机械动力空岛3.1.0b
---

# Minecraft modpack feature audit (read-only)

Use when the user asks whether a modpack has a feature (chest carrying, fake players, schematics), how a specific mod item/command works, or which mod provides an ability, while the game may be running.

## Rules
- Never write in the instance folder while the game runs. Extract jars under a temp dir OUTSIDE `mods/` (`T=$(mktemp -d)`; on Git Bash `/tmp` may not exist, use `$T`), or use `unzip -p` pipes; delete any accidental extraction.
- Treat file scan results as evidence; do not launch the game just to check.
- Distinguish a real mod from compat-only files: other mods may ship `data/<modid>/...` tags/classes for a mod that is NOT installed.

## Locate
- Instance: e.g. `D:/software/hmcl/.minecraft/versions/<pack>/`
- Files: `mods/*.jar` (count with `ls | wc -l`), `config/`, `kubejs/`, `datapacks/`, `logs/latest.log`, `excluded.json`, `modpack.cfg`.
- Before answering "is there a mod for X", list `mods/` once and grep the filename; then confirm with `fabric.mod.json` / `META-INF/neoforge.mods.toml` inside the jar.
- Non-obvious jar names are the risk: dump every id+name in one pass instead of trusting filenames.
  `for f in *.jar; do n=$(unzip -p "$f" fabric.mod.json 2>/dev/null | tr -d '\357\273\277' | jq -r '"\(.id)|\(.name)"'); echo "$f => $n"; done`

## Is mod X installed?
```bash
cd "…/mods"
ls -1 | grep -iE 'carry|chest|storage'
for f in *.jar; do unzip -l "$f" 2>/dev/null | grep -qiE 'pkgname' && echo "$f"; done
rm -rf _tmp && mkdir _tmp && unzip -oq target.jar -d _tmp && grep -rl 'item_id' _tmp | head
javap -p -c _tmp/path/Class.class | grep -A20 'methodName'
rm -rf _tmp
```
Bulk-scan all jars for an output recipe without extracting:
```python
import zipfile,glob,re
for f in glob.glob('*.jar'):
    z=zipfile.ZipFile(f)
    for n in z.namelist():
        if re.search(r'(recipe|recipes).*\.json$',n,re.I):
            t=z.read(n).decode('utf-8','ignore')
            if 'target_id' in t: print(f,n,t[:500])
```

## Feature-name false positives (check before saying "有")
- **连锁挖矿 (= vein miner)**: real mods are `veinmining`, `chain-mining`, `fastmine`, `areaminer`. Scan class names, not config text:
  `for f in *.jar; do unzip -l "$f" | grep -oiE 'veinmine[r]?|chainmine[r]?|areamine[r]?|massmine[r]?' | sed "s|^|$f: |"; done`
  - `grep -i chain config/` hits are usually Create (`maxChainConveyorLength`, `chain_conveyor`), not mining.
  - Tweakeroo `fastLeftClick` (`Generic.fastLeftClickCount`, e.g. 10) is **auto fast-clicking one block**, not vein mining.
  - Litematica/TweakerMore placement tweaks only affect placing.
  - Leftover `config/worldedit/` with no worldedit jar in `mods/` is a dead folder; do not promise `//` commands.
- Other aliases: 假人 = Carpet `/player` / GCA `/bot`; 连点 = fastLeftClick; 一键合成 = itemscroller/mass crafting; 范围放置 = placementRestriction.

## Fabric: metadata, deps, and nested jars
- Identity + required deps: `unzip -p mod.jar fabric.mod.json | jq '{id,name,version,depends,description}'` — jq on a file that is not strict JSON fails (BOM/parse error), pipe `tr -d '\357\273\277'` first.
- Multi-version "wrapper" jars (e.g. gugle-carpet-addition) put real code in `META-INF/jars/<name>-mc<ver>-….jar`; pick the inner jar matching the instance MC version, extract it to a temp dir, then `javap -cp inner …`.
- Command name = literal passed to `Commands.literal` / `ModCommands.root(dispatcher, "…")`; read `GcaExtension.registerCommands` bytecode to list registered roots.
- Rule defaults are the values put into `CarpetSettings` / `GcaSetting` static fields in `<clinit>`: `javap -p -c -cp inner <pkg>.GcaSetting | sed -n '1,140p'` shows `iconst_0/1` (boolean) or `ldc "ops"` (command permission strings). Carpet `commandPlayer` default `"ops"` means level 2+ and is usable in a cheats-enabled singleplayer world (host = level 4).
- Check the world actually permits it: `saves/<world>/level.dat` — pattern `allowCommands` followed by tag byte + value (`\x01\x01` = true); ops in `ops.json`; per-world rule/config overrides live in `saves/<world>/serverconfig/<modid>/`.

## Explain an item/feature (order of evidence)
1. `assets/<modid>/lang/zh_cn.json` — item names, tooltips, task descriptions, config strings.
2. `assets/*/patchouli_books/**/zh_cn/entries/...` — official in-game guide text; most accurate usage.
3. `data/<modid>/recipe/*.json` — how to obtain, altar vs crafting table, counts.
4. `config/<modid>-common.toml` — options that change behavior in THIS pack.
5. **`config/<modid>.json` for client mods: read the `Hotkeys` section, do not quote upstream defaults.** Example: Litematica here has `openGuiMainMenu = J` and `M` used only as a combo prefix (`M,L`, `M,S`), tool item `minecraft:stick` under `Generic.toolItem`. Report "本实例配置值", since the user's keybinds may differ from defaults.
6. Bytecode for exact click path: `javap -p -c Class.class` (look for `isShiftKeyDown`, `useOn`, `interactLivingEntity`, `InteractionResult`); check field order with `javap -p` before interpreting constructor args.
7. `logs/latest.log` — confirm loaded version and mixin warnings.

## Fabric Carpet family (fake players, 假人)
- `/player <name> spawn|kill|move|attack|use|look|jump|sneak|drop|hotbar|slot|mount|dismount|shadow|stop` — literals in `carpet/commands/PlayerCommand.class`. `use`/`attack` take `once|continuous|interval <ticks>`; spawn options `in <dim> at <x y z> [facing …] in <gamemode>`.
- Fake players are real `ServerPlayer`s: `/give <name> …` works, `kill` drops the inventory, `unload` does not.
- GCA (`gugle-carpet-addition`, mod id `gca`) adds `/bot`: `list`, menu on bare `/bot`, `add <player> [desc]`, `load|unload|remove <player>`, `group create|list|bot add|load|unload`, `action add|remove|startup|clear`.
- Persistence: Carpet fake players vanish when you leave the world unless `fakePlayerResident=true` (GCA rule); `fakePlayerReloadAction=true` restores actions.
- Automation rules: `fakePlayerAutoFish`, `fakePlayerAutoReplenishment` (+`...FormShulkerBox`), `fakePlayerAutoReplaceTool`, `openFakePlayerInventory` (sneak + right-click).
- Bot storage: `saves/<world>/serverconfig/guglecarpetaddition/bot.json` and `bot_group.json` (empty `{}` = no saved bots yet).
- Server-side only: joining someone else's server needs Carpet there and op level 2+, regardless of client mods.

## Quest rewards (FTB Quests)
- Data: `config/ftbquests/quests/chapters/*.snbt`, groups in `data.snbt`, text in `lang/zh_cn.snbt` (`chapter.<ID>.title`, `quest.<ID>.title`, `.quest_subtitle`, `.quest_desc`).
- Find reward: `grep -rn 'item_id' config/ftbquests/quests`; a reward block is `rewards: [{ count: 64, item: { count: 1, id: "..." }, type: "item" }]` → 64 items total, not 64 stacks.
- `tasks:` is the requirement; `hide_until_deps_complete: true` means hidden until `dependencies` are done. Map each dependency ID in the same chapter files.
- For 1.21 packs, quests may live in per-chapter `.snbt`; older/small packs may use `config/ftbquests/quests/*.snbt` or a packed `config/ftbquests/quests.snbt`.

## NeoForge fluid interactions
- Main mod class registers: `FluidInteractionRegistry.addInteraction(FluidType, new InteractionInformation(otherFluidTypeOrPredicate, resultState))`.
- Predicate signature `(Level, BlockPos, BlockPos relativePos, FluidState)`; `pos.below()` is the block under the reacting fluid, `relativePos` the neighbor (e.g. blue ice).
- Result `Function<FluidState, BlockState>` branches on `FluidState.isSource()` → source vs flowing outputs.
- To map `invokedynamic #N` to the lambda, use `javap -v` and read `BootstrapMethods` `Method arguments:` lines.
- JEI categories may expose a separate hard-coded recipe list (e.g. `compat/jei/*Recipes.all()`), not data JSON; decompile that list for display-only semantics such as "output at left liquid position" / "below must be X".

## Reporting
- Answer in Chinese, terse; separate "exists/not", exact usage steps, and pack-specific caveats.
- Name the evidence files; mark inference explicitly.
- If a compat-only hit appears, say the base mod is absent and whether adding it would auto-work.
- For "which mod is X" questions give a small table: file, version, role (本体/依赖/可选), plus the instance's real keybinds and storage paths.
- For "有/没有 X 模组" answer: hit/no-hit list of the 45-jar scan, then a small table of the *look-alike* features that exist (what they actually do), then what to install / where, and that it needs a restart.
  Example (机械动力空岛3.1.0b, 1.20.1 Fabric, 45 mods): no vein-miner; nearest is Tweakeroo `fastLeftClick=10`; Create `chain_conveyor` config hits are unrelated.
