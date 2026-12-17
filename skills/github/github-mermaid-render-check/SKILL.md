---
name: github-mermaid-render-check
description: 用 secret gist + 无头浏览器验证 GitHub README/文档中 Mermaid 图的真实渲染结果，排查 VS Code 与 GitHub 渲染差异
---

# GitHub Mermaid 渲染核查

## 适用场景
- Mermaid 图在 VS Code 预览正常，但在 GitHub 上报错、空白或样式异常。
- 修改过 Mermaid 语法或 README 图表后，需要确认 GitHub 实际渲染效果。

## 关键事实
- GitHub 在跨域 iframe（来自 `viewscreen.githubusercontent.com`）中客户端渲染 Mermaid。`github.com` 页面 HTML 只在 `data-json` 里带源码，不含 SVG。
- 私有仓库 README 未认证无法读取（返回 404）。测试应改用 **secret gist**。
- `section.querySelector('svg')` 可能命中加载动画而非图表；应检查 `viewscreen` frame。
- GitHub 解析器对标签内 `\n` 处理不一致：flowchart 可能原样显示、state 图边标签也可能原样显示。建议 flowchart 节点用 `<br/>`，state 标签保持单行。
- 某些桌面 Chrome 环境启动失败时，可换用本机已安装的 Edge/Chromium 可执行路径（按实际路径指定）。
- 若本机需要代理访问 GitHub，可在命令中通过 `HTTPS_PROXY`/`HTTP_PROXY` 或浏览器启动参数 `--proxy-server=http://127.0.0.1:<port>` 设置；端口以用户环境为准。

## 步骤

1. 用待测文件创建临时 secret gist：
   ```sh
   HTTPS_PROXY=http://127.0.0.1:<port> HTTP_PROXY=http://127.0.0.1:<port> \
     gh gist create --desc "temporary mermaid test" README.md doc/*.md
   ```
2. 在一次性目录安装 `puppeteer-core`：
   ```sh
   mkdir -p .tmp-render && cd .tmp-render && npm init -y
   HTTPS_PROXY=http://127.0.0.1:<port> HTTP_PROXY=http://127.0.0.1:<port> \
     npm i puppeteer-core --no-audit --no-fund
   ```
3. 编写 `check.js`：
   ```js
   const puppeteer = require('puppeteer-core');
   (async () => {
     const browser = await puppeteer.launch({
       executablePath: '<browser-executable>',
       headless: 'new',
       args: ['--no-sandbox', '--proxy-server=http://127.0.0.1:<port>', '--disable-gpu'],
     });
     const page = await browser.newPage();
     await page.goto(process.argv[2], { waitUntil: 'networkidle2', timeout: 120000 });
     await new Promise((r) => setTimeout(r, 12000));
     for (const frame of page.frames()) {
       if (!frame.url().includes('viewscreen')) continue;
       const data = await frame.evaluate(() => ({
         text: document.body.innerText.replace(/\s+/g, ' ').slice(0, 800),
         svgs: document.querySelectorAll('svg').length,
       }));
       console.log('FRAME', JSON.stringify(data));
     }
     await browser.close();
   })();
   ```
   无代理时去掉 `--proxy-server`。
4. 运行 `node check.js 'https://gist.github.com/<user>/<gist-id>'`。
   每张图都应有一个 `FRAME` 输出，`svgs > 0` 且文本与源码一致；检查是否出现 `Syntax error`、`Unable to render` 或字面 `\n`。
5. 清理临时资源：
   ```sh
   gh gist delete <gist-id> --yes
   rm -rf .tmp-render
   ```

## 结果判读
- 所有 frame 已渲染但用户浏览器一直转圈：多为浏览器/代理未覆盖 `viewscreen.githubusercontent.com`，不是 Markdown 语法问题。
- frame 缺失或文本含 `Syntax error`：修正图表源码，通常是给标签加引号、将 `\n` 换为 `<br/>`。
- 不要仅凭 VS Code 预览判断 GitHub 渲染；以 GitHub 实际渲染为准。
