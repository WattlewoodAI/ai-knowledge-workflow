# 其他证据来源：邮箱、Git、工单与监控

## 官方参考
- [Git 文档](https://git-scm.com/docs/git-log)
- [GitHub REST API 文档](https://docs.github.com/en/rest)
- [Grafana 服务账号](https://grafana.com/docs/grafana/latest/administration/service-accounts/)

## 配置步骤
1. 邮箱：从邮箱服务商官方文档查找 API 或允许的 IMAP OAuth／访问方式；只使用经授权的只读连接，范围限定具体邮箱和时间。不启用 SMTP 发送；如无需正文，只取所需元数据。
2. Git：优先用本地 git log、git show 查指定项目、分支和日期；远端用获准的只读仓库访问。不扫其他项目，不把提交记录中的秘密复制进笔记。
3. 工单：根据实际平台的官方 API、管理员批准和项目范围选只读权限，检查一条已知工单的状态与更新时间。
4. Grafana：仅在已有授权时按官方服务账号和组织权限说明开通最小读取能力，指定指标、数据源、时间范围及聚合口径。截图或指标只能支持实际观测，不自动证明已恢复或故障根因。
5. 每个来源用一条已知记录做实际验证，写证据时保留日期、ID／链接、摘要、数据范围、限制。若没有权限，则明确未验证，并保留人工证据入口。
