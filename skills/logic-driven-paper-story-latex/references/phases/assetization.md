# Phase A: Paper Assetization

Use this reference to turn a paper PDF or existing local paper assets into reusable inputs for analysis. The goal is to support reasoning, not to rush toward LaTeX.

## Step 1. Inspect Input and Prepare Project Folder

Use a paper-specific folder name derived from the title when possible.

Folder naming rules:

```text
1. Prefer a short slug derived from the paper title.
2. Use lowercase English letters, numbers, and underscores.
3. Remove punctuation, special symbols, and excessive stop words.
4. Keep the folder name concise but recognizable.
5. If title extraction is unreliable, use a sanitized PDF filename.
6. If the folder already exists, reuse and validate it rather than duplicating assets.
```

Examples:

```text
photonic_integrated_stream_cipher/
quantum_data_assimilation_qg_model/
pipelined_bicgstab_accuracy/
optical_convolutional_spectrometer/
```

Create or validate:

```text
<paper_title_slug>/
|-- source/
|-- assets/
`-- figures/
```

If the input is a PDF, store or reference it as:

```text
source/paper.pdf
```

## Step 2. Extract and Structure Text

Required text assets:

```text
assets/paper_full_text.md
assets/paper_sections.json
assets/paper_metadata.json
```

Optional text assets:

```text
assets/reference_list.md
```

The section asset should split the paper into meaningful parts when possible:

```text
Title
Abstract
Introduction
Related Work
Methods / Principle / Design
Results
Discussion
Conclusion
Acknowledgements
References
Supplementary sections, if available
```

The metadata asset should include, when available:

```text
Paper title
Authors
Venue / journal
Year
DOI
Keywords
Field
Source PDF path
Extraction notes
```

After this step, use extracted text assets for reasoning. Do not repeatedly reread the full PDF unless the extracted text is insufficient for a specific claim.

## Step 3. Extract and Save Figures

Extract all major paper figures under:

```text
figures/
```

Default naming:

```text
figures/fig1.png
figures/fig2.png
figures/fig3.png
```

Strategy:

```text
1. Save complete main figures first.
2. Do not split subpanels by default.
3. Split or crop subpanels only when a subpanel supports a distinct critique or claim better than the full figure.
4. Preserve original figure order in filenames.
5. Verify file paths before optional LaTeX rendering.
```

If figure extraction fails, record it in `assets/extraction_report.md`. Do not pretend the figure was seen.

## Step 4. Build Caption Bank, Table Bank, and Figure Manifest

Create:

```text
assets/caption_bank.md
assets/table_bank.md
assets/figure_manifest.json
```

Recommended figure manifest schema:

```text
Figure ID
File path
Page number
Caption
Subfigures
Extraction status
Caption status
Visual summary
What this figure can support
What this figure cannot support
Possible argument node
Possible critique relevance
Need full figure or subpanel
Notes
```

The manifest should prevent:

```text
1. Using a figure for a claim it cannot support.
2. Treating application demos as proof of broader theory or security.
3. Rendering LaTeX with missing figure paths.
```

## Step 5. Validate Assets

Check:

```text
[ ] paper_full_text.md exists or text extraction failure is recorded.
[ ] paper_sections.json exists or section extraction failure is recorded.
[ ] paper_metadata.json exists or metadata failure is recorded.
[ ] caption_bank.md exists or missing captions are recorded.
[ ] table_bank.md exists or missing tables are recorded.
[ ] figure_manifest.json exists.
[ ] all extracted figure files are saved under figures/.
[ ] every known figure has a manifest entry.
[ ] extraction failures and uncertainty are recorded in extraction_report.md.
```

If extraction is incomplete, continue only with explicit uncertainty labels.
