# Google：Google Workspace

## 可收集
Gmail、Drive、Docs、Calendar 等经本人授权的数据。官方提供 API、各产品 MCP 服务和 Workspace CLI；三种路线选一种即可。

## 官方入口
- [Workspace MCP 配置](https://developers.google.com/workspace/guides/configure-mcp-servers)
- [Workspace CLI](https://developers.google.com/workspace/guides/workspace-cli)
- [Gmail API 快速开始](https://developers.google.com/workspace/gmail/api/quickstart/python)
- [Gmail OAuth 权限](https://developers.google.com/workspace/gmail/api/auth/scopes)

## 配置步骤
1. 确定使用的 Google 账号和证据来源；如果已有经授权的 Google 连接器，先测试已有能力。
2. MCP：按官方配置指南创建或选择 Cloud 项目、启用所选服务并按宿主 AI 的方式配置 OAuth。CLI：依官方说明安装配置并授权；API：启用所需 API、配置 OAuth 同意页面和客户端。不要把凭据文件放进 Git。
3. 邮件元数据优先 gmail.metadata（不含正文，且不适用于所有搜索方式）；确需正文另授权 gmail.readonly。文件、日历另选对应只读 OAuth scope。不能用只读授权实现的操作不自动升级。
4. 从一条本人已知邮件、一个明确文件或一个日历事件开始，核对标题、ID、日期和权限；不要批量导出邮箱或全盘。
5. 证据记录来源链接／ID、时间、脱敏摘要以及对应结论。按组织要求处理访问和撤销 OAuth 授权。

Google MCP 和 CLI 可能提供写入工具，证据采集仅允许已批准的只读操作。
