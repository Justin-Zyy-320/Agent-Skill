# 🛡️ 安全审计

## 安装方式
已安装 (mayguard + healthcheck)

## Skill 安全扫描
```python
security_scan_skill(skill_path="./skills/new-skill.md")
# 检查：恶意命令、权限越界、数据泄露风险
```

## 系统安全检查
```bash
# 运行安全健康检查
python3 ~/clawd/scripts/healthcheck.py --full

# SSH 配置检查
exec(command="sshd -T | grep -E 'PermitRootLogin|PasswordAuthentication|Port'")

# 防火墙状态
exec(command="ufw status verbose")

# 检查异常进程
exec(command="ps aux | grep -v root | head -20")

# 检查开放端口
exec(command="netstat -tlnp")
```

## 依赖安全检查
```bash
# Python 依赖
exec(command="pip-audit")
exec(command="safety check")

# Node 依赖
exec(command="npm audit --audit-level=high")
```

## 安全评估报告模板
```markdown
## 安全审计报告 · [日期]

### 高危问题 🔴
-

### 中危问题 🟡
-

### 低危问题 🟢
-

### 已修复
-

### 建议行动
-
```

## 使用示例
- `扫描一下这个新skill有没有安全风险`
- `做一次系统全面安全检查`
- `检查服务器的SSH和防火墙配置是否安全`
