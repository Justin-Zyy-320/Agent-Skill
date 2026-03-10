# 🔭 浏览器控制

## 安装方式
内置能力（需要 Chrome/Chromium）

## 核心操作

### 截图
```python
browser_screenshot(url="https://example.com", output="shot.png")
```

### 获取可交互元素（snapshot）
```python
browser_snapshot(url="https://example.com")
# 返回页面所有可点击/输入元素列表
```

### 自动操作（点击、填表）
```python
browser_act(
  url="https://example.com/form",
  actions=[
    {"type": "click", "selector": "#submit-btn"},
    {"type": "fill", "selector": "#email", "value": "test@test.com"}
  ]
)
```

### 定时巡检
```python
# 每小时截图检查页面状态
schedule_task(
  interval="1h",
  task="browser_screenshot(url='https://mysite.com', output='check.png')"
)
```

## 使用示例
- `截图这个网页看看现在长什么样`
- `自动填写并提交这个表单`
- `定时检查我的网站是否正常运行`
- `改完代码帮我截图验收一下`
