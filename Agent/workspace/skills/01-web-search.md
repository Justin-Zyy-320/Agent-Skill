# 🌐 网页搜索

## 安装方式
内置能力，无需安装

## 使用方法

### 基础搜索
```python
web_search(query="搜索词", count=10)
```

### 带时效的搜索
```python
web_search(query="AI Agent 2026", count=10, freshness="pw")  # pw=过去一周
```

### 网页内容提取
```python
web_fetch(url="https://example.com", extractMode="markdown", maxChars=10000)
```

## 使用示例
- `美元兑人民币今日汇率`
- `搜索最近一周AI行业新闻`
- `获取这个URL的正文内容`
