# 📄 飞书文档

## 安装方式
内置能力，无需安装

## 核心功能

### 读取文档
```python
feishu_doc_read(doc_url="飞书文档链接")
```

### 创建文档
```python
feishu_doc_create(
  title="文档标题",
  content="Markdown格式正文"
)
```

### 更新文档
```python
feishu_doc_update(
  doc_id="文档ID",
  content="新内容"
)
```

### 知识库管理
```python
feishu_wiki_list()       # 列出知识库
feishu_wiki_read(id="")  # 读取指定页面
```

## 使用示例
- `读一下这个飞书文档，总结要点`
- `创建会议纪要文档，内容是XXX`
- `把今天的工作总结更新到飞书周报`
