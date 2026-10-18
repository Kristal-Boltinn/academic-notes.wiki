# Commutative diagrams and TikZ

[Guide home](https://github.com/Kristal-Boltinn/academic-notes/wiki/Home) · [简体中文](https://github.com/Kristal-Boltinn/academic-notes/wiki/Diagrams-and-TikZ-ZH)

## Commutative diagrams (Beta)

![Tensor product universal-property diagram](https://raw.githubusercontent.com/Kristal-Boltinn/academic-notes/main/screenshots/diagram.png)

1. Run **Academic Notes: Insert or edit commutative diagram (Beta)** from the command palette. Choose a 2×2 or 3×3 grid.
2. Click a point to enable/select it, then enter its **Node formula**, such as `M \otimes_R N`. Disable a point with **Enable selected node**. Labels accept bare TeX such as `\alpha`, `$\alpha$`, or `\(\alpha\)`. Obsidian's SVG math is retained when available; a bundled local TeX/AMS-to-SVG renderer handles hosts that return CommonHTML instead. No extra plugin or network connection is needed.
3. Choose **Connect arrows**, then click the source and target. Tap an arrow in the preview or its list button to select it, enter a label, choose a solid/dashed line, or move the label above/below or left/right. **Delete selected arrow** removes that arrow. **Undo** restores recent changes, including nodes removed by shrinking the grid.
4. To show that a triangular diagram commutes, connect **A → B**, **B → C** and **A → C**, then choose **Mark commutativity** and click **A**, **B**, **C** in that order. A short quarter-circle arrow appears inside the triangle. Tap the curve or its list button to select it; **Delete selected commutativity marker** removes it. Removing a required node or arrow also removes its marker. **Undo** restores recent changes.
5. Optionally enter a **Caption**, then click **Save diagram**. The result is stored in an `academic-diagram` JSON code block. Use **Edit diagram** to reopen it, or **Delete diagram** to remove it directly from reading view or Live Preview, without opening source mode.

The Beta supports straight/curved and parallel arrows, 2×2/3×3 grids, single-line labels up to 200 characters, and up to 12 triangular commutativity markers. The three nodes must be non-collinear and the three directed arrows must exist. Markers express your intended equality; the editor does not prove it. Curves are placed automatically inside the triangle; manual placement and more general path markers are not yet supported. Formulas and arrows share SVG coordinates, including in narrow mobile views. Diagrams render locally in reading view and Live Preview and are preserved in HTML/PDF exports.

Standalone diagrams share the **Figure** counter with ordinary pictures, in source order. A caption is optional. New diagrams receive a unique `^fig-diagram-N` block ID; reference them with `[[#^fig-diagram-1]]` or a cross-file link. For older diagrams, add an ID after the code fence manually or with the add-block-ID command. A diagram already inside a `figure` or `subfigure` callout uses its enclosing caption and is not counted twice. Deleting a standalone diagram also removes its adjacent owned block ID. A complete editable example is in [examples/commutative-diagram.md](https://github.com/Kristal-Boltinn/academic-notes/blob/main/examples/commutative-diagram.md).

## TikZ with the optional TikZJax plugin

Install and enable [TikZJax](https://github.com/artisticat1/obsidian-tikzjax) from Obsidian's Community plugins. Use **Insert academic environment → TikZ (TikZJax)** for a starter block, or write:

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

TikZJax also offers `tikz-cd` for handwritten commutative-diagram source; follow its documentation for supported packages. Academic Notes waits up to 60 seconds for its SVG, preserves glyph references across multiple diagrams/chapters, and includes the completed drawing in HTML/PDF. If TikZJax is missing or rendering does not finish, export stops with an explanatory error. Put a `tikz` block inside a `figure` callout to add a numbered caption.

## Parallel and shaped arrows

Select an arrow and choose **Add parallel arrow** to create another independent arrow between the same nodes. Each arrow has its own label, line style, selection and deletion. Parallel and opposing arrows receive separate paths automatically. Choose **Arrow type** for a normal arrow, injection, surjection or isomorphism; isomorphism adds a rendered `\cong` alongside the label. **Arrow curvature** adds a left/right bend or retains automatic routing. Label position remains adjustable. Version-1 diagrams without these optional fields retain their original appearance. The diagram still supports at most 36 arrows.
