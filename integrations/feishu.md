# 字节系：飞书

## 可收集
授权可见的工作群消息、云文档、任务等，具体接口权限因应用和组织而异。

## 官方入口
- [飞书开放平台](https://open.feishu.cn/)
- [获取会话历史消息](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/list)
- [消息权限常见问题](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/guide/faq)

## 配置步骤
1. 管理员或有权人员创建／选择企业自建应用，并设定测试群及应用可用范围。
2. 根据官方接口页面选择适用认证方式和最小只读权限，如 im:message:readonly（实际权限需与会话类型、身份匹配）；不要默认授权收发消息。
3. 按官方文档完成应用发布审批、获得凭据；如需机器人入群，先取得管理员和群授权。
4. 使用官方 API Explorer 或已授权的连接器测试一条消息的读取，限定群和起止时间，校验消息 ID、时间及实际内容；权限不足立即停止。
5. 保存必要证据摘要、对应会话或消息的稳定定位，记录证据等级；撤销方式按应用权限管理执行。

机器人收到的消息不等于可以读取所有既有会话。
