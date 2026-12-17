---
name: windows-maven-redis-sentinel-triage
description: 在 Windows Git Bash 下运行 Maven（mvnw/mvnw.cmd 的 PATH 与 JAVA_HOME 兼容问题）并排查 Spring Boot 启动时 Redisson/Redis Sentinel 连接失败，使用裸 RESP 探针定位认证与连接问题。
---

# Windows Maven 与 Redis Sentinel 排障

## 适用场景
- Windows Git Bash 下 `./mvnw` 或 `mvnw.cmd` 异常退出，或系统 `mvn` 报 JAVA_HOME 未正确设置。
- `@SpringBootTest` 报 `Failed to load ApplicationContext`，根因是 Redisson / Spring Data Redis 连接 Sentinel 或数据节点失败。

## 1. Maven Wrapper 兼容要点
Git Bash 的 `sh` 可能满足：`uname` 输出 `Windows_NT`、`HOME` 为空、PATH 为 Windows 分号格式。
- 该 sh 不识别冒号分隔的 Unix PATH，`command -v java` 会失败；使用 Windows 形式 PATH（分号分隔）可被找到。
- Windows JDK 下可执行文件是 `java.exe`，`[ -x "$JAVA_HOME/bin/java" ]` 判断为假，Maven 自带脚本会拒绝 `C:\...` 和 `/c/...` 两种 JAVA_HOME。
- 修复 `mvnw`：将 `Windows_NT` 视作 Windows；从 `USERPROFILE` 推导 `HOME`；检查 `bin/java.exe`；`exec` 前按当前 PATH 的分隔符把 `$JAVA_HOME/bin` 加入 PATH，然后 `unset JAVA_HOME` 让 Maven 直接按 PATH 查找 `java.exe`。
- 修复 `mvnw.cmd`：调用 Maven 前若 `%JAVA_HOME%\bin\java.exe` 不存在（如 Git Bash 导出了 `/c/...` 形式），在 stderr 警告并清空 `JAVA_HOME`，回退到 PATH 中的 `java.exe`。
- shell wrapper 与 cmd/PowerShell wrapper 使用不同 hash 算法缓存发行包，两个缓存目录共存属正常。

若 wrapper 仍不可用，可直接启动 Maven 主类（按本机 Maven 安装路径调整）：
```bash
java -cp '<maven-home>/boot/plexus-classworlds-*.jar' \
  -Dclassworlds.conf=<maven-home>/bin/m2.conf \
  -Dmaven.home=<maven-home> \
  -Dmaven.multiModuleProjectDirectory=<project> \
  org.codehaus.plexus.classworlds.launcher.Launcher -B test
```

## 2. 读取真实异常
控制台可能夹杂 ANSI 颜色噪声，优先看 `target/surefire-reports/*.txt` 或堆栈末尾的 `Caused by`。
典型链路：`RedisConnectionException: Unable to connect to Redis server` → 深层 `ERR invalid password`（数据节点密码错误）或 `NOAUTH Authentication required`（未配置密码）。

## 3. 裸 RESP 探测
无需 redis-cli，用 Python socket 发送 inline RESP 即可：
- `SENTINEL get-master-addr-by-name <master>` 获取主节点地址
- 连主节点：`AUTH <password>` → `PING`
- 注意 Sentinel 可能无密码（`ERR Client sent AUTH, but no password is set`），而数据节点需要密码。

## 4. Redisson + Spring Data Redis 共存检查
1. Redisson 配置的 `.setPassword(...)` 是**数据节点**密码；只有 Sentinel 本身开启认证时才设置 `.setSentinelPassword(...)`。
2. `application.yml` 中 `spring.data.redis.password`、`database`、`sentinel.master`、`sentinel.nodes` 必须完整，否则 `RedisTemplate` 可能静默回退到 `localhost:6379`。
3. 成功日志应包含主从/sentinel 已添加及 `connections initialized for ...`。
4. 通过的测试会打印实际序列化的值，确认读写路径真正走通。

## 常见坑
- 只看控制台首行异常会误判为网络不可达，实际是密码或认证配置不匹配。
- 把 Sentinel 密码和数据节点密码混用，导致一边 `NOAUTH`、一边认证失败。
- 在 Git Bash 中直接依赖 Unix 风格 JAVA_HOME，Maven 脚本无法识别；让 wrapper 回退到 PATH 是最稳的做法。
