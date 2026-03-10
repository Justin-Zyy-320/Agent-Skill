# 🖼️ AI 图片生成

## 安装方式
```bash
clawhub install nano-banana-pro
```

## 生成图片
```bash
uv run generate_image.py \
  --prompt "一只穿龙虾服的拉布拉多，白板手绘风" \
  --filename output.jpg \
  --resolution 2K
```

## 图片编辑（参考图+描述）
```bash
uv run edit_image.py \
  --input photo.jpg \
  --prompt "把背景换成海边" \
  --filename result.jpg
```

## 风格选项
- `白板手绘风` — 简洁线条感
- `极简白底` — 产品图首选
- `写实摄影风` — 真实感
- `插画风` — 文章配图
- `赛博朋克` — 科技感封面

## 使用示例
- `帮我画公众号封面图，主题：AI改变未来，极简风`
- `生成小红书配图，粉色系，主题减脂打卡`
- `把这张图的背景换成办公室`
