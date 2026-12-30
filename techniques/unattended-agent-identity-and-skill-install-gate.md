# 无人值守 agent 身份与技能安装门（2026-12-30 雷达 §82）

## 规则
1. 无人值守 agent 身份与触发人分离：每 agent/类一个可单独吊销的机器身份（OAuth client-credentials 类），短命 token；模型/工具凭证只在网关侧，agent 内不持有上游凭证；可达模型集显式 allowlist，不默认全开。出事在 IdP 停单个 client，不动全局 IAM。
   - 来源：AWS Machine Learning Blog 2026-12-29 AgentCore governed model access 模式（官方模式文+示例，无基准）。
   - 坑：无 aud claim 的 token 须 allowedClients 限缩；双鉴权头会被网关拒绝，选一种鉴权方式。
2. 审批判不了默认拒绝：自动审批遇到须提问规则且判不了时，有人在场问人、无人拒绝，不静默放行；审批服务不可用不等于授权。
3. 技能安装前审查不可被执行时保护替代：框架升级若去掉技能静态检查+确认（如 MS-Agent v1.7.1，2026-12-29），本地补回安装前独立审查门；包校验/沙箱是第二道，不是第一道。
   - 来源：MS-Agent v1.7.1 发布说明二手复述，维护者自报，未独立运行。

## 不适用
- 单人交互式本地 agent 不必上完整 IdP/网关，但凭证不进 agent 上下文、技能先审后装两条仍适用。

## 升级后安全默认读回 + 计费默认值生效日复核（2026-12-30 雷达 §83）

- Kiro Crew 0.17.0（2026-12-24，官方 changelog）：升级自动关闭全部内置 denied-command 规则（含升级前已开的受保护分支推送/文件上传），YOLO 变成无时限全聊天 Trust 且穿透多数 deny 规则；不可逆云命令只在有人在场时拦截，定时/无人值守直接执行只记日志。口径：①框架升级后逐项读回 deny 规则、审批模式、信任时限，不假设旧设置延续；②「有人在场才拦截」对无人值守等于没拦截，不可逆动作的门须对定时运行同样生效或显式拒绝；③无时限全信任不得由升级静默继承，信任须带过期。来源：https://kiro.dev/changelog/crew/
- GitHub Copilot 代码评审计费（2026-12-30 生效，11-25 宣布）：未保存选择的 Business/Enterprise 组织改由组织付费；Adaptive 折扣 12-31 结束，2027-01-14 默认强度 Balanced→Adaptive。口径：谁付费、默认强度、折扣到期是带生效日的配置项，生效日当天复核实际账单归属。来源：https://blog.github.com/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/
