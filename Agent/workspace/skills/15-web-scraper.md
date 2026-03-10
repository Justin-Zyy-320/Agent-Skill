# 🕷️ 反爬网页访问

## 安装方式
已安装

## 三种方法（自动切换）

### 方法1：移动端 UA（绕过基础反爬）
```bash
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15' \
  'https://example.com/article'
```

### 方法2：微信公众号专用
```python
wechat_article_fetch(url="微信文章链接")
# 自动处理微信UA和Cookie
```

### 方法3：无头浏览器（最强）
```python
browser_fetch(url="https://twitter.com/user", wait=3000)
# 等待JS渲染完成后提取内容
```

## 各平台规则
| 平台 | 推荐方法 |
|------|---------|
| 微信公众号 | 方法2（专用）|
| Twitter/X | 方法3（浏览器）|
| Reddit | 方法1（UA伪装）|
| 知乎 | 方法1或方法3 |
| 一般新闻网站 | 方法1 |

## 使用示例
- `帮我读这篇微信文章：[URL]`
- `抓取这个Twitter页面的内容`
- `这个网页打不开帮我看看内容`
