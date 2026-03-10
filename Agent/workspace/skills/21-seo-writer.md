# 🔍 SEO 内容写作

## 安装方式
内置能力

## SEO 文章结构
```markdown
# H1：包含核心关键词（唯一）

## H2：副标题（含长尾词）

正文：关键词密度 1-2%，自然融入

## H2：另一个小节

### H3：更细的分类

## 结论

---
**Meta Title**（60字以内）：核心关键词 | 品牌名
**Meta Description**（160字以内）：包含关键词的摘要，引导点击
```

## 关键词策略
```python
seo_keyword_research(
  seed="AI助手",
  region="zh-CN"
)
# 返回：搜索量、竞争度、长尾词列表
```

## 内部链接建议
```python
seo_internal_links(content="文章内容", site_url="https://mysite.com")
```

## 检查清单
- ✅ H1 包含主关键词
- ✅ 前100字出现关键词
- ✅ 图片 alt 标签包含关键词
- ✅ URL 简短含关键词
- ✅ Meta description 有吸引力

## 使用示例
- `写一篇SEO优化文章，关键词：AI写作工具，1500字`
- `优化这篇文章的SEO，目标词：提升工作效率`
- `生成这个页面的meta标签`
