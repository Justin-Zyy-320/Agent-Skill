# 📋 项目管理

## 安装方式
已安装 (project-manager skill)，基于飞书多维表格

## 核心操作

### 创建项目
```python
project_create(
  name="产品2.0上线",
  deadline="2026-04-30",
  owner="张总",
  members=["产品", "研发", "测试"]
)
```

### 创建任务
```python
task_create(
  project="产品2.0上线",
  title="完成登录页面设计",
  assignee="UI设计师",
  due="2026-03-20",
  priority="high"  # high/medium/low
)
```

### 更新任务状态
```python
task_update(
  task_id="任务ID",
  status="completed",  # todo/in_progress/completed/blocked
  note="已完成，待测试验收"
)
```

### 查看项目进度
```python
project_status(project="产品2.0上线")
# 返回：完成率、逾期任务、阻塞项
```

### 生成日报
```python
project_daily_report(
  project="产品2.0上线",
  send_to="feishu"
)
```

## 使用示例
- `创建一个新项目，名字叫XXX，4月底上线`
- `这个任务完成了，更新状态`
- `生成今天的项目日报发到群里`
- `有哪些任务快逾期了`
