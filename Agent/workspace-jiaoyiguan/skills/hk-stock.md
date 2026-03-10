# 🇭🇰 港股 AI 投研

## 安装方式
已安装 (hk-ai-stock-expert skill)

## 港股 AI 概念板块分析
```python
hk_stock_analysis(
  sector="AI",  # AI概念板块
  metrics=["south_flow", "pe", "revenue_growth"]
)
```

## 南向资金追踪
```python
# 今日南向资金流向
south_bound_flow(date="today")

# 南向资金净买入Top10
south_bound_top(limit=10, direction="buy")
```

## 个股深度分析
```python
hk_stock_detail(
  symbol="0700.HK",  # 腾讯
  aspects=["fundamentals", "south_flow", "adr_premium"]
)
```

## 港股 vs 美股 ADR 溢价
```python
# 港股与美股ADR价差分析（套利机会）
adr_premium_check(symbols=["BABA", "JD", "BIDU"])
```

## 分析报告模板
```markdown
## 港股 AI 板块周报 · [日期]

### 板块整体
- 恒生科技指数：
- 周涨跌幅：
- 成交额：

### 南向资金
- 本周净流入：
- 主要流入标的：

### 重点个股
| 股票 | 涨跌 | PE | 南向 | 亮点 |
|------|------|-----|------|------|

### 投资机会
（基本面+南向资金+技术面三维判断）

⚠️ 以上仅供参考，不构成投资建议。
```

## 使用示例
- `港股AI板块今天整体怎么样`
- `南向资金今天主要买了什么`
- `分析腾讯港股的投资价值`
- `港股和美股ADR有没有套利空间`
