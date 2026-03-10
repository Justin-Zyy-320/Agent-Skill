# 🧊 网页净化提取

## 安装方式
已安装 (distil skill)

## 使用方法
```python
distil_fetch(url="https://example.com/article")
# 通过 distil.net 代理净化后返回干净 Markdown
```

## 研究中的典型用法

### 批量净化多篇文章
```python
urls = [
    "https://techcrunch.com/article1",
    "https://36kr.com/article2",
    "https://hbr.org/article3"
]
contents = [distil_fetch(url) for url in urls]
# 然后交叉分析
```

### 配合深度研究使用
```python
# Step 1: 搜索
results = web_search(query="AI Agent trends 2026", count=10)

# Step 2: 提取可信来源正文
for result in results[:5]:
    content = distil_fetch(url=result['url'])
    # 分析内容...
```

## 适用场景
- 学术/专业文章（格式复杂）
- 新闻网站（广告多）
- 行业报告网页版（干扰多）

## 使用示例
- `用distil提取这篇研究报告的正文`
- `这个页面内容太乱，净化后给我分析`
