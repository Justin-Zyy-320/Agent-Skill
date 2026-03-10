# 🧊 网页净化提取

## 安装方式
已安装 (distil skill)

## 使用方法
```python
distil_fetch(url="https://example.com/article")
# 通过 distil.net 代理净化后返回干净 Markdown
```

## 对比普通 web_fetch
| 方式 | 适用场景 |
|------|---------|
| web_fetch | 普通网页，内容简洁 |
| distil_fetch | 广告多、排版乱、干扰元素多的页面 |

## 处理流程
1. 通过 distil.net 代理访问目标页面
2. 自动识别并去除：广告、导航栏、侧边栏、弹窗
3. 提取正文区域
4. 转换为干净 Markdown 输出

## 适用场景
- 新闻网站（广告多）
- 论坛帖子（评论区干扰）
- 电商页面（提取产品描述）
- 任何"太乱了读不了"的网页

## 使用示例
- `用distil抓取这篇文章：[URL]`
- `这个页面广告太多，帮我提取正文`
- `净化这个URL，只要主要内容`
