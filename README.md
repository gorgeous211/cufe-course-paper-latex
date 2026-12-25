# 中央财经大学课程论文 LaTeX 模板

本项目已全面重构为标准、模块化的课程论文 LaTeX 模板。

---

## 1. 排版效果对比

以下为官方参考模板 [附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf](attachments/附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf) 与本项目编译结果 [main.pdf](main.pdf) 的逐页并排对比。

> [!TIP]
> 依据规范，本项目已将参考文献调整为**独立成页**（[main.pdf](main.pdf) 第 7 页），并采用 `biblatex` 按 GB/T 7714 规范自动排版；封面页（[main.pdf](main.pdf) 第 1 页）则对应 [附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf](attachments/附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf)。

| 页面模块 | 官方模板（附件 3） | 本项目生成效果（`main.pdf`） |
| :---: | :---: | :---: |
| **内容摘要**（P1 / P2，罗马页码 I） | ![官方模板 第1页 内容摘要](figures/comparison/ref-1.png) | ![main.pdf 第2页 内容摘要](figures/comparison/main-2.png) |
| **目录**（P2 / P3，罗马页码 II） | ![官方模板 第2页 目录](figures/comparison/ref-2.png) | ![main.pdf 第3页 目录](figures/comparison/main-3.png) |
| **正文第 1 页**：标题层级 / 引言 / 脚注（P3 / P4） | ![官方模板 第3页 正文第1页](figures/comparison/ref-3.png) | ![main.pdf 第4页 正文第1页](figures/comparison/main-4.png) |
| **正文第 2 页**：三线表 / 插图 / 脚注（P4 / P5） | ![官方模板 第4页 正文第2页](figures/comparison/ref-4.png) | ![main.pdf 第5页 正文第2页](figures/comparison/main-5.png) |
| **正文第 3 页**：公式 / 结语（P5 / P6） | ![官方模板 第5页 正文第3页与参考文献](figures/comparison/ref-5.png) | ![main.pdf 第6页 正文第3页](figures/comparison/main-6.png) |
| **参考文献**：单独成页，GB/T 7714（P7） | 见上方附件 3 第 5 页下半部分 | ![main.pdf 第7页 参考文献](figures/comparison/main-7.png) |

---

## 2. 项目目录结构

```text
cufe-course-paper-latex/
├── CUFEpaper.cls                    # 课程论文 LaTeX 文档类（基于 connerald/CUFEpaper，已按规范增强排版）
├── main.tex                         # 论文主工程文件（元信息、页眉页脚、封面、摘要、目录与章节加载）
├── main.pdf                         # 预编译示例 PDF（共 7 页）
├── references.bib                   # 参考文献数据库（符合 GB/T 7714 规范）
├── LICENSE                          # 开源协议文件（MIT License）
├── attachments/                     # 学校官方规范与排版说明文档
│   ├── 课程论文排版格式要求.md
│   ├── 附件2：中央财经大学课程论文、报告、案例分析考核封面.pdf
│   └── 附件3：课程论文、报告模板（参照本科生毕业论文模板）.pdf
├── data/                            # 论文数据目录
│   └── raw/                         # 原始数据文件（含 .gitkeep 占位）
├── figures/                         # 插图与学校标识素材
│   ├── comparison/                  # README 排版效果对比图（130 dpi）
│   │   ├── main-2.png ~ main-7.png  # 由 main.pdf 第 2–7 页渲染
│   │   └── ref-1.png ~ ref-5.png    # 由附件 3 第 1–5 页渲染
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
│   └── table_logistics_types.tex    # 表格示例：不同类型物流企业面临的问题比较（三线表）
├── .gitignore                       # 编译临时文件忽略配置
└── README.md                        # 模板使用说明与排版指南
```

---

## 3. 编译指南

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

## 4. 模板核心功能与排版规范

### (1) 论文元信息配置
在 [main.tex](main.tex) 导言区填入个人与课程信息即可自动渲染标准封面与页眉：
```latex
\term{}                          % 例如：2024-2025学年第二学期
\course{}                        % 例如：物流与供应链管理
\code{}                          % 例如：LOG30101
\teacher{}                       % 任课教师姓名
\name{}                          % 学生姓名
\stuid{}                         % 学号
\class{}                         % 班级
\score{}                         % 考核总分，由评阅教师填写
\grader{}                        % 评分人，由评阅教师填写
\papertitle{我国第三方物流存在的问题及改进} % 论文题目
```

