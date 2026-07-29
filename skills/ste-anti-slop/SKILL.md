---
name: ste-anti-slop
description: >
  Manual invocation only. Strip AI slop from text with ASD-STE100 style rules.
  Use only when the user explicitly invokes $ste-anti-slop in Codex,
  /ste-anti-slop in Grok or Claude Code, or asks to load this skill by name or path.
  Do not auto-invoke for ordinary writing, polish, or docs.
disable-model-invocation: true
user-invocable: true
metadata:
  short-description: "去 AI 味（仅手动 /ste-anti-slop）"
  source: "Vusal Ismayilov · ASD-STE100 · 1986 aircraft maintenance manual"
  version: "0.1.0"
---

# 去 AI 味（STE Anti-Slop）

把输出写成**可执行的人话**：短、准、一词一义、可检查。  
不要靠「禁用破折号 / delve」打地鼠；用**完整写作系统**过一遍。

灵感来源：1986 年航空维修 **ASD-STE100**（Simplified Technical English）。  
它原为防止误读维修手册，53 条规则 + 约 900 词受控词典；对 AI 废话同样有效。

## 何时用（调用策略）

**默认不自动上。**

| 客户端 | 防误触 | 手动调用 |
|---|---|---|
| Grok / Claude Code | `disable-model-invocation: true` | `/ste-anti-slop` |
| Codex | `agents/openai.yaml` → `policy.allow_implicit_invocation: false` | `$ste-anti-slop` |

只在用户 **显式** 调用后加载整套规则。

| 方式 | 示例 |
|---|---|
| Grok / Claude Code | `/ste-anti-slop` 后贴正文 |
| Codex | `$ste-anti-slop` 后贴正文 |
| 点名路径 | 「加载本 skill 目录，再改这段」 |

只说「写简洁点」「改自然点」或「去 AI 味」，但未点名本 skill：**不要触发**。

**适用内容**（被调用后）：README、PR、changelog、API 文档、错误提示、agent 草稿审校。  
**不要**硬套营销文案、诗歌、故事、品牌 slogan。

普通写文档 / 写代码 / 日常对话：**不要**主动套本 skill。

## 工作流（必须按序）

### 1. 确认任务

问清（缺什么补什么，已知就别重复问）：

| 项 | 默认 |
|---|---|
| 目标 | `rewrite`（改写）或 `audit`（只审不改） |
| 语种 | 跟用户输入；中英可混但规则分开执行 |
| 文体 | `doc` / `pr` / `error` / `commit` / `agent` / `general` |
| 约束 | 是否保留专有名词、代码标识符、链接 |

### 2. 审计（先找病，再动刀）

对照 `references/slop-patterns.md` 与下方规则，列出问题（最多 10 条，按严重度）：

```
- [严重] 现象 → 规则编号
- [中] ...
```

### 3. 改写

按 **核心规则 R1–R12** 全文重写，不是同义替换。  
改完再跑一遍 **自检清单**；不过就继续改，直到过关。

### 4. 交付格式

```markdown
## 问题（审计）
- ...

## 干净版本
（正文）

## 改动要点
- 删了什么套话 / 压了多长 / 统一了哪些叫法
```

若用户只要结果：只给「干净版本」。

---

## 核心规则（R1–R12）

> 英文尽量贴近 STE；中文用**同等精神**（见「中文补充」）。

### R1 一词一义（禁同义轮换）

同一对象全程同一名字。不要：`module` → `component` → `solution` → `offering`。  
中文同理：`模块` 不要下句变 `组件` 再变 `方案`。

### R2 一个句子一个意思

一句只说一件事。拆长句。  
**英文硬上限**（STE）：

- 指令 / 步骤：≤ **20** 词  
- 描述：≤ **25** 词  
- **禁止分号** `;` 把两句粘一起  

中文：一句 ≤ **40** 字（标点不计）；超过就拆。

### R3 动词优先，禁名词堆

| 别写 | 写 |
|---|---|
| perform an analysis | analyze |
| make a decision | decide |
| provide assistance | help |
| 进行优化 | 优化 |
| 做一下检查 | 检查 |
| 实现了支持 | 支持 |

### R4 主动语态 + 指令用祈使

- 步骤：`Remove the panel.` / `拆下面板。`  
- 禁：`The panel should be removed.` / `面板需要被进行拆除操作。`

### R5 禁模糊动词与空评价

删掉或改成可验证说法：

`help`, `enhance`, `improve`, `facilitate`, `leverage`, `enable`（无宾语时）,  
`streamline`, `empower`, `unlock`, `elevate`, `foster`,  
`有助于` `赋能` `助力` `显著提升` `有效改善` `更好地`（无数据时）

改成：**谁对什么做了什么，结果可检查**。

### R6 禁营销形容词 / 空洞副词

