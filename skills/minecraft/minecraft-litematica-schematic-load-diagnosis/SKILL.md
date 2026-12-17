---
name: minecraft-litematica-schematic-load-diagnosis
description: "Diagnose read-only why Litematica (投影) in a modpack instance refuses .litematic/.schematic/.nbt schematic files: distinguish missing extension support from unsupported internal schematic Version, by decompiling the mod jar and parsing the file's NBT header."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-14T08:03:11.634Z
  updated: 2026-12-14T08:03:11.634Z
  sessions:
    - 01a2738f-e080-7220-ad81-130e74e7acb6
  projects:
    - D:\software\hmcl\.minecraft\versions\机械动力空岛3.1.0b
---

# Litematica schematic load diagnosis (read-only)

Use when a user says 投影/Litematica "不支持 .litematic" (or a schematic silently fails) in a modpack instance.

## Key fact

Litematica natively maps `.litematic` (and lists `.schem/.schematic/.nbt`). A load failure is almost always the internal `Version` field, not the suffix.

## Procedure

1. Confirm the actual jar and version:
   - `ls mods | grep -i litematica` (names may be `[投影] litematica-fabric-<mc>-<ver>.jar`).
2. Decompile only the classes needed (Java 17 `javap` works; no decompiler needed). Extract to a temp dir **outside the instance** (respect read-only), then delete it:
   - `FileType` → `fromFile` tells recognized suffixes (case-sensitive `endsWith`).
   - `WidgetSchematicBrowser$FileFilterSchematics` → `accept` lists suffixes shown in the browser; subdirectories are listed separately by malilib, so subfolders are browsable.
   - `LitematicaSchematic` constants (`javap -p -constants`) → `SCHEMATIC_VERSION` (e.g. 6 for 1.20.1 0.15.4).
   - `javap -p -c LitematicaSchematic | sed -n '/private boolean readFromNBT/,/readSubRegionsFromNBT/p'` → version gate `>= 1 && <= SCHEMATIC_VERSION`, else message key `litematica.error.schematic_load.unsupported_schematic_version`.
   - zh_cn lang: `不支持的或将来版本的原理图 '%d'`.
3. Parse each file's root NBT header (gzip + NBT; root is an unnamed compound). Read `Version`, `SubVersion`, `MinecraftDataVersion`, `Metadata.Name`, `Metadata.EnclosingSize`, and region count.
   - Write a minimal NBT reader in eval Python; avoid the common bug of forgetting to advance the offset after int/long payloads.
4. Map `MinecraftDataVersion` → MC release. Fast exact lookup: `curl -sL https://gofedako.com/mc/java/versions/` then grep the number. Examples seen: 3120=1.19.2, 3465=1.20.1, 3955=1.21.1, 4788=26.1.1, 4790=26.1.2, 4903=26.2.
5. Check whether an update could fix it: `curl -s 'https://api.modrinth.com/v2/project/litematica/version?game_versions=%5B%221.20.1%22%5D'` and inspect `version_number`/`date_published`. 0.15.4 is the last 1.20.1 build; v7 schematics have no 1.20.1 reader.

## Reporting

- State the premise is wrong when the suffix is supported; show the rejected field.
- Table: file | Version | DataVersion | source MC | loadable by installed mod.
- Also cover the "导入 vs 加载" confusion: Schematic Manager's Import button only appears for `.schematic/.schem/.nbt`; `.litematic` loads via 加载原理图.
- Do not suggest renaming the suffix. Patching `Version` 7→6 only bypasses the check; newer block states/data can be wrong.
- Real fixes: open with a matching-MC client + matching Litematica, or have the author re-export on the pack's MC version.

## Pitfalls

- Some files are valid but tiny; verify magic `1f 8b 08` and full NBT parse, not just size.
- `MinecraftDataVersion` can be *newer* than the pack; block names are strings in Litematica palettes, but numeric conversions and new fields are not guaranteed.
- Clean up temp extraction/cURL artifacts; leave the instance untouched.
