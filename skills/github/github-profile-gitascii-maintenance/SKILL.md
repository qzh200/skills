---
name: github-profile-gitascii-maintenance
description: "Maintain qzh200’s published GitHub profile in E:/qzh200: main branch, animated headphone cat, responsive tags, Tokscale, offline preview, scheduled contribution updates. No publishing without permission."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-14T13:18:35.206Z
  updated: 2026-12-14T14:27:13.490Z
  sessions:
    - 01a274aa-c7a0-7584-a94b-37fda501120a
    - 01a274c2-4dc0-7589-bb7a-a02f73f12b84
  projects:
    - E:\qzh200
---

## Repository
E:/qzh200 is already published to https://github.com/qzh200/qzh200. Local main tracks origin/main. master is the old pre-publication snapshot with unrelated history; do not merge it or push it over main. The initial local commits were rebased onto an empty remote initialization commit. Do not repeat setup. GitAscii is obsolete. For previews keep work local, never create remotes, push or dispatch workflows unless requested. User values Git history; use eval commit namespace and explicitly take generated screenshots or snapshots if unrecorded.

## Design
Soft blue-white everyday anime, no fantasy, neon, HUD, GitAscii, Ghstats or HoyoCard. assets/banner.svg shows a centered headphone kitten behind a laptop, blue triangular clip, animated notes, steaming coffee and swaying plant. Keep ID, nickname and extra slogans off banner. assets/tags.svg and tags-mobile.svg are separate technology capsules below it. about.svg and about-mobile.svg have the bio and kitten illustration. assets/links/ holds Blog, Home, X and Gitee. projects, usage, activity headings have mobile variants at 600px. Keep text stationary; animation uses SVG-internal CSS under @media(prefers-reduced-motion:no-preference) with static default. Internal prefers-color-scheme queries handle dark mode.

## Files and automation
README.md uses GitHub-safe HTML. Mirror markup and alt text in preview/index.html with ../assets/ paths. The offline preview runs without a server and adds theme controls only in preview. Keep the live Tokscale link https://tokscale.ai/u/qzh200 and dark image https://tokscale.ai/api/embed/qzh200/svg?template=graph&rank=total&tokens=full&cost=full with light fallback appending &theme=light (HTML escape ampersands). Preview #stats uses local preview/tokscale.svg and preview/tokscale-light.svg. No telemetry.
.github/workflows/calendar.yml runs at 01:17 UTC (09:17 China) daily and via workflow_dispatch. Node 24 runs tools/calendar.mjs fetching public GitHub contributions, generating assets/calendar.svg with animated pixel cat. Only changed SVGs are committed by github-actions[bot] to the default branch. Before publishing later local work, account for remote calendar commits; fetch and integrate safely, never force push. For local tests node tools/calendar.mjs accepts a saved contributions HTML path. Run from an isolated temp tools/ with adjacent assets/ for generation tests without touching tracked artwork. Check repeatability and incomplete input rejection, lint YAML with actionlint. Active workflow status is not proof of successful execution; inspect actual runs if requested.

## Verification
Use eval browser with app:'C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe', file:///E:/qzh200/preview/index.html at widths 1070 and 390. Click #theme to check both palettes and corresponding #stats files. Await image decode, check responsive selections, horizontal overflow and no HTTP resources. Inspect header, cards, links and calendar without clicking external links. For changed animation open SVG directly in an isolated tab and check document.getAnimations().map(a=>a.animationName); emulate prefers-reduced-motion:reduce via page.emulateMediaFeatures and expect none. Reset emulation. Return desktop to light and save preview/desktop.png via tab.run(async({page})=>{await page.screenshot({path:'E:/qzh200/preview/desktop.png',fullPage:true})}). Link preview/index.html. Distinguish local verification from published GitHub state.
