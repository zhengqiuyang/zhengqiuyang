<!-- privacy: handle-only — no real name, no location, no employer anywhere in this file -->
<!-- 中文版:README.zh-CN.md -->

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:1e1b4b,50:7c3aed,100:06b6d4&section=header&text=zhengqiuyang&fontSize=46&fontColor=ffffff&animation=twinkling" width="100%" alt="header" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1800&center=true&vCenter=true&width=760&height=50&color=8B5CF6&lines=gloss+%C2%B7+harness-visualizer+%C2%B7+lexiflow;git-dojo+%C2%B7+shuorenhua;interview-mate+%C2%B7+PixelTrace;Be+water,+my+friend." alt="typing" />
</p>

<p align="center">
  <strong><i>"Empty your mind, be formless, shapeless, like water."</i></strong><br/>
  <sub><strong>Be water, my friend.</strong> — <i>Bruce Lee</i></sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/repos_built-50-7C3AED?style=flat-square&logo=github&logoColor=white" alt="repos" />
  <img src="https://img.shields.io/badge/awesome_dsh_plugin-10_plugins_%C2%B7_24.5k%E2%98%85-22C55E?style=flat-square" alt="awesome" />
  <img src="https://img.shields.io/badge/merged_into-526k%2B%E2%98%85_of_OSS-06B6D4?style=flat-square" alt="reach" />
  <img src="https://img.shields.io/badge/merged_PRs-54-7C3AED?style=flat-square&logo=github&logoColor=white" alt="merged PRs" />
  <img src="https://img.shields.io/badge/external_repos-23-06B6D4?style=flat-square" alt="external repos" />
  <img src="https://img.shields.io/badge/median_merge-1.3d-22C55E?style=flat-square" alt="median merge" />
</p>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-7C3AED?style=flat-square" alt="English" /></a>
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-06B6D4?style=flat-square" alt="简体中文" /></a>
</p>

<p align="center">🧭 building deterministic agent tooling · 54 merged PRs across 17 external repos</p>

### 🧰 Projects

<p align="center"><sub>50 repos, one thesis: the guard-rail must be deterministic — zero LLM in the trust path. Highlights:</sub></p>

<div align="center">

**Personal projects**

