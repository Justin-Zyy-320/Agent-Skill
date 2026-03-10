# 🌤️ 天气查询

## 安装方式
内置能力，无需安装

## 查询方法

### 实时天气
```bash
curl -s "wttr.in/北京?lang=zh&format=3"
# 输出：北京: ⛅️  +18°C
```

### 详细预报（3-7天）
```bash
curl -s "wttr.in/上海?lang=zh"
```

### Open-Meteo API（更精准）
```python
web_fetch(url="https://api.open-meteo.com/v1/forecast?latitude=39.9&longitude=116.4&daily=temperature_2m_max,precipitation_probability_max&timezone=Asia/Shanghai")
```

### 多城市对比
```python
web_search(query="北京 上海 深圳 今日天气对比")
```

## 使用示例
- `北京今天天气怎么样，要带伞吗`
- `香港下周会下雨吗，我要去旅游`
- `东京和首尔哪个更暖和`
- `今天适合户外运动吗`
