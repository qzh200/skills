---
name: zeroclaw-remote-provider-switch
description: "Operate a remote ZeroClaw daemon over SSH: switch LLM provider/model (e.g. Mistral→DeepSeek official) and fully delete an agent (config sections, workspace, DB rows, restart+verify); covers config-dir pitfalls, encrypted api_key via CLI, TOML section surgery, cascade blockers, and log/backup purge."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-05T13:22:32.466Z
  updated: 2026-12-05T13:33:02.732Z
  sessions:
    - 01a2464f-986c-7616-879c-dbddca811eca
  projects:
    - C:\Users\25630\AppData\Local\Temp
---

# Remote ZeroClaw: provider/model switch, agent deletion, cleanup

Applies to hosts running `zeroclaw daemon` under systemd (e.g. Debian VPS via `ssh <alias>`, 0.9.0).
Always find the real config dir first: `systemctl cat zeroclaw` / `ps aux | grep zeroclaw` → `--config-dir` (on these boxes: `/etc/zeroclaw`). `~/.zeroclaw` is the default bash-CLI dir, NOT the live config when the unit passes `--config-dir`.

## 0. Recon
```bash
ssh H 'zeroclaw --version; systemctl cat zeroclaw | grep ExecStart; systemctl is-active zeroclaw'
ssh H 'zeroclaw providers | head -60'            # bare cmd lists 80 supported provider families
ssh H 'grep -n -E "model_provider|\[providers" /etc/zeroclaw/config.toml'
```
Provider section shape: `[providers.models.<family>.<alias>]`, agents reference `model_provider = "<family>.<alias>"`.

## 1. Validate a new API key before touching config
```bash
ssh H 'curl -sS https://api.deepseek.com/models -H "Authorization: Bearer $KEY" \
  | python3 -c "import sys,json;[print(m[\"id\"],m.get(\"context_window\"),m.get(\"input_modalities\")) for m in json.load(sys.stdin)[\"data\"]]"'
ssh H 'curl -sS https://api.deepseek.com/v1/chat/completions -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" -d "{\"model\":\"deepseek-flash\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}],\"max_tokens\":5}"'
```
Lessons: official catalogs may lack familiar ids — `deepseek-chat` is an alias resolving to `deepseek-flash`; check live `/models` rather than assuming names. DeepSeek V4.x effort levels: low/high/max (no medium); `deepseek-flash` accepts images, `deepseek-v4-pro` is text-only.

## 2. Create + fill the provider section via CLI (never hand-write secrets)
`zeroclaw config set` encrypts secrets to `enc2:` using `<config-dir>/.secret_key`; plaintext api_key in TOML is wrong.
```bash
Z='zeroclaw --config-dir /etc/zeroclaw'
$Z providers create models deepseek main                  # creates [providers.models.deepseek.main]
$Z config set providers.models.deepseek.main.model deepseek-flash --no-interactive
$Z config set providers.models.deepseek.main.api_key "$KEY" --no-interactive
$Z config set providers.models.deepseek.main.vision true --no-interactive
$Z config set providers.models.deepseek.main.context_window 1048576 --no-interactive
$Z config set providers.models.deepseek.main.timeout_secs 180 --no-interactive
$Z config set providers.models.deepseek.main.reasoning_effort_passthrough true --no-interactive
$Z config set agents.<alias>.model_provider deepseek.main --no-interactive
$Z config set multimodal.vision_model_provider deepseek.main --no-interactive
$Z config set multimodal.vision_model deepseek-flash --no-interactive
```
Pitfalls:
- Omitting `--config-dir` writes to `/root/.zeroclaw` and "succeeds" silently; verify with grep on the live file, then restore that stray file (`printf 'schema_version = 4\n\n[tools]\noptional = ["*"]\n'`).
- `config set` fails for agent aliases containing dots (`agents.Deliverer.w...` → "alias 'Deliverer' must start with a lowercase letter"): patch that line in TOML (plain string, not a secret).
- `config get providers.models.<family>.<alias>.model` may say "Unknown property" even though `set` works — trust `models status` / file contents.

