# 🐦 Twitter / X 运营

## 配置
Keys 文件：`~/clawd/scripts/data/x_fusheng_keys.json`

## 发推命令

### 单条推文
```bash
python3 ~/clawd/scripts/x_post.py post "推文内容（280字符以内）"
```

### Thread（长文拆分）
```bash
python3 ~/clawd/scripts/x_post.py thread "第1条内容||第2条内容||第3条内容"
```

### 删除推文
```bash
python3 ~/clawd/scripts/x_post.py delete <tweet_id>
```

## Thread 写作公式
```
第1条：钩子（问题/数字/反常识结论）
第2-N条：论点展开，每条独立可读
最后1条：总结 + CTA（关注/转发/评论）
```

## 互动策略
- 回复评论：在30分钟内回复，真实语气
- 转发：加评论转发比纯转发效果好3倍
- 发布时间：早8点/晚8点（中国时区）

## 铁律
**⚠️ 所有内容发布前必须经老板确认！**
