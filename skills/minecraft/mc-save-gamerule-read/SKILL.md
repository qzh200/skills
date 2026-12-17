---
name: mc-save-gamerule-read
description: 只读解析 Minecraft 存档的 level.dat，读取游戏规则、世界名称与游戏模式（命令行或 Python，不依赖完整 NBT 库）
---

# 只读读取存档 gamerules

## 适用场景
需要查询某个世界当前的 gamerule / 游戏模式 / 世界名，且游戏可能正在运行：**绝不在游戏运行时写入 level.dat**（只读安全）。

## 定位存档
- 启动器若启用版本隔离，活动存档在 `<实例目录>/saves/<world>/level.dat`，而不是 `.minecraft/saves`。
- 用 `stat` / 文件修改时间确认哪个是活存档（运行中的文件时间戳为秒级新）。

## 解析要点
- `level.dat` 是 gzip 压缩的无名根 TAG_Compound。不要用会严格 utf-8 解码的通用 NBT 解析器——部分字段名含非 utf-8 字节，会抛 `UnicodeDecodeError`；用 `errors="replace"` 或直接按已知键定位字节。
- `GameRules` 是 TAG_Compound，子项为 TAG_String：每项 = `0x08` 标签 + 2 字节名称长度 + 名称 + 2 字节值长度 + 值。**首项之后每项仍带自己的 `0x08` 标签字节，必须跳过**（常见错位 bug）。Compound 以 `0x00` 结束。
- 实用做法：整文件 gunzip，`find(b"GameRules")`，断言下一字节为 `0x08`，再按上述格式循环解析，直到 `0x00`。
- `LevelName`：`find(b"LevelName")` 后 2 字节长度 + 字符串。
- `GameType`：`find(b"GameType")` 后 4 字节大端整数（0 生存、1 创造、2 冒险、3 硬核）。

## 修改规则
- 不要直接编辑 `level.dat`。让用户进入世界执行 `/gamerule <rule> <value>`（需作弊/创造或权限），再 `/save-all flush`。
- 若用户报告 `Unknown command`，多为权限不足导致命令树被裁剪，见 `minecraft-hot-save-backup` 的 OWNER 权限门槛说明。
