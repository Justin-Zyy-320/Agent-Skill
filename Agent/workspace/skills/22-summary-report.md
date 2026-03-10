# 📊 工作汇报生成

## 安装方式
已安装 (summary-report skill)

## 自动生成日报
```python
summary_report(
  period="today",
  format="pdf",
  template="daily"
)
```

## 周报/月报
```python
summary_report(
  period="this_week",  # 或 "this_month"
  format="pdf",
  template="weekly"
)
```

## 汇报模板结构
```markdown
# 工作汇报 · [日期/周期]

## 本期完成
- [任务1] → 结果
- [任务2] → 结果

## 数据指标
| 指标 | 目标 | 实际 | 完成率 |
|------|------|------|--------|

## 重要决策/问题
-

## 下期计划
-
```

## 发送到飞书
```python
summary = summary_report(period="today")
feishu_send(chat_id="老板ID", content=summary)
```

## 使用示例
- `总结今天我们做了什么，发给老板`
- `生成本周工作周报PDF`
- `帮我看看团队这周完成了哪些目标`
