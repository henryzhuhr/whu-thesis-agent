# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

**whu-thesis** 是武汉大学毕业论文 LaTeX 模板，支持本科、硕士和博士学位论文的撰写。项目由 WHUTUG 团队在 GitHub 上维护。

## 技术栈

- **LaTeX2e** 配合 **LaTeX3 (expl3)** 编程接口
- 必须使用 **XeLaTeX** 或 **LuaLaTeX** 引擎（不支持 pdfLaTeX）
- 基于 `ctexbook` 文档类
- 参考文献：支持 `bibtex` 和 `biblatex` 两种后端
- 西文字体：TeX Gyre Termes / XITS；中文字体：平台相关（macOS/Windows/Fandol/思源）

## 仓库结构

```
whu-thesis.cls              # 核心文档类（模板主逻辑）
whudoc.cls                  # 用户手册专用文档类
whuthesis.dtx               # 用户手册源码（生成 whuthesis.pdf）
demo.tex                    # 使用示例文件
module/                     # 可选扩展模块
  module.algorithm2e.tex    # Algorithm2e 宏包集成
  module.cse.tex            # 网络空间安全学院模块
  module.cs.tex             # 计算机学院模块
pages/                      # 论文章节源文件（demo 用）
  chapter1.tex ... chapter4.tex
  abstract.tex, enabstract.tex, appendix.tex 等
ref/                        # 参考文献数据库（.bib 文件）
data/                       # BibTeX 样式（符合 GB/T 7714-2015）
logo/                       # 武汉大学校徽素材（PNG/PDF）
spine/                      # 论文书脊生成器（whu-thesis-spine.tex）
scripts/                    # 工具脚本（clear.sh, release.sh）
```

- `reference/` 已被 gitignore，包含黄正华老师提供的历史/旧版模板。
- `test/` 包含 BibTeX 测试文件。

## 开发命令

### 编译示例论文

```bash
xelatex demo.tex
bibtex demo          # 如果使用 bibtex 后端
xelatex demo.tex
xelatex demo.tex
```

或使用 latexmk：

```bash
latexmk -xelatex demo.tex
```

### 构建用户手册

```bash
xelatex whuthesis.dtx
makeindex -s gind.ist -o whuthesis.ind whuthesis.idx
makeindex -s gglo.ist -o whuthesis.gls whuthesis.glo
xelatex whuthesis.dtx
xelatex whuthesis.dtx
```

### 发布流程

```bash
bash scripts/release.sh
```

发布前需要更新：
1. `CHANGELOG.md`
2. `whu-thesis.cls` 中的版本号和日期（约第 23 行）
3. `whuthesis.dtx` 中的版本号和日期

### 代码导航

`.cls` 文件中使用 `%tag` 注释，配合 VS Code 插件 [Outline Map](https://github.com/Gerrnperl/outline-map) 生成代码大纲，方便快速跳转。

## 架构说明

- 全文使用 **LaTeX3/expl3** 语法。参考资料：[`interface3.pdf`](http://mirrors.ctan.org/macros/latex/required/l3kernel/interface3.pdf)、[`expl3.pdf`](http://mirrors.ctan.org/macros/latex/required/l3kernel/expl3.pdf)
- 用户通过 `\whusetup{}` 进行配置，设置 `whu/info` 和 `whu/style` 键族下的键值
- 文档类选项：`type`（bachelor/master/doctor）、`class`（academic/professional）
- 可选模块通过 `\whumodule{模块名}` 加载，对应引入 `module/module.<模块名>.tex`
- 模板大量使用 `ctexbook` 的钩子机制进行格式控制
- 参考文献须符合国标 GB/T 7714-2015
- 版本管理遵循[语义化版本](https://semver.org/)

## 修改时需关注的关键文件

- `whu-thesis.cls` — 核心类文件，几乎所有逻辑都在此处
- `demo.tex` — 标准使用示例，必须始终保持可正常编译
- `module/*.tex` — 按需加载的扩展模块
