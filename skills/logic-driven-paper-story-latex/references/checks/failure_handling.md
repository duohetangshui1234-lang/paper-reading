# Failure Handling

Use this reference when extraction, analysis quality, LaTeX, or compilation is incomplete.

## Missing or Noisy Text

If PDF text extraction is noisy:

```text
1. Use abstract, section headings, conclusion, captions, and visible figure text as anchors.
2. Preserve raw extracted text in paper_full_text.md.
3. Record extraction quality in extraction_report.md.
4. Avoid building fragile claims from noisy text.
5. Mark low-confidence interpretations in the analysis assets.
```

## Missing Figures

If figures cannot be extracted:

```text
1. Record the missing figure in extraction_report.md.
2. Use captions and nearby text only with an explicit uncertainty label.
3. Do not claim that the visual evidence was inspected.
4. Do not render a figure placeholder unless LaTeX/PDF was explicitly requested and the content gate passed.
```

## Missing Captions

If figures are available but captions are missing:

```text
1. Inspect the visual content.
2. Infer only visible evidence.
3. Mark caption uncertainty in figure_manifest.json.
4. Avoid using the figure for claims that require unavailable caption context.
```

## Content Gate Failure

If `content_quality_review.md` is FAIL:

```text
1. Stop before writing main.tex.
2. Do not compile PDF.
3. Report which gate items failed.
4. Explain what analysis asset needs repair.
5. Preserve all analysis assets generated so far.
```

Common reasons for FAIL:

```text
The critique is generic.
The true contribution repeats the abstract.
Evidence boundaries are missing.
The weakest evidence link is not identified.
Figures determine the article structure.
The analysis treats a demo as a proof.
The analysis does not identify forbidden overclaims.
```

## Too Many Figures

Prioritize figures by their role in the argument:

```text
1. Figures that reveal the central move.
2. Figures that explain mechanism.
3. Figures that validate the main claim.
4. Figures that expose limitations or boundaries.
5. Figures that provide application demos.
6. Supplementary details.
```

Low-priority figures can be accounted for in the manifest without appearing in optional LaTeX.

## Highly Theoretical Paper

For theoretical papers, replace figure-heavy evidence with:

```text
equation blocks
proof structure
assumption audit
theorem boundary
counterexample or failure condition
simulation or benchmark evidence
```

Still build claim pressure and evidence boundary assets.

## Review Paper

For review papers, reconstruct field logic rather than a single experimental chain:

```text
entry pressure
organizing lens
taxonomy
unresolved tension
representative evidence
comparison across routes
true contribution of the review
```

The critique should ask whether the taxonomy is useful, complete, and fair.

## Optional LaTeX or Compilation Failures

If LaTeX or PDF generation fails after the content gate passed:

```text
1. Preserve compile.log.
2. Identify the first fatal error.
3. Repair missing figure paths, syntax errors, missing packages, fonts, bibliography, labels, oversized figures, and overflowing tables in that order.
4. Recompile when reasonable.
5. If still blocked, deliver analysis assets, main.tex, compile.log, and a concise explanation.
```

## Anti-Patterns

Never produce:

```text
1. A polished PDF with weak analysis.
2. Figure-by-figure notes pretending to be logic-driven explanation.
3. Mechanical caption translation.
4. Sections named after figure numbers.
5. A long background review before the author's central move.
6. Generic critique points with no paper-specific pressure.
7. A true contribution that paraphrases the abstract.
8. Unsupported claims.
9. Overstated deployment or security conclusions.
10. Treating visual scrambling as formal security proof.
11. Treating proof-of-principle experiments as product-ready validation.
12. Ignoring the strongest skeptical reader question.
13. Writing main.tex before content_quality_review.md passes.
14. Claiming overall success because main.pdf exists.
```
