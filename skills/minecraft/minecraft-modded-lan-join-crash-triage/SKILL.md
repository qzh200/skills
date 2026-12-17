---
name: minecraft-modded-lan-join-crash-triage
description: 根据朋友发来的“错误报告-*.zip”排查模组版联机加入崩溃：读客户端崩溃、与主机日志交叉定位主因、区分后续 registry-sync NPE、对比双方模组列表、验证跨版本模组管线冲突
---

# 模组版局域网/穿透联机加入崩溃排查

## 适用场景
朋友联机报错并发送 `错误报告-*.zip`（PCL 等崩溃助手生成），主机运行同一整合包。客户端与主机可能在不同机器。

## 步骤
1. **先读客户端崩溃**
   - 解压到实例外临时目录（中文文件名可能乱码，按已知文件名取），`head -60 crash-*-client.txt`。
   - 常见表象（不是主因）：`Description: Ticking screen` + `NullPointerException` 位于 `MappedRegistry.remap/unmap`（registry-sync 断连钩子）、`ClientCommonPacketListenerImpl.onDisconnect`。
   - 真正错误更早在 `latest.log`：如 `Failed to handle packet ...ClientboundFinishConfigurationPacket, disconnecting` + `DataComponentInitializers$BakedEntry.apply` 空 Holder（客户端应用了服务端 registry 数据组件但遇到 null）→ 记录，先不修。
2. **与主机侧日志交叉（决定性）**
   - 查主机 `logs/latest.log` 末 40 条时间戳、`lost connection|PacketSendListener|NoSuchElement|Exception`。
   - 典型根因模式：某跨版本模组在登录压缩阶段重排 netty pipeline 抛 `NoSuchElementException: via-encoder`（`DefaultChannelPipeline.getContextOrDie`、`Connection.setupCompression`、`ServerLoginNetworkAddon.sendCompressionPacket`），主机随即踢出连接，客户端收到不完整配置后死于 registry NPE。主因是主机侧管线异常。
3. **证明不是模组集不一致**
   - 从双方日志提取 `Loading N mods:` 的模组树（`- <id>` 行排序），`diff`；为空即一致。仅客户端装饰类模组（皮肤等）可不一致，影响 registry 的 id 必须一致。
4. **更新前先比对字节码**
   - 不要假设“新版已修”。解压模组及其内层 jar（`META-INF/jars/`），用 `javap -p -c` 比对新旧版本的冲突类是否相同。
   - 同时确认其他模组（如 packetfixer 类）只改常量/缓冲区大小，不删除 netty handler。
5. **修复**
   - 同版本联机不需要跨版本兼容模组（如 ViaFabricPlus），异常在主机侧，优先主机移除，最好双方都移除：
     - 将 jar 移到 `mods-backup/` 并从整合包清单（`modpack.cfg` 的 `.manifest.files` / `modrinth.index.json` 的 `.files`）删除对应条目：`jq '(.manifest.files // .files) |= map(select(.path != "mods/xxx.jar"))'`。
     - 先扫所有 jar 的 `depends` 确认没有模组依赖它，移除才安全。
     - 编辑清单不需关游戏，但 jar 在游戏运行时被锁定（删除报错）→ 让主机先退出游戏。
   - 重测加入；若客户端仍 NPE，在朋友侧也移除该模组，再怀疑世界 datapack/registry 差异（服务端存档由不同模组创建），回看主机 `lost connection` 原因。

## 常见坑
- 客户端崩溃栈的空的 registry 映射多为下游后果，别把它当根因修。
- 内层嵌套 jar 才是实际代码所在，外层包装 jar 里看不出问题。
- 清理临时解压目录，不修改实例文件（除明确修复动作）。
