# 📈 股票实时监控

## 安装方式
已安装 (realtime_monitor.py)

## 启动监控
```bash
cd ~/clawd/stock-assistant && source venv/bin/activate
python3 ~/clawd/quant-trading/realtime_monitor.py
```

## 监控时段
| 市场 | 时段 |
|------|------|
| A股 | 09:15-11:30 / 13:00-15:00（工作日）|
| 港股 | 09:30-16:00（工作日）|
| 美股 | 20:30-次日05:00 |

非交易时段自动静默，不打扰。

## 技术指标信号

### RSI（相对强弱指数）
- RSI < 30：超卖，潜在买入信号
- RSI > 70：超买，潜在卖出信号

### MACD
- 金叉（MACD线上穿信号线）：买入信号
- 死叉（MACD线下穿信号线）：卖出信号

### 布林带
- 价格触下轨并反弹：买入参考
- 价格触上轨并回落：卖出参考

## 自定义监控标的
```python
monitor_config = {
  "stocks": ["000001", "600519", "AAPL", "NVDA", "0700.HK"],
  "alert_rsi_low": 30,
  "alert_rsi_high": 70,
  "notify_channel": "feishu"
}
```

## 策略回测
```bash
python3 ~/clawd/quant-trading/backtest.py \
  --symbol 000001 \
  --strategy macd \
  --days 180
```

## 使用示例
- `启动股票监控`
- `现在有什么买入信号吗`
- `帮我监控茅台、宁德时代、腾讯`
- `回测均线策略最近半年的胜率`

⚠️ **所有分析仅供参考，不构成投资建议。**
