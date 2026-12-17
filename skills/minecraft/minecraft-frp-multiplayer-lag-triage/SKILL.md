---
name: minecraft-frp-multiplayer-lag-triage
description: 排查 Minecraft 整合版局域网联机卡顿/超时/进不来：用游戏日志、jcmd、FRP 服务日志与 TCP RTT 区分主机 tick 卡顿、隧道节点与远端客户端问题
---

# 联机延迟与加入失败排查（FRP 隧道）

## 适用场景
单机开局域网（LanServerProperties 等）再经内网穿透（frp/SakuraFrp 类 TCP 隧道）联机时，玩家报告卡顿、回弹、连接超时，或某玩家反复“进不来”。

## 先认清环境
- 存档/日志在 `<实例>/saves/<world>`、`<实例>/logs/latest.log`、`debug.log`、`*.log.gz`；启动器版本 JSON 决定 classpath。
- 隧道服务日志在服务安装目录（常见为 `ProgramData` 下的服务日志目录，文件按日期命名），其 `config.json` **含账号 token，绝不打印**。
- 经 frpc 转发的远端玩家在服务端日志里显示为 `127.0.0.1:<port>`；主机自己是 `name[local:E:...]`。真实远端 IP 不可见。
- 隧道通常只转发 TCP 25565；语音模组 UDP 端口未转发属正常，不是卡顿源。

## 排查顺序
1. **确认 JVM**：`jcmd <pid> VM.command_line`、`VM.flags`、`GC.heap_info`；用分配/已用堆数值判断内存，不要凭感觉归咎内存。
2. **游戏日志关键字**：`Can't keep up`、`lost connection`、`连接超时`、`moved too quickly`、`Timed out`、`Connection reset`、世界生成/worker 行；与玩家进出、换维度的时间戳对齐。
3. **排除自造卡顿**：查 `command_history.txt` 是否有 `/tick rate <n>` 实验——`Running Xms or Y ticks behind` 中 Y 约等于 n×秒数 时是人为设置，不是真实过载。
4. **主机健康**：系统可用内存、CPU 负载/频率、电源计划、网卡错误/丢包、磁盘类型（SSD/HDD）；ping 网关与公共 DNS 看本地链路。
5. **隧道服务日志**：提取节点名、限速（`限速已更新: N Mibit/s`）、负载高告警、`网络波动导致数据连接断开`/EOF/连接映射目标失败、重连时间戳。
6. **分类定位**
   - `Can't keep up` + 同秒世界生成/worker 日志 + 首次进入维度 → 主机侧生成/TP 尖峰，多为一次性。
   - 超时时刻无 `Can't keep up`，但有 `moved too quickly` 成批出现或 frpc EOF/重连 → 网络路径（隧道/节点/远端）。
   - frpc 静默但超时 → 故障在 frpc 之外：远端↔节点或主机↔节点丢包（TCP 会无错误地停滞）。
   - `/tp` 后单发 `moved too quickly` 多为正常下落；只有大区块批量位移才是抖动征兆。
7. **测节点 TCP RTT**：节点常屏蔽 ICMP，100% ping 丢包不是证据。用 `TcpClient.Connect(node, port)` + `Stopwatch` 采样 5–6 次看均值与抖动。
8. **查存档规模**：`saves/<world>` 大小与 `.mca` 数量，判断自动保存是否可能是卡顿源。

## 登录阶段“进不来”的判定
日志格式区分阶段：
- `Name (/127.0.0.1:port) lost connection: 连接中断`（带地址）→ 登录/配置阶段。
- `Name lost connection: ...`（无地址）→ 已进入 PLAY 阶段。
- 检查标记：`UUID of player X is <uuid>`（正版会话校验通过）；`Failed to verify username but will let them in anyway!`（`hasJoined` 返回 null 且单机模式，离线放行）；两者皆无只有 `lost connection` → 客户端在发送 key 包前自行断开，是认证中止而非服务端踢出。
- UUID v3 = 离线档案（`md5("OfflinePlayer:"+name)`）；v4 = 会话 UUID。
- `disconnect.lost`（“连接中断”）是客户端异常关闭的默认文案；服务端主动拒绝会带明确 reason（`Incompatible client`、白名单、模组消息）。无 reason 就不是服务端拒绝。
- 决定性证据是**远端客户端自己的 latest.log**：`Setting user:` 看档案名；`InvalidCredentialsException: Status: 401` 或签名解析失败 = 会话失效/离线启动器；日志以 `Connecting to ...` 后直接 `Stopping!` 无错误 = 客户端握手自断。
- 需要确认机制时用 `javap` 读 `ServerLoginPacketListenerImpl`、`ServerLoginPacketListenerImpl$1`、`ClientHandshakePacketListenerImpl`：单机宽容仅在 `hasJoined` 返回之后生效，救不了更早中止的客户端。
- 修复：客户端用有效账号登录（或与服务端同 authlib-injector/认证服）；处理后让玩家重新提供客户端日志验证。
- 模组不匹配不是此症状主因：对比双方日志 `Loading N mods:` 树（名称+版本逐行 diff），完全一致即可排除。

## 常见坑
- `/tick rate` 造成的过载假象。
- 客户端 HTTP 代理（如 `-Djava.net.useSystemProxies=true` + 本地代理）只影响模组下载；frpc 若带 `--proxy none` 与游戏卡顿无关，除非存在 TUN 虚拟网卡。
- 整合包每局重建存档时 `server.properties`/playerdata 可能缺失，不能作为判断依据。

## 修复优先级
1. 换近处低负载节点，重启隧道重测。
2. 用 P2P（e4mc/Tailscale/ZeroTier）或同子网直连替代限速免费隧道。
3. 双方降低 `renderDistance`、`simulationDistance`（8–10 左右），减少实体距离。
4. 远端玩家尽量有线；测其到主机的抖动。
5. 首次进入末地等世界生成卡顿可接受，或提前踩点。
6. 登录失败：先解决账号认证，再复测。
