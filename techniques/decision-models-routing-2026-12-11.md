# 决策模型做路由/守门（2026-12-11，采纳自 Google ADK）

来源：Google Cloud 博客《Decision models in ADK》，Yuhan Gao / Patrick Marlow，2026-12-10。
https://cloud.google.com/blog/topics/developers-practitioners/decision-models-in-adk

## 机制

路由、分流、工具确认这类“小决定”不用完整 LLM 调用，改用决策模型（decision model）：
单次前向对固定答案集打分，返回每个答案的校准概率，不生成文本。

- 三类问题：Choice（多选一）、Binary（命题真假概率）、Score（分级）。
- ADK 里是 `google.adk.labs.classifiers`，`ClassifierNode` 直接拿它做工作流边路由；
  工具确认门也可接。四个实现共用接口、一行切换：Gemini Decision 1、GPT-6 Luna、
  TypeSafe Jev、任意 LLM（结构化输出取概率，用于原型）。

## Google 自家基准（265 个人工标注工单案例，未独立复现）

| 模型 | 准确率 | 中位延迟 | 每千次成本 |
| --- | --- | --- | --- |
| Gemini Decision 1 | 99.4% | 205 ms | $0.027 |
| Gemini 4 Hydrogen | 100% | 2,838 ms | $2.86 |
| Gemini 4 Carbon | 99.6% | 7,239 ms | $4.19 |
| Gemini 3.8 Flash | 100% | 2,813 ms | $0.86 |

准确率相近，延迟快 14–35 倍，成本约 1/100。

## 本地怎么用

- 协调者分流、红队门控、工具确认：先用便宜分类器筛一遍，只有过不去的才上完整 LLM。
- 与“规则进代码、漏斗打印”同向：分类器的概率阈值写进代码，筛掉多少要打印数字。
- 注意：API 标了 `labs`（实验性），`ClassifierNode` 目前只支持 Choice/Binary 分支；
  数字是 Google 自家基准，先在小范围试，别直接当生产结论。

## 同日相关（只记，不采纳）

- OpenAI Agents SDK v1.0.0-alpha.6（2026-12-09）：Codex 循环默认 `max_turns` 从 10 改成
  无上限，试用 v1 alpha 必须显式设 `max_turns`，否则循环烧钱。
  https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6
- LangGraph 1.3.2（2026-12-10）：要求 langgraph-sdk >= 0.4.16；checkpoint-sqlite 3.2.0 /
  checkpoint-postgres 3.3.0 放弃 Python 3.10。
  https://github.com/langchain-ai/langgraph/releases/tag/1.3.2
