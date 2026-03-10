# 📄 PDF 生成

## 安装方式
已安装 (pandoc + chrome)

## Markdown 转 PDF
```bash
# 基础转换
pandoc input.md -o output.pdf \
  --pdf-engine=wkhtmltopdf \
  --variable CJKmainfont="Noto Sans CJK SC"

# Chrome 引擎（支持CSS样式）
python3 ~/clawd/scripts/md_to_pdf.py \
  --input report.md \
  --output report.pdf \
  --template professional
```

## 模板选项
| 模板 | 适用场景 |
|------|---------|
| professional | 商务报告、白皮书 |
| minimal | 简洁文档 |
| article | 文章、博客 |
| resume | 简历 |

## 带 Logo 的报告
```bash
python3 md_to_pdf.py \
  --input report.md \
  --output report.pdf \
  --logo company_logo.png \
  --template professional
```

## 使用示例
- `把这篇文章转成PDF`
- `生成带公司logo的周报PDF`
- `导出这份竞品分析报告为PDF`