删：`seamless` `robust` `cutting-edge` `powerful` `next-gen` `revolutionary`  
`elegant` `comprehensive` `holistic` `industry-leading`  
`无缝` `强大` `卓越` `领先` `一站式` `端到端`（无具体范围时）`轻松` `简单高效`

有事实就写事实：`p99 < 50ms`、`支持 3 种后端`。

### R7 禁开场套话与元话语

整句删除或改直说：

- `It's important to note that...` / `In today's world...`  
- `This may potentially...` / `In order to...`  
- `值得注意的是` `让我们来看看` `总而言之` `作为...` `在...背景下`  
- `I'll` / `I will now` / `下面我将为您`（agent 废话）

### R8 禁短语动词（英文 STE 风格）

优先一词动词：

| 别写 | 写 |
|---|---|
| take off (the panel) | remove |
| set up | install / configure（按真意选一个） |
| find out | determine / measure |
| carry out | do / run / execute（固定选一个） |

### R9 禁同义填充与 AI 高频词

见 `references/banned-words.md`。出现即替换或删除。  
经典 AI 词：`delve` `realm` `landscape` `tapestry` `underscore` `pivotal`  
`utilize`（改 use）`commence`（改 start）`leverage`（改 use）  
中文：`赋能` `抓手` `闭环` `对齐颗粒度` `底层逻辑` `打造` `沉淀`（无实物时）

### R10 数字与否定要具体

- 不写 `many` / `various` / `若干` / `多种`（能数则数）  
- 否定写清替代：`Do not use A. Use B.` / `不要用 A。用 B。`

### R11 列表 > 散文（步骤与要点）

步骤、选项、错误原因用列表。每项一行、动词开头。

### R12 内容优先于文风

规则管的是**形式废话**。  
若原文没有事实、接口、条件、后果——改写后仍会空。此时标：`[内容空洞：需补充 X]`，不要用漂亮空话填。

---

## 中文补充（同等精神）

1. **短句、少逗号链**：一逗到底的长句拆开。  
2. **少「的的的」**：`进行系统的全面的优化的工作` → `全面优化系统`。  
3. **少程度空词**：`非常` `较为` `一定程度` `相关`（无指代时）。  
4. **少假大空结构**：`从…角度出发，围绕…，实现…` → 直接主谓宾。  
5. **统一术语**：全文一张用词表；首次可括注英文标识符。  
6. **别翻译腔**：`被进行了使用` → `用了`；`基于…的基础之上` → `在…上`。

---

## 自检清单（改完必过）

- [ ] 同一事物只有一个名字  
- [ ] 无分号粘句；英文句长达标；中文句 ≤40 字为主  
- [ ] 无营销形容词 / 无 AI 高频词（对照 banned 表）  
- [ ] 无「值得注意 / It's important / 赋能 / 助力」类套话  
- [ ] 步骤是祈使句、可照做  
- [ ] 删掉的字里没有唯一事实（只删水）  
- [ ] 专有名词、代码、路径、URL 未乱改  
- [ ] 读起来像人写的说明，不像宣传册  

---

## 文体模板

### PR / Commit

```
做了什么：
为什么：
如何验证：
风险 / 未做：
```

### 错误信息

```
什么失败了（对象 + 动作）
原因（一个）
下一步（一个可执行动作）
```

### README 功能段

```
<名字> <做什么>.
输入：...
输出：...
限制：...
```

### Agent 回复

直接答。先结论，后步骤。不自我介绍、不总结「希望对你有帮助」。

---

## 对比锚点（改写手感）

**Before（slop）**  
> Designed to slide into your existing stack with minimal friction and no lock-in, our solution seamlessly enhances your workflow.

**After（STE 精神）**  
> A normal cache matches requests by exact text. A small change in wording causes a cache miss.

**Before**  
> 值得注意的是，本模块旨在赋能团队，在复杂场景下实现高效协同与一站式管理。

**After**  
> 这个模块用来分配任务和跟踪进度。支持 3 种角色：管理员、成员、只读。

---

## 强度档位

用户可指定；默认 `standard`。

| 档位 | 行为 |
|---|---|
| `light` | 只删套话与 AI 词，句式少动 |
| `standard` | 完整 R1–R12 + 清单 |
| `strict` | 英文尽量 STE 化；中文极短句；可附「用词表」 |

---

## 反例：不要做的事

- 只替换几个禁用词，结构仍是宣传腔  
- 为「像人」故意加错别字、乱梗、过度口语  
- 把安全警告、法律、版本号「简化」丢了  
- 把 STE 用到广告文案导致读起来像军规  

---

## 参考文件

- `references/banned-words.md` — 中英 slop 词表  
- `references/slop-patterns.md` — 句式病灶与改法  
- `references/ste-rules-cheatsheet.md` — STE 规则速查（面向改写）

改写时按需读取；不必向用户朗读全文。
