# 🎙️ 语音合成

## 安装方式
已安装 (edge-tts + ffmpeg)

## 文字转语音
```bash
# 女声（默认）
edge-tts --voice zh-CN-XiaoxiaoNeural --text "今天天气不错" --write-media output.mp3

# 男声
edge-tts --voice zh-CN-YunxiNeural --text "内容文字" --write-media output.mp3
```

## 发送飞书语音条
```python
feishu_send_audio(
  chat_id="群ID",
  file_path="output.mp3"
)
```

## 常用音色
| 音色 | 风格 |
|------|------|
| zh-CN-XiaoxiaoNeural | 女声，温柔自然 |
| zh-CN-YunxiNeural | 男声，清晰标准 |
| zh-CN-XiaohanNeural | 女声，活泼 |
| zh-CN-YunjianNeural | 男声，浑厚 |

## 使用示例
- `用语音说：今日工作总结已完成`
- `用男声念这段文字，发飞书语音条`
- `把这篇文章转成音频`
