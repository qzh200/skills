---
name: network-node-inspector
description: 构建或维护 Go 桌面端订阅节点质检工具（解析订阅、节点测速/延迟、地域与 Globalping 多地点探测、Anycast 识别、单节点复检与打包发布）。
---

# Go 桌面订阅节点质检工具

适用于基于 Go 原生 GUI（如 Onevra / MyGo 一类即时模式 UI）的节点质量检测应用：粘贴订阅链接，解析节点，测量连接质量并按表格展示。

## 架构分层（保持单向依赖）

```
cmd/<app>       窗口与依赖装配，嵌入图标并设置窗口图标
internal/model  节点模型、国家前缀解析与排序名；不依赖 UI
internal/flags  内嵌国家/地区旗帜资源
internal/subscription  拉取订阅 + 格式识别 + URI/Clash/Xray/sing-box 解析
internal/probe  DNS/TCP/TLS 探测、评分、IP 归属地查询
internal/remote 第三方多地点探测（如 Globalping）与 Anycast 判定
internal/scan   工作池、结果有序输出、地理信息补全、进度
internal/app    状态机 + 异步任务 + 汇总；不绘图
internal/screen 纯绘制层，由 app 快照驱动
```

约束：核心层（app/scan/probe）不得 import UI 框架；所有网络请求都经由 app 的异步任务发出，便于取消与代次（gen）保护。

## 订阅与探测要点

- 格式识别顺序：JSON → Clash YAML（`proxies:`）→ base64（容忍空白与 76 列换行）→ URI 列表。
- 本地探测：多次 TCP 采样 + TLS 握手/证书；纯 QUIC 节点标记为 UDPOnly/未探测。
- 归属地：批量查询 API 时确认 `query` 字段在请求字段列表中；失败走备用 HTTPS 源。
- 取消/重入：异步任务用递增代次（gen）防旧结果覆盖；Load/Reprobe/Stop 都要清理忙碌标记；取消路径不要遗留错误信息。
- 多地点探测（Globalping 类）：POST 创建测量后轮询至 finished，丢失率 = (total-rcv)/total；注意接口限流（如 429/小时级配额）。

## Anycast / 就近边缘识别

多地点 Ping CDN/Anycast 节点时，各探测点会命中本地边缘，出现物理上不可能的 1–2ms 延迟。

- 利用探测点经纬度计算大圆距离 ≥ 2500 km 的探测点对，RTT 下限 = 2·km/200 ms（光纤约 200 km/ms）。
- 若两者 RTT 之和 < 0.8 × 下限，判为共享边缘并标记，不计入中位数/最小值/最大值。
- 全部共享边缘时中位数置 0，界面显示“边缘”而非虚假毫秒数。

## 旗帜与国家前缀

- Windows Segoe UI Emoji 不渲染国旗，会退化为两字母；不要用 emoji 旗帜。用内嵌 PNG 旗帜 + 名称前缀解析。
- 前缀解析先剥离前导零宽/格式字符（`unicode.Cf`，如 ZWSP、BOM），再匹配两位字母或区域指示符，再跳过分隔符（空格、NBSP、全角空格、零宽、`| - / · : _ ~ , 、`），余下部分以大写或非拉丁字符开头才接受；`uk` 映射为 `gb`。失败时返回清理后的名称。
- 图片按短边定高时，必须**同时指定宽和高**（`width = height * w/h`），否则单轴尺寸会拉伸填满剩余宽度，白底旗帜看起来像空白条。

## 单节点复检与行上下文菜单

- 复检只重测单行：置该行忙碌标记，调用扫描器处理单节点，只写回该行；共用主代次，后发起的 Load/Reprobe 优先；另一行开始时取消前一个并清空所有忙碌标记。
- 进度回调传 no-op 函数而非 nil，避免测试扫描器直接调用 progress 崩溃。
- 详情页与表格中用完成态/忙碌态区分，旧结果保留到新结果写回。
- 右键菜单需把行与菜单绑定在同一 key；按状态禁用不可用项（如无原始链接时的“复制链接”）。

## 下载测速（可选、默认关闭）

- 独立 speedGen + cancel，启动新测速取消旧的；Load/Reprobe/Stop 清空测速状态。
- 内置最小协议客户端（Trojan、SS AEAD、VLESS 等）通过代理流连接测速端点，报告下载速率与连接耗时；不支持的协议明确报“暂不支持”，绝不伪造数字。
- 常见协议坑：Shadowsocks AEAD 加解密对称（测试可复用为假服务端），`Seal` 的 dst 不要与明文重叠；VLESS 先写端口再写地址；101 升级后不要关闭 resp.Body；按测量上下文设置流超时。
- 协议正确性优先用本机假节点 + httptest 目标验证，避免依赖外网/代理环境影响判断。

## UI 与表格宽度

- 表格宽度 = `max(960, 窗口宽 - 页面留白 - 卡片边框 - 12px 滚动条槽)`；即时模式 UI 的滚动条常**覆盖**在内容上，缺少右侧槽位会遮住最后一列。
- 记住用户拖拽列宽的状态可能覆盖布局计算：每次构建前把列宽按容器宽度缩放、按各列最小宽度钳制、余量分给有余量的列；只允许纵向滚动。
- 过滤/统计要共享同一次 base 行计算，避免每帧重复过滤排序造成大量分配；排序缺失值放最后，搜索匹配原始名称。
- 反 AI 味 UI：克制配色、清晰层级、补齐空状态/错误态/加载态，不堆砌动效与 emoji。

## 打包与发布检查

- 交叉编译：`GOOS=... GOARCH=... CGO_ENABLED=0 go build -trimpath -buildvcs=false -ldflags="-s -w" -o dist/bin/<app>-<os>-<arch>[.exe] ./cmd/<app>`；构建产物写入仓库内临时目录而非跨文件系统映射的 /tmp。
- 用脚本打包（Windows zip / Unix tar 保留可执行位），附 README、LICENSE 与 `SHA256SUMS`（裸文件名）。
- Linux 二进制依赖系统 GTK/WebKit 包，在 README 说明；macOS 未签名需提示去 quarantine；未实际验证的平台如实标注。
- 发布前先推送默认分支或显式指定 `--target <sha>`，再创建 release；上传后检查资产列表并下载校验哈希。
- 提交前运行格式化与相关测试，按主题选择性提交，不夹带临时脚本/产物。
