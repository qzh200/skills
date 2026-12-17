---
name: minecraft-modpack-feature-audit
description: 只读审计已安装 Minecraft 整合包（Fabric/Forge/NeoForge）：从 jar 元数据、语言文件、配置、存档 serverconfig 与字节码判断某功能/模组是否存在及其精确用法，不修改存档与 mods
---

# 整合包功能只读审计

## 适用场景
用户询问整合包是否有某功能（连锁挖矿、假人、搬运箱子、投影等）、某物品/命令怎么用、某能力由哪个模组提供。游戏可能正在运行：**全程只读，不写入实例目录**。临时解压放实例外临时目录，用完删除。

## 通用规则
- 以文件/字节码为证据，不要为了确认而启动游戏。
- 区分本体模组与兼容文件：其他模组可能附带 `data/<其他modid>/...` 标签/类，不代表该模组已安装。
- 先列 `mods/` 文件名并 grep，再用 jar 内 `fabric.mod.json` / `META-INF/neoforge.mods.toml` 确认身份——jar 文件名不可靠。
  批量导出 id+name：
  `for f in *.jar; do n=$(unzip -p "$f" fabric.mod.json 2>/dev/null | tr -d '\357\273\277' | jq -r '"\(.id)|\(.name)"'); echo "$f => $n"; done`

## 判断模组/功能是否存在
- `ls -1 | grep -iE '<关键字>'`；再按类名扫描全部 jar：`unzip -l "$f" | grep -iE '<模式>'`（比配置文本可靠）。
- 需要看类实现：解压到临时目录，`javap -p -c`，或直接用 Python `zipfile` 扫所有 `recipe*.json` 找目标物品 id，不必解压整个包。
- Fabric 元数据：`unzip -p mod.jar fabric.mod.json | tr -d '\357\273\277' | jq '{id,name,version,depends,description}'`（BOM 会导致 jq 失败）。
- 多版本包装器 jar 的真实代码在 `META-INF/jars/<name>-mc<ver>-....jar`：按实例 MC 版本选内层 jar 解压后 `javap -cp`。
- 命令名 = `Commands.literal` / `ModCommands.root(dispatcher, "…")` 的字面量；配置默认值 = 静态字段 `<clinit>` 里的 `iconst_0/1` 或 `ldc "ops"` 等。权限默认 `"ops"` 表示 2 级，单机开作弊（房主 4 级）可用。
- 确认世界允许：`saves/<world>/level.dat`（`allowCommands` 后跟 tag 字节+值）、`ops.json`、每世界覆盖在 `saves/<world>/serverconfig/<modid>/`。

## 常见名称误报（说“有”之前先核对）
- **连锁挖矿**：真实模组类名含 veinmining/chain-mining/fastmine/areaminer 等；配置里 `chain` 命中常是传送带（Create `maxChainConveyorLength`/`chain_conveyor`）。
- 连续快速点击（如 `fastLeftClick`）是单方块自动左键，不是连锁挖矿。
- 投影/放置辅助模组只影响放置，不影响挖掘。
- 只剩 `config/<mod>/` 而无对应 jar 是残留配置，不代表命令可用。
- 其他别名：假人 = Carpet `/player` 或扩展 `/bot`；连点 = fastLeftClick；一键合成 = 物品整理类模组；范围放置 = placementRestriction。

## 解释物品/功能的证据顺序
1. `assets/<modid>/lang/zh_cn.json`：名称、tooltip、配置文案。
2. `assets/*/patchouli_books/**/zh_cn/entries/...`：游戏内指南，用法最准。
3. `data/<modid>/recipe/*.json`：获取方式、工作台/祭坛与数量。
4. `config/<modid>-common.toml`：本整合包生效的选项。
5. 客户端模组 `config/<modid>.json` 的 `Hotkeys` 段：**报告本实例实际键位**，不要引上游默认值；组合键需说明前缀用法。
6. 字节码 `javap -p -c`：精确点击路径（`isShiftKeyDown`、`useOn`、`interactLivingEntity`、`InteractionResult`）；解释构造参数前先 `javap -p` 看字段顺序。
7. `logs/latest.log`：确认实际加载版本与 mixin 警告。

## 常见模组族速查
- **Carpet 假人**：`/player <name> spawn|kill|move|attack|use|look|jump|sneak|drop|hotbar|slot|mount|dismount|shadow|stop`；`use`/`attack` 可接 `once|continuous|interval <ticks>`；假人是真实 `ServerPlayer`（`/give <name>` 有效，掉落物正常）。退出世界默认消失，需 `fakePlayerResident=true`；`fakePlayerReloadAction=true` 恢复动作。仅服务端需要安装且 op ≥ 2。
- **FTB Quests 奖励**：Snbt 在 `config/ftbquests/quests/chapters/*.snbt`；奖励块 `count`/`item.count` 区分“总数量”与“堆数”（`count: 64` + `item.count: 1` = 64 个）；`tasks:` 是要求，`hide_until_deps_complete: true` 表示依赖完成前隐藏。
- **NeoForge 流体交互**：`FluidInteractionRegistry.addInteraction`；谓词 `(Level, BlockPos, BlockPos relativePos, FluidState)`，`pos.below()` 为反应流体下方方块；结果函数按 `isSource()` 区分源/流动。`javap -v` 的 `BootstrapMethods` 解析 lambda 目标；JEI 分类可能有独立硬编码配方列表，需反编译其列表。

## 报告
- 中文简洁：明确“有/没有”、精确用法步骤、包内注意事项；标注证据文件，推断需明示。
- “有/没有某模组”类问题：先给命中/未命中列表，再给近似功能表（实际作用），最后给要装的模组与需要重启的说明。
- 兼容文件命中时说明本体缺失及补装是否自动生效。
