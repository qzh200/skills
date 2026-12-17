---
name: zeroclaw-remote-provider-switch
description: 通过 SSH 运维远程 ZeroClaw daemon：切换 LLM provider/model、经 CLI 加密存储 API key、安全删除 agent（配置/工作区/数据库/备份），并重启验证。
---

# 远程 ZeroClaw 运维：切换 Provider 与删除 Agent

## 适用场景
- 远程主机以 systemd 运行 `zeroclaw daemon`，需要把 agent 从旧 provider 切换到新 provider/model。
- 需要彻底删除某个 agent，包括配置段、工作区、数据库残留与历史备份。
- 涉及加密 api_key、TOML 配置手术、级联引用与重启验证。

## 0. 侦察
```bash
ssh H 'zeroclaw --version; systemctl cat zeroclaw | grep ExecStart; systemctl is-active zeroclaw'
ssh H 'zeroclaw providers | head -60'
ssh H 'grep -n -E "model_provider|\[providers" <config-dir>/config.toml'
```
先确认实际配置目录：以 `systemctl cat zeroclaw` / 进程参数中的 `--config-dir` 为准；`~/.zeroclaw` 只是默认目录，未必是运行中实例的配置目录。
Provider 段结构通常为 `[providers.models.<family>.<alias>]`，agent 通过 `model_provider = "<family>.<alias>"` 引用。

## 1. 先验证新 API key
在改配置前用官方端点验证 key 与模型名：
```bash
ssh H 'curl -sS https://<provider>/models -H "Authorization: Bearer $KEY" | ...'
ssh H 'curl -sS https://<provider>/v1/chat/completions -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" -d "{\"model\":\"<model>\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}],\"max_tokens\":5}"'
```
- 以实时 `/models` 为准，不要假设模型别名一定存在或能力固定。
- 注意不同模型对推理档位和视觉输入的支持差异，按实测能力填写。

## 2. 通过 CLI 创建并填充 provider（不手写密钥）
`config set` 会把密钥加密为 `enc2:` 形式并依赖 `<config-dir>/.secret_key`；直接写明文到 TOML 是错误做法。
```bash
Z='zeroclaw --config-dir <config-dir>'
$Z providers create models <family> <alias>
$Z config set providers.models.<family>.<alias>.model <model> --no-interactive
$Z config set providers.models.<family>.<alias>.api_key "$KEY" --no-interactive
$Z config set providers.models.<family>.<alias>.vision true --no-interactive
$Z config set providers.models.<family>.<alias>.context_window <n> --no-interactive
$Z config set providers.models.<family>.<alias>.timeout_secs <n> --no-interactive
$Z config set agents.<alias>.model_provider <family>.<alias> --no-interactive
$Z config set multimodal.vision_model_provider <family>.<alias> --no-interactive
$Z config set multimodal.vision_model <model> --no-interactive
```
注意事项：
- 漏掉 `--config-dir` 会静默写入默认目录并“成功”，务必用 grep 检查真实配置文件；误生成的默认文件可恢复为最小合法模板或删除。
- agent 别名含点等非法字符时 `config set` 可能拒绝，这类非密钥字段可直接在 TOML 中编辑。
- `config get` 对某些字段可能报 Unknown property，以 `models status` 与文件内容为准。

## 3. 移除旧 provider 段
先备份：`cp -a config.toml config.toml.bak.<tag>.$(date +%Y%m%d_%H%M%S)`。
按 TOML section 删除 `[providers.models.<old>.<alias>]` 及关联的 `[cost.rates...]`、空父表 `[providers]`/`[providers.models]`/`[providers.models.<family>]`，重写 `model_provider` 引用和过时注释。完成后 `grep -i <oldfamily> config.toml` 应为空。

## 4. 删除 agent
```bash
$Z agents delete "<alias>" --dry-run   # 列出硬引用阻塞项
$Z agents delete "<alias>" --yes       # 级联清理受管状态
```
- 常见阻塞是 `agents.<alias>.channels = ["chan.x"]`：改为 `[]` 后必须 **重启 daemon** 再重试，因为删除校验读取运行中进程的已加载配置。
- 工作区可能残留空目录，需 `rmdir`；清理因此孤立掉的 `[channels.<chan>]`、`[peer_groups.<group>]` 段。
- 数据库行不会级联删除：
  1. 停止服务并备份 DB。
  2. 用 `sqlite3` 删除 `sessions`、`session_metadata` 等表中匹配该 agent 前缀的行；若使用 external-content FTS5，执行 `insert into sessions_fts(sessions_fts) values("rebuild")`。
  3. 删除 `brain.db` 中 `agents`/`memories` 关联行（注意 `memories` 通过 `agent_id` 关联）。
- 验证：`agents list`、目录 `<config-dir>/agents`、配置 grep、服务日志中的 Agents/Channels 列表只含保留项。

## 5. 清理日志与历史备份
先停 daemon（运行中会重建或占用 trace/SQLite 文件）。盘点 `du -sh <config-dir>/data/state` 与备份文件后删除：
- 历史 `config.toml.bak.*` / `*.backup`
- `data/state/runtime-trace*`（主日志，临时文件常占主要空间）
- 数据库备份文件与整目录历史备份
保留成本账本类文件与状态文件。确认 `find ... -name "*bak*" -o -name "*.backup"` 为空。systemd journal 单独由 `journalctl --vacuum-time` 管理。

## 6. 重启并端到端验证
```bash
ssh H 'systemctl restart zeroclaw; sleep 4; systemctl is-active zeroclaw'
ssh H 'journalctl -u zeroclaw -n 15 --no-pager | grep -E "Model:|error"'
ssh H 'zeroclaw --config-dir <config-dir> models status'
```
daemon 占用数据目录时直接跑 `zeroclaw agent` 可能被拒绝（或 webhook 需要配对令牌）。要验证加密密钥可解密并完成调用，可复制 `config.toml` 与 `.secret_key` 到临时目录做一次性试跑，期望得到模型回复后删除临时目录：

```bash
ssh H 'mkdir -p /tmp/zc-verify && cp <config-dir>/config.toml <config-dir>/.secret_key /tmp/zc-verify/ && \
  timeout 150 zeroclaw --config-dir /tmp/zc-verify agent -a <alias> -m "reply OK"; rm -rf /tmp/zc-verify'
```

## 常见坑
- 不带 `--config-dir` 操作导致改错配置文件。
- 明文写 api_key，绕过 CLI 加密。
- 删 agent 前改了 channels 却没重启 daemon，删除持续报旧引用。
- 只删配置不清理 DB 与备份，造成残留数据或信息泄露。
- 清理前未停服务或未备份，trace/DB 文件被重建或损坏。
