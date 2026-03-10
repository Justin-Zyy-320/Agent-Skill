# 📰 Hacker News 日报

## 安装方式
已安装 (hn-digest skill)

## 抓取热帖
```python
hn_digest(limit=20, filter="all")
# filter 选项: all / tech / AI / health / startup
```

## 按主题过滤
```python
hn_digest(limit=10, filter="AI")
# 只返回 AI 相关帖子

hn_digest(limit=10, filter="startup")
# 只返回创业相关
```

## 输出格式
```markdown
## HN 热帖 · 2026-03-09

1. **[标题]** (分数: 423 | 评论: 187)
   - 链接：https://...
   - 摘要：[AI生成的一句话摘要]

2. **[标题]** ...
```

## 简短指令
直接说：
- `HN上有什么新鲜事`
- `hn AI` — 过滤AI话题
- `拉10条HN帖子`

## 与每日简报整合
```python
# 参谋早报流程
hn = hn_digest(limit=5, filter="tech")
trending = get_trending_topics()
report = compile_morning_brief(hn, trending)
```
