---
name: minecraft-frp-multiplayer-lag-triage
description: "Diagnose Minecraft modpack multiplayer lag/timeouts and single-player join failures on this Windows box: separate integrated-server tick stalls from SakuraFrp tunnel, node, and remote-player client issues using game logs, jcmd, frpc logs, and TCP RTT checks."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-05T12:21:53.672Z
  updated: 2026-12-07T10:50:48.685Z
  sessions:
    - 01a24609-c58c-74b1-915f-710a05bfbbbe
    - 01a2500c-d936-766e-a23c-35ed239b0c4d
  projects:
    - D:\software\hmcl\.minecraft\versions\PoopSky 2026
    - D:\software\hmcl\.minecraft\versions\Yet Another Bingo_ Ultimate
---

# When to use

User reports 联机卡顿 / rubberbanding / 连接超时 while hosting a singleplayer world opened to LAN (LanServerProperties) behind a SakuraFrp TCP tunnel on this Windows machine, **or** a named player "进不来" (join fails repeatedly).

# Layout on this box

- Instance: `D:/software/hmcl/.minecraft/versions/<pack name>` (e.g. `PoopSky 2026`, `Yet Another Bingo_ Ultimate`)
- Game logs: `logs/latest.log`, `logs/debug.log`, rotated `logs/*.log.gz`
- Launcher: SJMCL portable (`SJMCL_*.exe`), config `sjmclcfg.json`; version JSON holds classpath/args, memory is set by the launcher
- JDK tools: `C:/Program Files/jdk/bin/jcmd.exe`
- SakuraFrp: `C:\ProgramData\SakuraFrpService\Logs\SakuraFrpService.YYYYMMDD.log`; `config.json` **contains the account token — never print it**
- frpc command line includes `--proxy none`; tunnel endpoint is visible as `218.x.x.x:8088` in `netstat -ano | findstr <frpc pid>`
- Remote players all appear as `127.0.0.1:<port>` (frpc forward). Host's own account logs in as `name[local:E:xxxxxxxx]`.

# Triage order

1. **Identify the JVM.**
   `Get-CimInstance Win32_Process -Filter "name='java.exe'" | Select ProcessId,WorkingSetSize`
   `jcmd <pid> VM.command_line`, `VM.flags`, `GC.heap_info`.
   Heap ~8 GB with 3–4 GB used is healthy; do not blame memory without numbers.
2. **Grep the game log** for: `Can't keep up`, `lost connection`, `连接超时`, `moved too quickly`, `Timed out`, `Connection reset`, `Saving sub-levels`, `c2me-worker`.
   Correlate exact timestamps with player join/leave/dimension change.
3. **Rule out fake lag.** Read `command_history.txt`: `/tick rate <n>` experiments produce `Running Xms or Y ticks behind` where Y = n × seconds. If Y matches the rate, it is self-inflicted, not lag.
4. **Host health.** `Win32_OperatingSystem` (free RAM), `Win32_Processor` (LoadPercentage, clocks), `powercfg /getactivescheme`, `Get-NetAdapterStatistics -Name WLAN` (errors/discards), `Get-PhysicalDisk` (SSD vs HDD). Ping gateway and `223.5.5.5` for local loss/latency.
5. **Read the SakuraFrp service log** (one file per day). Extract:
   - node name/host (e.g. `frp-rib.com`, `石家庄联通PLUS1`)
   - `限速已更新: N Mibit/s` (free tunnel cap)
   - `负载较高` warnings
   - `网络波动导致数据连接断开` / `EOF` / `连接映射目标 ... 失败`
   - reconnect timestamps
6. **Classify the symptom.**
   - `Can't keep up` + worldgen/mixin worker lines at the same second + first dimension entry → host-side worldgen/TPS spike, usually one-off.
   - Timeouts with **no** `Can't keep up` at that time, plus `moved too quickly` batching, plus frpc EOF/reconnect → network path (tunnel/node/remote).
   - Timeout while frpc is silent → break beyond frpc: remote player ↔ node, or host ↔ node packet loss (TCP can stall without an frpc error).
   - `moved too quickly` alone after a `/tp` is often only the teleport; check for a large delta (e.g. >10 blocks y) as a packet-batching hint.
7. **Measure RTT to the node over TCP** (ICMP is usually blocked 100%, which is normal).
   PowerShell `TcpClient.Connect(node, 8088)` with a `Stopwatch`, 5–6 samples. 30–45 ms with ~15 ms spread is typical for a cross-province free node.
8. **Check the world** (`saves/<world>`): size, `*.mca` count. A 30–100 MB world means autosave is not the cause.

# Join failure in the login phase (player never enters)

Read the two log formats — they identify the phase:

- `Name (/127.0.0.1:port) lost connection: 连接中断` **with** address → login/configuration listener.
- `Name lost connection: ...` **without** address → PLAY listener (already in world).

Then check for three markers:

