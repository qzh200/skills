# skills

个人可复用的 omp skills 与 agent 定义，按**场景**组织，内容与本机具体项目解耦，可直接适配同场景的其他项目。仓库规范见 [`AGENTS.md`](AGENTS.md)。

## 目录结构

```
skills/
├── docs-reports/     中文文档 / 实验报告 / DOCX / 答辩材料
├── courses/          课程作业与实验
├── github/           GitHub 仓库与资料维护
├── board-game-ai/    棋类 AI 引擎、文档与发布
├── minecraft/        Minecraft 排障、存档与工具开发
├── network-tools/    网络节点检测 / 代理工具（Go 桌面）
├── desktop-apps/     Windows 原生桌面应用与打包脚本
└── dev-tooling/      仓库维护、构建排障、远程运维
agents/
└── <name>.md         omp 任务 agent 定义（frontmatter: name/description/tools/skills）
```

每个 skill 为 `skills/<场景>/<name>/SKILL.md`：frontmatter 必填 `name`（与目录名一致）与 `description`，正文是去除了本机路径与个人信息的通用流程。

## 场景索引

| 场景 | skills | agent |
| --- | --- | --- |
| 报告与文档 | `chinese-docx-report-omml`, `cn-course-lab-docx-report`, `cn-docx-report-omml`, `game-report-docx`, `lab-report-debug-prose-cleanup`, `report-defense-qa`, `wsl-pyflink-lab-report` | `docs-writer` |
| 课程作业 | `ml-course-assignment-suite`, `pml-experiment-folder`, `suanfa-lab-slide-code-audit` | `course-assistant` |
| GitHub 运维 | `gh-private-repo-push`, `github-mermaid-render-check`, `github-profile-readme-maintenance`, `github-profile-repo-reset`, `github-repo-full-reset` | `github-ops` |
| 棋类 AI | `gomoku-az-engine`, `gomoku-classical-engine`, `gomoku-doc-rewrite`, `gomoku-mygo-workflow`, `gomoku-windows-release-packaging` | `board-game-dev` |
| Minecraft | `mc-save-gamerule-read`, `minecraft-fabric-loader-dep-conflict`, `minecraft-frp-multiplayer-lag-triage`, `minecraft-hot-save-backup`, `minecraft-litematica-schematic-load-diagnosis`, `minecraft-modded-lan-join-crash-triage`, `minecraft-modpack-feature-audit`, `minecraft-schematic-editor`, `minecraft-vanilla-block-models` | `minecraft-dev` |
| 网络工具 | `network-node-inspector`, `network-proxied-region-check`, `network-xray-kernel` | `network-tools-dev` |
| 桌面应用 | `lobe-mygo-native-desktop-apps`, `go-windows-gui-console-icon`, `windows-bat-crlf-and-ps1-bom`, `viper-acer-service-maintenance` | `desktop-dev` |
| 开发工具链 | `omp-commit-staged-windows-cn-paths`, `strip-comments-docs`, `windows-maven-redis-sentinel-triage`, `zeroclaw-remote-provider-switch` | `repo-maintainer` |

## 使用

omp 的 skill 发现是非递归的 `*/SKILL.md`，两种安装方式任选：

1. 把各场景目录加入 `~/.omp/agent/config.yml`（custom directory 指向含 `<skill>/SKILL.md` 的父目录）：

```yaml
skills:
  customDirectories:
    - <repo>/skills/docs-reports
    - <repo>/skills/courses
    - <repo>/skills/github
    - <repo>/skills/board-game-ai
    - <repo>/skills/minecraft
    - <repo>/skills/network-tools
    - <repo>/skills/desktop-apps
    - <repo>/skills/dev-tooling
```

2. 或平铺复制到用户 skill 目录：

```bash
for d in skills/*/*/; do cp -r "$d" ~/.omp/agent/skills/; done
```

agents 安装：把 `agents/*.md` 复制到 `~/.omp/agent/agents/`（或项目 `.omp/agents/`），通过 task 的 `agent` 字段按 `name` 调度。agent 的 `skills` 是父会话 skills 的允许列表（支持 glob）。

## License

MITNC-1.0 — see [LICENSE](LICENSE).
