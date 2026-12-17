# skills

个人可复用的 omp skills 与 agent 定义。仓库规范见 [`AGENTS.md`](AGENTS.md)。

## 目录结构

```
skills/
├── docs-reports/     中文报告/实验报告/DOCX、文档清理、答辩
├── courses/          课程作业与实验（ML、算法、PyFlink 报告见 docs-reports）
├── github/           GitHub 仓库创建/重置/推送、Mermaid 渲染、profile 维护
├── gomoku/           Gomoku/MyGo 引擎、文档、发布打包
├── minecraft/        Minecraft 整合包/存档只读排障
├── ipscan/           订阅质检（Go 桌面应用）
├── litecat/          LiteCat 投影编辑器
├── desktop-apps/     Windows 桌面 UI、Go GUI 图标、发布脚本、Viper
└── dev-tooling/      跨项目提交、清理、Maven/Redis 排障、远程运维
agents/
└── <name>.md         omp 任务 agent 定义（frontmatter: name/description/tools/skills）
```

## 场景索引

| 场景 | skills | agent |
| --- | --- | --- |
| 报告与文档 | `chinese-docx-report-omml`, `cn-course-lab-docx-report`, `cn-docx-report-omml`, `lab-report-debug-prose-cleanup`, `wsl-pyflink-lab-report`, `gomoku-classical-report-docx`, `gomoku-report-defense-qa` | `docs-writer` |
| 课程作业 | `ml-course-assignment-suite`, `pml-experiment-folder`, `suanfa-lab-slide-code-audit` | `course-assistant` |
| GitHub 运维 | `gh-private-repo-push`, `github-mermaid-render-check`, `github-profile-gitascii-maintenance`, `github-profile-repo-reset`, `github-repo-full-reset` | `github-ops` |
| Gomoku/MyGo | `gomoku-az-engine`, `gomoku-classical-engine`, `gomoku-doc-rewrite`, `gomoku-mygo-workflow`, `gomoku-windows-release-packaging` | `gomoku-dev` |
| Minecraft | `mc-save-gamerule-read`, `minecraft-fabric-loader-dep-conflict`, `minecraft-frp-multiplayer-lag-triage`, `minecraft-hot-save-backup`, `minecraft-litematica-schematic-load-diagnosis`, `minecraft-modded-lan-join-crash-triage`, `minecraft-modpack-feature-audit` | `minecraft-triage` |
| ipscan | `ipscan-node-inspector`, `ipscan-proxied-region-check`, `ipscan-xray-kernel` | `ipscan-dev` |
| LiteCat | `litecat-schematic-editor`, `litecat-vanilla-block-models` | `litecat-dev` |
| 桌面应用 | `lobe-mygo-native-desktop-apps`, `go-windows-gui-console-icon`, `windows-bat-crlf-and-ps1-bom`, `viper-acer-service-maintenance` | `desktop-dev` |
| 开发工具链 | `omp-commit-staged-windows-cn-paths`, `strip-comments-docs`, `windows-maven-redis-sentinel-triage`, `zeroclaw-remote-provider-switch` | `repo-maintainer` |

## 使用

每个 skill 是 `skills/<场景>/<name>/SKILL.md`（YAML frontmatter: `name`, `description` + 流程正文）。

omp 的 skill 发现是非递归的 `*/SKILL.md`，两种安装方式任选：

1. 把各场景目录加入 `~/.omp/agent/config.yml`（custom directory 的上一级）：

```yaml
skills:
  customDirectories:
    - E:/skills/skills/docs-reports
    - E:/skills/skills/courses
    - E:/skills/skills/github
    - E:/skills/skills/gomoku
    - E:/skills/skills/minecraft
    - E:/skills/skills/ipscan
    - E:/skills/skills/litecat
    - E:/skills/skills/desktop-apps
    - E:/skills/skills/dev-tooling
```

2. 或平铺复制到用户 skill 目录：

```bash
for d in skills/*/*/; do cp -r "$d" ~/.omp/agent/skills/; done
```

agents 安装：把 `agents/*.md` 复制到 `~/.omp/agent/agents/`（或项目 `.omp/agents/`），通过 task 的 `agent` 字段按 `name` 调度。agent 的 `skills` 是父会话 skills 的允许列表（支持 glob）。

## License

MIT — see [LICENSE](LICENSE).
