# 💻 代码助手

## 安装方式
需要 Claude Code（当前环境已具备）

## 执行代码任务

### 复杂任务（委托 Claude Code）
```bash
exec(command="claude '完整描述任务'", pty=true, workdir="/path/to/project")
```

### 简单文件编辑
```python
edit(file_path="app.py", old_string="旧代码", new_string="新代码")
```

### 运行脚本
```bash
exec(command="python3 script.py")
exec(command="node app.js")
exec(command="bash deploy.sh")
```

### 调试报错
```python
# 粘贴错误日志
exec(command="python3 app.py 2>&1")
# 分析 traceback，定位问题，修复
```

## 开发原则
- 复杂任务委托 Claude Code，简单修改直接 edit
- 改动前先读懂现有代码
- 涉及生产环境必须经老板确认
- 优先简洁可读，不过度工程化

## 支持语言
Python · JavaScript/TypeScript · Go · Bash · SQL · Rust

## 使用示例
- `写Python脚本每天自动备份数据库`
- `这段报错帮我分析并修复`
- `把这个Shell脚本重写成Python`
- `给这个函数写单元测试`
