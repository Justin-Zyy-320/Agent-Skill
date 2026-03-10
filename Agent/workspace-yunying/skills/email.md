# 📧 邮件管理

## 安装方式
需要配置邮箱凭证（飞书邮件API 或 IMAP/SMTP）

## 核心操作

### 读取未读邮件
```python
email_list(folder="inbox", unread=true, limit=20)
```

### 按紧急程度分类
```python
email_prioritize(
  criteria=["老板", "客户", "合同", "紧急", "URGENT"]
)
```

### 发送邮件
```python
email_send(
  to="recipient@example.com",
  subject="主题",
  body="正文",
  cc=["cc@example.com"]  # 可选
)
```

### 回复邮件
```python
email_reply(id="邮件ID", body="回复内容")
```

### VIP 监控
```python
email_watch(
  senders=["boss@company.com", "vip@client.com"],
  notify_channel="feishu"
)
```

### 每日摘要
```python
email_daily_summary(time="09:00")
# 每天早上9点推送邮件概览
```

## 使用示例
- `检查有没有重要未读邮件`
- `帮我起草回复这封邮件，语气正式友好`
- `今天邮件里有没有需要我决策的事`
- `设置老板邮件的实时提醒`
