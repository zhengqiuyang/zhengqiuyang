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
</p>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-7C3AED?style=flat-square" alt="English" /></a>
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-06B6D4?style=flat-square" alt="简体中文" /></a>
</p>

<p align="center">🧭 building deterministic agent tooling · fixing real bugs in 526k+★ of open source</p>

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

### 🏆 Merged into

<div align="center">

| Repo | ★ | PRs | Shipped |
|:---:|:-:|:-:|:---:|
| [home-assistant/core](https://github.com/home-assistant/core) | ![](https://img.shields.io/github/stars/home-assistant/core?style=flat-square&label=%E2%98%85) | [#190963](https://github.com/home-assistant/core/pull/190963) · [#191537](https://github.com/home-assistant/core/pull/191537) · [#189882](https://github.com/home-assistant/core/pull/189882) · [#189876](https://github.com/home-assistant/core/pull/189876) · [#189635](https://github.com/home-assistant/core/pull/189635) · [#191601](https://github.com/home-assistant/core/pull/191601) | **×6** — tplink_omada sensor crash fixes, WeatherFlow stuck entities, PSK redaction in diagnostics, imou discovery matchers, WLED zeroconf KeyError on ignored entries |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | ![](https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square&label=%E2%98%85) | [#8019](https://github.com/heygen-com/hyperframes/pull/8019) · [#8032](https://github.com/heygen-com/hyperframes/pull/8032) · [#8037](https://github.com/heygen-com/hyperframes/pull/8037) · [#8133](https://github.com/heygen-com/hyperframes/pull/8133) | **×4** — overlap renders cap the software encoder to the cores capture leaves free (#7458); lint timing reader now clamps a negative `data-start` (#8031) and skips a runtime-resolved mount start instead of inventing a blank tail (#8036) |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ![](https://img.shields.io/github/stars/headroomlabs-ai/headroom?style=flat-square&label=%E2%98%85) | [#4875](https://github.com/headroomlabs-ai/headroom/pull/4875) · [#4904](https://github.com/headroomlabs-ai/headroom/pull/4904) | **×2** — lossless tables keep strings that look like JSON containers as strings (#4874); relay tasks survive re-registering the same WS handle |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | ![](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square&label=%E2%98%85) | [#8757](https://github.com/bytedance/deer-flow/pull/8757) | BoxdSandbox `read_file` raises EFBIG for oversized files instead of returning an error string, preserving read-before-write gating |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | ![](https://img.shields.io/github/stars/HKUDS/LightRAG?style=flat-square&label=%E2%98%85) | [#4692](https://github.com/HKUDS/LightRAG/pull/4692) | `strip_markdown_code_fence` strips four-plus backtick and tilde fences; closes the JSON-rebuild deadlock when the model wraps output in longer fences |
| [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) | ![](https://img.shields.io/github/stars/google-deepmind/mujoco?style=flat-square&label=%E2%98%85) | [#3818](https://github.com/google-deepmind/mujoco/pull/3818) | `rollout` accepts a sequence of `MjData`, not only a list (#3817) |
| [cline/cline](https://github.com/cline/cline) | ![](https://img.shields.io/github/stars/cline/cline?style=flat-square&label=%E2%98%85) | [#15520](https://github.com/cline/cline/pull/15520) | streaming reasoning text cleared on session reset (VSCode) |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | ![](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square&label=%E2%98%85) | [#50249](https://github.com/BerriAI/litellm/pull/50249) | Cohere embeddings ignored `COHERE_API_BASE` (rerank honored it); chat-endpoint bases now map to the same host's `/v2/embed`, explicit `api_base` passes through verbatim |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | ![](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square&label=%E2%98%85) | [#1145](https://github.com/alirezarezvani/claude-skills/pull/1145) | `readme-polish` (ecosystem-calibrated README upgrades + deterministic lint gate); `source-audit` shipped via maintainer PR [#1159](https://github.com/alirezarezvani/claude-skills/pull/1159) after our [#1158](https://github.com/alirezarezvani/claude-skills/pull/1158) was closed |
| [The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent) | ![](https://img.shields.io/github/stars/The-PR-Agent/pr-agent?style=flat-square&label=%E2%98%85) | [#4651](https://github.com/The-PR-Agent/pr-agent/pull/4651) · [#4652](https://github.com/The-PR-Agent/pr-agent/pull/4652) · [#4761](https://github.com/The-PR-Agent/pr-agent/pull/4761) · [#4787](https://github.com/The-PR-Agent/pr-agent/pull/4787) · [#4799](https://github.com/The-PR-Agent/pr-agent/pull/4799) · [#5106](https://github.com/The-PR-Agent/pr-agent/pull/5106) · [#5142](https://github.com/The-PR-Agent/pr-agent/pull/5142) · [#5156](https://github.com/The-PR-Agent/pr-agent/pull/5156) · [#5175](https://github.com/The-PR-Agent/pr-agent/pull/5175) · [#5176](https://github.com/The-PR-Agent/pr-agent/pull/5176) · [#5177](https://github.com/The-PR-Agent/pr-agent/pull/5177) · [#5178](https://github.com/The-PR-Agent/pr-agent/pull/5178) | **×12** — diff-parsing robustness: unified-diff headers, fence-aware stripping, hunk mapping, per-provider line counts; tilde/backtick fences with matching character and length; four-backtick diff and YAML wrappers; Bitbucket Cloud failed content reads now mark the file unreadable instead of silently empty |
| [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | ![](https://img.shields.io/github/stars/awesome-dsh-plugin/awesome-dsh-plugin?style=flat-square&label=%E2%98%85) | [#7227](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7227) · [#7700](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7700) · [#7701](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7701) · [#7743](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7743) · [#8133](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/8133) | **×5** — listed ten dsh plugins in the catalog: read-guard, pr-gate, attest-chain, mcp-test, egress-gate, prompt-drift, janitor, freeze, compaction-guard, trust-panel |
| [makecindy/cindy](https://github.com/makecindy/cindy) | ![](https://img.shields.io/github/stars/makecindy/cindy?style=flat-square&label=%E2%98%85) | [#8569](https://github.com/makecindy/cindy/pull/8569) | DeepSeek custom tool-cleaning applied across all model spellings |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | ![](https://img.shields.io/github/stars/wangzan101/Mika?style=flat-square&label=%E2%98%85) | [#222](https://github.com/wangzan101/Mika/pull/222) · [#745](https://github.com/wangzan101/Mika/pull/745) · [#746](https://github.com/wangzan101/Mika/pull/746) · [#767](https://github.com/wangzan101/Mika/pull/767) · [#912](https://github.com/wangzan101/Mika/pull/912) | **×5** — timezone-change schedules recomputed in local time; compression keeps the round whose ask_user follows a progress call; backup import stages every entry so a failure leaves the old data intact; export refuses a backup the import cap would reject; Markdown export escapes literal lists, strikethrough and setext headings |
| [opengeos/GeoLibre](https://github.com/opengeos/GeoLibre) | ![](https://img.shields.io/github/stars/opengeos/GeoLibre?style=flat-square&label=%E2%98%85) | [#3301](https://github.com/opengeos/GeoLibre/pull/3301) | `readPluginAsset` app API for plugin-bundled assets |
| [TestSprite/testsprite-cli](https://github.com/TestSprite/testsprite-cli) | ![](https://img.shields.io/github/stars/TestSprite/testsprite-cli?style=flat-square&label=%E2%98%85) | [#723](https://github.com/TestSprite/testsprite-cli/pull/723) · [#724](https://github.com/TestSprite/testsprite-cli/pull/724) | **×2** — shared JUnit report-flag rules; same-name tests kept distinct |
| [opengeos/geoai](https://github.com/opengeos/geoai) | ![](https://img.shields.io/github/stars/opengeos/geoai?style=flat-square&label=%E2%98%85) | [#949](https://github.com/opengeos/geoai/pull/949) · [#950](https://github.com/opengeos/geoai/pull/950) | **×2** — honor `device`/`model` args; restore missing einops dependency |
| [reticlehq/reticle](https://github.com/reticlehq/reticle) | ![](https://img.shields.io/github/stars/reticlehq/reticle?style=flat-square&label=%E2%98%85) | [#2147](https://github.com/reticlehq/reticle/pull/2147) | FOREIGN probe retried once; fill spelling mapped onto type |

</div>

<p align="center"><sub>every PR in the table is linked — 51 authored merges, 4 in my own repos; `source-audit` shipped via maintainer PR #1159 after our #1158 was closed (not counted as an authored merge)</sub></p>

### 📊 Stats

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

<p align="center"><sub>numbers collected 2026-11-23 via GitHub API — every claim verifiable through the links above</sub></p>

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
