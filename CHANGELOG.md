# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 格式。

## [0.1.0] - 2026-04-14

### 首次发布

从零建成的完整 skill，包含：

#### 核心
- `SKILL.md` — 6 步工作流骨架 + Refusal Protocol（政治议题硬性拒答）+ Anti-Patterns
- `references/methodology-cards.md` — 10 条原语的完整诊断卡片（每条包含适用决策 / 用得好 vs 用得烂 / 诊断问题 / 常见误用 / 与其他原语的组合）
- `references/source-excerpts/01-10.md` — 10 条原语对应的原文摘抄和案例

#### 10 条方法论原语

哲学层：
1. 主要矛盾 / 次要矛盾
2. 矛盾的主要方面
3. 实践论 · 认识—实践—再认识
4. 调查研究 · 没有调查就没有发言权

战略层：

5. 集中优势兵力，各个歼灭
6. 持久战三阶段
7. 游击战原则（十六字诀）

组织关系层：

8. 阶级 / 力量分析
9. 统一战线 · 又团结又斗争
10. 群众路线 · 从群众中来到群众中去

#### 蒸馏方法论
- 原语人工拍板（不让 LLM 从全文聚类），避免滑向金句复读
- 分层设计：SKILL.md 骨架 + methodology-cards 诊断卡 + source-excerpts 原文库
- 原语卡片参考 Skill Forge 的 5 问提取框架
- 工作流结构参考 thinking-partner 的 6 步设计
- Friction 机制参考 Lolla 的"避免 fluency 吞噬 friction"思路

#### 评测
- 10 轮独立 Gemini 测试全部通过（测试场景：SaaS 战略防御 / 制造业组织政治 / 内容创作速胜论 / 高端品牌副牌 / 硬科技投资谈判 / 医疗 AI 产品路线 / 环保 NGO / 个人家庭财务 / 空降管理者 / 极端情绪化议题）
- 完整测试记录存在 `logs/test-transcripts.md`

#### 文档
- 中文 README.md（含定位、免责声明、快速上手、项目结构）
- INSTALL.md（多平台安装指南：Claude Code / Codex / Cursor 等 IDE agent / 自定义 GPT / 通用环境）
- CONTRIBUTING.md
- LICENSE（MIT）

---

## 规划中

### [0.2.0] 候选方向
- 增加 5 条原语（考虑方向：《论十大关系》的平衡术、人民内部矛盾的区分、论联合政府的治理思路）
- 每条原语补 2-3 个经过验证的现代商业 / 个人决策案例
- 原语之间的"推荐组合"图谱
- 更精细的触发条件指南（尤其游击战原语的低使用率问题）

### [0.3.0] 候选方向
- 英文版 README + SKILL.md 翻译（保持中英双语）
- 一个 web playground：让用户不装 Claude Code 也能试用
