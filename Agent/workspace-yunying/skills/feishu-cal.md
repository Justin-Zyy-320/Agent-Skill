# 📅 飞书日历

## 安装方式
内置能力（需飞书 API 授权）

## 核心操作

### 查看日程
```python
feishu_cal_list(
  start="2026-03-09",
  end="2026-03-15"
)
```

### 创建日程
```python
feishu_cal_create(
  title="产品评审会",
  start="2026-03-10 14:00",
  end="2026-03-10 15:30",
  attendees=["user1@company.com", "user2@company.com"],
  description="本周产品迭代评审"
)
```

### 修改日程
```python
feishu_cal_update(
  event_id="日程ID",
  start="2026-03-10 15:00",  # 改时间
  end="2026-03-10 16:30"
)
```

### 冲突检测
```python
feishu_cal_conflicts(
  date="2026-03-10",
  time_range=["14:00", "16:00"]
)
```

### 今日/本周日程概览
```python
feishu_cal_today()    # 今日所有日程
feishu_cal_week()     # 本周日程
```

## 使用示例
- `看看我今天有什么会`
- `帮我约明天下午3点的产品会，叫上张总和李总`
- `本周三下午有空档吗`
- `把周五的评审会推迟到下周一`
