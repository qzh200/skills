---
name: github-mermaid-render-check
description: Verify how GitHub actually renders README/doc Mermaid diagrams using a secret gist and headless Edge with the 10808 proxy; diagnose VS Code-vs-GitHub differences.
---

# GitHub Mermaid render check

Use when a Mermaid diagram renders in VS Code but fails or looks broken on GitHub, or after changing Mermaid syntax.

## Key facts

- GitHub renders Mermaid client-side in a cross-origin iframe from `viewscreen.githubusercontent.com`. The `github.com` HTML only carries the source in `data-json`; it contains no diagram SVG.
- A private repo's README is not fetchable unauthenticated (GitHub returns 404). Test through a secret gist instead.
- On this workstation Chrome fails to launch (`side-by-side configuration is incorrect`); use Edge:
  `C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`.
- GitHub access uses proxy `http://127.0.0.1:10808`.
- `section.querySelector('svg')` matches the loading spinner, not the diagram. Inspect the `viewscreen` frames via Puppeteer.
- GitHub's parser treats `\n` in labels inconsistently: flowcharts can show it literally, state-diagram edge labels show it literally. Prefer `<br/>` in flowchart node labels and single-line state labels.

## Procedure

1. Create a secret gist from the files to test:

```sh
HTTPS_PROXY=http://127.0.0.1:10808 HTTP_PROXY=http://127.0.0.1:10808 \
  gh gist create --desc "temporary mermaid test" README.md doc/*.md
```

2. In a throwaway directory install only `puppeteer-core`:

```sh
mkdir -p .tmp-render && cd .tmp-render
npm init -y
HTTPS_PROXY=http://127.0.0.1:10808 HTTP_PROXY=http://127.0.0.1:10808 \
  npm i puppeteer-core --no-audit --no-fund
```

3. Checker script (`check.js`):

```js
const puppeteer = require('puppeteer-core');

(async () => {
  const browser = await puppeteer.launch({
    executablePath: 'C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe',
    headless: 'new',
    args: ['--no-sandbox', '--proxy-server=http://127.0.0.1:10808', '--disable-gpu'],
  });
  const page = await browser.newPage();
  await page.goto(process.argv[2], { waitUntil: 'networkidle2', timeout: 120000 });
  await new Promise((r) => setTimeout(r, 12000));

  for (const frame of page.frames()) {
    if (!frame.url().includes('viewscreen')) continue;
    const data = await frame.evaluate(() => ({
      text: document.body.innerText.replace(/\s+/g, ' ').slice(0, 800),
      svgs: document.querySelectorAll('svg').length,
      html: document.body.innerHTML.slice(0, 300),
    }));
    console.log('FRAME', JSON.stringify(data));
  }
  await browser.close();
})();
```

4. Run against the gist URL:

```sh
node check.js 'https://gist.github.com/<user>/<gist-id>'
```

Every diagram must produce a `FRAME` line with `svgs > 0` and label text matching the source. Look for `Syntax error`, `Unable to render`, or literal `\n` in the extracted text.

5. Clean up:

```sh
HTTPS_PROXY=http://127.0.0.1:10808 gh gist delete <gist-id> --yes
cd .. && rm -rf .tmp-render
```

## Interpreting results

- All frames render but the user's browser shows a spinner: the browser/proxy does not cover `viewscreen.githubusercontent.com`; this is not a Markdown syntax bug.
- A frame is missing or its text says `Syntax error`: fix the diagram source, usually by quoting labels and replacing `\n` with `<br/>`.
- Changing syntax based on VS Code preview alone is unreliable; GitHub's renderer is the authority.
