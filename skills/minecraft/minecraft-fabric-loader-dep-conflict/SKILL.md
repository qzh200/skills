---
name: minecraft-fabric-loader-dep-conflict
description: 修复 Fabric 整合包“Incompatible mods found”与升级 Fabric Loader：从日志定位真实 HARD_DEP 根因、排除连带误报、离线验证版本谓词、同步实例 JSON 与整合包清单、安全替换模组 jar
---

# Fabric 依赖冲突与 Loader 升级

## 适用场景
HMCL/其他启动器管理的自包含 Fabric 实例（`versions/<instance>/`）启动时报 `Incompatible mods found` / `Mod resolution failed`，或需要把 Loader/mixin 版本升到满足某模组要求。

## 关键路径
- 实例目录 `versions/<instance>/`：实例 JSON（Loader 与 sponge-mixin 版本各出现两次）、`mods/`、`logs/latest.log`、`config/`、`.fabric/processedMods/`。
- 版本块放实例 JSON 内（`inheritsFrom: null` 时），不是单独的原版 profile。
- Loader 正式库清单不要凭记忆猜，从元数据获取：
  `curl -s "https://meta.fabricmc.net/v2/versions/loader/<mc>/<loader>/profile/json" | jq -r '.libraries[].name'`
  （含 asm、sponge-mixin、fabric-loader 的精确版本）。

## 步骤
1. **先看本次日志，找根因**
   - `head -40 logs/latest.log` 确认 `Loading Minecraft X with Fabric Loader Y`（运行时实际用到的 Loader）。
   - grep `Immediate reason|HARD_DEP|Fix:|Incompatible`。
   - `Immediate reason: [HARD_DEP_NO_CANDIDATE <mod> ... depends fabricloader @ [>=X]]` 才是根因；`Reason:` 里可能混有求解器连带列出的无关模组，不要逐个去修。
2. **不启动游戏枚举模组元数据**
   - 单包：`unzip -p mods/X.jar fabric.mod.json | jq -r '.id,.version,(.depends|tostring),(.breaks|tostring)'`（文件头可能带 BOM，先 `tr -d '\357\273\277'`）。
   - 全量扫 `depends.fabricloader`：遍历 `mods/*.jar` 输出 `版本范围 | jar 名` 后去重。
   - “包装器”模组（如多版本合并 jar）在 `fabric.mod.json > jars` 里列多个分支，每个分支有自己的 `minecraft` 范围；不匹配游戏版本的分支常作为连带项出现在报错里。`unzip -Z1` 查 `META-INF/jars/`，取匹配游戏版本的内层 jar 分析；`.fabric/processedMods/` 可看出成功启动时选中了哪个分支。
3. **离线验证版本谓词**（避免误报）
   - 用实例 `libraries/net/fabricmc/fabric-loader/<ver>/fabric-loader-<ver>.jar` 写一个小 Java 主类调用 `Version.parse` + `VersionPredicate.parse(p).test(mc)`，`javac`/`java -cp` 运行。
   - 数组形 `depends` 值要先 `join(" ")` 展平；直接 `jq tostring` 得到 `[">=x"]` 会解析成功但恒为 false。
   - 只能看到顶层 jar：内层 jar 里的 id 显示 MISSING 属正常，忽略。
   - 升级前确认没有模组给 `fabricloader` 设上界（如 `<0.20`）。
4. **三处同步升级 Loader**
   - 备份实例 JSON；替换其中两处 loader 版本与对应 sponge-mixin 版本。
   - 同步 `modpack.cfg`、`modrinth.index.json` 中的 `"fabric-loader"` 字段。
   - `jq -e .` 校验三个 JSON；确认对应 library jar 已存在。
5. **启动器内存缓存陷阱**
   - 启动器打开时编辑实例 JSON **不生效**：下次启动复用内存中的 Version 对象，日志字节级不变。用启动器自身日志中 `Launched process` 的 classpath 核对实际加载的 `fabric-loader-*.jar` 版本。
   - 解决：完全退出启动器（含托盘）后重开再启动。
   - 不要尝试从启动器日志里复刻命令行直接 `javaw` 启动，日志已转义路径且可能无输出；让用户从启动器启动。
6. **安全替换模组 jar**
   - 先备份旧 jar 到 `mods-backup/`，再放入新 jar。
   - 同步 `modpack.cfg`（`.manifest.files`）与 `modrinth.index.json`（`.files`）里的 path/sha1/sha512/URL/fileSize，`jq -e .` 校验。
   - 用谓词工具验证新包自身 `depends`；确认旧版缺失的类已存在于新包（`unzip -Z1 new.jar | grep <class>`）。
   - 改 `mods/` 不需要重启启动器；只有改版本 JSON 才需要。
   - 无 CurseForge API key 时可用 `mediafilez.forgecdn.net/files/<id/1000>/<id%1000>/<filename>` 对 sha1；Modrinth 用 `api.modrinth.com/v2/project/<slug>/version`。
7. **新日志确认成功**
   - grep `Fabric Loader|Loading [0-9]+ mods|Incompatible mods found|Mod resolution failed|Setting user|Game took`：新版本 Loader、模组正常加载、无依赖失败、进入世界。

## 常见坑
- 报错里的连带模组（Reason 列表）不要追；只修 Immediate reason。
- `logs/latest.log` 每次启动被覆盖；需保留上一次日志时先备份。
- 已知良性日志（配置插件入口点缺失、Realms 网络失败、mixin 主动让位、可选集成类缺失、非语义化版本警告）不要当故障修。
- 观察用户重启：轮询 `latest.log` 修改时间，新内容出现后提取关键行，不要阻塞等待。
