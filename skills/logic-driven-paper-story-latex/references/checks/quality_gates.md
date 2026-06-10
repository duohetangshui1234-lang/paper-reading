# Quality Gates

Run the mandatory gates before any final delivery. The Critique Gate is a hard gate before optional LaTeX/PDF rendering.

```text
1. Asset Gate
2. Critique Gate
3. Figure Gate
4. Optional LaTeX Gate
5. Optional PDF Gate
```

## Asset Gate

```text
[ ] source/paper.pdf exists or the source location is recorded.
[ ] paper_full_text.md exists or extraction failure is recorded.
[ ] paper_sections.json exists or section extraction failure is recorded.
[ ] paper_metadata.json exists or metadata failure is recorded.
[ ] caption_bank.md exists or missing captions are recorded.
[ ] table_bank.md exists or missing tables are recorded.
[ ] figure_manifest.json exists.
[ ] Major figures are saved under figures/ or missing figures are recorded.
[ ] extraction_report.md records noisy text, missing figures, or other uncertainty.
```

## Critique Gate

Create `assets/content_quality_review.md` before `main.tex`.

Required header:

```text
Status: PASS or FAIL
proceed_to_latex = yes or no
```

PASS requires all of the following:

```text
[ ] claim_pressure_map.md contains at least three paper-specific pressure points.
[ ] Every main claim has supporting evidence and an evidence boundary.
[ ] evidence_boundary_audit.md distinguishes what the evidence proves from what it does not prove.
[ ] reader_question_bank.md includes advisor, reviewer, and public-facing reader questions.
[ ] true_contribution.md is not a paraphrase of the abstract.
[ ] At least one high-density public-account-style core paragraph is present.
[ ] The review names claims that must not appear in the final article.
[ ] The weakest evidence link is identified.
[ ] The most important boundary to admit to an advisor is stated.
```

FAIL if any of these occur:

```text
[ ] The analysis could apply to almost any paper in the field.
[ ] Critique points are generic, such as "more experiments are needed," without paper-specific reasons.
[ ] Figures determine the article structure.
[ ] Application demos are treated as formal proof.
[ ] Proof-of-principle results are written as deployment-ready conclusions.
[ ] The true contribution merely repeats the abstract.
[ ] The final prose would be mostly a summary rather than an explanation under pressure.
```

If the Critique Gate fails:

```text
1. Stop before LaTeX.
2. Do not create main.tex.
3. Do not compile PDF.
4. Report the failed items and the analysis assets that need repair.
```

## Figure Gate

```text
[ ] All major figures are included or explicitly accounted for.
[ ] Each figure has a realistic claim it can support.
[ ] Each figure has a boundary or "do not use for" statement.
[ ] No figure is used to support a claim it cannot prove.
[ ] Figures do not determine the section structure.
[ ] Optional rendering uses figures only near relevant claims.
```

## Optional LaTeX Gate

Run only when the user requested LaTeX/PDF and the Critique Gate passed.

```text
[ ] content_quality_review.md says Status: PASS.
[ ] content_quality_review.md says proceed_to_latex = yes.
[ ] latex_storyboard.md is drafted from approved analysis assets.
[ ] main.tex follows the selected narrative style.
[ ] The article includes critique and evidence boundaries, not just summary.
[ ] Figure captions explain narrative function and evidence limits.
[ ] The final section states true contribution and limits.
```

## Optional PDF Gate

Run only when `main.tex` was rendered and compilation was attempted.

```text
[ ] main.pdf exists or compile failure is preserved in compile.log.
[ ] compile.log records the exact command and exit status.
[ ] If main.pdf exists, it is non-empty and opens successfully.
[ ] Rendered pages show readable text.
[ ] Figures appear correctly.
[ ] Captions are readable.
[ ] No large unexpected blank pages appear.
[ ] No severe overlap or clipping appears.
```

Final reports must mention Critique Gate status before PDF status.
