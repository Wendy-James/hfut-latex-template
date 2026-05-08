# 合肥工业大学课程设计 LaTeX 模板

这是一个用于合肥工业大学课程设计、论文和规范化报告排版的 LaTeX 模板。模板包含封面、目录、正文、参考文献、附录、公式编号、图表标题和代码高亮等常见论文结构，适合在 TeX Live、MacTeX 或 MiKTeX 环境中使用。

## 项目结构

- `thesis.tex`：主编译入口。
- `body/cover.tex`：封面信息。
- `body/document.tex`：正文内容。
- `body/reference.tex`：参考文献相关内容。
- `body/appendices.tex`：附录。
- `bibfile.bib`：参考文献数据库。
- `figure/`：模板图片和校徽相关资源。
- `pythonhighlight.sty`：Python 代码高亮样式。

## 编译方式

编译论文：

```bash
latexmk -xelatex thesis.tex
```

清理编译产生的临时文件：

```bash
latexmk -c
```

## 使用建议

1. 先确认本机已经安装 TeX Live、MacTeX 或 MiKTeX。
2. 修改 `body/cover.tex` 中的课程、姓名、学院等封面信息。
3. 在 `body/document.tex` 中撰写正文。
4. 在 `bibfile.bib` 中维护参考文献。
5. 编译前检查学校或课程老师给出的最新格式要求。

## 参考资料

- [LaTeX 安装介绍](https://github.com/OsbertWang/install-latex)
- [lshort-zh-cn 中文 LaTeX 入门](http://mirrors.ctan.org/info/lshort/chinese/lshort-zh-cn.pdf)
- [HFUT Course Report Template Releases](https://github.com/LaureatePoet/HFUT_Course_Report_Template/releases)
- [常见问题 FAQ](https://github.com/LaureatePoet/HFUT_Course_Report_Template/wiki/常见问题)
