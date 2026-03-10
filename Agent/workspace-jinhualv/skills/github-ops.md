# 🐙 GitHub 操作

## 核心命令

### 日常 Git 操作
```bash
exec(command="git status")
exec(command="git add -A && git commit -m '描述性提交信息'")
exec(command="git push origin main")
exec(command="git pull origin main")
```

### 分支管理
```bash
exec(command="git checkout -b feature/新功能名")
exec(command="git merge feature/新功能名")
exec(command="git branch -d feature/新功能名")
```

### gh CLI（GitHub 操作）
```bash
# 创建 PR
exec(command="gh pr create --title '功能：XXX' --body '描述修改内容'")

# 查看 PR 列表
exec(command="gh pr list")

# 合并 PR
exec(command="gh pr merge 123 --squash")

# 创建 Issue
exec(command="gh issue create --title 'Bug：登录页面崩溃' --body '复现步骤：...'")

# 查看 Actions 状态
exec(command="gh run list --limit 5")
```

### 代码审查
```bash
exec(command="gh pr diff 123")  # 查看PR改动
exec(command="git log --oneline -20")  # 查看提交历史
```

## 使用示例
- `把今天改的代码提交推送，信息写XXX`
- `创建一个PR，说明这次修复了登录bug`
- `查看最近的GitHub Actions有没有失败`
- `帮我处理这个merge conflict`
