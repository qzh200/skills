---
name: mc-save-gamerule-read
description: "Read-only parse of Minecraft saves/level.dat gamerules and world info (gzip NBT, no full NBT parser) on this HMCL box"
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-09T09:34:10.012Z
  updated: 2026-12-09T09:34:10.012Z
  sessions:
    - 01a25a25-a787-7220-9e12-2cbe22941c12
  projects:
    - D:\software\hmcl\.minecraft\versions\XPlus PerioTable based on Minecraft 26.1.2 (Fabric)
---

# Read Minecraft save gamerules (read-only)

Use when asked about a save's current gamerules/game mode and the game may be running (never write level.dat while the game runs).

1. Save dir on this box: `D:/software/hmcl/.minecraft/saves/<world>/level.dat` (gzip'd NBT).
2. Do NOT use a general NBT parser that utf-8-decodes strictly — names can contain non-utf8 bytes (UnicodeDecodeError). Parse with `errors="replace"` or target known keys directly.
3. GameRules is a TAG_Compound of TAG_String entries: each entry = `0x08` tag + 2-byte name length + name + 2-byte value length + value. After the FIRST entry, every subsequent entry starts with its own `0x08` tag byte — remember to skip it (common misparse bug). Compound ends with `0x00`.
4. Working approach: gunzip whole file, `find(b"GameRules")`, assert next byte is 8, then loop entries as above.
5. LevelName: after `find(b"LevelName")`, 2-byte length then string. GameType: after `find(b"GameType")`, 4-byte big-endian int (0 survival, 1 creative, 2 adventure, 3 hardcore).
6. To change values: tell the user to run `/gamerule <rule> <value>` in-game (creative mode or cheats), then `/save-all flush`. Never edit level.dat directly while the game is running.
