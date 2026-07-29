# ste-anti-slop

Agent skill：去掉文本里的 **AI 味**（AI slop）。  
规则来自航空维修文档标准 **ASD-STE100**（Simplified Technical English），不是禁用几个词玩打地鼠。

兼容：**Grok** · **Claude Code** · **Codex**  
默认 **不自动触发**，只认显式调用。

---

## 灵感从哪来

1986 年，航空业为 **飞机维修手册** 制定了受控英语标准（后称 **ASD-STE100**）：

- 约 **53 条**可检查规则  
- 约 **900 词**受控词典  
- 目标：非母语机务也能读对步骤，少因误读出事  

核心不是「文采」，是 **一词一义、短句、主动语态、可执行**。

后来有人把同一套思路用在对抗大模型套话上（参见 Vusal Ismayilov 等讨论：*The cure for AI slop is a 1986 aircraft manual*）。  
本 skill 把那套精神收成 **R1–R12 + 词表 + 句式病灶表**，给 agent 当写作检验清单。

> 准确说法是 **航空维修手册 / 技术文档** 标准，不是飞行员操作手册。  
> 正式规范很长；这里是 **改写用子集**，不是 ASD 官方全文。

---

## 它解决什么

| 问题 | 做法 |
|---|---|
| 营销空话、AI 高频词 | 删或换成可核对事实 |
| 同义词轮换造成歧义 | 一词一义 |
| 长句、套话开场 | 拆句、直说 |
| 只禁 `delve` / 破折号 | 不够；用完整规则过一遍 |

**适合：** README、PR、changelog、API 文档、错误信息、agent 草稿审校。  
**不适合：** 广告文案、小说、品牌 slogan（会写死）。

---

## 目录

```
ste-anti-slop/
├── SKILL.md                 # 主流程 + R1–R12（Grok / Claude 等）
├── agents/
│   └── openai.yaml          # Codex 兼容：展示名 + 禁止隐式调用
├── references/
│   ├── banned-words.md      # 中英 slop 词表
│   ├── slop-patterns.md     # 句式病灶与改法
│   └── ste-rules-cheatsheet.md
└── README.md
```

---

## 安装

### Grok

```powershell
# 用户级
git clone https://github.com/susyimes/ste-anti-slop.git $env:USERPROFILE\.grok\skills\ste-anti-slop
```

或把本仓库拷到 `~/.grok/skills/ste-anti-slop`。

### Claude Code

拷到 `~/.claude/skills/ste-anti-slop`，或项目 `.claude/skills/ste-anti-slop`。

### Codex

拷到 Codex 的 skills 目录（以你本机 Codex 文档为准），保证存在：

- `SKILL.md`
- `agents/openai.yaml`

`openai.yaml` 已设：

```yaml
policy:
  allow_implicit_invocation: false
```

---

## 使用方法

### 调用（必显式）

| 客户端 | 命令 |
|---|---|
| Grok / Claude Code | `/ste-anti-slop` |
| Codex | `$ste-anti-slop` |

然后贴正文，或说明要改的文件路径。

示例：

```
/ste-anti-slop
把下面 README 去 AI 味，保留 API 名和链接：

（正文）
```

```
$ste-anti-slop
audit 这段错误信息，再 rewrite
```

### 可选参数（对话里说清即可）

| 项 | 取值 |
|---|---|
| 目标 | `rewrite`（默认）/ `audit`（只审不改） |
| 强度 | `light` / `standard`（默认）/ `strict` |
| 文体 | `doc` / `pr` / `error` / `commit` / `agent` / `general` |

### 默认交付

1. **问题（审计）** — 病灶 + 规则编号  
2. **干净版本** — 改写正文  
3. **改动要点** — 删了什么水、统一了什么叫法  

只要结果时，可说：`只要干净版本`。

### 为何不自动触发

`SKILL.md`：`disable-model-invocation: true`  
Codex：`allow_implicit_invocation: false`  

避免一提「写文档 / 润色」就套整套军规。需要时再 `/` 或 `$`。

---

## 规则速览（R1–R12）

1. 一词一义  
2. 一句一意；英文指令 ≤20 词、描述 ≤25 词；禁分号粘句  
3. 动词优先，少名词堆  
4. 主动语态；步骤用祈使  
5. 禁模糊动词与空评价  
6. 禁营销形容词  
7. 禁开场套话 / 元话语  
8. 英文少用短语动词  
9. 对照 `banned-words.md`  
10. 数字与否定要具体  
11. 步骤用列表  
12. 没事实就标空洞，不编漂亮空话  

细节见 `SKILL.md` 与 `references/`。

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

## 参考

- ASD-STE100（Simplified Technical English）— 航空技术文档受控语言  
- Vusal Ismayilov 等关于 *AI slop* 与 1986 aircraft manual 的讨论  

本仓库 **不** 分发 ASD 官方全文。正式合规写作请以 ASD 现行规范为准。

---

## License

MIT（见 `LICENSE`）。规则思想来自公开讨论的 STE 实践摘要，表述为独立整理。
