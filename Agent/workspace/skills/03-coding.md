# 💻 代码助手

## 安装方式
需要 Claude Code（当前环境已具备）

## 执行代码任务

### 复杂任务（委托 Claude Code）
```bash
exec(command="claude '描述任务'", pty=true, workdir="/path/to/project")
```

### 简单文件编辑（直接做）
```python
edit(file_path="app.py", old_string="旧代码", new_string="新代码")
```

### 运行脚本
```bash
exec(command="python3 script.py")
exec(command="node app.js")
exec(command="bash deploy.sh")
```

## 支持语言
Python · JavaScript/TypeScript · Go · Bash · SQL · HTML/CSS

## 使用示例
- `写Python脚本每天自动备份数据库到OSS`
- `这段报错帮我分析原因并修复`
- `把这个Shell脚本改成Python版本`
- `帮我写单元测试`
