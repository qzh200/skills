---
name: minecraft-hot-save-backup
description: 热备份正在运行的 Minecraft 世界：定位版本隔离下的真实存档、robocopy/tar 复制、处理 session.lock 与 /save-off /save-all 的权限门槛
---

# 运行中世界热备份

## 定位真实存档
- 启用版本隔离的启动器（HMCL 等，按实际启动器确认）中，活动存档在 `<实例目录>/saves/<world>`，而非全局 `.minecraft/saves`。
- 用 `stat` 比较 `level.dat` 修改时间确认：活存档是秒级新、体积通常更大；不要备份陈旧的同名副本。

## 复制命令
Windows 原生 robocopy，先加 `/L` 预演：
```
robocopy "<saves>/<world>" "<backup>/<yyyyMMdd-HHmm>/<world>" /E /R:2 /W:1 /NP /NFL /NDL
```
- `session.lock` 被占用跳过是预期行为，保留跳过即可。
- 以退出码 0 和“失败 0”行作为成功依据；同样命令重跑一次可收敛为全跳过。
- 用 `diff -rq src dst` 校验：只应有 `session.lock` 和复制期间被游戏改写的 region 文件不同。
- 单文件备选：`tar -a -c -f out.zip -C "<saves 父目录>" "<world>"`（Windows 自带 bsdtar）。

## 权限门槛：/save-off 与 /save-all 是 OWNER 级
- 现代版本中 `save-all`（含 `flush`）、`save-off`、`save-on` 都注册在 `Commands.LEVEL_OWNERS`（op 4 级 / `COMMANDS_OWNER`）。
- 权限不足时客户端命令树被裁剪，游戏提示 `未知命令 / Unknown command` 而非权限错误——**不要误判为命令被移除**，可解包游戏 jar 用 `javap` 查 `SaveAllCommand`/`SaveOffCommand`/`SaveOnCommand` 的注册级别。
- `ops.json` 列出 4 级玩家；`/save-all flush` 与 `/save-off` 同一门槛。不确认权限就不要给出 `/save-off`→复制→`/save-on` 流程。

## 两种可行流程
1. **仅房主**：`Esc` → 对局域网开放 → 允许作弊 → 发布（主机获临时 4 级），然后 `/save-off` → `/save-all flush` → robocopy → `/save-on`。
2. **任意玩家**：打开 `Esc` 暂停菜单（单机暂停 ticking，不再写 region；不要点“对局域网开放”），或退回标题界面，再执行 robocopy。无需权限即可得到冷快照。

`/save-all flush` 可作为礼节性操作，但它属房主路径，不能解决权限门槛。
