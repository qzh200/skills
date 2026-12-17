---
name: viper-acer-service-maintenance
description: 维护硬件厂商控制中心程序与后台服务集成（以 Acer 控制中心为例）：诊断设备查询失败、用回退策略读写灯光/模式、卸载官方厂商应用并安全发布修复包。
---

# 硬件控制中心服务维护（Acer 示例）

适用场景：Go + GUI 的第三方控制中心（如 Acer 控制中心类工具）通过本地服务读写硬件状态；需要诊断 `GET_CONNECTED_DEVICE` 等查询失败、清理官方厂商应用、生成可分发 ZIP 包。

相关技能：`windows-bat-crlf-and-ps1-bom`（bat CRLF / ps1 BOM）、`go-windows-gui-console-icon`（windowsgui + .syso 图标）。

## 1. 本地服务协议（Acer 示例）

- TCP `127.0.0.1:46933`，帧 = `ACER` + uint32 LE packet id + JSON `{Function, Parameter}`；响应为单个 JSON 对象，`result:"0"` 表示成功。
- packet id：0 初始化/能力，10 显示器，20 读数据，30 `GET_CONNECTED_DEVICE`，40 效果，100 写设置。
- 部分服务版本会对 packet 30 永久返回 `result:"1"`，而 packet 20 的 `LIGHTING` 正常。设备 slot 0 为全局模式（效果/速度/方向/亮度/颜色），slot 1..N 为分区 `LEDs`。
- **结论**：读状态与写后校验不要依赖设备列表；读取失败时回退到按 slot 0/1 构建设备模型（`lightingFrom`），校验也基于返回载荷（`verifyLightingFromPayload`）。设备查询可能还要求厂商灯光服务在运行；安装脚本应启动相关服务（如 `AASSvc` 与 `AcerLightingService`）。

只读探测示例（不改状态）：

```bash
python - <<'EOF'
import socket,struct,json
def ask(s,p,b):
    s.sendall(b"ACER"+struct.pack("<I",p)+json.dumps(b,separators=(',',':')).encode())
    s.settimeout(5); buf=b""; d=0; st=False; ins=False; esc=False
    while True:
        c=s.recv(1)[0]; buf+=bytes([c])
        if ins:
            if esc: esc=False
            elif c==0x5c: esc=True
            elif c==0x22: ins=False
            continue
        if c==0x22: ins=True
        elif c==0x7b: d+=1; st=True
        elif c==0x7d:
            d-=1
            if st and d==0: return buf.decode()
s=socket.create_connection(("127.0.0.1",46933),5)
print(ask(s,30,{}))
print(ask(s,20,{"Function":"LIGHTING","Parameter":{"device":0}}))
EOF
```

另提供只读的端到端探测子命令（如 `go run ./cmd/agcheck machine`）便于排障。

## 2. 卸载官方厂商应用（PredatorSense 示例）

先用 `Get-AppxPackage -AllUsers`、注册表 Uninstall 键（HKLM / HKLM WOW6432Node / HKCU）枚举实际标识，**核实后再删，不要硬编码版本**。常见类型：

- Appx 包：`Get-AppxPackage -AllUsers <name>` 后 `Remove-AppxPackage -AllUsers`，并用 `Get-AppxProvisionedPackage -Online` 去预置。
- Burn bundle：注册表 `QuietUninstallString`（形如 `"...\Package Cache\{...}\X.exe" /uninstall /quiet`），用 `Start-Process` 执行并等待结束。
- MSI：按 `DisplayName -like '<VendorApp>*'` 找到 ProductCode 后 `msiexec /x {code} /qn /norestart`（1605 = 已不存在，3010 = 需重启）。
- 卸载脚本始终支持 `-DryRun`；不要删除本工具自己的服务/驱动，但要警告官方卸载可能移除它们、重跑安装脚本可恢复。
- 启动器 bat 保持纯 ASCII（`chcp 65001` 下含多字节字符的 bat 易被 cmd 误解析），中文提示由 PowerShell 输出。

## 3. 发布与环境注意

- 发布流程：打包脚本 → `dist/<app>`（bin + 官方驱动 + 模板脚本）→ ZIP 根目录直接放文件（不套一层文件夹）；打包后回读检查 bat 为 CRLF、中文文件名完好、模板脚本与产物逐字节一致。
- MSYS/Git Bash 调 `cmd.exe /c` 需 `MSYS_NO_PATHCONV=1` 且引号易损坏；测试批处理时用 ASCII 命名的副本或包装 bat。
- Windows PowerShell 5.1 无 BOM 时按 ANSI（中文系统 GBK）解码，含中文的 `.ps1` 必须带 UTF-8 BOM；`.bat` 必须 CRLF 并在 `.gitattributes` 标记 `eol=crlf`。详见 `windows-bat-crlf-and-ps1-bom`。
- 修改服务/驱动安装卸载逻辑后，用 shim 方案隔离验证，不直接改动系统状态。
