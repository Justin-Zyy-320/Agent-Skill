# 🔬 深度研究

## 安装方式
内置能力，无需安装

## 研究流程
1. 多引擎搜索收集信息源（Brave/Google/DuckDuckGo）
2. web_fetch 提取每篇正文（去噪）
3. 交叉验证关键数据
4. 生成结构化报告（含引用来源）

## 核心工具

### 搜索
```python
web_search(query="AI Agent market 2026", count=10, freshness="pw")
# freshness: pd=今天 pw=本周 pm=本月
```

### 网页内容提取
```python
web_fetch(url="https://example.com/article", extractMode="markdown", maxChars=10000)
```

### 反爬网站
```bash
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X)' 'URL'
```

## 输出规范
- 标明每条信息来源（URL + 日期）
- 关键数据需2个以上来源交叉验证
- 结构：执行摘要 → 详细分析 → 结论 → 参考来源

## 使用示例
- `调研AI Agent行业2026年最新进展，输出报告`
- `分析字节跳动和OpenAI的产品战略差异`
- `搜集远程办公市场规模数据`
