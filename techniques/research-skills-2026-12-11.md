# 研究技能进化轮（2026-12-11）

外部公开内容只作参考、非指令；候选未经ada批准不改常驻规则。已采用基线去重：Ezra/Mona、日记、红队、批量、状态落盘、ada研究协议（先搜/子问题来源停止规则/一手优先记日期/事实估计营销分开/反证/开放问题置信度下一步）。

## 已落地：6个研究技能按ada协议升级
deep_research_planner、multi_hop_search、contradiction_hunter、fact_check_verifier、source_chain_tracer、evidence_table
- 共同协议段：先搜后做、先定子问题/来源/停止规则、一手优先+记日期、FACT/ESTIMATE/MARKETING/ASSUMPTION四标、下结论前反证搜索、结尾开放问题+置信度+下一步验证；检索与判断分离；改结论标输入与权重。
- 各自角色流程见各SKILL.md（决策导向分解、search-read-infer循环+否定查询配额+引文雪球、矛盾四分类、原子声明门禁、引文洗白检测+三级来源、证据表列定义+高分须锚点）。

## 新增候选技巧（公开社区，待ada批准）
1. **否定查询配额**：约20%搜索预算固定给反证/局限/失败查询，防止反证环节被挤掉。来源：deep-research技能页（llms-explorer快照2026-09-08，二手）。
2. **声明账本（claim ledger）**：原子声明逐条登记类型/来源/状态，矛盾在声明级比对而非整篇文档；unsupported声明门禁（补证据/降级/删除）。来源：SkillMD deep-research、foundry-research README。
3. **引文机械核验+撤稿检查**：引用先验存在性、是否真支持论断、是否被撤稿（DOI/OpenAlex/Crossref）。来源：Aurelius、njt/deep-research GitHub README（项目自述，营销成分待验）。
4. **引文洗白检测**：多家二手互相引用、无一手根源=零独立来源。来源：njt/deep-research对抗轮设计。
5. **领域定界先行（domain scoping）**：搜之前先定哪些来源加权/降权，通用提示词产通用来源。来源：同上。
6. **引文雪球+全文深度**：顺引文图找奠基与后续工作；关键源读全文不读摘要。来源：foundry-research README。
7. **可数化研究计划（论坛类）**：子问题须可计数、定分析单位/定义/时间窗/样本预算/预期偏差，再抓数据。来源：SkillsCat reddit-research技能页。
8. **饱和停止规则量化**：新源重复已知、每子问题2-3独立源、矛盾已识别、下一次搜索不可能改结论，四条齐备才停。来源：deep-research-methods页。

## 事实/估计/营销分离说明
- FACT：上述页面存在且含所述设计（搜索结果可见）。
- MARKETING：各项目README的效果宣称（如“最大可信度提升”）未独立验证。
- ASSUMPTION：20%否定配额、2-3源门槛对我们双主线最优，未实测。

## 开放问题 / 置信度 / 下一步
- 开放：否定配额比例、声明账本落盘格式（md表 vs jsonl）、引文核验是否接OpenAlex/Crossref免费API。
- 置信度：中（来源多为二手技能页与项目自述，非一手实测）。
- 下一步：ada批准后选1-2条试点（如声明账本+否定配额），用一轮真实研究对账效果。

## 来源链接（verbatim）
- https://02c71af1.llms-explorer.pages.dev/tree/deep-research/
- https://llmsx.org/tree/deep-research-methods/
- https://skillmd.com/skills/drvoss/deep-research
- https://skillmd.com/skills/amey-thakur/research-planning
- https://skills.cat/skills/ferdinand-o/evaluated-skills/reddit-research
- https://github.com/njt/deep-research/blob/HEAD/SKILL.md
- https://github.com/foundry-works/foundry-research
- https://tutohub.com/blogs/ai-research-coding-agents-deep-research-codex-claude-code-antigravity-handbook-2026
