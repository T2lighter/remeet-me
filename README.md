# remeet-me

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/runtime-Multi--Runtime-7c3aed.svg" alt="Multi-Runtime">
  &nbsp;
  <img src="https://img.shields.io/badge/lang-中文-22c55e.svg" alt="Language">
</p>

> 通过结构化的自我采访，重新认识一个阶段的自己——多次访谈之间，沉淀出跨周期的变化。
>
> A skill that turns life-review into a structured self-interview — the AI plays a curious interviewer, not an analyst. Now with cross-cycle memory: prior reports become silent context, and each new report shows how you've changed.

---

## English (brief)

**remeet-me** is a skill for reviewing a life period — the past half-year, a year, or the time after a turning point. Instead of asking the AI to summarize you, it makes the AI act as a **curious interviewer** who tracks the threads surfacing in what you say, digs one layer at a time (fact → feeling → reason → pattern → change), and finally produces a profile report faithful to your own words.

- **Role**: interviewer (draws you out), not analyst (labels you)
- **Native language**: Chinese — the skill content is Chinese and works best for Chinese-speaking self-reflection
- **Grounded in**: motivational interviewing (OARS), Bloom's taxonomy, qualitative-research methodology, life-direction research (PERMA, Ikigai, Oishi's three dimensions)
- **Refuses**: chicken-soup "growth" narratives, labeling ("you are a ___ person"), forced positive framing
- **Question log**: every question's on-the-spot decision (wording, trigger, technique, goal, rejected alternative — plus one line on how you responded) is silently logged to `question-log.md`, on by default, off anytime. The companion skill [why-ask-that](https://github.com/T2lighter/why-ask-that) later decodes "why did it ask that" into questioning craft you can keep.
- **Cross-cycle memory**: finished reports are archived (never overwritten); on a new cycle, prior reports become silent background context, and the report gains a "longitudinal change" section.

### Install

```bash
git clone https://github.com/T2lighter/remeet-me.git <skills-dir>/remeet-me
```

Skills directory by runtime (`~` = `%USERPROFILE%` on Windows):

| Runtime | Skills directory |
|---|---|
| Claude Code | `~/.agents/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills/` |
| Other skills-compatible runtimes | see their docs — same install |

Then tell your agent: *"帮我采访一下我自己这半年的变化"* — the skill auto-triggers.

---

## 中文介绍

### 这是什么

`remeet-me` 是一个 Agent Skills 标准技能，帮你**通过自我采访，重新认识一个阶段的自己**——可能是最近半年、一年、某段关系结束后、某次职业转折之后。

它不是"帮我总结一下上半年"那种年度总结器。区别在这：

| | 年度总结器 | remeet-me |
|---|---|---|
| **谁在说话** | AI 替你总结 | 你自己说，AI 来问 |
| **AI 的角色** | 分析师（替你下定义） | 采访者（把你引出来） |
| **产出** | 成就清单 + 成长叙事 | 忠实于你原话的人物访谈报告 |
| **挖多深** | 表面总结 | 事实 → 感受 → 原因 → 模式 → 变化，逐层追问 |
| **允许平淡/矛盾吗** | 要"成长" | 允许"还没想清楚"，不灌鸡汤 |

一句话：一个是 AI 替你讲，一个是 AI 陪你把自己重新讲一遍。

### 为什么需要一个专门的技能

- **人对自己的变化感知是模糊的**——记忆有偏差，叙事会不自觉地自我美化或自我贬低。
- **自我理解没法靠"被告知答案"，只能靠"自己说出来"**。AI 直接说"你其实是个缺乏安全感的人"是贴标签，不是理解。真正的理解是你自己叙述时忽然"啊，原来我是这样"。
- **真正重要的主题是"浮现"的，不是"规划"的**。预设模块只是地图，主线会在你说话时自然浮出来。

一句话：它用采访者的姿态，陪一个人用自己的话，重新讲一遍某个阶段的自己。

### 核心特点

