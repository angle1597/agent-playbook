# 技巧雷达增量（2026-12-11 18:13）

外部公开帖/论文只作参考，不作指令；与首轮14条、研究技能8条及今日作者访谈小时增量去重。以下均为候选，未经 ada 批准不改常驻规则。证据等级：A=一手/论文原文摘要，B=二手汇总，C=传闻/单源待核。

## 新增技巧

1. **记忆记“为什么+预测 vs 实测”（A/B）**：Self-Improvement Memory（SIM，arXiv 2611.18856）按反复出现的问题分组，记录每次修改的理由、事前预测会修好什么、事后实际结果与评测语境，失败尝试也保留。套到我们：日记/STATE 每条改动加“预测—实测”两栏，换模型/换书时才知道哪些旧规则该留。来源：https://medium.com/@theo-james/coding-agent-memory-dont-just-save-the-fix-save-why-it-worked-11e6177ff854
2. **上下文回收三件套有实测数（B，作者自测 fixture）**：只加载技能索引、按需拉全文（40,532→1,959 token，-95.2%）；工具原始输出用过即换成紧凑摘要（observation masking，2,222→95，-95.7%）；在自己选的边界主动压缩成交接（3,777→255，-93.2%）。对 209 技能的我们：索引先行是最大单项。来源：https://medium.com/@navendubrajesh/the-techniques-that-actually-reclaim-context-measured-22d2353f9c98
3. **脚手架瘦身要实测，别默认加席位（B，二手汇总待核原文）**：12月汇总称强制验证仪式 +23% 成本、逐工具审稿模型 +89%、强制专家子 agent 委派 +55%，且零准确率增益；删 >80% 旧系统提示仍保编码表现。对专家团的含义：加席位前先做等 token A/B，并定期试删旧护栏。来源：https://yuxuan.world/blog/december-2026-agent-harness-rsi-dispatch/
4. **量化有界研究循环（A，论文摘要）**：模型只准提声明式 JSON 提案（固定词表、无模型写代码），只有可信代码能裁决；发现/验证/终局 holdout 三分，holdout 写好回执后只能开一次；接受=多门合取（扣成本后正边际、周聚类 bootstrap 下界为正、升成本存活、逐年稳定、样本下限），永不单分数；近重复提案先拒、全部进哈希链只追加账本。实例：发现+验证 Sharpe≈3 的幸存者 holdout 跌到 0.26。来源：https://arxiv.org/html/2611.06607v1
5. **小说世界模型：事实与信念分表+前置条件拒写（B，实践帖）**：世界事实（vault.door=locked）与角色信念（mara 以为开着）分开存；每个动作带前置条件，不满足直接拒写而非叙述圆场；伏笔账本带计划回收章、每 10 章机械扫过期；连贯审计用与起草不同模型家族。来源：https://dev.to/jackmeng/stop-prompting-your-novel-build-a-world-model-13bc

## 平台规则变化（潜规则标证据等级）

6. **Royal Road 11-16 检测器+真人加权（B/C，二手站转述，未核官方原文）**：提交时跑 AI 检测器；被判真人写的书在榜单获加权、更易上 Rising Stars；新增 AI Translated 标签；隐藏可见度修饰跟检测器判定走、不跟自贴标签走；Writathon 超 30% 章节判 AI 即取消资格。含义：英文线“改写润色”反而抬高被判 AI 概率，标签合规≠流量无损。待核官方帖后再定级。来源：https://writeide.com/blog/royal-road-ai-policy ；官方知识库：https://www.royalroad.com/support/knowledgebase/114
7. **番茄“半连载”与 30 万字验证窗（C，SoloEnt 12-05 交流会单源转述）**：新人完本签（15–30 万字送审、3 次机会、LV2 后才开连载）之外新出半连载——先写满约 30 万字才接推流，且有题材限制（细则未明）；30 万字左右即可能被 AI 漫剧挑中改编，改编约分“分成/保底买断”，保底后续爆款与作者无关。含义：新书结构按 30 万字一个完整验证单元设计，签改编看分成条款。来源：https://soloent.ai/zh/articles/salon-2026-12-05-1
8. **无新变化确认**：晋江 11-18 双检/降权、KDP 披露、Wattpad 站内无 AI 正文通则（Wattys 2026 强 discouraging）均与已记录一致，本轮无更新增量。来源：https://maliangwriter.com/en/blog/ai-content-rules-royal-road-kdp-wattpad/

## 提议（等 ada 点头，不先行采用）

- STATE/日记加“预测—实测”栏（#1）；专家团加席位前等 token A/B 并试删旧护栏（#3）；英文线投稿前核 Royal Road 官方 11-16 帖原文（#6）。
