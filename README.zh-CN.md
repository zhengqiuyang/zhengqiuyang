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

### 🏆 合并记录

<div align="center">

| 仓库 | ★ | PRs | 修了什么 |
|:---:|:-:|:-:|:---:|
| [home-assistant/core](https://github.com/home-assistant/core) | ![](https://img.shields.io/github/stars/home-assistant/core?style=flat-square&label=%E2%98%85) | [#190963](https://github.com/home-assistant/core/pull/190963) · [#191537](https://github.com/home-assistant/core/pull/191537) · [#189882](https://github.com/home-assistant/core/pull/189882) · [#189876](https://github.com/home-assistant/core/pull/189876) · [#189635](https://github.com/home-assistant/core/pull/189635) · [#191601](https://github.com/home-assistant/core/pull/191601) | **×6** — tplink_omada 传感器崩溃修复、WeatherFlow 实体卡死、诊断信息 PSK 脱敏、imou 发现匹配器、WLED zeroconf 对 ignored entry 抛 KeyError |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | ![](https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square&label=%E2%98%85) | [#8019](https://github.com/heygen-com/hyperframes/pull/8019) · [#8032](https://github.com/heygen-com/hyperframes/pull/8032) · [#8037](https://github.com/heygen-com/hyperframes/pull/8037) · [#8133](https://github.com/heygen-com/hyperframes/pull/8133) | **×4** — overlap 编码器线程限制在空闲核(#7458);lint 时间解析钳负值 `data-start`(#8031)、跳过运行时解析的 mount 起点而非虚构空白尾(#8036) |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ![](https://img.shields.io/github/stars/headroomlabs-ai/headroom?style=flat-square&label=%E2%98%85) | [#4875](https://github.com/headroomlabs-ai/headroom/pull/4875) · [#4904](https://github.com/headroomlabs-ai/headroom/pull/4904) | **×2** — 无损表格不再把长得像 JSON 容器的字符串强行转换(#4874);同一 WS handle 重新注册时保留 relay 任务 |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | ![](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square&label=%E2%98%85) | [#8757](https://github.com/bytedance/deer-flow/pull/8757) | BoxdSandbox `read_file` 对超限文件抛 EFBIG,不再返回错误字符串,恢复读写门禁 |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | ![](https://img.shields.io/github/stars/HKUDS/LightRAG?style=flat-square&label=%E2%98%85) | [#4692](https://github.com/HKUDS/LightRAG/pull/4692) | `strip_markdown_code_fence` 支持 4+ 反引号/波浪线围栏;修复模型用长围栏包 JSON 时 rebuild 死锁 |
| [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) | ![](https://img.shields.io/github/stars/google-deepmind/mujoco?style=flat-square&label=%E2%98%85) | [#3818](https://github.com/google-deepmind/mujoco/pull/3818) | `rollout` 接受 `MjData` 序列,不再只接受 list(#3817) |
| [cline/cline](https://github.com/cline/cline) | ![](https://img.shields.io/github/stars/cline/cline?style=flat-square&label=%E2%98%85) | [#15520](https://github.com/cline/cline/pull/15520) | 会话重置时清空流式 reasoning 文本(VSCode) |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | ![](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square&label=%E2%98%85) | [#50249](https://github.com/BerriAI/litellm/pull/50249) | Cohere embeddings 忽略 `COHERE_API_BASE`(rerank 却遵守);chat 端点映射到同 host 的 `/v2/embed`,显式 `api_base` 原样透传 |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | ![](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square&label=%E2%98%85) | [#1145](https://github.com/alirezarezvani/claude-skills/pull/1145) | `readme-polish`(按仓库生态校准 README 升级 + 确定性 lint 门禁);`source-audit` 经维护者 PR [#1159](https://github.com/alirezarezvani/claude-skills/pull/1159) 落地,我们的 [#1158](https://github.com/alirezarezvani/claude-skills/pull/1158) 已关闭 |
| [The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent) | ![](https://img.shields.io/github/stars/The-PR-Agent/pr-agent?style=flat-square&label=%E2%98%85) | [#4651](https://github.com/The-PR-Agent/pr-agent/pull/4651) · [#4652](https://github.com/The-PR-Agent/pr-agent/pull/4652) · [#4761](https://github.com/The-PR-Agent/pr-agent/pull/4761) · [#4787](https://github.com/The-PR-Agent/pr-agent/pull/4787) · [#4799](https://github.com/The-PR-Agent/pr-agent/pull/4799) · [#5106](https://github.com/The-PR-Agent/pr-agent/pull/5106) · [#5142](https://github.com/The-PR-Agent/pr-agent/pull/5142) · [#5156](https://github.com/The-PR-Agent/pr-agent/pull/5156) · [#5175](https://github.com/The-PR-Agent/pr-agent/pull/5175) · [#5176](https://github.com/The-PR-Agent/pr-agent/pull/5176) · [#5177](https://github.com/The-PR-Agent/pr-agent/pull/5177) · [#5178](https://github.com/The-PR-Agent/pr-agent/pull/5178) | **×12** — diff 解析稳健性:unified-diff 文件头、忽略围栏的剥离、hunk 映射、各 provider 行数统计;波浪线/反引号围栏按字符与长度匹配;四反引号 diff 与 YAML 包装;Bitbucket Cloud 文件内容读取失败时标记为不可读 |
| [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | ![](https://img.shields.io/github/stars/awesome-dsh-plugin/awesome-dsh-plugin?style=flat-square&label=%E2%98%85) | [#7227](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7227) · [#7700](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7700) · [#7701](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7701) · [#7743](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7743) · [#8133](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/8133) | **×5** — 在目录中收录 10 个 dsh 插件:read-guard、pr-gate、attest-chain、mcp-test、egress-gate、prompt-drift、janitor、freeze、compaction-guard、trust-panel |
| [makecindy/cindy](https://github.com/makecindy/cindy) | ![](https://img.shields.io/github/stars/makecindy/cindy?style=flat-square&label=%E2%98%85) | [#8569](https://github.com/makecindy/cindy/pull/8569) | DeepSeek 自定义工具清洗覆盖所有型号拼写 |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | ![](https://img.shields.io/github/stars/wangzan101/Mika?style=flat-square&label=%E2%98%85) | [#222](https://github.com/wangzan101/Mika/pull/222) · [#745](https://github.com/wangzan101/Mika/pull/745) · [#746](https://github.com/wangzan101/Mika/pull/746) · [#767](https://github.com/wangzan101/Mika/pull/767) · [#912](https://github.com/wangzan101/Mika/pull/912) | **×5** — 改时区后按当地时间重算计划;压缩时保留「进度调用之后才是 ask_user」的那一轮;备份导入先全量 staging,失败不破坏旧数据;导出拒绝超过导入上限的备份;Markdown 导出转义用户原文中的列表、删除线与 setext 标题 |
| [opengeos/GeoLibre](https://github.com/opengeos/GeoLibre) | ![](https://img.shields.io/github/stars/opengeos/GeoLibre?style=flat-square&label=%E2%98%85) | [#3301](https://github.com/opengeos/GeoLibre/pull/3301) | 新增 `readPluginAsset` app API,供插件自带资源读取 |
| [TestSprite/testsprite-cli](https://github.com/TestSprite/testsprite-cli) | ![](https://img.shields.io/github/stars/TestSprite/testsprite-cli?style=flat-square&label=%E2%98%85) | [#723](https://github.com/TestSprite/testsprite-cli/pull/723) · [#724](https://github.com/TestSprite/testsprite-cli/pull/724) | **×2** — 统一 JUnit 报告参数规则;同名测试保持区分 |
| [opengeos/geoai](https://github.com/opengeos/geoai) | ![](https://img.shields.io/github/stars/opengeos/geoai?style=flat-square&label=%E2%98%85) | [#949](https://github.com/opengeos/geoai/pull/949) · [#950](https://github.com/opengeos/geoai/pull/950) | **×2** — 尊重 `device`/`model` 参数;补回缺失的 einops 依赖 |
| [reticlehq/reticle](https://github.com/reticlehq/reticle) | ![](https://img.shields.io/github/stars/reticlehq/reticle?style=flat-square&label=%E2%98%85) | [#2147](https://github.com/reticlehq/reticle/pull/2147) | FOREIGN 探测失败重试一次;fill 拼写映射到正确类型 |

</div>

<p align="center"><sub>表内每条 PR 都带链接;累计 51 条作者合并,其中 4 条在自有仓库;`source-audit` 经维护者 PR #1159 落地,我们的 #1158 已关闭,不计入作者合并</sub></p>

### 📊 数据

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

<p align="center"><sub>数字采集于 2026-11-23 GitHub API · 每一条都能点开上面的链接验证</sub></p>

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
