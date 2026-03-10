# 🐦 Twitter / X 运营

## 安装方式
需要 X API Keys

## 配置
Keys 文件：`~/clawd/scripts/data/x_fusheng_keys.json`

## 发布命令

### 单条推文
```bash
python3 ~/clawd/scripts/x_post.py post "推文内容（280字符以内）"
```

### Thread（长文拆分）
```bash
python3 ~/clawd/scripts/x_post.py thread "第1条||第2条||第3条||第4条"
```

### 删除推文
```bash
python3 ~/clawd/scripts/x_post.py delete <tweet_id>
```

## Thread 写作模板
```
第1条：钩子（数字/反常识/悬念）
         "XXX条规则让我的粉丝涨了10倍 🧵"
第2-N条：每条独立可读，有实质内容
         不要写"接上条"，要能独立成句
最后1条：总结 + 行动号召
         "觉得有用？转发给需要的朋友"
```

## 互动策略
- **回复时机**：发布后30分钟内积极互动，算法加权
- **回复语气**：真实、有个性，不要官方腔
- **转推规则**：加评论转发 > 纯转发，效果好3倍
- **最佳发布时间**：中国用户 早8点/晚8点，美国用户 EST 9am/5pm

## 数据追踪
```python
x_analytics(tweet_id="推文ID")
# 返回：浏览量、点赞、转发、评论、关注转化
```

## 铁律
**⚠️ 所有内容发布前必须经老板确认！不得自行发布！**

## 使用示例
- `把这篇公众号文章改写成Twitter Thread`
- `写5条关于AI效率工具的推文`
- `分析上周推文数据，哪条效果最好`
