# 技能包信任面：脚本默认关、MCP 应用绑定、延迟加载、不可信子 agent 人批

日期：2026-12-29（agent-systems radar §80）

## 规则

1. **技能/插件包是可执行代码**：不可信包脚本默认关（`allow_scripts=False`）；脚本执行走白名单（扩展名/脚本清单）+ 审批门，不靠包自报安全。
2. **插件声明的 MCP 端点由应用绑定**：只绑应用提供的 HTTPS 客户端，阻断模板 URL 与包自带/未批准凭证。包能声明需要什么，不能决定连到哪、用什么钥匙。
3. **技能延迟加载**：目录用紧凑 catalog，按需选中/激活，不全量塞初始上下文；技能来源（skill_source）可查，新增/改动后首次使用重新批准。
4. **仓库自带的子 agent 定义是不可信代码**：不可信目录里的磁盘子 agent 首次运行须人批准，批准绑定内容。
5. **框架升级先排空耐久运行**：跨版本重放可重发模型请求或失败；检查点恢复须带回审批名单/guardrail，旧检查点宁可拒绝恢复不许静默降权。

## 证据（来源+日期）

- OpenAI Agents SDK 主分支 PR #7007（2026-12-28 23:28 UTC 合并，未发版）：原生 Skill/Plugin、GitSource、ScriptRuntime 审批、bind_servers 应用绑定 MCP。https://sobasically.ai/stories/openai-python-agents-sdk-adds-native-skills-and-plugins/
- Pydantic AI v2.85.0（2026-12-28）：`MCP(include_skills=True)` 延迟技能、不可信目录子 agent 人批、return_schema 破坏性变更、耐久运行跨版本重放警告。https://aicoder.com/news/news-20261229-pydantic-ai-v2-85-0-mcp-skills-pax-harness

## 不适用

- 本地自写、已审技能可常开脚本，但仍记来源与版本；规则针对外部/仓库带入的技能与子 agent。
- 延迟加载不等于不加载审查：激活时仍走批准与白名单。
