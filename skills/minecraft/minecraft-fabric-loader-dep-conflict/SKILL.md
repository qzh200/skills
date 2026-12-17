---
name: minecraft-fabric-loader-dep-conflict
description: "Fix Fabric modpack \"Incompatible mods found\" and update Fabric on this Windows HMCL box: read logs/latest.log for the true HARD_DEP root cause, filter collateral false positives, bump loader in the instance JSON + modpack.cfg/modrinth.index.json (correct mixin from fabric meta profile), verify predicates offline with a Java harness, safely swap jars with manifest hash sync, and verify JEI entrypoints; covers the HMCL in-memory version cache pitfall and verified version table for MC 26.1.2."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-08T05:22:19.886Z
  updated: 2026-12-08T05:52:34.947Z
  sessions:
    - 01a25408-84a7-763d-88b0-a5e91b886662
  projects:
    - D:\software\hmcl\.minecraft\versions\XPlus PerioTable based on Minecraft 26.1.2 (Fabric)
---

# Fabric “Incompatible mods found” / loader updates in HMCL on this Windows box

## Scope
`D:/software/hmcl/.minecraft/versions/<instance>/` — self-contained HMCL profiles (`inheritsFrom: null`), Modrinth/CF packs imported by HMCL. Loader version lives in the instance JSON, not in a separate vanilla profile. HMCL settings: `D:/software/hmcl/hmcl.json`, logs in `D:/software/hmcl/.hmcl/logs/`.

## Verified version table (MC 26.1.2, checked against meta + Modrinth)
| component | compatible | note |
|---|---|---|
| Fabric Loader | **0.20.1** | only `stable=true` in `meta.fabricmc.net/v2/versions/loader/26.1.2`; 0.19.5 is the minimum for Farmer's Delight |
| sponge-mixin | **0.17.5+mixin.0.8.7** | required by loader 0.20.1 (0.19.x line used 0.17.3) |
| Fabric API | **0.155.4+26.1.2** | pack ships 0.154.0+26.1.2, also works |
| WTHIT | 19.1.0 | 19.0.1 ships no `integration/jei/JeiRecipeAction.class` |
| Configured | 2.7.5+26.1.2 | latest for 26.1.2; its JEI entrypoint is broken upstream |

