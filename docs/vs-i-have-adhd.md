# ste-anti-slop 与 i-have-adhd：作用对比

两仓库都是「改 agent 输出形态」的 skill / 插件。  
**不高度重合**，更宜看成 **互补**，不是互相替代。

| | **[i-have-adhd](https://github.com/ayghri/i-have-adhd)** | **[ste-anti-slop](https://github.com/susyimes/ste-anti-slop)**（本仓库） |
|---|---|---|
| **要解决什么** | 读起来费劲：答案埋在中间、步骤乱、跑题 | 写得像 AI：套话、营销词、同义轮换、空话 |
| **输出像什么** | 行动优先、编号步骤、少枝节、进度可见 | 短句、一词一义、可检查事实、像维修手册 |
| **典型触发** | 「步骤拆开 / ADHD 友好」；可 always-on | 显式 `/ste-anti-slop` 或 `$ste-anti-slop`；默认 **不** 自动上 |
| **规则来源** | 可读性 / 执行导向的输出设计 | ASD-STE100（1986 航空维修文档英语）精神 |
| **最适合** | 调试步骤、操作清单、长回复收束 | README / PR / 错误信息 / 技术文档去 slop |
| **不适合** | 需要长篇论述、散文式解释时会太「清单」 | 广告、故事、品牌文案会写死 |

---

## 重合点（浅）

- 输出往往更短  
- 更可执行  
- 少废话  

两招叠用时，结果可能「又短又像清单」——那是 **叠加效果**，不是同一 skill。

## 不重合点（深）

| i-have-adhd 管、ste-anti-slop 不管 | ste-anti-slop 管、i-have-adhd 不管 |
|---|---|
| 先写下一步 | `delve` / seamless / 赋能 等词表 |
| 抑制跑题 | 一词一义、同义轮换 |
| 复述当前状态 | 句长、禁营销形容词 |
| 进度可见 | STE 式可检查事实 |

---

## 各自优缺点

### i-have-adhd

**优点**

- 会话级「怎么说话」：先行动、编号、少跑题  
- 可 always-on，适合长期改助手风格  
- 安装 / 插件形态成熟（marketplace）  

**缺点**

- 不去 AI 营销腔 / STE 术语纪律  
- 开 always-on 后，有时会过度清单化  
- 和「文档润色 / 去 AI 味」不是一类问题  

### ste-anti-slop

**优点**

- 专治 AI slop：词表 + 句式 + 可检查规则  
- 默认手动，不污染日常对话  
- 中英技术文案、PR / 错误信息很对口  
- 支持 Claude / Codex marketplace 与 Grok skills 目录安装  

**缺点**

- 不管 ADHD 阅读节奏（不会自动「先写下一步」）  
- `strict` 档会偏硬，别乱用在创意文案  
- Grok 侧仍多依赖 clone / copy（见 [INSTALL.md](../INSTALL.md)）  

---

## 怎么选 / 怎么叠

| 场景 | 用哪个 |
|---|---|
| 「别绕，告诉我下一步」 | i-have-adhd |
| 「这段 README / PR 太 AI」 | ste-anti-slop |
| 又要步骤清楚，又要文案不像 AI | 可先 ste-anti-slop 去套话，再 i-have-adhd 收步骤（或反过来，按你更烦哪边） |

**一句话：**  
一个管 **读 / 执行结构**，一个管 **去 AI 文风**。

---

## 安装（两端都是插件形态）

**i-have-adhd**（上游文档为准）：

```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd

codex plugin marketplace add ayghri/i-have-adhd --ref main
codex plugin add i-have-adhd@i-have-adhd
```

**ste-anti-slop**（本仓库）：

```bash
claude plugin marketplace add susyimes/ste-anti-slop
claude plugin install ste-anti-slop@ste-anti-slop

codex plugin marketplace add susyimes/ste-anti-slop --ref main
codex plugin add ste-anti-slop@ste-anti-slop
```

详见 [INSTALL.md](../INSTALL.md) 与 [README.md](../README.md)。

---

*整理自会话旁注（btw）中对两仓库作用的对比；表述以本仓库为准。i-have-adhd 为独立项目，版权与行为以其仓库为准。*
