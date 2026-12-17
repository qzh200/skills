---
name: minecraft-litematica-schematic-load-diagnosis
description: 只读诊断 Litematica（投影）加载 .litematic/.schematic/.nbt 失败：区分“后缀不支持”与“内部 Schematic Version 过高”，通过反编译模组类与解析文件 NBT 头部定位
---

# Litematica 投影加载失败诊断

## 适用场景
用户反馈投影/Litematica “不支持 .litematic” 或导入后无反应，实例可能正在运行，全程只读。

## 核心事实
Litematica 原生支持 `.litematic`，并在列表中接受 `.schem/.schematic/.nbt`。加载失败几乎总是文件内 `Version` 字段超出当前模组支持范围，而不是后缀问题。

## 步骤
1. 确认实际模组 jar 与版本：`ls mods | grep -i litematica`（文件名可能带 `[投影]` 前缀）。
2. 只需反编译相关类（`javap` 即可，无需完整反编译器）；解压到**实例外**临时目录，结束删除：
   - `FileType` 的 `fromFile`：识别后缀（区分大小写 `endsWith`）。
   - `WidgetSchematicBrowser$FileFilterSchematics` 的 `accept`：浏览器显示的后缀；子目录由前置库单独列出。
   - `LitematicaSchematic` 常量（`javap -p -constants`）取 `SCHEMATIC_VERSION`。
   - `readFromNBT` 字节码中的版本门槛 `>= 1 && <= SCHEMATIC_VERSION`，否则报错键 `litematica.error.schematic_load.unsupported_schematic_version`（中文 lang：`不支持的或将来版本的原理图 '%d'`）。
3. 解析文件根 NBT 头部（gzip + NBT，无名根 compound）：读取 `Version`、`SubVersion`、`MinecraftDataVersion`、`Metadata.Name`、`Metadata.EnclosingSize`、区域数量。用 eval Python 写最小 NBT 读取器，注意每个 int/long 负载后推进偏移。
4. 将 `MinecraftDataVersion` 映射到 MC 版本（可查公开版本表或 `gofedako` 类站点，grep 数字）。
5. 查是否有可修复的更新：Modrinth `api.modrinth.com/v2/project/litematica/version?game_versions=[...]` 看 `version_number`/`date_published` 与目标 MC 版本的支持情况。

## 报告
- 若后缀本身被支持，先纠正前提并指出被拒绝的字段。
- 给表格：文件 | Version | DataVersion | 来源 MC 版本 | 当前模组能否加载。
- 区分“导入 vs 加载”：Schematic Manager 的 Import 按钮仅对 `.schematic/.schem/.nbt` 出现；`.litematic` 用“加载原理图”入口。
- 不要建议改后缀。将 `Version` 改小只绕过检查，新方块状态/字段可能错误。
- 真正修复：用匹配 MC 版本的客户端 + 对应 Litematica 打开，或让作者按整合包版本重新导出。

## 常见坑
- 文件很小不一定是坏的；验证 gzip 魔数 `1f 8b 08` 并完整解析 NBT。
- `MinecraftDataVersion` 可能比整合包更新；Litematica 调色板是字符串方块名，但数值转换和新字段不保证兼容。
- 清理临时解压与缓存产物，不改动实例。
