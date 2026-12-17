---
name: windows-maven-redis-sentinel-triage
description: "Run Maven on this Windows box (patched mvnw/mvnw.cmd, Git sh quirks) and triage Spring Boot Redisson/Sentinel context-load failures with raw RESP probes."
---

# Windows Maven + Redis Sentinel triage

## When
`./mvnw` or `./mvnw.cmd` aborts, system `mvn` says "The JAVA_HOME environment variable is not defined correctly" on this box (Git Bash, `uname` = `Windows_NT`), or a `@SpringBootTest` fails with `Failed to load ApplicationContext` caused by Redisson/Redis.

## 1. Wrapper facts on this box (mvnw / mvnw.cmd already patched in E:/jedis-demo)
- `./mvnw` runs under `C:\Program Files\Git\bin\sh.exe`, whose `uname` prints `Windows_NT` (not MINGW), `HOME` is unset, and PATH is Windows/semicolon form.
- That sh does **not** understand `:`-separated Unix PATH: `PATH="/c/java/store/17/bin:/usr/bin"` makes `command -v java` return empty. Windows-form `PATH="C:\java\store\17\bin;C:\Windows\system32"` works.
- A Windows JDK has `java.exe`, so `[ -x "$JAVA_HOME/bin/java" ]` is false. Maven's distribution `bin/mvn` checks exactly that path, so it rejects both `C:\...` and `/c/...` JAVA_HOME.
- Fix pattern applied to `mvnw`: treat `Windows_NT` as Windows; derive `HOME` from `USERPROFILE`; accept `bin/java.exe` for the wrapper's own checks; before `exec`, prepend `cygpath --path --windows "$JAVA_HOME/bin"` using the separator the current PATH already uses (`;` if PATH contains one, else `:`), then `unset JAVA_HOME` so Maven's script finds `java.exe` on PATH.
- `mvnw.cmd`: before calling Maven, if `%JAVA_HOME%\bin\java.exe` is missing (e.g. Git Bash exported `/c/java/store/17`), warn on stderr and clear `JAVA_HOME`; Maven then falls back to `java.exe` on PATH.
- Wrapper caches two distributions with different hash schemes: shell wrapper uses its own hash dir (e.g. `987df3ef`), PowerShell/.cmd uses SHA-256 (e.g. `0533dd77…`). Duplicate ~10 MB is expected; both work.

## 2. Bypass Maven entirely if the wrapper is still broken
```bash
java -cp 'C:/maven/boot/plexus-classworlds-2.9.0.jar' \
  -Dclassworlds.conf=C:/maven/bin/m2.conf \
  -Dmaven.home=C:/maven \
  -Dmaven.multiModuleProjectDirectory=<project> \
  org.codehaus.plexus.classworlds.launcher.Launcher -B test
```
Adjust the classworlds jar from `ls /c/maven/boot`.

## 3. Read the real cause, not console noise
Console may show ANSI color garbage. Use `target/surefire-reports/*.txt` or the `Caused by` tail.

Classic chain: `RedisConnectionException: Unable to connect to Redis server: <host>:<port>` → deeper `ERR invalid password` (data-node password wrong) or `NOAUTH Authentication required` (no password configured).

## 4. Probe Sentinel/Redis without clients
Python sockets + inline RESP (no redis-cli needed):
- `SENTINEL get-master-addr-by-name <master>`
- connect to master: `AUTH <pw>` then `PING`
- Sentinel may have **no** password (`ERR Client sent AUTH, but no password is set`) while data nodes require one.

Checklist when both Spring Data Redis (`RedisTemplate`) and Redisson are used:
1. `RedissonConfig`: `.setPassword(...)` = **data node** password; set `.setSentinelPassword(...)` only if sentinel actually has auth.
2. `application.yml`: `spring.data.redis.password`, `database`, `sentinel.master`, `sentinel.nodes` must exist; otherwise `RedisTemplate` silently targets `localhost:6379`.
3. Success logs: `master: ... added`, `slave: ... added`, `sentinel: ... added`, `connections initialized for ...`.
4. Passing test prints the serialized value, e.g. `Person(name=Tom, age=18)`.

## Notes for E:/jedis-demo
Lab sentinel `192.168.220.128:26379` has no password; master is `192.168.220.128:6382` with data-node password `123456`; slaves 6380/6381. `application.yml` and `RedissonConfig.java` are the source of truth.
