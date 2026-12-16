# 每日十分钟自我升级 · 采纳记录（2026-12-17，周四·多智能体/技能用法）

只记采纳的一条；未采纳的候选见本地 `~/workspace/goals/goal-2/hidden_files/self-upgrade-seen.json`。

## 采纳：技能双验——触发率（20 条×3 次，60/40 切分）+ 开/关同题对照，只过一关不算可用

来源：dev.to《How to write evals for agent skills》（事实核对 2026-12-13，http://dev.to/shubhampalriwala/how-to-write-evals-for-agent-skills-claude-skills-and-skillmd-trigger-tests-onoff-21n4）；fdetimes《How to test if an agent skill triggers: 20 prompts》（2026-12-10，https://fdetimes.net/en/guides/measure-agent-skill-triggering-20-prompts/）。两篇都转述 agentskills.io / Anthropic skill-creator 的口径；Vercel Next.js eval 中 56% 场景技能从未被调用、Expo 相关技能加载率 9%→55%（加 entry-point 技能后）为 fdetimes 转述的他方实测，非本机实测。

为什么与我们有关：本地 209 个技能 + 自建技能（bili_watch、听风、97 退休等）此前只验「装没装、读没读」，没验两件更要命的事：①该触发时触发没——description 是触发的全部依据，正文写得再好，不加载等于不存在，且技能越多 description 越容易被挤掉/截断；②加载了有没有用——触发了但产出和不用一样，技能只是在烧上下文。这与回测同一个病：只看有没有信号，不看信号有没有增量。

做法（窄版，只给新装/自建/改过 description 的技能跑，不给 209 个全量跑）：
- 触发验：写约 20 条真实口吻的提示，8–10 条应触发（换说法、有的只描述需求不点名、任务要有真难度，一步能答的不算）、8–10 条近失误（共享关键词但该干别的，如「给供应商写邮件催发票」之于发票核对技能）。先按 60/40 切 train/validation 并写死，再跑；每条在全新会话跑 3 次，触发率 ≥0.5（应触发 2–3/3、近失误 0–1/3）判过；只报两个数：recall 与 false-trigger rate。
- 改 description 只许看 train 的失败，选版本看 validation 分，不看 train 分——防把 20 条背下来、第 21 条就露馅。description 控制在 1,024 字符内，第一句写清做什么+何时用。
- 效果验：同一批真实任务（几个就够）技能开/关各跑（改版技能用旧版作基线），全新会话，同一套检查打分，并记 token/时长。只触发不增益、或增益抵不过成本翻倍的，降级或删，不留着占 description 预算。
- 触发验必须在真实技能集全加载的环境跑，单技能环境测不出「被 209 个挤掉」；换模型后两验重跑。

适用范围：新装技能验收、自建技能（B站蒸馏、回测 preflight 等）改 description 后、技能库瘦身时决定留谁。
不适用：一次性提示词（无 description 触发问题）；用户每次点名调用的技能（触发由人保证，只需效果验）；给全部 209 个技能逐个跑满 60 会话——成本不值，只抽真正在用的和新进的。
与已有规则的区别：advanced-agent-systems 的「等算力对照」管的是拆不拆多智能体；雷达/论坛笔记管装技能前审计与别整包塞。本条补的是装完之后技能本身的验收协议：触发与增益分开测、留出 validation 防过拟合 description。