Official profile with correct library set (don't guess mixin):
```bash
curl -s "https://meta.fabricmc.net/v2/versions/loader/26.1.2/0.20.1/profile/json" | jq -r '.libraries[].name'
# org.ow2.asm:* 9.10.1, net.fabricmc:sponge-mixin:0.17.5+mixin.0.8.7, net.fabricmc:fabric-loader:0.20.1
```

## 1. Find the real cause — always `logs/latest.log`
```bash
V="D:/software/hmcl/.minecraft/versions/<instance>"
head -40 "$V/logs/latest.log"
grep -aE 'Fabric Loader|Immediate reason|HARD_DEP|Fix:|Incompatible' "$V/logs/latest.log"
```
- `Loading Minecraft X with Fabric Loader Y` → loader actually used by **that** run.
- `Immediate reason: [HARD_DEP_NO_CANDIDATE <mod> ... {depends fabricloader @ [>=0.19.x]}]` → root cause; `Reason:` may list unrelated mods (solver dumps collateral constraints when any dep has no candidate). Do not chase those.
- `Fix:` from loader is usually correct.

## 2. Map jars to metadata without launching
```bash
jq -r '.id, .version, (.depends|tostring), (.breaks|tostring)' <(unzip -p "$V/mods/X.jar" fabric.mod.json)
cd "$V/mods"; for j in *.jar; do d=$(unzip -p "$j" fabric.mod.json 2>/dev/null | jq -r '.depends.fabricloader // empty'); [ -n "$d" ] && echo "$d | $j"; done | sort -u
```
ModWrapper jars (e.g. `gugle-carpet-addition`) list 10–15 nested branches in `fabric.mod.json > jars`, each with its own `minecraft` range; wrapper itself is `minecraft: "*"`.
```bash
unzip -Z1 gca.jar | grep META-INF/jars
unzip -p gca.jar 'META-INF/jars/*mc26.1.2*' > /tmp/gca2612.jar
```
The branch that does not match game version appears in the error text only as collateral. `.fabric/processedMods/` shows which branch a successful run resolved — strong evidence.

## 3. Verify version predicates offline
```bash
P="$LOCALAPPDATA/Temp/predtest"; mkdir -p "$P"; cd "$P"
cat > T.java <<'EOF'
import net.fabricmc.loader.api.Version;
import net.fabricmc.loader.api.metadata.version.VersionPredicate;
public class T { public static void main(String[] a) throws Exception {
  Version mc = Version.parse("26.1.2");
  for (String p : a) System.out.println(p + " -> " + VersionPredicate.parse(p).test(mc));
}}
EOF
L="D:/software/hmcl/.minecraft/libraries/net/fabricmc/fabric-loader/0.20.1/fabric-loader-0.20.1.jar"
javac -cp "$L" T.java && java -cp "$L;." T ">=26.1- <26.2-" ">=26.3-" ">=0.19.5" "0.8.x"
```
- Array-form `depends` values must be flattened with `join(" ")` (raw `jq tostring` gives `[">=26.1.2"]`, which parses but always tests false → false positives).
- Only top-level jars are visible; ids from nested jars (`fabric-*-v1`, `xaerolib`, `b100lib`, `mixinextras`, `conditional-mixin`, `spruceui`, `yumi_mc_core`, `lambdynlights_api`) show as MISSING — ignore.
- Check for upper bounds before bumping: no `<0.20`/`~0.19` found in this pack, so 0.20.1 satisfies every `depends.fabricloader`.

## 4. Bump loader in all three places
```bash
V=...; cd "$V"; cp "x.json" "x.json.bak-<oldver>"
sed -i 's|net\.fabricmc:sponge-mixin:0\.17\.3+mixin\.0\.8\.7|net.fabricmc:sponge-mixin:0.17.5+mixin.0.8.7|g; s|net\.fabricmc:fabric-loader:0\.19\.5|net.fabricmc:fabric-loader:0.20.1|g' "x.json"
sed -i 's|"fabric-loader": "0\.19\.5"|"fabric-loader": "0.20.1"|g' modpack.cfg modrinth.index.json
jq -e . x.json modpack.cfg modrinth.index.json >/dev/null
```
The instance JSON holds loader (and mixin) **twice** — both occurrences must change. Verify library jars exist under `libraries/net/fabricmc/{fabric-loader,sponge-mixin}/...`; both usually already present.

## 5. CRITICAL: HMCL caches the version object in memory
Editing the JSON while HMCL is open has **no effect**; the next launch reuses the cached `Version` and the log is byte-identical. Prove it:
```bash
L="D:/software/hmcl/.hmcl/logs/$(ls -t D:/software/hmcl/.hmcl/logs/*.log | head -1)"
grep 'Launched process' "$L" | tail -1 | tr ';' '\n' | grep -oE 'fabric-loader[^;\\"]*\.jar'
```
Old jar + JSON says new → cache; nothing on disk to patch (`.hmcl/state`, `.hmcl/cache`, `launcher-settings.json`, `game-settings.json` hold no loader pin). Fix: fully quit HMCL (tray exit / kill `hmcl-dev-*.exe`), reopen, launch — or use HMCL → 版本设置 → 自动安装.
Do **not** try to reproduce the launch from HMCL's logged command line: the log escapes backslashes (`D:\\software\\...`) and direct `javaw` spawn produced no log; always have the user launch from HMCL.

## 6. Safely swapping a mod jar (keeps pack consistent)
```bash
V=...; cd "$V"; mkdir -p mods-backup; cp "mods/$OLD" mods-backup/; cp "$NEWJAR" mods/
```
Then sync both manifests (`(.manifest.files // .files)` covers modpack.cfg vs modrinth.index.json) with new path/sha1/sha512/URL/fileSize via `jq`, then `jq -e .`.
Verify the new build's own `depends` with the predicate harness (minecraft/loader/fabric-api/badpackets) and that the class the old build was missing is present:
```bash
unzip -Z1 "$NEWJAR" | grep 'integration/jei/JeiRecipeAction.class'
```
Mods dir changes need **no** HMCL restart (only version JSON does).
Hash/source verification without a CF API key: `https://mediafilez.forgecdn.net/files/<id/1000>/<id%1000>/<filename>` (first 4 digits / next 3), compare `sha1sum` with the installed jar; Modrinth via `api.modrinth.com/v2/project/<slug>/version?game_versions=[...]&loaders=[...]`.

## 7. Confirm success from the new log
```bash
grep -aE 'Fabric Loader|Loading [0-9]+ mods|gca|wthit|farmersdelight|Incompatible mods found|Mod resolution failed|Setting user|Game took' "$V/logs/latest.log"
```
Expect new loader version, `Loading N mods:`, wrapper → matching gca branch, `Setting user:`, `Game took ... seconds to start`, zero `Incompatible mods found`.

## Known-benign lines (do not “fix”)
- `Failed to load config provider from mod: configured` / `Configured specified an invalid entrypoint for its JEI plugin` / `ClassNotFoundException: com.mrcrayfish.configured.impl.jei.*` → upstream packaging bug in 2.7.5+26.1.2 (jar sha1 equals CF official; no newer 26.1.2 build). Only loses JEI's Configured button.
- `Failed to fetch Realms feature flags`, `Couldn't connect to realms` → CN network.
- `Disabled mixin ... due to 'conflicted/unsupported mod carpet@...'` (Tweakeroo structure block) and `... iris@/sodium@...` (fog, view bob) → intentional yielding.
- `Error loading class: net.minecraft.class_128/129/408`, `net.coderbot.iris...`, `vulkanmod...`, `amecs...` → optional-integration probes.
- `DurabilityViewer did not find Trinkets API`, `Missing texture references ... particle`, ModernUI font fallbacks, non-semver version warnings → cosmetic/optional.

## Watchdog while the user relaunches
```bash
start=$(stat -c %Y "$V/logs/latest.log")
for i in $(seq 1 170); do sleep 5; t=$(stat -c %Y "$V/logs/latest.log"); [ "$t" -gt "$start" ] && sleep 5 && grep -aE 'Fabric Loader|HARD_DEP|Incompatible|Setting user' "$V/logs/latest.log" | head -15 && exit 0; done; echo TIMEOUT
```
Run `async` with `notify`; never block the turn.
