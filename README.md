# ste-anti-slop

<p align="center">
  <strong>去掉 AI 味。用 1986 年飞机维修文档那套写法。</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/susyimes/ste-anti-slop?style=flat" alt="License"></a>
  <a href="https://github.com/susyimes/ste-anti-slop"><img src="https://img.shields.io/github/stars/susyimes/ste-anti-slop?style=flat" alt="Stars"></a>
  <a href="./COMPARISON.md"><img src="https://img.shields.io/badge/vs-i--have--adhd-blue?style=flat" alt="Comparison"></a>
</p>

Agent skill：去掉文本里的 **AI 味**（AI slop）。  
规则来自航空维修文档标准 **ASD-STE100**（Simplified Technical English）。  
不是禁用几个词玩打地鼠。

兼容：**Claude Code** · **Codex** · **Grok**  
默认 **不自动触发**，只认显式调用。

---

## 对比清单：vs [i-have-adhd](https://github.com/ayghri/i-have-adhd)

两仓库都改 agent 输出，**不高度重合**，是 **互补**。

| | **i-have-adhd** | **ste-anti-slop**（本仓库） |
|---|---|---|
| **要解决什么** | 读起来费劲：答案埋中间、步骤乱、跑题 | 写得像 AI：套话、营销词、同义轮换、空话 |
| **输出像什么** | 行动优先、编号步骤、少枝节、进度可见 | 短句、一词一义、可检查事实、像维修手册 |
| **典型触发** | 「步骤拆开 / ADHD 友好」；可 always-on | 显式 `/ste-anti-slop` 或 `$ste-anti-slop`；默认 **不** 自动上 |
| **规则来源** | 可读性 / 执行导向 | ASD-STE100（1986 维修文档英语）精神 |
| **最适合** | 调试步骤、操作清单、长回复收束 | README / PR / 错误信息 / 技术文档去 slop |
| **不适合** | 长篇论述、散文式解释（易过度清单） | 广告、故事、品牌文案（会写死） |
| **一句话** | 别把答案埋中间 | 别写成宣传册 |

| 场景 | 用哪个 |
|---|---|
| 「别绕，告诉我下一步」 | i-have-adhd |
| 「这段 README / PR 太 AI」 | ste-anti-slop |
| 步骤清楚 + 文案不像 AI | 可叠用（先去 slop 再收步骤，或反过来） |

优缺点、重合/不重合细节 → **[COMPARISON.md](./COMPARISON.md)**（仓库根目录）

---

## Install

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add susyimes/ste-anti-slop
claude plugin install ste-anti-slop@ste-anti-slop
```

然后输入 `/ste-anti-slop`。  
无需本地 clone：Claude Code 会拉仓库并保持更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add susyimes/ste-anti-slop --ref main
codex plugin add ste-anti-slop@ste-anti-slop
```

然后输入 `$ste-anti-slop`。  
已关闭隐式调用，不会随便自动套规则。

</details>

<details>
<summary><strong>Grok</strong></summary>

```powershell
git clone https://github.com/susyimes/ste-anti-slop.git $env:TEMP\ste-anti-slop-repo
Copy-Item -Recurse $env:TEMP\ste-anti-slop-repo\skills\ste-anti-slop $env:USERPROFILE\.grok\skills\ste-anti-slop
```

然后输入 `/ste-anti-slop`。

</details>

更多端、手动装、给 agent 执行的步骤见 [INSTALL.md](./INSTALL.md)。

---

## 灵感从哪来

1986 年，航空业为 **飞机维修手册** 制定了受控英语标准（后称 **ASD-STE100**）：

- 约 **53 条**可检查规则  
- 约 **900 词**受控词典  
- 目标：非母语机务也能读对步骤  

核心不是「文采」，是 **一词一义、短句、主动语态、可执行**。

同一套思路后来被用来对抗大模型套话（参见 Vusal Ismayilov 等讨论：*The cure for AI slop is a 1986 aircraft manual*）。  
本 skill 收成 **R1–R12 + 词表 + 句式表**。

> 准确说法是 **航空维修 / 技术文档** 标准，不是飞行员操作手册。  
> 本仓库是改写用子集，**不是** ASD 官方全文。

---

## 它解决什么

| 问题 | 做法 |
|---|---|
| 营销空话、AI 高频词 | 删或换成可核对事实 |
| 同义词轮换 | 一词一义 |
| 长句、套话开场 | 拆句、直说 |
| 只禁 `delve` / 破折号 | 不够；用完整规则过一遍 |

**适合：** README、PR、changelog、API 文档、错误信息、agent 草稿。  
**不适合：** 广告、小说、品牌 slogan。

---

## 使用

```
/ste-anti-slop
把下面 README 去 AI 味，保留 API 名和链接：

（正文）
```

可选：`rewrite` / `audit`，强度 `light` | `standard` | `strict`。

默认交付：问题列表 → 干净版本 → 改动要点。  
只要结果：说 `只要干净版本`。

---

## 改写手感

**Before**  
> Designed to slide into your existing stack with minimal friction and no lock-in.

**After**  
> A normal cache matches requests by exact text. A small change in wording causes a cache miss.

**Before**  
> 值得注意的是，本模块旨在赋能团队，实现一站式高效协同。

**After**  
> 这个模块用来分配任务和跟踪进度。支持 3 种角色：管理员、成员、只读。

---

## 仓库结构

```
ste-anti-slop/
├── COMPARISON.md            # vs i-have-adhd（根目录）
├── INSTALL.md
├── README.md
├── .claude-plugin/
├── .codex-plugin/
├── .agents/plugins/
├── skills/ste-anti-slop/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
└── LICENSE
```

---

## License

MIT

规则思想来自公开讨论的 STE 实践摘要。正式合规写作以 ASD 现行规范为准。
