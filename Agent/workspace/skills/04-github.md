# 🐙 GitHub 操作

## 使用方法

### 基本操作
```bash
# 克隆仓库
exec(command="git clone https://github.com/user/repo.git")

# 查看状态
exec(command="git status")

# 提交代码
exec(command="git add -A && git commit -m '描述'")

# 推送
exec(command="git push origin main")
```

### 通过 gh CLI
```bash
# 创建 PR
exec(command="gh pr create --title '标题' --body '描述'")

# 查看 Issues
exec(command="gh issue list")

# 创建 Issue
exec(command="gh issue create --title '标题' --body '描述'")
```

## 使用示例
- `把今天修改的代码提交并推送`
- `帮我创建一个PR，描述是XXX`
- `查看仓库最近的Issue`
