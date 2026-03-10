# ✈️ 机票查询

## 安装方式
已安装 (flights-search-plus)

## 单程查询
```python
flight_search(
  from="PEK",     # 北京首都
  to="SHA",       # 上海虹桥
  date="2026-03-20",
  cabin="economy"  # economy/business/first
)
```

## 往返查询
```python
flight_search_roundtrip(
  from="HKG",
  to="NRT",
  depart="2026-04-01",
  return_date="2026-04-07"
)
```

## 价格日历（找最低价日期）
```python
flight_price_calendar(
  from="SZX",
  to="CTU",
  month="2026-04"
)
```

## 城市→机场代码（自动转换）
- 北京 → PEK（首都）/ PKX（大兴）
- 上海 → PVG（浦东）/ SHA（虹桥）
- 香港 → HKG
- 东京 → NRT（成田）/ HND（羽田）

## 使用示例
- `北京飞上海下周五最便宜多少钱`
- `香港到东京往返，找最便宜日期`
- `下个月深圳飞成都价格日历`
