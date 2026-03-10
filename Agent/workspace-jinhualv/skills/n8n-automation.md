# ⚡ 自动化工作流（n8n）— 进化官视角

## 安装方式
已安装 (n8n-workflow-automation)

## 工作流开发

### 创建技术型工作流
```python
n8n_create_workflow(
  name="代码质量守门",
  trigger={"type": "webhook", "path": "/github-pr"},
  nodes=[
    {"type": "code_lint", "params": {"rules": "eslint"}},
    {"type": "security_scan"},
    {"type": "ai_review"},
    {"type": "human_approval", "approver": "进化官"},
    {"type": "github_merge"}
  ]
)
```

### 系统监控工作流
```python
n8n_create_workflow(
  name="服务健康监控",
  trigger={"type": "schedule", "cron": "*/5 * * * *"},  # 每5分钟
  nodes=[
    {"type": "http_check", "params": {"url": "https://myapp.com/health"}},
    {"type": "condition", "params": {"if": "status != 200"}},
    {"type": "feishu_alert", "params": {"message": "服务异常！"}}
  ],
  error_handling={"retry": 3, "on_failure": "notify_feishu"}
)
```

### 自动部署工作流
```python
n8n_create_workflow(
  name="自动部署",
  trigger={"type": "github_push", "branch": "main"},
  nodes=[
    {"type": "run_tests"},
    {"type": "human_approval", "timeout": "10m"},
    {"type": "deploy", "params": {"env": "production"}}
  ]
)
```

## 使用示例
- `帮我建一个代码提交自动触发测试的工作流`
- `设计服务异常自动报警的n8n流程`
- `当GitHub PR合并时自动部署到服务器`