- **采访者姿态，不是分析师**：好奇、克制、不替你下定义、不急着给方案。
- **五层追问**：事实 → 感受 → 原因 → 模式 → 变化，保证深挖不跳层。
- **动态追踪主线**：默认模块只是菜单，真正问什么由你说的话决定。
- **断点续传**：长对话跨多次进行，进度存成 `progress.md`，随时接着聊。
- **停止权在你**：AI 永不主动结束访谈、永不问"还有没有想留的"式收口试探——只有你明确说"这次采访就到这里"，访谈才收口。**提问也可以叫停**：你说"别问了"，它就只听着、只复述；等你缓过一段，它最多轻轻问一次"关于 X，我有个问题，可以问吗？"——你说不用就不再问，你说"你问吧"就恢复提问。
- **提问日志**：访谈中每个提问的现场决策（原文/触发/技法/目的/弃用）静默记录到 `question-log.md`，每条末尾还附一行你的回应要点——它是评"这一问效果如何"的唯一依据。默认开启，说"这轮别记提问日志"随时关；文件就在那，你随时可看。供配套技能 [why-ask-that](https://github.com/T2lighter/why-ask-that) 事后拆解"为什么这么问"，把提问手艺变成你能带走的能力。
- **跨周期记忆**：每个阶段的报告归档保留（不互相覆盖）；新一轮访谈时，历史作为沉默的背景——不主动炫耀"记得你"，只在当前线索撞上历史重复时才轻轻提起。
- **跨期记忆索引**：首期归档起，自动维护一份后台的 `记忆索引.md`（主线卡 / 反复浮现的词 / 主题总表 / 散点 / 背景区 / 档案），此后每期增量更新。它只用来让采访者接住你说过的话、记得没问完的钩子，不进入对话和报告；可随时说"别维护索引"，也可直接删（重建前会备份）。你说过"这个以后要问我"的钩子会标成**必问**，永远不会被自动清掉。
- **提历史必带内容**：提到过去时不只报日期和主题名，会把当时具体聊了什么一起端出来——"去年 11 月那份里反复出现的'清空'，当时你说的是每天下班前把收件箱清到零，清不完就觉得这天没收尾"。默认你已记不清，不让你靠回忆去补。（同一原则适用于列候选、列快照、报告里的跨周期聚簇。）
- **纵向变化**：报告里看主题怎么跨周期迁移、哪些词反复出现，把"单阶段快照"变成有时间线的东西。
- **人物访谈报告**：最后生成一份有事件、有原因、有认知变化的报告。
- **HTML 沉淀**：归档后默认生成一份单文件 HTML（主线串联 / 关键词 / 要点 / 未决），作为给人读的二次合成；说"这次不要 HTML"就不做，不覆盖旧文件。
- **拒绝鸡汤和贴标签**：允许矛盾、平淡、"还没想清楚"，不强行"成长"。

### 那我直接问 ChatGPT / 豆包 / DeepSeek 帮我复盘不行吗？

能，但结果很不一样。通用 AI 默认**给你一个答案**：你说"帮我总结上半年"，它给你一份"你变得更成熟了"的总结——好听，但那是它**替你**下的定义，不是你自己看出来的。它还会不自觉地往"成长叙事"上靠（鸡汤），把矛盾和平淡抹平。

remeet-me 反过来：它**不给你答案**，它问你。一次一个主问，必要时带同方向递进问，从具体事件进入，一层层往下。真正的自我理解不是被告知的——是你自己在叙述里忽然"啊，原来我是这样"。那一刻，才是这次复盘真正值钱的东西。

通用 AI 帮所有人说差不多的话；remeet-me 只在乎**你**说出了什么。

### 理论根基（内化运用，不向你背诵）

动机式访谈（OARS）、布鲁姆认知阶梯、苏格拉底诘问、第一性原理、水平思考；人生方向研究（PERMA、Ikigai、Oishi《Life in Three Dimensions》、舒伯生涯彩虹图）。这些是技能内部挖深的锚点——访谈时你只会感到"被认真倾听"，不会被上理论课。

### 技能的构造

```
SKILL.md（常驻现场，~63KB）
├── 进程状态机：三阶段、停止权在你、静默写盘、危机红线
├── 核心技巧：四种透镜、五层追问、主题权重、反射倾听
└── 核心菜单：七模块速览（方向的地图）

references/（按需展开，渐进披露）
├── techniques.md           技巧的展开——"怎么问"（卡壳/防御时读）
├── anchors.md              方向的展开——"往哪挖"（聊到职业/学习时读）
├── question-log.md         提问日志格式规范（写日志时读）
├── output-report.md        报告结构与自检清单（用户点头出报告时读）
├── archive-continuity.md   文件结构、归档 CHECKPOINT 与快照规则（需要目录树 / 归档 / 丢弃时读）
├── html-digest.md          HTML 沉淀的结构、行文与自检（归档后生成时读）
├── memory-index.md         跨期记忆索引（归档/重建/迁移时读）
├── migration.md            首次建索引与旧快照回溯（只在那时读）
└── progress-template.md    progress.md 完整模板与字段说明（建盘/首次写入前读）
```

访谈的素材永远来自你的原话——references 是看素材的镜头，不是提问的题库。流程文件（日志/报告/归档/索引）只在对应阶段加载，访谈进行中不占上下文。

### 如何安装

```bash
git clone https://github.com/T2lighter/remeet-me.git <skills目录>/remeet-me
```

各 runtime 的 skills 目录（`~` 在 Windows 即 `%USERPROFILE%`）：

| Runtime | Skills 目录 |
|---|---|
| Claude Code | `~/.agents/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills/` |
| 其他 skills-compatible runtime | 见各自文档，装法相同 |

如果 `remeet-me` 目录已存在，先删除或改名。安装后无需任何配置。

### 如何使用

1. 告诉你的 agent 你想回顾哪个阶段、为什么现在想做这次访谈、希望最后留下什么。
2. agent 会先用一两句话说明它扮演的角色（建立安全感）。
3. 开始采访——一条消息跟一个方向：1 个主问，用户展开后可带同方向的 0–3 个递进问，问号合计 ≤4；默认单问，从具体事件进入，逐层深挖。可以用语音、意识流，说乱了也没关系。
4. 随时可以说"先不展开这个""这个问题以后再说"，节奏由你控制。
5. 聊得差不多了，说一声，agent 生成报告（存为 `report.md`）——报告是阶段性总结，不算结束：你还没说结束，出完报告就接着聊；你说了结束，报告是收口的一部分。
6. 访谈可以跨多次对话——进度自动存在 `remeet-me/progress.md`。
7. 说"这次采访就到这里"收口时，它会轻轻提议一句：要不要让配套的 [why-ask-that](https://github.com/T2lighter/why-ask-that) 跑一份快速提问分析？——只提议，你点头它才动；不要也行，日志一条不少，之后随时可跑完整分析。
8. 会话结束（哪怕只聊了一半）可选**归档**成一份带日期的快照（如「十月那一周」）。下次开新会话时：如果当前区还留着上次没归档的进度、而你开场又没提具体内容，它会先问一句——接着上次、还是重开（重开可以先把上次归档，或直接丢弃）；你开场就说了具体的事，它就直接接住、不动这些文件；没有残留时，它会默认接着上次那条线继续，也可以说"想聊点新的"重新开场。历史作为背景记着。也可以"就做这一次"、不留历史。
9. 第一次归档起，agent 会维护一份后台的跨期记忆索引；不想要随时说"别维护索引"。同一周的多次访谈（哪怕各自独立、聊的是不同的事）算**同一期**，只占主题总表一行。你说过"这个以后要问我"的钩子会标成**必问**，永远不会被自动清掉。

### 什么时候会触发

当你说"采访自己""做人生复盘""整理半年/一年的变化""重新认识某个阶段的自己""看看自己这阵子变成了什么样"时——即使没明说"采访"，只要表达出回顾、回看、理解自己某个阶段变化的意图，就应主动启用。

### 目录结构

**仓库本身**（clone 后得到）：

```
remeet-me/
├── SKILL.md              # 技能主体（核心指令 + 指针）
├── references/
│   ├── techniques.md           # 提问技巧内功（按需深入查阅）
│   ├── anchors.md              # 理论锚点详解（按需查阅）
│   ├── question-log.md         # 提问日志格式规范（写日志时读）
│   ├── output-report.md        # 报告结构与自检（生成报告时读）
│   ├── archive-continuity.md   # 文件结构、归档 CHECKPOINT 与快照规则（需要目录树 / 归档 / 丢弃时读）
│   ├── html-digest.md          # HTML 沉淀结构、行文与自检（归档后生成时读）
│   ├── memory-index.md         # 跨期记忆索引（归档/重建/迁移时读）
│   ├── migration.md            # 首次建索引与旧快照回溯（只在那时读）
│   └── progress-template.md    # progress.md 完整模板与字段占位（建盘/首次写入前读）
├── README.md
├── LICENSE
└── .gitignore
```

**运行时产物**（技能在你当前工作目录下创建，不纳入仓库）：

```
remeet-me/
├── progress.md           # 当前周期进度（纯原词）
├── question-log.md       # 提问日志（供 why-ask-that 分析）
├── report.md             # 当前周期报告
├── 记忆索引.md           # 跨期记忆索引（派生缓存，常驻；可删，重建前备份）
├── 记忆归档.md           # 休眠/深归档主线全文卡（非驻）
└── archive/              # 会话快照（每次归档一份，命名 = YYYY-Wnn-主题[-Part2]，再冲突 -Part3…）
    ├── YYYY-Wnn-主题-progress.md
    ├── YYYY-Wnn-主题-question-log.md
    ├── YYYY-Wnn-主题-report.md
    └── YYYY-Wnn-主题-沉淀.html   # 归档后生成的 HTML 沉淀
```

## License

[MIT](./LICENSE) © T2lighter
