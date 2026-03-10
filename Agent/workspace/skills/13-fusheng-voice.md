# 🗣️ 傅盛语音克隆

## 安装方式
已安装 (fusheng-voice skill)

## 使用方法
```python
fusheng_voice_say(
  text="大家好，今天跟大家分享一个重要消息",
  output="fusheng_output.mp3"
)

# 发送到飞书
feishu_send_audio(chat_id="群ID", file_path="fusheng_output.mp3")
```

## 适用场景
- 团队鼓励消息（用老板声音说"大家辛苦了"）
- 重要公告播报
- 节日祝福语音

## ⚠️ 注意事项
- 仅限内部使用，不得对外传播
- 发送前务必经老板本人确认内容
- 不得用于误导性场景

## 使用示例
- `用傅盛语音说：本周大家表现很棒！`
- `用老板声音录一条元旦祝福发到群里`
