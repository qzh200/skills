---
name: minecraft-modded-lan-join-crash-triage
description: "Diagnose modded Minecraft LAN/FRP join crashes from a friend's \"错误报告-*.zip\": read client crash, triangulate with host-side latest.log, separate primary connection failure from downstream registry-sync NPE, diff both mod lists, and identify ViaFabricPlus compression-pipeline bugs."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-08T06:10:10.585Z
  updated: 2026-12-08T06:10:10.585Z
  sessions:
    - 01a25408-84a7-763d-88b0-a5e91b886662
  projects:
    - D:\software\hmcl\.minecraft\versions\XPlus PerioTable based on Minecraft 26.1.2 (Fabric)
---

# Modded LAN join crash triage (host + friend, MC 26.x Fabric)

## Trigger
Friend reports "联机报错" and sends `错误报告-YYYY-MM-DD_HH.MM.SS.zip` (produced by PCL/崩溃助手). The host runs the same pack on this box (`D:/software/hmcl/.minecraft/versions/<instance>`), friend on another machine (`D:\PCL——MC\versions\<instance>`).

## 1. Unpack and read the client crash first
```bash
T="$LOCALAPPDATA/Temp/crash-1405"; rm -rf "$T"; mkdir -p "$T"; cd "$T"
unzip -o -q "<zip path>"      # filenames may be mojibake; ignore, use known names
head -60 crash-*-client.txt
```
Most common shape — **symptom, not cause**:
```
Description: Ticking screen
java.lang.NullPointerException: Ticking screen
  at MappedRegistry.remap/unmap            <- fabric-registry-sync-v0 disconnectAfter
  at Minecraft.unmap
  at ...ClientCommonPacketListenerImpl.onDisconnect
```
The real failure is earlier in `latest.log`: look for
```
[..] [Render thread/ERROR]: Failed to handle packet ...ClientboundFinishConfigurationPacket, disconnecting
java.lang.NullPointerException: ... "this.element" is null
  at DataComponentInitializers$BakedEntry.apply
  at RegistryDataCollector.updateComponents / collectGameRegistries
```
= client applied server registry data components and hit a null Holder → incomplete/mismatched registry snapshot. Record it, but do not fix it yet.

## 2. Triangulate with the HOST-side log (decisive)
```bash
V="D:/software/hmcl/.minecraft/versions/<instance>"
grep -anE '^\[1[0-9]:' "$V/logs/latest.log" | tail -40
grep -aE 'lost connection|PacketSendListener|NoSuchElement|Exception' "$V/logs/latest.log"
```
Known root cause pattern seen live (ViaFabricPlus 4.5.5 + Fabric API networking, MC 26.1.2):
```
java.util.NoSuchElementException: via-encoder
  at DefaultChannelPipeline.getContextOrDie / remove
  at ViaChannelInitializer.reorderPipeline
  at Connection.handler$...$viafabricplus$reorderCompression
  at Connection.setupCompression
  at ServerLoginNetworkAddon.sendCompressionPacket
[..] [Server thread/INFO]: <player> (<uuid>) lost connection: 连接中断
```
Host drops the login connection; the client then receives a partial configuration and dies with the registry NPE above. Primary cause = host-side pipeline exception.

## 3. Prove it is NOT a mod-set mismatch
Extract both `Loading N mods:` trees from host and friend logs and diff:
```bash
ex() { awk '/Loading [0-9]+ mods:/{f=1;next} f&&/^\[/{f=0} f' "$1" | grep -E $'^\t- ' | sed -E $'s/^\t- //; s/ +$//' | sort; }
ex "$V/logs/latest.log" > host-top.txt; ex "$T/latest.log" > friend-top.txt
diff host-top.txt friend-top.txt   # empty => same 261 mods incl. builtins
```
Client-only cosmetics (e.g. CustomSkinLoader) may show up; registry-affecting ids must match.

## 4. Before recommending an update, compare the offending code
Don't assume "newer = fixed". ViaFabricPlus 4.5.6 still ships the **identical** `ViaChannelInitializer.reorderPipeline` bytecode as 4.5.5 (unconditional `pipeline.remove(injector.getEncoderName())`):
```bash
unzip -p ViaFabricPlus-4.5.x.jar 'META-INF/jars/viaversion-common-*' ... > v.jar
unzip -p v.jar com/viaversion/viaversion/platform/ViaChannelInitializer.class > x.class
javap -p -c x.class | sed -n '/reorderPipeline/,/^$/p'
```
Check `packetfixer` too: its mixins only `ModifyConstant` buffer/timeout sizes (`ConnectionMixin`, `Compression*Mixin`), they do not remove netty handlers — so it is not the cause.

## 5. Fix
- Same-version LAN does not need ViaFabricPlus (it only bridges cross-version servers / older clients). Remove it on the **host** first (exception is host-side), ideally both sides:
  - `mods/ViaFabricPlus-4.5.5.jar` → move to `mods-backup/` and delete entries from `modpack.cfg` + `modrinth.index.json` (`jq '(.manifest.files // .files) |= map(select(.path != "mods/ViaFabricPlus-4.5.5.jar"))'`).
  - No mod declares a dependency on `viafabricplus`/`viaversion` (verify with a `depends` scan), so removal is safe; the game need not be closed to *edit manifests*, but the jar is **locked while the game runs** (`rm`: os error 32) → have the host exit the game first.
- Retest join. If the client still NPEs, remove VFP on the friend's side as well, then suspect world datapack/registry differences (server world created with different mods) and check the host's `lost connection` reason again.
