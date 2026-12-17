---
name: github-profile-readme-maintenance
description: 维护 GitHub Profile 仓库（README 展示件、SVG 横幅/徽章、离线预览、定时贡献日历更新工作流）的通用流程与检查清单
---

# GitHub Profile README 维护

## 适用场景
- 维护名为 `<username>/<username>` 的 GitHub Profile 仓库，含自绘 SVG 横幅/卡片、响应式标签、统计图链接与定时更新的贡献日历。
- 改动 README、SVG 资产或 GitHub Actions 工作流前后的本地与线上核查。

## 仓库约定
- Profile 仓库名必须与用户名完全相同；默认分支（通常 `main`）跟踪 `origin/main`。
- 若存在历史遗留分支（如旧的快照分支、无关历史的 `master`），不要合并或覆盖主分支。
- 预览与素材生成保持本地；未经用户明确许可不创建远程、不推送、不触发 workflow。
- 用户重视提交历史时，用会话 `commit` 命名空间，并显式纳入本次生成的截图/快照。

## 设计与文件
- 明确视觉风格并保持一致，避免混入多种模板化组件（外部统计卡、第三方头像卡等）。
- `assets/` 放 SVG 横幅、标签、关于卡片、链接图标；为窄屏（如 600px 以下）提供独立 SVG 或媒体查询变体。
- README 使用 GitHub 安全 HTML；`preview/index.html` 用相对路径镜像同样的结构与 alt 文本，离线可打开，并仅在预览中提供主题切换控件。
- 动画优先用 SVG 内部 CSS 并包裹在 `@media (prefers-reduced-motion: no-preference)` 内；默认静态，尊重减少动效偏好。
- 深色模式通过 `prefers-color-scheme` 或独立深色图片处理。
- 统计图等外链使用用户自己的参数与账号路径，不放占位个人数据。

## 自动化（可选）
- 定时工作流按 cron 运行脚本，抓取公开贡献数据并生成日历 SVG；只在文件变化时由 `github-actions[bot]` 提交到默认分支。
- 本地测试脚本时支持传入已保存的 HTML 输入；在隔离临时目录中生成，避免污染已跟踪素材。
- 校验重复执行（幂等）与异常/不完整输入被拒绝。
- 用 `actionlint` 检查 YAML；工作流"启用中"不代表执行成功，需查看实际运行记录。

## 验证
- 用浏览器自动化（或本地打开）在桌面与移动宽度（如 1070 / 390）检查离线预览：
  - 主题切换后两套配色与统计图文件均正确；
  - 图片 decode 完成、响应式元素切换、无横向溢出、无外部 HTTP 资源。
  - 检查标题、卡片、链接与日历；修改动画时直接打开 SVG 检查 `document.getAnimations()`，并模拟 `prefers-reduced-motion: reduce` 确认无动画。
  - 如需保存截图，保存到约定预览位置。
- 若之前有远程自动提交（如日历更新），推送前先 fetch 并安全整合，绝不 force push。

## 常见坑
- 公开前重复执行初始化步骤（仓库已存在、分支已重写）。
- 误把远程自动提交覆盖掉。
- 只改 README 未同步 `preview/`，导致预览与线上不一致。