| Repo | What it is |
|:---:|:---:|
| [bug-vet](https://github.com/zhengqiuyang/bug-vet) | Contract-bug hunter — structural oracles + executable red/green proof + fail-closed evidence gate · 契约级 Bug 猎人,12 个真实合并 bug 召回 10/12 |
| [gloss](https://github.com/zhengqiuyang/gloss) | Learn a term once, own it forever — a vocabulary notebook with an LLM for a heart · 查一次,永久拥有. Local-first, any OpenAI-compatible API |
| [harness-visualizer](https://github.com/zhengqiuyang/harness-visualizer) | Auto-visualize your agent's harness (outer system) as an interactive diagram · 把 agent 外围系统从配置自动可视化成结构图 |
| [lexiflow](https://github.com/zhengqiuyang/lexiflow) | 本地优先的全能英语学习应用:沉浸阅读 + SM-2 + 词书 + AI 口语(BYO key),零构建零依赖 |
| [git-dojo](https://github.com/zhengqiuyang/git-dojo) | 面向新手的 Git 闯关学习平台:真实沙盒终端 + 分支图实时可视化 + 仓库感知 AI 助教 |
| [shuorenhua](https://github.com/zhengqiuyang/shuorenhua) | 说人话 · 职场黑话词典 — 把 OKR、MVP、「对齐颗粒度」翻译成人话 · 147 terms × 8 categories |
| [interview-mate](https://github.com/zhengqiuyang/interview-mate) | 🎯 AI Agent 驱动的面试训练系统:智能体教练 / 模拟面试 / 间隔重复 / 岗位雷达,零依赖本地运行 |
| [PixelTrace](https://github.com/zhengqiuyang/PixelTrace) | Pure-frontend pixel-level image diff — 6 comparison views, PSNR/SSIM/ΔE metrics, folder batch compare, zero upload |

</div>

<div align="center">

**dsh plugins** — 10 of them listed in [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) (24.5k★)

| Plugin | What it does |
|:---:|:---:|
| [dsh-read-guard](https://github.com/zhengqiuyang/dsh-read-guard) | Prompt-injection interception — scans what the agent READS before it enters model context; obfuscation-resistant |
| [dsh-pr-gate](https://github.com/zhengqiuyang/dsh-pr-gate) | Deterministic write gate — scope policy + residue scan at the moment of the write |
| [dsh-attest-chain](https://github.com/zhengqiuyang/dsh-attest-chain) | Signed chain-of-custody — hash-chained, ed25519-signed records of what the agent actually did |
| [dsh-mcp-test](https://github.com/zhengqiuyang/dsh-mcp-test) | Tool-surface snapshot & drift gate — every visible tool baselined; silent changes fail loud |
| [dsh-egress-gate](https://github.com/zhengqiuyang/dsh-egress-gate) | Deterministic network egress gate — web fetches checked against an allowlist before they run |
| [dsh-prompt-drift](https://github.com/zhengqiuyang/dsh-prompt-drift) | System-prompt surface drift gate — sections any plugin contributes are hashed and baselined |
| [dsh-janitor](https://github.com/zhengqiuyang/dsh-janitor) | Artifact lifecycle — scans session debris, returns a reviewable cleanup plan; the janitor is never an agent |
| [dsh-freeze](https://github.com/zhengqiuyang/dsh-freeze) | Hermetic composition lock — profile fingerprint; drifted compositions warn or fail (strict) |
| [dsh-compaction-guard](https://github.com/zhengqiuyang/dsh-compaction-guard) | Compaction integrity — what the agent was told to remember and silently forgot is reported loudly |
| [dsh-trust-panel](https://github.com/zhengqiuyang/dsh-trust-panel) | Plain-language trust dashboard — nine channels, one status light, zero jargon |

</div>

<p align="center"><sub>…plus 40+ more: mcp-test, agent-attest, agent-pr-gate, agentbench-local, cronagent, backlens, ctxlens, clipbrain, callkeeper, clauselens, dsh-guardian-pet, dsh-spend-audit — <a href="https://github.com/zhengqiuyang?tab=repositories">full list</a></sub></p>

### 🧪 Agent Skills

<p align="center"><sub>portable skills in the open <a href="https://agentskills.io">Agent Skills</a> format — one <code>npx skills add</code>, any compatible agent</sub></p>

<div align="center">

| Skill | What it does |
|:---:|:---:|
| [monetize](https://github.com/zhengqiuyang/monetize-skill) | Turn a career history into an honest, actionable side-income plan — six modules, sourced numbers, one leverage action |
| [readme-polish](https://github.com/zhengqiuyang/readme-polish) | Upgrade an existing README to the top-repo standard of its own ecosystem, with a deterministic lint gate |
| [source-audit](https://github.com/zhengqiuyang/source-audit) | Pre-publish source audit — fetch every cited link, grade every claim in a Chinese draft |

**Install:** `npx skills add zhengqiuyang/<repo>` — e.g. `npx skills add zhengqiuyang/monetize-skill`

| Tooling | What it does |
|:---:|:---:|
| [skill-ci](https://github.com/zhengqiuyang/skill-ci) | Static CI for agent skills — lint `SKILL.md`, test trigger selection, gate PRs |
| [vendor-skills](https://github.com/zhengqiuyang/vendor-skills) | Pinned, validated skill vendoring — reproducible, offline installs |

**DSH bundle:** [dsh-extra-income](https://github.com/zhengqiuyang/dsh-extra-income) ships `monetize` · [dsh-readme-polish](https://github.com/zhengqiuyang/dsh-readme-polish) ships `readme-polish`

</div>

### 🏆 Selected fixes

<p align="center"><sub>Eight merged fixes that show the shape of the work — every link goes to the real PR.</sub></p>

#### 1. DeerFlow — a failed sandbox read disabled the write gate

[`bytedance/deer-flow#8757`](https://github.com/bytedance/deer-flow/pull/8757) · merged

**Bug:** `BoxdSandbox.read_file` swallowed `OSError(EFBIG)` into an `"Error: ..."` string, so `ReadBeforeWriteMiddleware` thought the file was unreadable rather than protected — and `str_replace_tool` could overwrite a >100 MB file with the error text.

**Fix:** raise `EFBIG` on the real content path; the gate now blocks the write. Tests cover the gate and the `str_replace` path.

<p align="center"><img src="assets/case-deerflow.svg" width="720" alt="DeerFlow EFBIG / write gate" /></p>

#### 2. pr-agent — a failed Bitbucket read looked like empty content

[`The-PR-Agent/pr-agent#5178`](https://github.com/The-PR-Agent/pr-agent/pull/5178) · merged

**Bug:** Bitbucket Cloud file-content exceptions were converted to `""`; `content_fetch_failed` stayed false, so review output rendered an empty diff instead of a manual-review notice.

**Fix:** propagate the failure through the real `get_diff_files` path, set the flag, clear the patch, and keep 404 as intentionally empty. Reviewer quote: *“Thanks for turning that around so quickly.”*

<p align="center"><img src="assets/case-bitbucket.svg" width="720" alt="Bitbucket content fetch" /></p>

#### 3. Mika — user text became Markdown structure

[`wangzan101/Mika#912`](https://github.com/wangzan101/Mika/pull/912) · merged

**Bug:** exported user text was passed through unescaped: `- item`, `1. item`, `~~text~~`, and `===` rendered as lists, strikethrough, and setext headings.

**Fix:** escape line-start markers including 1–3 leading spaces, but leave 4+ spaces as indented code. The regression test drives the full export backend.

<p align="center"><img src="assets/case-mika.svg" width="720" alt="Mika Markdown escaping" /></p>

#### 4. LightRAG — longer code fences escaped the parser

[`HKUDS/LightRAG#4692`](https://github.com/HKUDS/LightRAG/pull/4692) · merged

**Bug:** `strip_markdown_code_fence` only understood three-backtick fences; four-plus backticks and tilde fences leaked into the JSON rebuild path.

**Fix:** match the fence character and run length, strip the matching closer, and keep normal fences unchanged.

<p align="center"><img src="assets/case-lightrag.svg" width="720" alt="LightRAG fence parsing" /></p>

#### 5. hyperframes — overlap renders over-subscribed the encoder

[`heygen-com/hyperframes#8019`](https://github.com/heygen-com/hyperframes/pull/8019) · merged

**Bug:** the software encoder used every core, fighting the capture path during overlapping renders.

**Fix:** cap it to the cores capture leaves free; the render and lint timing regressions stay covered.

<p align="center"><img src="assets/case-hyperframes.svg" width="720" alt="hyperframes encoder cores" /></p>

#### 6. Home Assistant — a removed WLED entry crashed discovery

[`home-assistant/core#191601`](https://github.com/home-assistant/core/pull/191601) · merged

**Bug:** WLED zeroconf discovery raised `KeyError` when an ignored entry had already disappeared.

**Fix:** guard the lookup and keep the normal discovery path intact.

<p align="center"><img src="assets/case-ha.svg" width="720" alt="Home Assistant WLED discovery" /></p>


#### 7. NestJS — a streamed multipart request hung after disconnect

[`nestjs/nest#18774`](https://github.com/nestjs/nest/pull/18774) · merged

**Bug:** the file-stream interceptor awaited the multipart iterator without racing the client disconnect. A malformed part header plus a client close left the request pending forever.

**Fix:** race the iterator against `rejectWhenDisconnected`, stop the listener in `finally`, and cover the disconnect path in the interceptor tests.

<p align="center"><img src="assets/case-nest.svg" width="720" alt="NestJS streamed multipart disconnect" /></p>


#### 8. Chrome DevTools MCP — a closed telemetry pipe crashed the server

[`ChromeDevTools/chrome-devtools-mcp#3651`](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3651) · merged

**Bug:** `WatchdogClient.send()` caught synchronous `stdin.write()` errors, but never listened for the asynchronous `stdin` `'error'` event. A closed watchdog pipe produced `EPIPE` after the try/catch and killed the MCP server.

**Fix:** attach a `stdin` error handler that drops the message; the server survives a dead watchdog. The probe reproduced the async EPIPE crash on Node 24.

<p align="center"><img src="assets/case-chrome.svg" width="720" alt="Watchdog stdin EPIPE" /></p>

### 🆕 Recently merged

| Repository | PR | What changed |
|---|---|---|
| `huggingface/transformers` | [#51545](https://github.com/huggingface/transformers/pull/51545) | SmolVLM video token counting in `_get_num_multimodal_tokens` |
| `deepset-ai/haystack` | [#13739](https://github.com/deepset-ai/haystack/pull/13739) | Pipeline deserialization rejects non-mapping input with a clear error |
| `ChromeDevTools/chrome-devtools-mcp` | [#3649](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3649) | Redact `wsOptions.headers` from connection logs |
| `open-jarvis/OpenJarvis` | [#1410](https://github.com/open-jarvis/OpenJarvis/pull/1410) · [#1411](https://github.com/open-jarvis/OpenJarvis/pull/1411) | MCP/A2A tools marked non-local; consolidation keeps summary order |
| `JuneYaooo/rea-video` | [#104](https://github.com/JuneYaooo/rea-video/pull/104) · [#105](https://github.com/JuneYaooo/rea-video/pull/105) · [#106](https://github.com/JuneYaooo/rea-video/pull/106) | Clamp audio slices and fps; cross-platform path safety |
| `nestjs/nest` | [#18774](https://github.com/nestjs/nest/pull/18774) | Streamed multipart parsing fails cleanly when the client disconnects |

### 🧭 Capability map

| Area | Representative work |
|---|---|
| **Data integrity** | backup / restore / export atomicity — Mika #745/#746/#767; read-before-write gate — DeerFlow #8757 |
| **Protocol & parsing** | diff/YAML/Markdown fences — pr-agent #5178/#5176; LightRAG #4692 |
| **Runtime & lifecycle** | encoder scheduling — hyperframes #8019; streamed multipart disconnect — Nest #18774; watchdog pipe crash — chrome-devtools-mcp #3651; zeroconf lifecycle — HA #191601 |
| **Security boundaries** | sandbox read limits — DeerFlow #8757; literal-user-text escaping — Mika #912 |

### 📊 By the numbers

<p align="center">
  <img src="https://img.shields.io/badge/authored_merges-63-7C3AED?style=flat-square" alt="63 authored merges" />
  <img src="https://img.shields.io/badge/external-59-06B6D4?style=flat-square" alt="59 external merges" />
  <img src="https://img.shields.io/badge/external_repos-23-22C55E?style=flat-square" alt="23 external repos" />
  <img src="https://img.shields.io/badge/median_merge-1.3_days-F59E0B?style=flat-square" alt="median 1.3 days" />
</p>

<table align="center">
  <thead><tr><th align="center">Repository</th><th align="center">Merged</th></tr></thead>
  <tbody>
    <tr><td><a href="https://github.com/The-PR-Agent/pr-agent">The-PR-Agent/pr-agent</a></td><td align="center">12</td></tr>
    <tr><td><a href="https://github.com/home-assistant/core">home-assistant/core</a></td><td align="center">6</td></tr>
    <tr><td><a href="https://github.com/wangzan101/Mika">wangzan101/Mika</a></td><td align="center">5</td></tr>
    <tr><td><a href="https://github.com/awesome-dsh-plugin/awesome-dsh-plugin">awesome-dsh-plugin</a></td><td align="center">5</td></tr>
    <tr><td><a href="https://github.com/heygen-com/hyperframes">heygen-com/hyperframes</a></td><td align="center">4</td></tr>
    <tr><td><a href="https://github.com/JuneYaooo/rea-video">JuneYaooo/rea-video</a></td><td align="center">3</td></tr>
    <tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td align="center">3</td></tr>
    <tr><td><a href="https://github.com/open-jarvis/OpenJarvis">open-jarvis/OpenJarvis</a></td><td align="center">2</td></tr>
    <tr><td><a href="https://github.com/bytedance/deer-flow">bytedance/deer-flow</a></td><td align="center">2</td></tr>
    <tr><td><a href="https://github.com/headroomlabs-ai/headroom">headroomlabs-ai/headroom</a></td><td align="center">2</td></tr>
    <tr><td><a href="https://github.com/TestSprite/testsprite-cli">TestSprite/testsprite-cli</a></td><td align="center">2</td></tr>
    <tr><td><a href="https://github.com/opengeos/geoai">opengeos/geoai</a></td><td align="center">2</td></tr>
  </tbody>
</table>

<p align="center"><sub>…plus 11 more repos · <a href="./docs/merged-prs.md">full merged-PR ledger</a></sub></p>

### 📈 Contribution graph

<table align="center">
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/war-record-dark.svg" />
        <img src="assets/war-record-light.svg" alt="at a glance" width="100%" />
      </picture>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=zhengqiuyang&hide_border=true&background=0D1117&border=30363D&dates=8B949E&ring=8B5CF6&currStreakNum=FFFFFF&currStreakLabel=22D3EE&sideNums=C9D1D9&sideLabels=8B949E" />
        <img src="https://streak-stats.demolab.com?user=zhengqiuyang&hide_border=true" alt="streak" width="100%" />
      </picture>
    </td>
  </tr>
</table>

<p align="center"><sub>numbers collected 2026-11-30 via GitHub API — every claim verifiable through the links above</sub></p>

### 🐍 Contribution snake

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-snake-dark.svg" />
  <img src="assets/github-snake-light.svg" alt="snake" width="100%" />
</picture>
</p>

<p align="center"><sub>generated by GitHub Action — refreshed daily and on every push</sub></p>

### 🧰 Toolbox

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,ts,js,cpp,nodejs,react,vite,numpy,ai,pytorch,bash,git,githubactions,md&perline=7" alt="toolbox" /></a>
</p>

<p align="center"><sub>Python · TypeScript · JavaScript · C++17 at the core — deterministic CLIs & agent guard-rails, React front-ends, a hand-rolled numpy autograd engine, CLIP on PyTorch; everything local-first, zero upload by default</sub></p>

---

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:1e1b4b,50:7c3aed,100:06b6d4&section=footer" width="100%" alt="footer" />

<!-- built with: capsule-render · readme-typing-svg · streak-stats · skillicons.dev · platane/snk · 自绘 at-a-glance SVG -->
