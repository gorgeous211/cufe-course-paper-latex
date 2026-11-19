# 中央财经大学课程论文 / 报告 LaTeX 模板

本项目已全面重构为标准、模块化的课程论文与学术报告 LaTeX 模板。

> [!NOTE]
> **致谢与上游项目声明**：  
> 本项目基于 GitHub 开源项目 [connerald/CUFEpaper](https://github.com/connerald/CUFEpaper)（原作者：[@connerald](https://github.com/connerald)）进行重构与二次开发。本项目完整保留了原作者设计的 [CUFEpaper.cls](CUFEpaper.cls) 核心文档类文件（未做任何侵入式修改），并在其基础上对项目工程结构进行了模块化解耦，将示范内容严格对齐中央财经大学教务处发布的官方规范文件：
> - [附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf](docs/附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf)
> - [附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf](docs/附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf)

---

## 1. 项目目录结构

```text
course-paper/
├── CUFEpaper.cls                    # 课程论文 LaTeX 文档类（基于 connerald/CUFEpaper，保持原生规范）
├── main.tex                         # 论文主工程文件（元信息、封面、摘要、目录与章节加载）
├── references.bib                   # 参考文献数据库（符合 GB/T 7714 规范）
├── docs/                            # 学校官方规范与附件文档
│   ├── 附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf
│   └── 附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf
├── figures/                         # 插图与学校标识素材
│   ├── logo/
│   │   └── school_logo.png          # 中央财经大学校徽（封面专用）
│   └── fig_dissatisfaction_comparison.pdf # 示例高清矢量对比柱状图（对齐附件3第4页）
├── fonts/                           # 本地字体文件
│   └── simsun.ttc                   # 宋体中文字体文件
├── sections/                        # 正文各章节模块化源文件
│   ├── 01_overview.tex              # 第1部分：引言与第三方物流概况（标题/引言/概念/列项）
│   ├── 02_problems.tex              # 第2部分：问题与现状分析（子节/表格/脚注文献/图表）
│   └── 03_summary.tex               # 第3部分：数据平稳化与结论建议（行内公式/编号方程/结语）
├── tables/                          # 独立表格源文件
│   └── table_logistics_types.tex    # 表格示例：不同类型物流企业面临的问题比较
├── .gitignore                       # 编译临时文件忽略配置
└── README.md                        # 模板使用说明与排版指南
```

---

## 2. 编译指南

推荐使用 **TeX Live 2022+** 环境及 **XeLaTeX + Biber** 引擎进行编译。

### 命令行编译

#### 方式一：使用 latexmk（推荐，一键全自动编译）
```bash
latexmk -xelatex main.tex
```

#### 方式二：手动多步编译（确保交叉引用与参考文献完整）
```bash
xelatex -interaction=nonstopmode main.tex
biber main
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```

### 编辑器配置
- **VS Code (LaTeX Workshop)**：选择编译配置为 `Recipe: xelatex -> biber -> xelatex*2`。
- **TeXStudio**：在“选项 -> 设置 TeXStudio -> 构建”中将默认编译器设为 `XeLaTeX`，默认文献工具设为 `Biber`。
- **Overleaf**：在 Menu 设置中将 Compiler 选择为 `XeLaTeX`。

---

## 3. 模板核心功能与排版规范

### (1) 论文元信息配置
在 [main.tex](main.tex) 导言区直接填入个人与课程信息即可自动渲染标准封面与页眉：
```latex
\term{2024-2025学年第二学期}
\course{物流与供应链管理}
\code{LOG30101}
\teacher{任课教师姓名}
\name{学生姓名}
\stuid{2021000001}
\class{物流管理21-1班}
\score{}                         % 考核总分，由评阅教师填写
\grader{}                        % 评分人，由评阅教师填写
\papertitle{我国第三方物流存在的问题及改进} % 论文题目
```

### (2) 封面与摘要
- **封面**：调用 `\makecover` 自动生成符合《附件2》规定的考核封面，包含校徽与下划线元信息框。
- **中文摘要**：使用 `\begin{abstract} ... \end{abstract}` 环境，首行自动居中二号黑体论文大标题，紧接三号加粗“内容摘要”，行距1.5倍，末尾附带加粗关键词。
- **英文摘要**（可选）：如课程需要英文摘要，可直接取消 `\makeenabstract{Abstract}{Keywords}` 注释。

### (3) 标题层级体系
依据《附件3》规范，中文标题自动编号：
- **一级标题**：`\section{我国第三方物流的概况}` $\rightarrow$ 居中四号黑体 `一、我国第三方物流的概况`
- **二级标题**：`\subsection{市场需求远期潜力很大，但近期容量较小}` $\rightarrow$ 首行缩进2字符小四黑体 `（一）市场需求远期潜力很大，但近期容量较小`
- **三级标题**：`\subsubsection{第三方物流的有效需求不足}` $\rightarrow$ 首行缩进2字符小四宋体 `1. 第三方物流的有效需求不足`

### (4) 脚注与带圈标号
中文学术论文脚注需使用圈码 `①`、`②` 并按页重置编号。模板已在 `main.tex` 中配置好：
```latex
\footnote{供应链（supply chain）定义为相互间通过提供原材料...组成的网络。}
```

### (5) 表格与插图
- **表格**：位于 [tables/table_logistics_types.tex](tables/table_logistics_types.tex)，采用符合规范的顶底粗线（1.2pt）、表头细线及列分隔线，标题居中置于表上方（如 `表 1  不同类型物流企业面临的问题比较`）。
- **插图**：置于浮动体环境，标题置于图下方（如 `图 1  生产企业对TPL及自营物流不满意度的比较`）。

### (6) 数学公式
- **行内公式**：如 `$Z_t = (1-B)Y_t = Y_t - Y_{t-1}$`。
- **编号公式**：
  ```latex
  \begin{equation}
  PV = \sum_{t=t_1}^{t_n} \frac{B}{(1+r)^t}
  \label{eq:pv}
  \end{equation}
  ```

### (7) 参考文献（BibLaTeX + GB/T 7714）
参考文献收录于 [references.bib](references.bib)，涵盖专著 `[M]`、电子文献 `[EB/OL]`、期刊 `[J]`、报纸 `[N]` 和译著等标准文献类型。正文通过 `\cite{key}` 引用，文末自动排版为标准格式。

---

## 4. 致谢与开源协议 (Acknowledgements & License)

- **上游致谢**：特别感谢原作者 [@connerald](https://github.com/connerald) 开源的 [connerald/CUFEpaper](https://github.com/connerald/CUFEpaper) 项目，为中央财经大学 LaTeX 模板生态奠定了坚实的基础。
- **协议说明**：本项目类文件 `CUFEpaper.cls` 遵循 [LaTeX Project Public License (LPPL 1.3c)](https://www.latex-project.org/lppl.txt) 开源协议。
