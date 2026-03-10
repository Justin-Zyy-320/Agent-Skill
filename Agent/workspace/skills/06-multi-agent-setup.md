# 🏗️ 多Agent团队配置

## 配置文件位置
`openclaw.json` → `agents.list`

## 定义新 Agent
```json
{
  "id": "new-agent",
  "name": "新角色",
  "workspace": "./workspace-new-agent"
}
```

## 派发任务给子 Agent
```python
# 一次性任务
sessions_spawn(
  task="完整任务描述（含所有上下文）",
  agentId="creator"
)

# 持续对话
sessions_send(agentId="canmou", message="追加问题")
```

## 共享文件协作
```python
write("./workspace/tasks/today.md", "今日任务内容")
read("./workspace/tasks/today.md")
```

## 重启生效
```bash
openclaw gateway restart
openclaw status
```
