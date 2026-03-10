# 三万同款 AI 团队 · Justin Team

## 项目概述

本目录是「三万同款团队」的完整配置，基于 EasyClaw（龙虾）平台，7个Agent协作运转。

## 团队架构

```
🎯 Justin（总指挥）← 老板唯一入口
    ├── ✍️ 笔杆子   → 内容创作
    ├── 🔬 参谋     → 深度研究
    ├── 📋 运营官   → 日常运营
    ├── 🧬 进化官   → 技术开发
    ├── 📈 交易官   → 股票分析
    └── 💬 社区官   → 社区运营
```

## 目录结构

```
Agent/
├── CLAUDE.md                      ← 本文件
├── openclaw.json                  ← EasyClaw 主配置
│
├── workspace/                     ← 🎯 Justin（总指挥）
│   ├── SOUL.md                   ← 人设
│   ├── AGENTS.md                 ← 派发规则手册
│   └── skills/                   ← 22个技能
│       ├── 01-web-search.md
│       ├── 02-deep-research.md
│       ├── 03-coding.md
│       ├── 04-github.md
│       ├── 05-stock-monitor.md
│       ├── 06-multi-agent-setup.md
│       ├── 07-intelligence.md
│       ├── 08-email.md
│       ├── 09-feishu-doc.md
│       ├── 10-feishu-cards.md
│       ├── 11-image-gen.md
│       ├── 12-voice-gen.md
│       ├── 13-fusheng-voice.md
│       ├── 14-browser-vision.md
│       ├── 15-web-scraper.md
│       ├── 16-humanizer.md
│       ├── 17-pdf-gen.md
│       ├── 18-weather.md
│       ├── 19-train-tickets.md
│       ├── 20-flight-search.md
│       ├── 21-seo-writer.md
│       └── 22-summary-report.md
│
├── workspace-creator/             ← ✍️ 笔杆子（5技能）
│   ├── SOUL.md
│   └── skills/
│       ├── wechat.md
│       ├── blog-writer.md
│       ├── xiaohongshu.md
│       ├── video-summary.md
│       └── distil-web.md
│
├── workspace-canmou/              ← 🔬 参谋（6技能）
│   ├── SOUL.md
│   └── skills/
│       ├── deep-research.md
│       ├── competitor-research.md
│       ├── trending.md
│       ├── hn-digest.md
│       ├── xiaohongshu.md
│       └── distil-web.md
│
├── workspace-yunying/             ← 📋 运营官（5技能）
│   ├── SOUL.md
│   └── skills/
│       ├── email.md
│       ├── feishu-cal.md
│       ├── twitter.md
│       ├── project-manager.md
│       └── n8n-automation.md
│
├── workspace-jinhualv/            ← 🧬 进化官（6技能）
│   ├── SOUL.md
│   └── skills/
│       ├── coding.md
│       ├── github-ops.md
│       ├── self-evolution.md
│       ├── security-audit.md
│       ├── n8n-automation.md
│       └── xiaohongshu.md
│
├── workspace-jiaoyiguan/          ← 📈 交易官（3技能）
│   ├── SOUL.md
│   └── skills/
│       ├── stock-monitor.md
│       ├── stock-analysis.md
│       └── hk-stock.md
│
└── workspace-shequguan/           ← 💬 社区官（1技能）
    ├── SOUL.md
    └── skills/
        └── twitter.md
```

## 关键配置文件

### openclaw.json
EasyClaw 主配置，定义了：
- 7个Agent的ID、名称、工作目录
- 模型选择（claude-sonnet-4-6）
- 飞书绑定配置
- Gateway端口（3000）

**启动前需修改**：将 `./workspace` 系列路径改为绝对路径。

### SOUL.md（每个Agent必有）
Agent的身份设定文件，定义：
- 角色是谁、负责什么
- 工作风格和边界
- 技能工具清单

### AGENTS.md（仅总指挥有）
Justin 的任务派发手册，包含：
- 角色清单和对应能力
- 派发决策树
- `sessions_spawn` 调用语法
- 典型工作流示例

## 启动流程

```bash
# 1. 下载 EasyClaw
# https://cmcm.bot

# 2. 将本目录路径填入 openclaw.json
# 把 ./workspace 改成绝对路径，如：
# D:/Cladue code/Agent/workspace

# 3. 配置飞书 App ID
# 在 openclaw.json 的 bindings 里填入你的飞书应用ID

# 4. 启动
openclaw gateway restart

# 5. 验证
openclaw status
```

## 派发规则速查

| 任务类型 | 派给 | Agent ID |
|---------|------|----------|
| 写公众号/博客/小红书 | 笔杆子 | `creator` |
| 行业调研/竞品分析 | 参谋 | `canmou` |
| 邮件/日历/项目/Twitter运营 | 运营官 | `yunying` |
| 写代码/GitHub/系统优化 | 进化官 | `jinhualv` |
| 股票监控/投资分析 | 交易官 | `jiaoyiguan` |
| Twitter互动/Discord | 社区官 | `shequguan` |

## 重要约束

- **发布类操作**（发推、发文章、发邮件）必须经老板确认
- **生产环境改动**必须经老板确认
- **傅盛语音克隆**仅限内部，不得对外传播
- **股票分析**仅供参考，不构成投资建议
- 子Agent没有总指挥的记忆，`sessions_spawn` 时务必给完整上下文
