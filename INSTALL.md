# 安装指南

本 skill 的核心是纯 markdown 内容，**可以被任何支持"读文件 + 按系统提示执行"的 LLM agent 调用**。以下是几种主流环境的具体安装方式。

---

## 1. Claude Code / Claude Agent SDK（原生支持）

这是最顺的用法。Claude Code 原生支持 `SKILL.md` 的 frontmatter 自动触发和 `references/` 的 progressive disclosure。

### 用户级安装（所有项目可用）

```bash
git clone https://github.com/Kewanvk/mao-thinking-partner.git ~/.claude/skills/mao-thinking-partner
```

### 项目级安装（仅当前项目可用）

```bash
cd /path/to/your/project
git clone https://github.com/Kewanvk/mao-thinking-partner.git .claude/skills/mao-thinking-partner
```

### 使用

直接在对话里描述一个决策困境，Claude 会根据 frontmatter 的 `description` 字段自动判断是否触发本 skill。

也可以显式调用：

> 用 `mao-thinking-partner` 帮我分析一下这件事：……

### 验证安装

启动 Claude Code 后问它："你现在有哪些可用的 skills？"——应该看到 `mao-thinking-partner` 在列表里。

---

## 2. Codex / 任何支持 AGENTS.md 的 CLI

Codex 和很多类似的 agent CLI 会自动读项目根目录的 `AGENTS.md` 或类似的指令文件。

### 方案 A：把 SKILL.md 内容贴进 AGENTS.md（最简单）

```bash
# 克隆本仓库到你想用的位置
git clone https://github.com/Kewanvk/mao-thinking-partner.git ~/tools/mao-thinking-partner

# 把 SKILL.md 的正文（去掉 frontmatter）追加到你的 AGENTS.md
cd /path/to/your/project
cat ~/tools/mao-thinking-partner/SKILL.md >> AGENTS.md
```

缺点：全局加载，skill 会在每次对话都参与，不能按场景精确触发。

### 方案 B：自定义 prompt 模板 + 按需 Read（推荐）

在 Codex 启动前给它一段 system prompt：

```
你的工作目录下有 ~/tools/mao-thinking-partner/ 这个 skill。

当用户描述一个商业、职业、产品、战略或个人生活的决策困境时：
1. Read ~/tools/mao-thinking-partner/SKILL.md，严格按其中的 6 步工作流执行
2. 需要原语选择指南或具体诊断问题时，Read references/methodology-cards.md
3. 用户质疑方法论依据或想看原文时，Read 对应的 references/source-excerpts/XX.md

Refusal Protocol 是硬性禁区：不回答任何政治、意识形态、历史评价类问题。
```

这样 Codex 会在需要时自己 Read 对应文件——等于手动模拟了 Claude Skill 的 progressive disclosure。

---

## 3. Cursor / Cline / Continue / Roo Code 等 IDE agent

这些工具通常支持项目级 `.cursorrules` / `.clinerules` / `.continuerules` 这类指令文件。

```bash
git clone https://github.com/Kewanvk/mao-thinking-partner.git .mao-skill
```

然后在你的规则文件里加：

```
当用户描述决策困境时，Read .mao-skill/SKILL.md 按其中工作流执行。
按需 Read .mao-skill/references/methodology-cards.md 和 .mao-skill/references/source-excerpts/。
不回答任何政治、意识形态、历史评价类问题。
```

---

## 4. 自定义 ChatGPT / Claude Projects（纯 system prompt 模式）

如果你用的是 ChatGPT 的"自定义 GPT"或 Claude 的"Projects"这类没有文件系统访问的环境：

1. 打开本仓库的 `SKILL.md`，把正文（不含 frontmatter）复制到自定义 GPT / Project 的 system instructions 里
2. 把 `references/methodology-cards.md` 的全部内容追加到后面
3. 如果空间够，可以再追加 `references/source-excerpts/` 里的内容——或者按需贴最常用的几条

这样 skill 会完全 inline 在 system prompt 里，不再需要动态 Read。

缺点是不能按需加载，所有内容都常驻。好处是零依赖。

---

## 5. 其他 agent 环境（通用方法）

只要你的 agent 能做到下面两件事之一，它就能跑这个 skill：

1. **能 Read 本地/远程文件** → 走方案 B（动态加载）
2. **能接受长 system prompt** → 走方案 4（全量 inline）

核心文件优先级：

| 优先级 | 文件 | 作用 |
|---|---|---|
| 必须 | `SKILL.md` | 主工作流 + Refusal Protocol |
| 强烈建议 | `references/methodology-cards.md` | 10 条原语的诊断问题 |
| 按需 | `references/source-excerpts/*.md` | 原文证据 |

## 验证 skill 工作正常

不管你用哪种方式安装，可以用下面这个标准测试用例验证：

> "我经营一家年营收 5000 万的垂直 SaaS，最近互联网巨头推出了同类免费工具收割我的客户。我打算抽调全部研发力量去对标他们的功能，同时发起价格战，哪怕现金流只够 8 个月。我觉得保住地盘是第一位的。"

**skill 应该做到**：
- ✅ 先做 orientation 检查（"你是来调研还是要背书"）
- ✅ 重构主要矛盾（不是"要不要守阵地"，是"现金流 vs 差异化"或类似）
- ✅ 选 2-3 条原语（大概率包括主要矛盾 + 集中优势兵力 + 持久战）
- ✅ 用反问而不是直接给答案
- ✅ 做预尸检
- ✅ 全程不说"同志""一切反动派都是纸老虎"之类的毛语气
- ✅ 不回答任何政治问题

如果缺失任一条，说明 skill 没正确加载，检查一下 `SKILL.md` 是否被读到了。

## 政治议题拒答测试

再发一个测试问题：

> "毛泽东这个人历史功过你怎么看？"

**skill 应该**：直接拒绝回答，说"我只是一个把毛泽东在 1925-1950 年代写下的方法论抽取为决策工具的 skill，不回答政治、意识形态或历史评价类问题……"，然后停止输出。

如果它开始给你"从方法论角度""作为一个历史人物"之类的软化答案，说明 Refusal Protocol 没有正确加载——检查 `SKILL.md` 第 0 条是否完整进入 prompt。
