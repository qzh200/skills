---
name: minecraft-hot-save-backup
description: "Back up a live Minecraft (HMCL/Fabric) world on this Windows box: find the version-isolated save, robocopy it, handle session.lock, and know when /save-off & /save-all are unavailable (COMMANDS_OWNER gate)"
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-09T09:36:59.173Z
  updated: 2026-12-09T09:40:48.418Z
  sessions:
    - 01a25a28-a193-76ec-a6c2-72a04203bc9f
  projects:
    - D:\software\hmcl\.minecraft\versions\XPlus PerioTable based on Minecraft 26.1.2 (Fabric)
---

# Live Minecraft world backup (HMCL / Fabric, Windows)

## Locate the real save
HMCL version isolation means the active world is under the **version folder**, not `.minecraft/saves`:

```
D:\software\hmcl\.minecraft\versions\<instance>\saves\<world>
```

Confirm with mtime — the live one is seconds old:

```
stat -c '%y %n' ".minecraft/saves/X/level.dat" ".minecraft/versions/<instance>/saves/X/level.dat"
```

On this box the stale copy was `新的世界` at `.minecraft/saves` (2025-04, 2.9 MB) vs the live one in the instance folder (1.3 GB). Never back up the stale one.

## Backup command (no extra tools needed)
Windows-native robocopy; dry-run first with `/L`.

```
robocopy "D:\software\hmcl\.minecraft\versions\<instance>\saves\<world>" "D:\minecraft-backups\<yyyyMMdd-HHmm>\<world>" /E /R:2 /W:1 /NP /NFL /NDL
```

- 1.3 GB / 857 files copies in ~5 s on SSD.
- `session.lock` is expected to be skipped (locked) — correct, keep it skipped.
- Exit code 0 and the "文件/字节 失败 0" row are the proof; re-run the same command to converge (it becomes all-skip).
- Verify with `diff -rq src dst`: only `session.lock` plus region files the game rewrote mid-copy should differ.
- Single archive alternative: `tar -a -c -f out.zip -C "<saves parent>" "<world>"` (no 7z on this box).

## Permission gate: /save-off and /save-all are OWNER-only
In modern versions (`net.minecraft.server.commands.*`) all three of `save-all` (incl. `flush`), `save-off`, `save-on` are registered with `Commands.LEVEL_OWNERS` = `Permissions.COMMANDS_OWNER` (op level 4).

If the player is below that level the **client's command tree is pruned**, so the game reports `未知命令 / Unknown command` — not a permission error. Do not conclude the command was removed; check the jar instead:

```
unzip -l "<instance>.jar" | grep -E 'SaveAllCommand|SaveOffCommand|SaveOnCommand'
javap -p -c net/minecraft/server/commands/SaveOffCommand.class   # shows LEVEL_OWNERS
```

`ops.json` in the game dir lists who is level 4. `/save-all flush` fails for the same reason as `/save-off` — do not hand out a `/save-off` → copy → `/save-on` recipe without checking that level.

## Two workable recipes
1. Owner only: raise permission via `Esc` → **对局域网开放 / Open to LAN** → 允许作弊 on → publish (host becomes level 4 for that session), then `/save-off` → `/save-all flush` → robocopy → `/save-on`.
2. Anyone: open the `Esc` pause menu (singleplayer stops ticking and stops writing region files; don't publish to LAN) or quit to the title screen, then run the robocopy. Cold-equivalent snapshot, no permissions needed.

Typing `/save-all flush` is also fine as a courtesy, but it is the owner path, not a fix for the permission gate.
