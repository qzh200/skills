---
name: ipscan-xray-kernel
description: "Use when changing ipscan's Xray-core integration: kernel download/update, node→Xray config generation, per-node SOCKS routing, kernel-backed latency/speed/Google-region checks, scoring rules, or score readiness."
---

# ipscan Xray kernel integration

App: `E:/ip_scan`. Measurements go through a downloaded Xray-core binary; no built-in proxy client remains. Only Xray-expressible nodes are listed.

## Layout
- `internal/kernel/manager.go` — release discovery, asset naming, SHA256 from `.dgst`, zip extraction, `xray version` validation, atomic replace, cache `<UserCacheDir>/ipscan/kernel`, status + `OnChange` wake.
- `internal/kernel/config.go` — `model.Node` → Xray outbound; `nodeKey` = sha256 of canonical outbound JSON; exported `Validate` is the single support check; `vlessEncryption` validates the user-level encryption string.
- `internal/kernel/runtime.go` — one SOCKS inbound per node on 127.0.0.1, routing `inboundTag → outboundTag`; `Manager` doubles as `tunnel.Tunnel`.
- `internal/tunnel` — `Tunnel{Dial, Supports}`, `ErrNotReady`, `ErrUnsupported`.
- `probe.Prober.Tunnel`, `speedtest.Client.Tunnel`, `google.Lookup.Tunnel`.
- `internal/subscription` — parsers call `kernel.Validate(node)` and skip unsupported nodes into `Document.Warnings`.

## Supported node set
- vmess, vless (flow + `mlkem768x25519plus` encryption), trojan, shadowsocks (AEAD/2022), socks5, http.
- tcp, ws, grpc, httpupgrade, xhttp, kcp; none/tls/reality.
- Rejected: ssr, hysteria2, tuic, SS+SIP003, h2/quic, trojan without TLS, vision without TLS/REALITY, bad uuid/reality key/SS method/encryption.

## Hard-won facts (Xray 26.x)
- **SOCKS success is not a connection signal.** Xray answers the local SOCKS request in ~0.2 ms before the node's upstream works; a dead node then EOFs on the first byte. `probe.sampleLatency` must complete a TLS handshake (`tlsRoundTrip`, `InsecureSkipVerify`) on the tunnelled stream and time that; failure = lost sample; all-failed = `节点不可用`.
- Kernel latency budget: `Options.Timeout` 5 s, each tunnelled sample 10 s (`kernelLatencyTimeout`). Real nodes 0.5–4 s; 3 s produced false “不可用”.
- VLESS encryption must be forwarded verbatim (`encryption=mlkem768x25519plus.<native|xorpub|random>.<1rtt|0rtt>.<key>`); `pqv` is not a kernel field.
- One bad node kills the whole config (trojan w/o TLS, vision w/o TLS, bad uuid/key/method) — reject in `buildOutbound`.
- REALITY needs `serverName`. h2/quic removed. Windows spawn hides the window.

## Google region (product wants Google's service region)
- `internal/google`: `GET https://www.google.com/searchdomaincheck?format=domain&type=chrome` through the node → `.google.com.hk` / `.google.co.kr` / `.google.com` (11–14 bytes). `Parse` maps suffix → code (`uk`→GB, bare `.google.com`→US). Verified equal to YouTube's `"GL":"XX"` on HK/KR/TW/US/JP/SG.
- **Robustness (why “查询失败” happened):** slow CDN exits need 10–16 s; a single 20 s timeout left 14/24 failures. Now: 30 s per-node budget, 20 s per attempt, one retry with a fresh stream on TLS/read timeout; 3xx handled by reading the country domain out of `Location` (`domainFromLocation`). Result on the same 24-node subscription: 10/24 → 20/24; the rest were genuinely broken (IPv6-only resets, one CDN EOF).
- UI shows Chinese names (`screen.countryName` via `x/text/display`, strips `中国`/`特别行政区`), sort/search use the name, detail shows `中文名（代码）`.

## Scoring (probe/score.go `Result.Evaluate(n, Extras)`)
- Base 92; latency 0/−5/−12/−22/−35/−50; jitter 0/−5/−12/−20; loss −45×; TLS fail −10 / cert unverified −8; proxy flag −8; Google region CN −30; residential +8, mobile +4; speed ≥1 MB/s +5, <1 −10 (unmeasured 0). Clamp 1–100; grades 85/70/50.
- `SpeedQualifiedMBps = 1.0` is the only threshold (`probe.Qualified`); detail shows 合格/未达标, list colours the number.
- **Readiness gate:** `Row.ScoreReady` = `GeoDone && !GoogleBusy`. The UI shows `计算中…` until both the IP-registry enrichment and the Google-region attempt are done; region/speed re-run `scoreRow` (which re-calls `Result.Evaluate`). `Summarize` counts only ready rows for Healthy/AvgScore/SubscriptionScore, while Reachable/AvgDelay count every probed row. `Stop` sets `GeoDone` and scores partial rows.
- `Stats.SubscriptionScore` = mean score over ready rows, unreachable = 0; 4th stat card is “订阅评分”.
- Score tests pin every weight (`internal/probe/score_test.go`); screen fixtures must go through the same calculation now that the app recomputes — hardcoded fixture scores are overwritten.

## Verification
- `go test ./...`, `go vet ./...`, `go build -trimpath -ldflags="-s -w" -o ipscan.exe ./cmd/ipscan`.
- Config check: `xray run -test -config cfg.json`.
- Real scan: `scan.New()` + `Geo = probe.NewGeoChain()` + `Prober.Tunnel = core`, then `google.Lookup` per reachable node + `Result.Evaluate`.
- UI snapshots `%TEMP%\ipscan-*.png`; `ipscan-sort.png` shows 订阅评分, `ipscan-speed.png` the 合格 badge.

## Pitfalls
- `Manager.wake` on every status change; final “就绪” must not be swallowed.
- `Manager.Close` stops the runtime; cancel the startup download context first.
- TLS/DNS probing stays direct; only latency/speed/region go through the kernel.
- Never `taskkill /IM xray.exe` — the user runs v2rayN's core. Identify by `Get-CimInstance Win32_Process` command line and kill only ipscan's cache-dir instance.
- Trial subscriptions include pseudo-nodes (`剩余流量：…`, `套餐到期：…`) on the same CDN host; they parse as nodes and probe as dead.
- Fixtures need real-shaped UUIDs and 32-byte base64url REALITY keys.
- `go build ./dir` writes `dir.exe` on Windows; a source dir named like the binary breaks `./name`.
