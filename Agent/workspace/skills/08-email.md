# 📧 邮件管理

## 安装方式
需要配置邮箱凭证（飞书邮件API 或 IMAP/SMTP）

## 核心功能

### 读取邮件
```python
email_list(folder="inbox", limit=20, unread=true)
email_read(id="邮件ID")
```

### 发送邮件
```python
email_send(
  to="recipient@example.com",
  subject="邮件主题",
  body="正文内容"
)
```

### 回复邮件
```python
email_reply(id="邮件ID", body="回复内容")
```

### VIP 提醒规则
```python
# 老板/客户邮件秒级提醒
email_watch(sender=["boss@company.com"], notify=true)
```

## 使用示例
- `检查有没有重要未读邮件`
- `帮我回复这封邮件，语气正式`
- `按紧急程度排序今天的邮件`
- `给张总发邮件，内容是XXX`
