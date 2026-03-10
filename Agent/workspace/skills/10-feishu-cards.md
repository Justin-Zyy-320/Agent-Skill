# 🃏 飞书互动卡片

## 安装方式
已安装 (feishu-interactive-cards)

## 卡片类型

### 按钮卡片（审批确认）
```python
feishu_card_send(
  chat_id="群ID",
  type="button",
  title="请确认发布",
  buttons=[
    {"text": "✅ 确认发布", "action": "confirm"},
    {"text": "❌ 取消", "action": "cancel"}
  ]
)
```

### 投票卡片
```python
feishu_card_send(
  chat_id="群ID",
  type="vote",
  title="选择方案",
  options=["方案A", "方案B", "方案C"]
)
```

### 链接卡片
```python
feishu_card_send(
  chat_id="群ID",
  type="link",
  title="文章标题",
  url="https://...",
  description="文章摘要"
)
```

## 使用示例
- `发个投票让大家选方案A还是B`
- `给老板发确认按钮审批这篇文章`
- `用卡片格式发送这个链接`
