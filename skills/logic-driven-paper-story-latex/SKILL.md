---
name: logic-driven-paper-story-latex
description: Use this skill when the user provides a research paper PDF or extracted paper assets and wants an analysis-first, logic-driven paper explanation with strong narrative, claim pressure, evidence boundaries, critique, and optional LaTeX/PDF rendering. The skill first builds deep analysis assets such as claim_pressure_map.md, evidence_boundary_audit.md, reader_question_bank.md, true_contribution.md, and content_quality_review.md. Only render main.tex/main.pdf when the content quality gate passes and the user explicitly wants a LaTeX/PDF artifact.
---

# Logic-Driven Paper Story LaTeX

## Mission

Turn a research paper into a high-quality, logic-driven explanation. The default goal is not to produce a PDF. The default goal is to understand and explain the paper well enough that a sharp reader, advisor, or public-facing technical audience can see:

```text
what the paper wants us to believe
why that claim matters
what the authors actually changed
where the mechanism is plausible
what the evidence really proves
what the evidence does not prove
what the true contribution is after critique
```

LaTeX/PDF rendering is optional post-processing. It is allowed only after `assets/content_quality_review.md` is marked `PASS`.

## Non-Negotiable Principle

Content quality leads. Rendering follows.

Do not treat a compiled PDF as success if the explanation is shallow. A successful run must first pass the critique gate. The skill must prefer a strong analysis package without PDF over a polished PDF with weak thinking.

## Default Style

Use the user's language. For Chinese requests, default to a high-quality public-account style: readable, narrative, and vivid, but still technically serious. The voice should be useful for an advisor discussion, not a loose popularization.

The final explanation should contain pressure, not just summary. It should surface the strongest claims, the weakest evidence links, and the boundary between demonstrated results and implied promises.

## Required Default Outputs

Each paper uses a paper-specific folder:

```text
<paper_title_slug>/
|-- source/
|   `-- paper.pdf
|-- figures/
|   `-- fig1.png ...
`-- assets/
    |-- paper_metadata.json
    |-- paper_full_text.md
    |-- paper_sections.json
    |-- caption_bank.md
    |-- table_bank.md
    |-- figure_manifest.json
    |-- extraction_report.md
    |-- argument_spine.md
    |-- claim_pressure_map.md
    |-- evidence_boundary_audit.md
    |-- reader_question_bank.md
    |-- true_contribution.md
    |-- visual_evidence_spine.md
    |-- logic_figure_alignment.md
    `-- content_quality_review.md
```

Optional render outputs, only after the content gate passes and rendering is requested:

```text
<paper_title_slug>/
|-- main.tex
|-- main.pdf
`-- compile.log
```

## Workflow

For the detailed phase checklist, read `references/phases/workflow.md`.

```text
Phase A. Paper Assetization
    Read references/phases/assetization.md

Phase B. Argument and Critique Reconstruction
    Read references/phases/paper_understanding.md

Phase C. Content Quality Gate
    Read references/checks/quality_gates.md

Phase D. Optional LaTeX/PDF Rendering
    Read references/phases/latex_construction.md
    Read references/phases/compilation_pdf_verification.md
```

Core rules:

```text
1. Build reusable text and figure assets before reasoning.
2. Reconstruct the paper's argument before writing final prose.
3. Build critique assets before any LaTeX.
4. Write `content_quality_review.md` with PASS or FAIL.
5. If the content gate is FAIL, stop and report what failed.
6. If the content gate is PASS and the user requested LaTeX/PDF, render and verify.
```

## Reference Files

Load only the files needed for the current phase.

```text
references/phases/workflow.md
    Full analysis-first workflow and handoff contract.

references/phases/assetization.md
    PDF text extraction, figure extraction, captions, tables, metadata, and asset validation.

references/phases/paper_understanding.md
    Argument spine, claim pressure, evidence boundary audit, reader questions, true contribution, and figure alignment.

references/checks/quality_gates.md
    Asset Gate, Critique Gate, Figure Gate, optional LaTeX Gate, and optional PDF Gate.

references/checks/failure_handling.md
    Handling noisy extraction, missing assets, failed content gate, LaTeX issues, and anti-patterns.

references/phases/latex_construction.md
    Optional rendering from approved analysis assets into a public-account-style LaTeX article.

references/phases/compilation_pdf_verification.md
    Optional compilation and PDF verification after content approval.

references/templates/latex_templates.md
    Clean Chinese LaTeX skeleton and narrative section patterns.
```

## Content Gate Contract

`assets/content_quality_review.md` must be created before `main.tex`. It must include:

```text
Status: PASS or FAIL
Three or more high-quality critique points
Main claims with supporting evidence and evidence boundaries
True contribution, not abstract paraphrase
One high-density public-account-style core paragraph
Claims that must not appear in the final article
Decision: proceed_to_latex = yes/no
```

If `Status: FAIL` or `proceed_to_latex = no`, do not write `main.tex`, do not compile PDF, and explain the content weakness instead.

## Final Response Format

For analysis-only runs, briefly state:

```text
0. Project folder generated or updated.
1. Analysis assets generated.
2. Content gate status.
3. Key critique findings.
4. Whether LaTeX/PDF was skipped or requested.
5. Any extraction uncertainty.
```

For optional render runs, report content gate status before PDF status:

```text
0. Project folder generated or updated.
1. Content gate status: PASS.
2. main.tex generated.
3. main.pdf generated and verified, or compile failure preserved in compile.log.
4. Analysis assets generated.
5. Any extraction or rendering uncertainty.
```

Never claim success because a PDF exists. Claim success only when the analysis assets and content gate support the final artifact.
