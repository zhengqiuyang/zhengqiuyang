<!-- privacy: handle-only — 全文仅使用 handle,无真名/位置/雇主信息 -->
<!-- English version: README.md -->

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:1e1b4b,50:7c3aed,100:06b6d4&section=header&text=zhengqiuyang&fontSize=46&fontColor=ffffff&animation=twinkling" width="100%" alt="header" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1800&center=true&vCenter=true&width=760&height=50&color=8B5CF6&lines=gloss+%C2%B7+harness-visualizer+%C2%B7+lexiflow;git-dojo+%C2%B7+shuorenhua;interview-mate+%C2%B7+PixelTrace;Be+water,+my+friend." alt="typing" />
</p>

<p align="center">
  <strong><i>「Empty your mind, be formless, shapeless, like water.」</i></strong><br/>
  <sub><strong>Be water, my friend.</strong> —— <i>李小龙</i></sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E8%87%AA%E5%BB%BA%E4%BB%93%E5%BA%93-50-7C3AED?style=flat-square&logo=github&logoColor=white" alt="repos" />
  <img src="https://img.shields.io/badge/awesome_dsh_plugin-10_plugins_%C2%B7_24.5k%E2%98%85-22C55E?style=flat-square" alt="awesome" />
  <img src="https://img.shields.io/badge/%E5%90%88%E8%BF%9B-526k%2B%E2%98%85_%E5%BC%80%E6%BA%90-06B6D4?style=flat-square" alt="reach" />
  <img src="https://img.shields.io/badge/%E5%90%88%E5%B9%B6_PRs-51-7C3AED?style=flat-square&logo=github&logoColor=white" alt="merged PRs" />
  <img src="https://img.shields.io/badge/%E5%A4%96%E9%83%A8%E4%BB%93%E5%BA%93-23-06B6D4?style=flat-square" alt="external repos" />
  <img src="https://img.shields.io/badge/%E4%B8%AD%E4%BD%8D%E5%90%88%E5%B9%B6-1.3d-22C55E?style=flat-square" alt="median merge" />
</p>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-7C3AED?style=flat-square" alt="English" /></a>
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-06B6D4?style=flat-square" alt="简体中文" /></a>
</p>

<p align="center">🧭 用确定性给 agent 造护栏 · 修进 526k+★ 的开源项目</p>

### 🧰 项目

<p align="center"><sub>50 个仓库,一个信念:护栏必须是确定性的——信任路径上零 LLM。精选:</sub></p>

<div align="center">

**个人项目**

