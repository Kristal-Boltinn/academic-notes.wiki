# 图片、表格与子图

[文档首页](https://github.com/Kristal-Boltinn/academic-notes/wiki/Home-ZH) · [English](https://github.com/Kristal-Boltinn/academic-notes/wiki/Figures-and-tables)

题注写在 Callout 标题中。图注在图下方，表注在表上方，表格使用三线表。图片路径换成库中实际存在的文件。

```markdown
> [!figure] 函数曲线
> ![[附件/曲线.svg]]

^fig-curve

> [!table] 参数
> | 参数 | 数值 |
> | --- | --- |
> | $a$ | 1 |
> | $b$ | 2 |

^tab-parameters

参见 [[#^fig-curve]]、[[#^tab-parameters]]。
```

子图必须嵌套在主图内：

```markdown
> [!figure] 两种状态
> > [!subfigure] 初始状态
> > ![[附件/初始.svg]]
>
> ^fig-initial
>
> > [!subfigure] 最终状态
> > ![[附件/最终.svg]]
>
> ^fig-final

^fig-states
```

子图显示 `(a)`、`(b)`；引用 `[[#^fig-initial]]` 显示例如 `fig 1.1(a)`。窄窗口自动换行。孤立的子图只显示题注并给出诊断警告。支持别名 `fig`、`tbl`、`subfig`。

普通图片不从 alt 文本猜测题注。**H6 始终是六级标题**；图表必须使用明确的 Callout 语法。

可选笔记属性：

```yaml
---
cssclasses:
  - academic-serif
  - academic-indent
---
```

`academic-serif` 使用本机可用的衬线字体；`academic-indent` 让普通段落首行缩进，框内、列表等不缩进；`academic-keep-table-style` 保留主题的表格样式。

子图不需要题注时，写 `> [!subfigure]`，右括号后不填标题即可。未被引用的无标题子图只显示图片，不显示字母，也不留题注空白或占用字母序号；下一幅有标题的子图仍从 `(a)` 开始。仅有块 ID 不会强制显示标签；如果有链接实际引用了该 ID，或手动指定编号，则保留可识别的标签。手动设置的折叠控件在笔记中仍可操作，PDF 不保留空题注。

### 快捷插入与图组布局

在命令面板运行 **Academic Notes：插入学术环境**，也可在 Obsidian 的快捷键设置中为此命令绑定按键。可选定理、定义、证明、注记、单图、子图组、表格；子图组可选择 2–12 幅、最大列数及可选的统一图片高度。命令在当前行前插入完整结构（位于 callout 内时插入到所属引用块之前），保留原文并选中标题，自动生成与当前笔记已有 ID 不冲突的块 ID。把示例图片路径改成自己的附件即可；之后仍可直接编辑 Markdown。

统一设置写在**外层 figure**，例如：

```markdown
> [!figure|cols=auto height=180] 对比图
> > [!subfigure] 横图
> > ![[Attachments/wide.png]]
>
> > [!subfigure] 竖图
> > ![[Attachments/tall.png]]
```

- `cols=auto`：两幅最多两列、四幅最多四列，其余最多三列。四列直接变两列，再变一列；四幅不会出现 3+1。同组单元格等宽，最后一行未满时居中。
- `cols=1`、`2`、`3`、`4`：指定最大列数，窄图组仍会减少列数；四列上限同样跳过三列。换行依据图组本身的宽度，分栏阅读和 PDF 页面均适用。
- `height=180` 或 `height=180px`：每幅子图使用相同的目标高度 180 像素。图片等比例完整显示、不拉伸、不裁剪；如果最宽图片放不进当前列，整组会一起降到相同的较小高度。此设置会覆盖本组图片自身的 `![[图片.png|300]]` 宽度。图片文件本身自带的白边仍会保留。允许 16–1200 像素；PDF 导出时会按比例缩小过高图组，具体限制见下文“图片跨页保护”。
- 不写 `height` 就保留单张图片的宽度设置。图组参数不影响普通图片；无效参数值会忽略。可与编号参数合用，例如 `|A.1 cols=2 height=180`、`|* cols=2`。

![宽图组：四幅同排](https://raw.githubusercontent.com/Kristal-Boltinn/academic-notes/main/screenshots/subfigures-wide.png)

![窄图组：两行两列](https://raw.githubusercontent.com/Kristal-Boltinn/academic-notes/main/screenshots/subfigures-compact.png)

如果喜欢缩写展开，可选用附带的 [LaTeX Suite snippets](https://github.com/Kristal-Boltinn/academic-notes/blob/main/examples/latex-suite-snippets.js)：提供 `subfig2`、`subfig3`、`subfig4`、`subfig6`、`athm`、`aproof`、`aremark`。将条目合并进已有 snippets 数组，在顶层空行输入缩写并按 Tab 展开，再按 Tab 逐项填写，详见 [LaTeX Suite 文档](https://github.com/artisticat1/obsidian-latex-suite/blob/main/DOCS.md)。这些 snippets 不生成 ID；需要引用时用插件的添加块 ID 命令。内置插入命令不依赖其他插件。
