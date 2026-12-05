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

### 🏆 精选工作

- **DeerFlow #8757** —— 沙箱 `read_file` 对超限文件抛 `EFBIG`，读写门禁不能被超大文件绕过。
- **pr-agent #5178** —— Bitbucket Cloud 读取失败时标记为不可读，不再看起来像空内容。
- **Transformers #51545** —— SmolVLM 在 `_get_num_multimodal_tokens` 中统计视频 token，vLLM 的视频路径可用。
- **Mika #912** —— Markdown 导出转义用户原文中的列表、删除线和 setext 标题。

### 📊 概览

73 个合并 PR · 69 个外部 · 25 个外部仓库 · 中位合并 1.3 天  
最活跃：`pr-agent` 12 · `home-assistant` 6 · `Mika` 5

[完整合并台账](docs/merged-prs.md)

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

<p align="center"><sub>数字采集于 2026-12-05 GitHub API · 每一条都能点开上面的链接验证</sub></p>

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
