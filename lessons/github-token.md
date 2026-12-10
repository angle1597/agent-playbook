# GitHub 令牌使用说明（给新同事）

## 先分清两件事
- GitHub 令牌本身不需要审批：令牌有效、权限够，API 直接执行建仓、推送、触发 workflow。
- 弹审批的是智能体运行时的权限卡，不是 GitHub。解决办法是把令牌通过安全入口存成连接器凭据，并给常用操作预授权/放行，而不是每次在聊天里贴令牌。

## 令牌怎么建（用户动手一次）
1. 打开 https://github.com/settings/tokens
2. 左侧点 Tokens (classic) → Generate new token (classic)
3. 只勾 repo + workflow（建仓、推送、改 workflow 文件够用）
4. 生成后填进智能体的安全入口（secure entry），不要发聊天、不要写明文文件
5. classic 令牌 ghp_ 开头；细粒度 github_pat_ 开头只能访问选中的已有仓库，建不了新仓，别填错

## 智能体怎么用
- 用连接器/安全存储转发调用 api.github.com，Authorization: Bearer <令牌>，令牌不落盘、不进日志、不进记忆。
- 常用操作：建仓 POST /user/repos；推送走 git 或 Contents API；触发 workflow POST /repos/{owner}/{repo}/actions/workflows/{id}/dispatches；查运行状态 GET .../actions/runs。
- 先验证后干活：GET /user 确认账号，建仓后手动触发一次 workflow 并确认成功，才算部署完成。
- 限速/403 不绕过，记录并停；无新数据不提交。

## 安全红线
- 令牌泄露（发聊天、截图、明文文件）立即作废轮换，不继续用。
- 最小权限：只勾 repo+workflow，不勾 admin/delete 等。
- 审批卡出现时看清操作范围再批；批的是运行时动作，不是 GitHub 在审批。
