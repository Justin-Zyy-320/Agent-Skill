# ⚡ 自动化工作流（n8n）

## 安装方式
已安装 (n8n-workflow-automation)

## 创建工作流
```python
n8n_create_workflow(
  name="每日邮件摘要",
  trigger={"type": "schedule", "cron": "0 9 * * 1-5"},  # 每周一至五早9点
  nodes=[
    {"type": "email_read", "params": {"unread": true}},
    {"type": "ai_summarize"},
    {"type": "feishu_send", "params": {"chat_id": "老板ID"}}
  ]
)
```

## 常用触发器
| 触发器 | 说明 |
|--------|------|
| schedule | 定时触发（Cron表达式）|
| webhook | HTTP请求触发 |
| email_receive | 收到邮件触发 |
| feishu_message | 收到飞书消息触发 |

## 内置错误处理
```python
n8n_create_workflow(
  ...,
  error_handling={
    "retry": 3,           # 失败重试3次
    "retry_interval": 60, # 间隔60秒
    "on_failure": "notify_feishu"  # 失败通知
  }
)
```

## 人工审核节点（human-in-the-loop）
```python
# 在发送前暂停，等待人工确认
{"type": "human_approval", "approver": "老板飞书ID", "timeout": "30m"}
```

## 常用工作流模板
- **每日简报**：早9点抓热榜+股市+邮件→汇总→发飞书
- **内容发布流**：写完文章→人工审核→确认后发布
- **异常监控**：服务异常→立即通知→自动重启

## 使用示例
- `帮我设计一个定时发送日报的n8n工作流`
- `建一个自动处理邮件的流程，VIP邮件单独提醒`
- `当飞书收到关键词消息时，自动转发给对应人`
