# 仓库指南

## 项目结构与模块组织

本仓库是基于 LaTeX 类文件的武汉大学论文模板，不是常规应用程序。核心逻辑位于 `whu-thesis.cls`，文档类支持位于 `whudoc.cls`，用户手册源码位于 `whuthesis.dtx`。`demo.tex` 是首选的集成验证入口。可复用扩展放在 `module/`（如 `module/module.<name>.tex`），示例章节内容放在 `pages/`，参考文献数据库放在 `ref/`，BibTeX 样式放在 `data/`，书脊相关文件放在 `spine/`，辅助脚本放在 `scripts/`，回归性质的参考文献测试样例放在 `test/`。

## 构建、测试与开发命令

- `latexmk -xelatex demo.tex`：本地编译示例论文的首选命令。
- `xelatex demo.tex`，再执行 `bibtex demo`，最后再运行两次 `xelatex demo.tex`：用于手动检查 BibTeX 行为。
- `cd test` 后执行 `TEXINPUTS=..//: xelatex test-bibtex.tex`、`bibtex test-bibtex`，再运行两次 XeLaTeX：验证参考文献与引用相关修改。
- `xelatex whuthesis.dtx`、`makeindex -s gind.ist -o whuthesis.ind whuthesis.idx`、`makeindex -s gglo.ist -o whuthesis.gls whuthesis.glo`，再运行两次 XeLaTeX：在修改 `whuthesis.dtx` 或 `whudoc.cls` 后重建手册。
- `bash scripts/clear.sh`：清理 LaTeX 中间文件。
- `bash scripts/release.sh`：打包发布用 zip 文件。

## 代码风格与命名约定

遵循 `whu-thesis.cls` 现有的 LaTeX3/expl3 风格。保留 `%tag`、`%region`、`%endregion` 标记，它们用于编辑器导航。内部宏继续使用既有的 `\__whu_...` 形式，文件名保持小写且具描述性，例如 `module/module.algorithm2e.tex`；`pages/` 下的示例内容文件也应保持同样规则。

## 测试要求

本仓库没有独立的单元测试框架，能否成功编译就是主要回归门槛。功能改动后必须重新编译 `demo.tex`。涉及参考文献、引用或样式的修改时，需重编 `test/test-bibtex.tex`；该测试应从 `test/` 目录运行，因为相对资源路径会影响结果。若修改发布信息，还需确认 `CHANGELOG.md`、`whu-thesis.cls` 和 `whuthesis.dtx` 中的版本号与日期保持一致。

## 提交与 Pull Request 规范

提交信息应简短、明确，建议使用祈使句；仓库历史同时包含中英文提交，只要表达清楚即可。若提交用于解决特定 issue 或 discussion，请在末尾附上类似 `fix bibliography spacing (#15)` 的引用。PR 需要说明影响的论文类型（`bachelor`、`master`、`doctor`）、验证所用的操作系统与 TeX 发行版；如果改动会影响版式，请附上修改前后的 PDF 截图。
