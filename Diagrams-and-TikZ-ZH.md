# 交换图与 TikZ

[文档首页](https://github.com/Kristal-Boltinn/academic-notes/wiki/Home-ZH) · [English](https://github.com/Kristal-Boltinn/academic-notes/wiki/Diagrams-and-TikZ)

## 交换图编辑器（Beta）

![张量积泛性质交换图](https://raw.githubusercontent.com/Kristal-Boltinn/academic-notes/main/screenshots/diagram.png)

1. 在命令面板运行 **Academic Notes：插入或编辑交换图（Beta）**，选择 2×2 或 3×3 网格。
2. 点击一个点启用／选择节点，在“节点公式”中填写 `M \otimes_R N` 等 LaTeX 公式，支持直接输入 `\alpha`、`$\alpha$` 或 `\(\alpha\)`。优先保留 Obsidian 的 SVG 公式；宿主返回 CommonHTML 等格式时，由内置的本地 TeX／AMS 渲染器生成 SVG，无需额外插件或联网。“启用当前节点”开关可以关闭节点。
3. 切到“连接箭头”，依次点击起点和终点。点击预览中的箭头或箭头列表按钮选中它，再填写标注，设置实线／虚线、标注在上／下或左／右的位置。“删除当前箭头”只删除所选箭头。“撤销”可以恢复近期修改，包括缩小网格时删除的节点。
4. 表示三角图交换时，先连接 **A→B、B→C、A→C** 三条箭头，再选择“**标记交换**”，依次点击 **A、B、C**。三角区域内会出现短的四分之一圆弧箭头。点击弧线或对应列表按钮选中，用“删除当前交换符”移除；删除依赖的节点或箭头时，交换符也会移除，可用撤销恢复。
5. 可选填“图注”，然后点击“保存交换图”。数据保存在笔记的 `academic-diagram` JSON 代码块中。图下的“编辑交换图”可以重新打开编辑器；“删除交换图”可直接在阅读模式或实时预览删除整张图，无需切到源码模式。

Beta 支持直线、弯曲及平行箭头、2×2／3×3 点阵，以及最多 200 字符的单行标签。公式通过宿主 SVG 或内置本地渲染器生成，并与箭头共用 SVG 坐标，适应移动端窄屏。最多添加 12 个三角交换符；三个节点不能共线，且必须存在对应的三条有向箭头。标记只表达你声明的路径相等，不自动验证数学结论。弧线自动放置在三角区域内，暂不支持手动移动或更一般的路径标记。阅读模式和实时预览均可显示，也可保存进 HTML／PDF。

独立交换图与普通图片**共用 Figure 编号**，按原文顺序计数，图注可以留空。新建交换图会自动添加唯一的 `^fig-diagram-N` 块 ID，可用 `[[#^fig-diagram-1]]` 或跨文件链接引用。旧图可以在代码块后手动添加 ID，或运行“为光标所在公式、定理或图表添加块 ID”。已经放在 `figure`／`subfigure` 环境里的交换图使用外层图注，不重复计数。删除独立图时会一并清理紧邻且属于它的块 ID。完整可编辑示例见 [examples/commutative-diagram.md](https://github.com/Kristal-Boltinn/academic-notes/blob/main/examples/commutative-diagram.md)。

## TikZ 绘图：可选 TikZJax 插件

在 Obsidian 社区插件中安装并启用 [TikZJax](https://github.com/artisticat1/obsidian-tikzjax)。通过“插入学术环境 → TikZ (TikZJax)”可以插入起始模板，也可以手写：

````markdown
```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}
  \node (A) at (0,0) {$A$};
  \node (B) at (3,0) {$B$};
  \draw[->] (A) -- (B) node[midway,above] {$f$};
\end{tikzpicture}
\end{document}
```
````

TikZJax 还提供 `tikz-cd` 包，可手写更复杂的交换图，具体支持范围见其文档。Academic Notes 导出时会等待最多 60 秒，保留完成的 SVG，并隔离多图、多章节的字形 ID。缺少插件或渲染未完成时会停止导出并说明原因。需要编号和图注时，把 `tikz` 代码块放进 `figure` 环境。

## 平行箭头与数学箭头类型

选中一条箭头，点 **添加平行箭头**，即可在相同节点之间增加另一条独立箭头，各自设置标注、线型、选中与删除。平行及反向箭头自动分开路径。**箭头类型** 可选普通箭头、单射、满射或同构；同构会在标签旁渲染 `\cong`。**箭头弯曲** 可以增加左／右弯曲，或保留自动路径；标注位置仍可调整。旧版 version-1 数据没有这些可选字段时保留原外观。每张图仍最多 36 条箭头。