## 3. Remove the old provider block
Back up first: `cp -a config.toml config.toml.bak.<tag>.$(date +%Y%m%d_%H%M%S)`.
Section-wise strip with python (drop `[providers.models.<oldfamily>.<alias>]`, `[cost.rates.providers.models.<oldfamily>..."model"]`, empty parent tables `[providers]`, `[providers.models]`, `[providers.models.<family>]`; rewrite `model_provider = "old.x"` refs and stale comments). Then `grep -i <oldfamily> config.toml` must be empty.

## 4. Delete an agent (config + workspace + DB rows)
```bash
Z='zeroclaw --config-dir /etc/zeroclaw'
$Z agents delete "<alias>" --dry-run      # shows hard references blocking deletion
$Z agents delete "<alias>" --yes          # cascades owned state
```
- Hard-reference blocker is usually `agents.<alias>.channels = ["chan.x"]`. Set it to `[]` in TOML, then **restart the daemon** (`systemctl restart zeroclaw`) before retrying: the delete validates against the running daemon's loaded config, so it keeps reporting the old reference even after the file is fixed.
- `agents delete` empties the workspace but may leave an empty dir: `rmdir` it, plus remove now-orphaned `[channels.<chan>]` and `[peer_groups.<group>]` sections (TOML header-based strip).
- DB rows are NOT cascaded. Stop the service, back up DBs, then clean:
```python
import sqlite3
s=sqlite3.connect("/etc/zeroclaw/data/sessions/sessions.db")
s.execute('delete from sessions where session_key like "qq_deliverer_%"')
s.execute('delete from session_metadata where session_key like "qq_deliverer_%"')
s.execute('insert into sessions_fts(sessions_fts) values("rebuild")')  # external-content FTS5
b=sqlite3.connect("/etc/zeroclaw/data/memory/brain.db")
b.execute('delete from agents where alias="Deliverer.w"')  # memories has agent_id column; check count
```
Verify: `agents list` shows the rest; `ls <config-dir>/agents`; grep config clean; service log `🤖 Agents:` / `📡 Channels:` lines list only survivors.

## 5. Purge logs and historical backups
Stop the daemon first (it recreates/opens trace + SQLite files). Inventory: `du -sh <config-dir>/data/state`, `ls <config-dir> | grep -E "bak|backup"`.
```bash
rm -f /etc/zeroclaw/config.toml.backup /etc/zeroclaw/config.toml.bak.* /etc/zeroclaw/config.toml.v3.backup
rm -f /etc/zeroclaw/data/state/runtime-trace*          # main log; tmp.* files dominate size (1.1G seen)
rm -f /etc/zeroclaw/data/{memory/brain.db,sessions/sessions.db}.bak.*
rm -rf /etc/zeroclaw-back                              # whole historical config/data backup (~700M)
find /etc/zeroclaw /root/.zeroclaw -name "*bak*" -o -name "*.backup"   # must be empty
```
Keep `data/state/costs.jsonl` (cost ledger used for limits) and `memory_hygiene_state.json`. systemd journal entries are separate (`journalctl --vacuum-time=1d` if asked).

## 6. Restart and verify end to end
```bash
ssh H 'systemctl restart zeroclaw; sleep 4; systemctl is-active zeroclaw'
ssh H 'journalctl -u zeroclaw -n 15 --no-pager | grep -E "Model:|error"'
ssh H 'zeroclaw --config-dir /etc/zeroclaw models status'
```
`zeroclaw agent` refuses while the daemon owns `<config-dir>/data`; webhook needs a pair token ("Unauthorized — pair first"). To prove the encrypted key decrypts, run a throwaway copy:
```bash
ssh H 'rm -rf /tmp/zc-verify; mkdir -p /tmp/zc-verify; cp /etc/zeroclaw/config.toml /etc/zeroclaw/.secret_key /tmp/zc-verify/; \
  timeout 150 zeroclaw --config-dir /tmp/zc-verify agent -a <alias> -m "只回复：OK"; rm -rf /tmp/zc-verify'
```
Expect `OK`: config → secret decrypt → provider HTTP → agent loop.
