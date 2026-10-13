# 开发与发布

[文档首页](https://github.com/Kristal-Boltinn/academic-notes/wiki/Home-ZH) · [English](https://github.com/Kristal-Boltinn/academic-notes/wiki/Development)

Node.js 22+：

```sh
npm ci
npm test
npm run lint
npm run build
npm run test:electron
npm run check:release
```

`npm ci` 仅用于开发/CI，会安装测试用 Electron；用户安装的插件不运行它。`npm run dev` 监听源码。TypeScript 源码位于 `src/`，esbuild 将 pdf-lib 和 CSS 后备资源内嵌；构建只需分发 `main.js`、`manifest.json`、`styles.css`。`snippets/` 是可选独立布局，`examples/` 为合成示例，`tests/` 不使用个人笔记。

样式分别维护在 `src/styles/callouts.css`（数学环境和目录）、`src/styles/ui.css`（插件界面）、`src/styles/document.css`（导出排版）和 `snippets/academic-layout.css`（图表布局）。构建会展开嵌套 CSS，发布样式与导出快照使用同一份编译结果。

原生测试会启动隐藏的独立 Electron 测试窗口，将 README 示意图保存到 `screenshots/`，将 PDF 和报告保存到 `output/`。它验证真实 Chromium 打印和样式，不等同于真实 Obsidian 实时预览验收。可将环境变量 `ACADEMIC_TEST_THEME` 设为本机主题 CSS 路径，额外检查兼容性。完整的证明与注记示例见 [examples/proof-and-remark.md](https://github.com/Kristal-Boltinn/academic-notes/blob/main/examples/proof-and-remark.md)。

修改版本时同步 `package.json`、lockfile、`manifest.json`、`versions.json` 和 CHANGELOG。推送与 manifest 版本一致的 tag（例如 `2.5.0`）后，GitHub Actions 构建、测试并创建**草稿 Release**，上传三个安装文件；人工审阅后再公开。发布前按 [RELEASING.md](https://github.com/Kristal-Boltinn/academic-notes/blob/main/RELEASING.md) 核对作者、唯一 ID、实际桌面验收和 Community Directory 扫描。

## 维护文档

README 保留项目功能概览；安装、语法、设置和排错说明维护在本 Wiki。功能更新时同步修改对应的中英文页面。Wiki 使用独立 Git 仓库：`https://github.com/Kristal-Boltinn/academic-notes.wiki.git`。
