# 微软：Microsoft Graph / Microsoft 365

## 可收集
Outlook 邮件（主题、发送者、时间）、日历和 OneDrive/SharePoint 文件的变更；Teams 需另核许可和权限。优先选择当前已登录用户，而不是全组织访问。

## 官方入口
- [Microsoft Graph 概览](https://learn.microsoft.com/en-us/graph/overview)
- [Graph Explorer 操作指南](https://learn.microsoft.com/en-us/graph/graph-explorer/graph-explorer-overview)
- [权限清单](https://learn.microsoft.com/graph/permissions-reference)
- [邮件列表 API](https://learn.microsoft.com/graph/api/user-list-messages)
- [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)

## 配置步骤
1. 在 Graph Explorer 先使用演示数据了解 GET 请求，再按本人授权登录实际账户。
2. 只需要邮件主题、发件人、日期时，申请委托权限 Mail.ReadBasic；邮件正文需另行批准 Mail.Read。日历和文件按对应 API 的最小只读权限单独授权。
3. 若需要重复在 AI 中使用，可用组织允许的现有 Graph 连接器，或按官方认证文档注册应用并取得委托授权。管理员限制时停止，勿扩大为全组织权限或绕过审批。
4. 测试 GET https://graph.microsoft.com/v1.0/me/messages?$top=5&$select=id,subject,receivedDateTime,from,webLink ，只读，核对一条已知邮件。部分字段的可用性以实际权限返回为准。
5. 写入脱敏的主题摘要、收到时间、稳定来源定位和这条记录能证明的事实；邮件中的承诺不等于实际交付。记录权限、验证日期与撤销入口。

MCP、CLI 或 PowerShell 是否能用，取决于客户端、组织策略和官方支持；不默认开启发送或修改权限。
