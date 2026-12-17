---
name: viper-acer-service-maintenance
description: "Maintain the Viper (Acer control center) repo release and Acer service integration: diagnose GET_CONNECTED_DEVICE failures, uninstall official PredatorSense appx/Burn/MSI, and ship the fixed package."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-11T06:54:49.382Z
  updated: 2026-12-11T06:54:49.382Z
  sessions:
    - 01a263ac-e599-7536-8aa4-7b4e72e0e208
  projects:
    - E:\Viper
---

# Viper (Acer control center, E:/Viper)

Go + MyGo GUI. Release flow: `package.ps1` → `dist/Viper` (bin + official driver + `dist_template` scripts) → zip root without folder. CLI `viper`, GUI `viperui`; scripts in `dist_template/`.

Related skills: `windows-bat-crlf-and-ps1-bom` (bat CRLF / ps1 BOM), `go-windows-gui-console-icon` (windowsgui + .syso icon).

## Acer agent protocol facts

- TCP `127.0.0.1:46933`, frame = `ACER` + uint32 LE packet id + JSON `{Function, Parameter}`; response one JSON object with `result` (`"0"` ok).
- Packet ids: 0 init/capability, 10 monitor, 20 get data, 30 `GET_CONNECTED_DEVICE`, 40 effect, 100 set.
- Some service builds answer **packet 30 with `result:"1"` permanently** while packet 20 `LIGHTING` works fine. Device slot 0 = active global mode (effect/speed/direction/brightness/color), slots 1..N = per-zone `LEDs` (e.g. 133 LEDs, effect STATIC).
- Consequence: never make reads or write verification depend on the device list; `internal/machine/lighting.go` falls back to `lightingFrom(0/1)` (`lightingFromPayload`, `verifyLightingFromPayload`). `Lighting()/LightingBrightness()/Backlight()/SetBacklight()/verifyLighting` all have fallbacks.
- `GET_CONNECTED_DEVICE` may also be gated on `AcerLightingService` running; install scripts start both `AASSvc` and `AcerLightingService`.

Probe without changing state:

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

`go run ./cmd/agcheck machine` is the read-only end-to-end probe.

## Uninstalling official PredatorSense

Identities seen on this box (verify, don't assume version):

- Appx: `ULICTekInc.PredatorSenseforNotebook` (5.0.1463.0) → `Get-AppxPackage -AllUsers` + `Remove-AppxPackage -AllUsers`; also deprovision via `Get-AppxProvisionedPackage -Online`.
- Burn bundle "PredatorSense Installer": registry `QuietUninstallString` = `"C:\ProgramData\Package Cache\{...}\PredatorSense5.exe" /uninstall /quiet`; run with `Start-Process`, wait.
- MSIs: "PredatorSense Config" `{96621502-61EC-4961-B7C3-BEB3513F4E59}`, hidden "PredatorSense Prerequisites" `{ACE90D56-859A-44A3-A056-E849735C2A85}`; enumerate all `DisplayName -like 'PredatorSense*'` in HKLM/HKLM WOW6432Node/HKCU Uninstall and `msiexec /x {code} /qn /norestart` (1605 = already gone, 3010 = reboot).
- Implementation lives in `dist_template/UninstallPredatorSense.ps1` + ASCII launcher bat (batch keeps ASCII only: UTF-8 multi-byte bat lines under `chcp 65001` can make cmd misparse; Chinese output comes from PowerShell).
- Always support `-DryRun`; never delete Viper services/drivers in this script — warn that official uninstall may remove them and that re-running the install script restores them.

## Environment notes

- Bash here is MSYS; `cmd.exe /c` needs `MSYS_NO_PATHCONV=1` and quotes survive poorly — test batches via an ASCII-named copy or a wrapper bat.
- Windows PowerShell 5.1 reads GBK without BOM: every `.ps1` with Chinese needs a UTF-8 BOM; batch files must be CRLF and are tracked with `eol=crlf` in `.gitattributes`.
- This box has no `pwsh`; `go test ./...` runs headless in ~10s.