| 仓库 | 简介 |
|:---:|:---:|
| [bug-vet](https://github.com/zhengqiuyang/bug-vet) | 契约级 Bug 猎人:结构化 oracle + 可执行红绿证据 + fail-closed 门禁 · 12 个真实合并 bug 召回 10/12 |
| [gloss](https://github.com/zhengqiuyang/gloss) | 查一次,永久拥有 —— 以 LLM 为心的生词本,本地优先,兼容任意 OpenAI 接口 |
| [harness-visualizer](https://github.com/zhengqiuyang/harness-visualizer) | 把 agent 的外围系统(harness)从配置自动可视化成交互结构图 |
| [lexiflow](https://github.com/zhengqiuyang/lexiflow) | 本地优先的全能英语学习应用:沉浸阅读 + SM-2 + 词书 + AI 口语(BYO key),零构建零依赖 |
| [git-dojo](https://github.com/zhengqiuyang/git-dojo) | 面向新手的 Git 闯关学习平台:真实沙盒终端 + 分支图实时可视化 + 仓库感知 AI 助教 |
| [shuorenhua](https://github.com/zhengqiuyang/shuorenhua) | 说人话 · 职场黑话与术语词典:把 OKR、MVP、「对齐颗粒度」翻译成人话 · 147 词条 × 8 大类 |
| [interview-mate](https://github.com/zhengqiuyang/interview-mate) | 🎯 AI Agent 驱动的面试训练系统:智能体教练 / 模拟面试 / 间隔重复 / 岗位雷达,零依赖本地运行 |
| [PixelTrace](https://github.com/zhengqiuyang/PixelTrace) | 纯前端像素级图像对比:6 种对比视图、变化区域聚类、PSNR/SSIM/ΔE 指标、文件夹批量对比,无后端无上传 |

</div>

<div align="center">

**dsh 插件** —— 10 个被 [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)(24.5k★)收录

| 插件 | 简介 |
|:---:|:---:|
| [dsh-read-guard](https://github.com/zhengqiuyang/dsh-read-guard) | 提示注入拦截:在进入模型上下文之前扫描代理读了什么,抗混淆 |
| [dsh-pr-gate](https://github.com/zhengqiuyang/dsh-pr-gate) | 确定性写入门禁:写入瞬间的范围策略 + 残留扫描 |
| [dsh-attest-chain](https://github.com/zhengqiuyang/dsh-attest-chain) | 签名监管链:哈希链 + ed25519 签名,记录代理的真实行为 |
| [dsh-mcp-test](https://github.com/zhengqiuyang/dsh-mcp-test) | 工具面快照与漂移门禁:所有可见工具基线化,静默变更即大声报错 |
| [dsh-egress-gate](https://github.com/zhengqiuyang/dsh-egress-gate) | 确定性网络出口门禁:web 请求先过目的地白名单 |
| [dsh-prompt-drift](https://github.com/zhengqiuyang/dsh-prompt-drift) | 系统提示词漂移门禁:各插件贡献的段落哈希基线化 |
| [dsh-janitor](https://github.com/zhengqiuyang/dsh-janitor) | 产物生命周期:扫描会话残留,产出可审阅的清理计划——清洁工不是 agent |
| [dsh-freeze](https://github.com/zhengqiuyang/dsh-freeze) | 封闭组合锁:profile 指纹,组合漂移即警告或失败(strict) |
| [dsh-compaction-guard](https://github.com/zhengqiuyang/dsh-compaction-guard) | 压缩完整性:代理被告知记住却被悄悄忘记的内容,大声报告 |
| [dsh-trust-panel](https://github.com/zhengqiuyang/dsh-trust-panel) | 白话信任面板:九个通道,一个状态灯,零黑话 |

</div>

<p align="center"><sub>…另有 40+ 个仓库:mcp-test、agent-attest、agent-pr-gate、agentbench-local、cronagent、backlens、ctxlens、clipbrain、callkeeper、clauselens、dsh-guardian-pet、dsh-spend-audit —— <a href="https://github.com/zhengqiuyang?tab=repositories">完整列表</a></sub></p>

### 🧪 技能（Agent Skills）

<p align="center"><sub>开源的 <a href="https://agentskills.io">Agent Skills</a> 格式，一条 <code>npx skills add</code> 装进任何兼容的 agent</sub></p>

<div align="center">

| 技能 | 做什么 |
|:---:|:---:|
| [monetize](https://github.com/zhengqiuyang/monetize-skill) | 把职业经历变成诚实、可执行的副业收入方案：六模块、数字带来源、只给一个杠杆动作 |
| [readme-polish](https://github.com/zhengqiuyang/readme-polish) | 把已有 README 升级到同生态头部仓库的水准，附确定性 lint 门禁 |
| [source-audit](https://github.com/zhengqiuyang/source-audit) | 发布前信源审计：逐链接抓取，核对中文稿件里的每条断言 |

**安装：** `npx skills add zhengqiuyang/<repo>`，例如 `npx skills add zhengqiuyang/monetize-skill`

| 配套工具 | 做什么 |
|:---:|:---:|
| [skill-ci](https://github.com/zhengqiuyang/skill-ci) | 技能的静态 CI：lint `SKILL.md`、测试触发选择、卡 PR |
| [vendor-skills](https://github.com/zhengqiuyang/vendor-skills) | 锁定版本、校验后再 vendoring —— 可复现、离线安装 |

**DSH 插件：** [dsh-extra-income](https://github.com/zhengqiuyang/dsh-extra-income) 内置 `monetize` · [dsh-readme-polish](https://github.com/zhengqiuyang/dsh-readme-polish) 内置 `readme-polish`

</div>

### 🏆 精选修复

<p align="center"><sub>八个合并修复，展示工作形状——每个链接都指向真实 PR。</sub></p>

#### 1. DeerFlow —— 沙箱读取失败反而绕过了写入门禁

[`bytedance/deer-flow#8757`](https://github.com/bytedance/deer-flow/pull/8757) · 已合并

**Bug：**`BoxdSandbox.read_file` 把 `OSError(EFBIG)` 吞成 `"Error: ..."` 字符串，`ReadBeforeWriteMiddleware` 把“读不了”当成可放行，`str_replace_tool` 甚至能把超过 100 MB 的文件覆写成错误文本。

**修复：**在真实读取路径上抛 `EFBIG`，门禁改为阻断写入；测试覆盖门禁和 `str_replace` 路径。

<p align="center"><img src="assets/case-deerflow.svg" width="720" alt="DeerFlow EFBIG / write gate" /></p>

#### 2. pr-agent —— Bitbucket 读取失败被当成空内容

[`The-PR-Agent/pr-agent#5178`](https://github.com/The-PR-Agent/pr-agent/pull/5178) · 已合并

**Bug：**Bitbucket Cloud 文件内容异常被转成 `""`，`content_fetch_failed` 仍是 false，review 输出显示空 diff，而不是“无法读取，请人工检查”。

**修复：**通过真实 `get_diff_files` 路径传播失败、设置标志、清空 patch；404 仍保持“空文件”语义。维护者评价：*“Thanks for turning that around so quickly.”*

<p align="center"><img src="assets/case-bitbucket.svg" width="720" alt="Bitbucket content fetch" /></p>

#### 3. Mika —— 用户原文被渲染成 Markdown 结构

[`wangzan101/Mika#912`](https://github.com/wangzan101/Mika/pull/912) · 已合并

**Bug：**导出的用户原文没有转义，`- item`、`1. item`、`~~text~~`、`===` 会变成列表、删除线和 setext 标题。

**修复：**转义行首标记，覆盖 1–3 个前导空格；4 个以上空格保留为缩进代码块。回归测试走完整导出后端。

<p align="center"><img src="assets/case-mika.svg" width="720" alt="Mika Markdown escaping" /></p>

#### 4. LightRAG —— 更长代码围栏逃过了解析

[`HKUDS/LightRAG#4692`](https://github.com/HKUDS/LightRAG/pull/4692) · 已合并

**Bug：**`strip_markdown_code_fence` 只认三反引号围栏，四反引号以上的反引号/波浪线围栏进入 JSON 重建路径。

**修复：**按围栏字符和长度匹配，只剥离匹配的闭合围栏，普通围栏行为不变。

<p align="center"><img src="assets/case-lightrag.svg" width="720" alt="LightRAG fence parsing" /></p>

#### 5. hyperframes —— 重叠渲染抢占编码器核心

[`heygen-com/hyperframes#8019`](https://github.com/heygen-com/hyperframes/pull/8019) · 已合并

**Bug：**软件编码器用满所有核心，与重叠渲染的采集路径争抢资源。

**修复：**只使用采集后剩余的核心；渲染与 lint timing 回归测试保留。

<p align="center"><img src="assets/case-hyperframes.svg" width="720" alt="hyperframes encoder cores" /></p>

#### 6. Home Assistant —— WLED 条目消失导致发现崩溃

[`home-assistant/core#191601`](https://github.com/home-assistant/core/pull/191601) · 已合并

**Bug：**WLED zeroconf 发现遇到已被忽略、且已从数据源消失的条目时抛 `KeyError`。

**修复：**查表前校验存在性，正常发现路径不变。

<p align="center"><img src="assets/case-ha.svg" width="720" alt="Home Assistant WLED discovery" /></p>


#### 7. NestJS —— 流式 multipart 断连后请求永久挂起

[`nestjs/nest#18774`](https://github.com/nestjs/nest/pull/18774) · 已合并

**Bug：**文件流拦截器直接 `await` multipart iterator，没有监听客户端断开；畸形 part header 加连接关闭会让请求永久 pending。

**Fix：**用 `rejectWhenDisconnected` 与 iterator 做竞态，在 `finally` 停止监听，并补断连回归测试。

<p align="center"><img src="assets/case-nest.svg" width="720" alt="NestJS streamed multipart disconnect" /></p>


#### 8. Chrome DevTools MCP —— telemetry 管道关闭导致服务器崩溃

[`ChromeDevTools/chrome-devtools-mcp#3651`](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3651) · 已合并

**Bug：**`WatchdogClient.send()` 只捕获同步 `stdin.write()` 异常，没有监听异步 `stdin` 的 `'error'` 事件；watchdog 管道关闭后，`EPIPE` 绕过 try/catch，直接杀掉 MCP server。

**Fix：**给 `stdin` 挂错误处理并丢弃消息；watchdog 死掉后 server 仍存活。Node 24 探针复现了异步 EPIPE 崩溃。

<p align="center"><img src="assets/case-chrome.svg" width="720" alt="Watchdog stdin EPIPE" /></p>

### 🆕 最近合并

| 仓库 | PR | 改了什么 |
|---|---|---|
| `huggingface/transformers` | [#51545](https://github.com/huggingface/transformers/pull/51545) | SmolVLM 在 `_get_num_multimodal_tokens` 中正确统计视频 token |
| `deepset-ai/haystack` | [#13739](https://github.com/deepset-ai/haystack/pull/13739) | Pipeline 反序列化拒绝非 mapping 输入并给出明确错误 |
| `ChromeDevTools/chrome-devtools-mcp` | [#3649](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3649) | 连接日志脱敏 `wsOptions.headers` |
| `open-jarvis/OpenJarvis` | [#1410](https://github.com/open-jarvis/OpenJarvis/pull/1410) · [#1411](https://github.com/open-jarvis/OpenJarvis/pull/1411) | MCP/A2A 工具标记为非本地；合并摘要保持顺序 |
| `JuneYaooo/rea-video` | [#104](https://github.com/JuneYaooo/rea-video/pull/104) · [#105](https://github.com/JuneYaooo/rea-video/pull/105) · [#106](https://github.com/JuneYaooo/rea-video/pull/106) | 音频切片/fps 裁剪；跨平台路径安全 |
| `nestjs/nest` | [#18774](https://github.com/nestjs/nest/pull/18774) | 客户端断连时流式 multipart 解析干净失败 |

### 🧭 能力地图

| 方向 | 代表工作 |
|---|---|
| **数据完整性** | 备份/恢复/导出原子性 —— Mika #745/#746/#767；读写门禁 —— DeerFlow #8757 |
| **协议与解析** | diff/YAML/Markdown 围栏 —— pr-agent #5178/#5176；LightRAG #4692 |
| **运行时与生命周期** | 编码器调度 —— hyperframes #8019；流式 multipart 断连 —— Nest #18774；watchdog 管道崩溃 —— chrome-devtools-mcp #3651；zeroconf 生命周期 —— HA #191601 |
| **安全边界** | 沙箱读取上限 —— DeerFlow #8757；用户原文转义 —— Mika #912 |

### 📊 数据

<p align="center">
  <img src="https://img.shields.io/badge/%E4%BD%9C%E8%80%85%E5%90%88%E5%B9%B6-63-7C3AED?style=flat-square" alt="63 authored merges" />
  <img src="https://img.shields.io/badge/%E5%A4%96%E9%83%A8-59-06B6D4?style=flat-square" alt="59 external merges" />
  <img src="https://img.shields.io/badge/%E5%A4%96%E9%83%A8%E4%BB%93%E5%BA%93-23-22C55E?style=flat-square" alt="23 external repos" />
  <img src="https://img.shields.io/badge/%E4%B8%AD%E4%BD%8D%E5%90%88%E5%B9%B6-1.3_%E5%A4%A9-F59E0B?style=flat-square" alt="median 1.3 days" />
</p>

<table align="center">
  <thead><tr><th align="center">仓库</th><th align="center">合并数</th></tr></thead>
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

<p align="center"><sub>另有 11 个仓库 · <a href="./docs/merged-prs.md">完整合并台账</a></sub></p>

### 📈 贡献曲线

<table align="center">
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/war-record-zh-dark.svg" />
        <img src="assets/war-record-zh-light.svg" alt="一图速览" width="100%" />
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

<p align="center"><sub>数字采集于 2026-11-30 GitHub API · 每一条都能点开上面的链接验证</sub></p>

### 🐍 贡献蛇

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-snake-dark.svg" />
  <img src="assets/github-snake-light.svg" alt="snake" width="100%" />
</picture>
</p>

<p align="center"><sub>由 GitHub Action 生成 —— 每天与每次推送后自动刷新</sub></p>

### 🧰 工具箱

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,ts,js,cpp,nodejs,react,vite,numpy,ai,pytorch,bash,git,githubactions,md&perline=7" alt="toolbox" /></a>
</p>

<p align="center"><sub>核心是 Python · TypeScript · JavaScript · C++17——确定性 CLI 与 agent 护栏、React 前端、手写 numpy autograd 引擎、PyTorch 跑 CLIP;一切本地优先,默认不上传</sub></p>

---

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:1e1b4b,50:7c3aed,100:06b6d4&section=footer" width="100%" alt="footer" />

<!-- built with: capsule-render · readme-typing-svg · streak-stats · skillicons.dev · platane/snk · 自绘一图速览 SVG -->
