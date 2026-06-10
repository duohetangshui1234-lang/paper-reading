# Workflow Reference

Use this reference for the full analysis-first execution sequence.

## Phase A. Paper Assetization

```text
Step 1. Inspect input, determine paper-specific project folder name, and prepare source/assets/figures folders.
Step 2. Extract or validate reusable paper text.
Step 3. Extract or validate major figures.
Step 4. Build caption bank, table bank, and figure manifest.
Step 5. Record extraction limits in extraction_report.md.
```

Required assets:

```text
source/paper.pdf
assets/paper_metadata.json
assets/paper_full_text.md
assets/paper_sections.json
assets/caption_bank.md
assets/table_bank.md
assets/figure_manifest.json
assets/extraction_report.md
figures/fig1.png, figures/fig2.png, ...
```

## Phase B. Argument and Critique Reconstruction

```text
Step 6. Build argument_spine.md.
Step 7. Build claim_pressure_map.md.
Step 8. Build evidence_boundary_audit.md.
Step 9. Build reader_question_bank.md.
Step 10. Build true_contribution.md.
Step 11. Build visual_evidence_spine.md.
Step 12. Build logic_figure_alignment.md.
```

Goal: make the paper's real intellectual pressure visible before drafting prose. The agent must not merely arrange figures. It must identify the paper's strongest claims, most fragile links, and true contribution after critique.

## Phase C. Content Quality Gate

```text
Step 13. Build content_quality_review.md.
Step 14. Decide PASS or FAIL.
Step 15. If FAIL, stop before LaTeX and report the content weaknesses.
Step 16. If PASS, continue only if LaTeX/PDF was requested.
```

This phase is mandatory. `main.tex` is forbidden until `content_quality_review.md` says:

```text
Status: PASS
proceed_to_latex = yes
```

## Phase D. Optional LaTeX/PDF Rendering

```text
Step 17. If requested, build latex_storyboard.md from approved analysis assets.
Step 18. Draft main.tex from the storyboard and analysis assets.
Step 19. Insert figures only where they support nearby claims.
Step 20. Compile main.tex when possible and save compile.log.
Step 21. Render-check or visually verify main.pdf.
Step 22. Report content gate status before PDF status.
```

If the user did not request LaTeX/PDF, skip Phase D and deliver the analysis assets.

## Final Handoff Contract

Default handoff:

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

Optional rendering handoff:

```text
<paper_title_slug>/
|-- main.tex
|-- main.pdf
|-- compile.log
`-- assets/latex_storyboard.md
```

Do not claim the skill succeeded merely because `main.pdf` exists.
