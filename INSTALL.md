# Install ste-anti-slop

默认 **不自动触发**。装完后要显式调用：

| 客户端 | 调用 |
|---|---|
| Claude Code / Grok | `/ste-anti-slop` |
| Codex | `$ste-anti-slop` |

---

## Claude Code（推荐，可更新）

```bash
claude plugin marketplace add susyimes/ste-anti-slop
claude plugin install ste-anti-slop@ste-anti-slop
```

然后：`/ste-anti-slop` + 正文。

不需要本地 clone。Claude Code 会拉仓库并保持更新。

---

## Codex

```bash
codex plugin marketplace add susyimes/ste-anti-slop --ref main
codex plugin add ste-anti-slop@ste-anti-slop
```

然后：`$ste-anti-slop` + 正文。

本 skill 在 Codex 侧关闭了隐式调用（`allow_implicit_invocation: false`）。

---

## Grok

Grok 目前按 skills 目录扫描，不一定支持 Claude marketplace。

```powershell
# Windows
git clone https://github.com/susyimes/ste-anti-slop.git $env:TEMP\ste-anti-slop-repo
Copy-Item -Recurse $env:TEMP\ste-anti-slop-repo\skills\ste-anti-slop $env:USERPROFILE\.grok\skills\ste-anti-slop
```

```bash
# macOS / Linux
git clone https://github.com/susyimes/ste-anti-slop.git /tmp/ste-anti-slop-repo
cp -R /tmp/ste-anti-slop-repo/skills/ste-anti-slop ~/.grok/skills/ste-anti-slop
```

或在 `~/.grok/config.toml`：

```toml
[skills]
paths = ["D:/ste-anti-slop/skills/ste-anti-slop"]
```

然后：`/ste-anti-slop`。

---

## 手动 / 给 Agent 执行

把下面整段交给 agent（改路径按需）：

```
Install ste-anti-slop for this machine:

1. Clone https://github.com/susyimes/ste-anti-slop (branch main).
2. Copy skills/ste-anti-slop/ to the correct skills dir:
   - Grok: ~/.grok/skills/ste-anti-slop
   - Claude: ~/.claude/skills/ste-anti-slop  (or use plugin marketplace above)
   - Codex: follow Codex skills/plugin path, or use marketplace above
3. Confirm SKILL.md and references/ exist under that folder.
4. Do not enable always-on. User must type /ste-anti-slop or $ste-anti-slop.
```

---

## 验证

1. 新开一轮对话。  
2. 输入 `/ste-anti-slop` 或 `$ste-anti-slop`。  
3. 贴一段带「赋能 / seamless / It's important to note」的废文。  
4. 应得到短句、一词一义、少套话的改写。  
5. 普通聊天 **不应** 自动套本 skill。

---

## 更新

| 安装方式 | 更新 |
|---|---|
| Claude / Codex marketplace | 客户端按 marketplace 拉新版本 |
| git clone / copy | `git pull` 后再拷一次 `skills/ste-anti-slop` |

---

## 卸载

- Claude：`claude plugin uninstall ste-anti-slop`（以本机 CLI 为准）  
- Codex：对应 `plugin remove` / 从 marketplace 移除  
- Grok：删除 `~/.grok/skills/ste-anti-slop`
