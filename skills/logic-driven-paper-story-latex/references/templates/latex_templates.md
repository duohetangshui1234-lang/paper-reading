# LaTeX Templates

Use these templates only after the Critique Gate passes.

## Minimal Chinese `main.tex` Skeleton

```latex
\documentclass[11pt,a4paper]{ctexart}

\usepackage{geometry}
\usepackage{graphicx}
\usepackage{float}
\usepackage{caption}
\usepackage{booktabs}
\usepackage{array}
\usepackage{xcolor}
\usepackage{hyperref}
\usepackage{amsmath}
\usepackage{amssymb}

\geometry{margin=2.2cm}
\graphicspath{{figures/}}
\captionsetup{font=small,labelfont=bf}
\hypersetup{
    colorlinks=true,
    linkcolor=blue!60!black,
    citecolor=blue!60!black,
    urlcolor=blue!60!black
}

\setlength{\parindent}{2em}
\setlength{\parskip}{0.35em}
\renewcommand{\arraystretch}{1.12}

\newenvironment{storybox}[1]
{\par\medskip\noindent\textbf{#1}\par\smallskip\noindent\hrule\smallskip}
{\smallskip\noindent\hrule\par\medskip}

\newcommand{\term}[1]{\textbf{#1}}

\title{<论文逻辑解读标题>}
\author{Logic-driven paper story}
\date{}

\begin{document}
\maketitle

\section*{开场判断}
<用一段高密度文字说明：这篇论文最想让读者相信什么，为什么值得读，最大边界是什么。>

\section{论文真正的问题}
<不要写长背景。写清楚问题压力如何逼出作者的 central move。>

\section{作者的转向}
<写作者真正改变了问题的哪个层次：概念、机制、器件、方法、评价或系统包装。>

\section{机制为什么可能成立}
<解释 causal path。不要只说结果变好了。>

\section{证据链如何逐步加压}
<按 claim 组织证据。每个证据都写清证明了什么和没证明什么。>

\section{最容易被质疑的地方}
<写最强的三类质疑，以及论文是否回答了它们。>

\section{真实贡献与边界}
<区分作者声称、论文证明、论文暗示但未证明的内容。>

\end{document}
```

## Narrative Figure Template

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.92\textwidth]{fig1.png}
    \caption{这张图在本文中的作用是支撑 <claim>。它直接显示 <evidence>，因此可以说明 <supported conclusion>；但它不能证明 <boundary>。}
    \label{fig:meaningful_label}
\end{figure}
```

## Core Paragraph Pattern

Use this pattern for a public-account-style opening:

```text
这篇论文真正有意思的地方，不是 <surface description>，而是 <real move>。
它要解决的不是泛泛的 <broad topic>，而是 <specific pressure>。
作者的做法把问题从 <old framing> 转成 <new framing>。
这一步如果成立，意义在于 <why it matters>；但它最容易被质疑的地方也很清楚：<main boundary>.
```

## Critique Paragraph Pattern

```text
最容易被误读的是 <overclaim>。
论文真正证明的是 <supported claim>，依据是 <evidence>。
但这个证据没有覆盖 <missing condition>，所以更稳妥的说法应该是 <safe formulation>。
```

## True Contribution Pattern

```text
作者摘要里的贡献是 <stated contribution>。
但重构证据链之后，真实贡献更准确地说是 <reconstructed contribution>。
它的价值在于 <why valuable>，边界在于 <boundary>。
```

## Boss-Facing Oral Summary Pattern

```text
老师，这篇文章最想证明的是：<main claim>。
它值得读的原因不是背景很热，而是作者抓住了 <specific pressure>。
作者真正的转向是 <central move>。
机制上，<why it might work>。
证据上，最关键的是 <strongest evidence>，但最弱的一环是 <weakest link>。
所以我会把它的真实贡献概括为 <true contribution>。
需要主动承认的边界是 <boundary>。
```
