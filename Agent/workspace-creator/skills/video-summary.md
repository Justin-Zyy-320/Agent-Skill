# 🎬 视频总结

## 安装方式
已安装 (vsum skill)

## YouTube 视频总结
```python
video_summary(
  url="https://www.youtube.com/watch?v=xxxxx",
  language="zh",       # 输出语言
  format="structured"  # structured/bullets/timeline
)
```

## B站视频总结
```python
video_summary(
  url="https://www.bilibili.com/video/BVxxxxx",
  language="zh"
)
```

## 输出格式选项

### structured（结构化，默认）
```markdown
## 视频概览
**标题**：XXX
**时长**：45分钟
**核心主题**：

## 主要内容
### 第一部分（0:00-15:00）
...

## 关键观点
-

## 行动建议
-
```

### bullets（要点列表）
快速提取核心要点，适合高效浏览

### timeline（时间轴）
按时间戳列出内容，方便跳转

## 使用示例
- `总结这个YouTube视频的核心观点`
- `这个B站视频讲了什么，要点列表`
- `提取这个播客的关键内容`
