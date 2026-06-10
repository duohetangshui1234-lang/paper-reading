# Phase D1: Optional LaTeX Construction

Use this reference only when:

```text
assets/content_quality_review.md says Status: PASS
assets/content_quality_review.md says proceed_to_latex = yes
the user requested LaTeX or PDF output
```

If any condition is missing, do not write `main.tex`.

## Step 17. Build `latex_storyboard.md`

Draft the storyboard from approved analysis assets, especially:

```text
argument_spine.md
claim_pressure_map.md
evidence_boundary_audit.md
reader_question_bank.md
true_contribution.md
logic_figure_alignment.md
content_quality_review.md
```

Recommended storyboard schema:

```text
Section title:
Reader takeaway:
Pressure point:
Core prose move:
Evidence used:
Evidence boundary:
Figure slot:
Caption intent:
Transition:
Forbidden overclaim:
```

Do not draft from figure order. Do not draft from the abstract alone.

## Public-Account-Style Default Structure

For Chinese output, prefer this shape unless the paper demands another structure:

```text
1. 开场判断
2. 论文真正的问题
3. 作者的转向
4. 机制为什么可能成立
5. 证据链如何逐步加压
6. 最容易被质疑的地方
7. 真实贡献与边界
```

This structure is a narrative guide, not a mandatory section-title list. Adapt section titles to the paper.

## Step 18. Draft `main.tex`

The article should feel like a serious technical essay:

```text
claim under pressure
-> mechanism or design choice
-> evidence
-> boundary
-> transition to the next pressure point
```

Every major section should answer at least one of these:

```text
Why does this problem force the author's move?
What exactly changed?
Why might the change work?
What evidence reduces skepticism?
Where does skepticism remain?
```

## Step 19. Insert Figures With Narrative Captions

Each figure insertion should follow:

```text
Before figure: state the question or claim.
Figure: show the evidence.
After figure: interpret what it proves and what it cannot prove.
```

Figure format:

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.92\textwidth]{fig1.png}
    \caption{这张图在本文中的作用不是复述原 caption，而是支撑一个具体论点：<claim>。它能够说明 <evidence>，但不能证明 <boundary>。}
    \label{fig:meaningful_label}
\end{figure}
```

Good captions must:

```text
1. Explain why the figure appears here.
2. Name the claim the figure supports.
3. State the evidence boundary when the figure is easy to overread.
4. Avoid mechanically translating the original caption.
```

## Required Critical Section

The rendered article must include a section equivalent to:

```text
最容易被质疑的地方
```

This section should not be a perfunctory limitations paragraph. It should name the strongest objections and explain whether the paper answers them.

## Final Section

End with true contribution and boundary:

```text
这篇论文真正贡献了什么
它没有证明什么
下一步最关键的问题是什么
如果向导师汇报，应主动承认哪条边界
```

Do not end by repeating the abstract.
