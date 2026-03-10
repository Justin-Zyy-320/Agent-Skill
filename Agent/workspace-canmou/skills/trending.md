# 🔥 今日热榜

## 数据源

### 微博热搜
```python
web_fetch(url="https://weibo.com/hot/search", extractMode="markdown")
```

### 知乎热榜
```python
web_fetch(url="https://www.zhihu.com/hot", extractMode="markdown")
```

### B站热门
```python
web_fetch(url="https://www.bilibili.com/v/popular/rank/all", extractMode="markdown")
```

### 抖音热点
```python
web_search(query="抖音今日热点 site:douyin.com OR site:toutiao.com", count=10, freshness="pd")
```

### Hacker News
```python
web_fetch(url="https://news.ycombinator.com/", extractMode="markdown", maxChars=5000)
```

## 每日简报格式
```markdown
# 今日热榜简报 · [日期]

## 🔥 社会热点（Top 5）
1. [标题] — [一句话说明]

## 💻 科技热点（Top 3）
1. [标题] — [一句话说明]

## 🌍 HN Today（Top 3，含中文摘要）
1. [标题] — [摘要]

## 📝 内容机会
基于以上热点，可以做的选题：
-
```