### (2) 页面版式、封面与摘要
- **页面与行距**：A4 纸张，页边距上下 `2.54cm`、左右 `2.5cm`（`headheight=15pt`、`headsep=0.51cm`、`footskip=0.79cm`）；普通段落统一采用固定行距 `22bp`（对应 Word 固定值 22 磅）。
- **页眉页脚**：摘要与目录页使用 `plain` 样式（罗马数字页码居中，无页眉）；正文及参考文献页使用 `body` 样式（阿拉伯数字页码居中，页眉居中显示论文题目并配 `0.75pt` 横线）。
- **封面**：调用 `\makecover` 自动生成符合《附件2》规定的考核封面，包含校徽与下划线元信息框。
- **中文摘要**：使用 `\begin{abstract} ... \end{abstract}` 环境，首行居中二号黑体论文大标题（单独设置固定行距 `30bp`，避免两行标题过挤），题下空两行接三号加粗“内容摘要”，正文固定行距 `22bp`，末尾附带加粗关键词。
- **目录样式**：通过 `titletoc` 自动排版，使用细匀且垂直居中的常规圆点引导线（`0.3em` 起始间距、`4pt` 点距、`\raisebox{0.5ex}{.}`），右侧页码使用常规字重对齐。
- **英文摘要**（可选）：如课程需要英文摘要，可直接取消 `\makeenabstract{Abstract}{Keywords}` 注释。

### (3) 标题层级体系
依据《附件3》规范，中文标题自动编号并统一采用固定行距 `22bp`：
- **一级标题**：`\section{我国第三方物流的概况}` → 居中四号黑体 `一、我国第三方物流的概况`（段前后各留 1 行 `22bp`）
- **二级标题**：`\subsection{市场需求远期潜力很大，但近期容量较小}` → 首行缩进 2 字符小四黑体 `（一）市场需求远期潜力很大，但近期容量较小`
- **三级标题**：`\subsubsection{第三方物流的有效需求不足}` → 首行缩进 2 字符小四宋体 `1. 第三方物流的有效需求不足`

### (4) 脚注与带圈标号
中文学术论文脚注使用圈码 `①`、`②`…`⑩`（超过 10 自动使用带圈数字）并按页重新编号。该规则已在 [CUFEpaper.cls](CUFEpaper.cls) 中通过 `perpage` 宏包内置配置，格式为宋体五号、顶格、单倍行距、1/4 页宽分隔线：
```latex
\footnote{供应链（supply chain）定义为相互间通过提供原材料...组成的网络。}
```

### (5) 表格与插图
- **图表标题**：通过 `caption` 宏包统一设置为五号字，标号与标题之间空两格（`\qquad`），无冒号；图表整体与正文间自动留出 1 行（`22bp`）。
- **表格**：位于 [tables/table_logistics_types.tex](tables/table_logistics_types.tex)，采用 `booktabs` 标准三线表（`\toprule` / `\midrule` / `\bottomrule`）与等宽 `tabular*` 布局，表内使用五号字、`22bp` 固定行距，标题居中置于表上方（如 `表 1  不同类型物流企业面临的问题比较`）。
- **插图**：置于浮动体环境，标题置于图下方（如 `图 1  生产企业对TPL及自营物流不满意度的比较`）。

### (6) 数学公式
- **行内公式**：如 `$Z_t = (1-B)Y_t = Y_t - Y_{t-1}$`。
- **编号公式**：编号统一使用全角括号 `（1）`，公式与上下文之间各空一行（`22bp`）：
  ```latex
  \begin{equation}
  PV = \sum_{t=t_1}^{t_n} \frac{B}{(1+r)^t}
  \label{eq:pv}
  \end{equation}
  ```

### (7) 参考文献（BibLaTeX + GB/T 7714）
参考文献收录于 [references.bib](references.bib)，涵盖专著 `[M]`、电子文献 `[EB/OL]`、期刊 `[J]`、报纸 `[N]`（需标注 `entrysubtype = {news}`）和译著等标准文献类型。模板采用 `biblatex` 按作者姓名首字母排序（先中文后英文，中文按拼音）、左对齐编号制（`style=gb7714-2015ay, sorting=gb7714-2015, sortlocale=zh__pinyin, gblanorder=chineseahead, gbalign=left, gbcitelabel=parensqj`），单独成页排版，条目内及条目间固定行距 `22bp`，并已按规范调整期刊与电子文献的日期位置及末尾全角句点。正文通过 `\cite{key}` 引用，文末自动排版。

---

## 5. 致谢与开源协议 (Acknowledgements & License)

- **上游致谢**：特别感谢原作者 [@connerald](https://github.com/connerald) 开源的 [connerald/CUFEpaper](https://github.com/connerald/CUFEpaper) 项目，为中央财经大学 LaTeX 模板生态奠定了坚实的基础。
- **协议说明**：本项目原创部分遵循 [MIT License](LICENSE) 开源协议；其中源自上游的类文件 `CUFEpaper.cls` 仍遵循其原有的 [LaTeX Project Public License (LPPL 1.3c)](https://www.latex-project.org/lppl.txt) 开源协议。
