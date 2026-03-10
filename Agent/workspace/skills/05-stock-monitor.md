# 📈 股票监控

## 启动监控
```bash
cd ~/clawd/stock-assistant && source venv/bin/activate
python3 ~/clawd/quant-trading/realtime_monitor.py
```

## 监控范围
- **A股**：09:15-11:30 / 13:00-15:00（工作日）
- **港股**：09:30-16:00（工作日）
- **美股**：20:30-次日05:00

非交易时段自动静默。

## 技术指标
| 指标 | 买入信号 | 卖出信号 |
|------|----------|----------|
| RSI | <30（超卖） | >70（超买） |
| MACD | 金叉 | 死叉 |
| 布林带 | 触下轨反弹 | 触上轨回落 |

## 策略回测
```bash
python3 ~/clawd/quant-trading/backtest.py --symbol 000001 --days 90
```

## 免责声明
**所有分析仅供参考，不构成投资建议。**