| marker | meaning |
|---|---|
| `UUID of player X is <uuid>` | server `hasJoined` succeeded (session verified) |
| `Failed to verify username but will let them in anyway!` | `hasJoined` returned null AND `server.isSingleplayer()` → offline profile, **let in** |
| neither, only `lost connection: 连接中断` | client closed before sending the key packet — it is an auth abort, not a kick |

Fast facts to distinguish:

- UUID v3 (`...-3xxx-...`, equals `md5("OfflinePlayer:"+name)`) = offline profile; v4 = session UUID from the auth server. Compute offline UUIDs to identify.
- `disconnect.lost` = "Connection Lost" (zh `连接中断`) is the default reason for an abrupt close; server kicks log their own reason (`Incompatible client`, `not white-listed`, mod message). No reason ⇒ not a server-side rejection.
- The integrated server (`MinecraftServer.getSingleplayerProfile()`) bypasses verification **only for the host's own account**; LAN players go through `usesAuthentication()`. Singleplayer's leniency applies *after* `hasJoined` returns, so it cannot rescue a client that aborts earlier.

**Decisive evidence is the remote client's own `latest.log`** (ask for it, WeChat file paths work: `G:/wx/xwechat_files/.../latest.log`):

- `Setting user: <name>` shows the client's profile name (compare with the name in the server log).
- `InvalidCredentialsException: Status: 401` / `Realms ... Failed to parse into SignedJWT: 0000...` ⇒ offline or expired session (cracked/offline launcher).
- Client `logs/latest.log` ends with `Connecting to <ip>, <port>` then `Stopping!` with no error ⇒ the client itself aborted the handshake (no screen log).

Bytecode proof (no decompiler needed, the jar ships mapped class names):

```
d=/c/Users/25630/AppData/Local/Temp/mccls; mkdir -p "$d"; cd "$d"
unzip -o -q "<instance>/<pack>.jar" "net/minecraft/server/network/ServerLoginPacketListenerImpl*.class" \
  "net/minecraft/client/multiplayer/ClientHandshakePacketListenerImpl.class"
javap -p -c -cp . net.minecraft.server.network.ServerLoginPacketListenerImpl
javap -p -c -cp . 'net.minecraft.server.network.ServerLoginPacketListenerImpl$1'
javap -p -c -cp . net.minecraft.client.multiplayer.ClientHandshakePacketListenerImpl
```

- Server `handleHello`: host-name match → local channel; else `usesAuthentication() && !isMemoryConnection()` → `ClientboundHelloPacket(..., shouldAuthenticate=true)`.
- Server `$1.run()`: `hasJoinedServer` → UUID line; null + `isSingleplayer` → warn + offline profile; else `unverified_username` kick.
- Client `handleHello` → `authenticateServer()` → `sessionService.joinServer(profileId, accessToken, hash)`; on failure: `serverData.isLan()` ⇒ log `Authentication failed: {}` and continue, **otherwise** `connection.disconnect(reason)` and no `ServerboundKeyPacket` is sent. That is the exact signature of "server logs nothing but lost connection".

Fix: the client must sign in with a valid account (Microsoft is enough — the server's `hasJoined` failing against littleskin still falls back to offline and lets them in). Mod-set mismatch is *not* implicated: diff both `Loading 140 mods:` blocks (name+version per line) before blaming it — an identical list rules it out.

# Pitfalls

- Player IP `127.0.0.1` means frpc forwarding, not a local player; the real remote IP is invisible.
- frp nodes commonly drop ICMP: 100% ping loss is not proof of packet loss.
- `running 1010ms or 2020 ticks behind` is usually `/tick rate 2000`, not overload.
- `moved too quickly` after `/tp player target` is often normal falling; only large batched deltas indicate jitter.
- The tunnel carries only TCP 25565. Simple Voice Chat `24454/udp` is not forwarded, so remote voice chat cannot work and is not a lag source.
- `-Djava.net.useSystemProxies=true` + v2rayN makes HTTP mod requests go to `127.0.0.1:10808`; frpc itself uses `--proxy none`, so this does not explain game lag. Check for a TUN adapter before suspecting the proxy.
- Do not conclude "不是正版验证" just because a fallback exists — the client-side `joinServer` can block long before the server's leniency runs. Get the client log first.
- Bingo-style packs reset/recreate `saves/<world>` each session, so `server.properties`/playerdata are absent and usercache only lists successful joins.

# Fixes, highest impact first

1. Switch SakuraFrp node to a nearby, low-load one; restart tunnel and retest.
2. Bypass the free 10 Mibit/s tunnel with P2P (e4mc / Tailscale / ZeroTier), or direct LAN `host-ip:25565` if both players share the campus subnet.
3. Lower `renderDistance` and `simulationDistance` to 8 for both players; cut entity distance.
4. Remote player: wired connection if possible; measure their jitter to the tunnel host.
5. Accept the first-End-entry worldgen stall, or pre-visit before a fight; keep `simulationDistance` ≤ 8–10.
6. Join failure at login: have the player sign in to a valid account (or install the same authlib-injector + auth server as the host); verify with their own `latest.log` afterwards.
