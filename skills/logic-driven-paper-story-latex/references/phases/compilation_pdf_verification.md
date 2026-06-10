# Phase D2: Optional Compilation and PDF Verification

Use this reference only after:

```text
content_quality_review.md says Status: PASS
content_quality_review.md says proceed_to_latex = yes
main.tex has been drafted
the user requested PDF output or LaTeX rendering
```

Compilation verifies rendering. It does not replace the Critique Gate.

## Compile `main.tex`

For Chinese LaTeX documents, prefer XeLaTeX.

Recommended command:

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

If `latexmk` is unavailable:

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

If the environment uses Tectonic or another compiler, record the exact command in `compile.log` or `README.md`.

Expected optional output:

```text
main.pdf
compile.log
```

## Inspect Compilation Result

Check:

```text
[ ] main.pdf exists.
[ ] main.pdf is not empty.
[ ] compilation finished without fatal errors, or the fatal error is preserved in compile.log.
[ ] all figure paths are valid.
[ ] references are resolved or unresolved references are explained.
[ ] Chinese characters render correctly.
[ ] no major package errors remain.
```

Warnings are not fatal by default, but inspect warnings about missing figures, missing fonts, unresolved references, and overfull boxes that cause visible clipping.

## Verify PDF Rendering

Render-check or visually inspect the generated PDF.

Check:

```text
[ ] first page renders correctly.
[ ] section headings are visible.
[ ] Chinese text is not garbled.
[ ] figures appear at expected locations.
[ ] captions are readable.
[ ] no figure is missing.
[ ] no large unexpected blank pages appear.
[ ] no severe overlap or clipping appears.
```

## Repair Order

Fix errors in this order:

```text
1. Missing figure files or wrong paths.
2. LaTeX syntax errors.
3. Missing packages.
4. Unicode or Chinese font issues.
5. Broken bibliography commands.
6. Broken labels or references.
7. Oversized figures.
8. Tables or captions causing layout overflow.
```

Do not silently ignore compilation errors.

If compilation cannot be repaired, preserve `main.tex` and `compile.log`, then report the first unresolved fatal error.

## Reporting

Always report:

```text
Critique Gate status first.
LaTeX/PDF status second.
Any rendering uncertainty third.
```

Do not claim overall success if the content gate failed, even if a PDF exists.
