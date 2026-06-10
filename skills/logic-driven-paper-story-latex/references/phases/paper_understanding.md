# Phase B: Argument and Critique Reconstruction

Use this reference to reconstruct the paper's logic before any LaTeX writing. The goal is not to fill a template. The goal is to make the paper's intellectual pressure visible.

Core rule:

```text
Explain the paper by claims under pressure, not by figure order.
```

At the end of this phase, create:

```text
assets/argument_spine.md
assets/claim_pressure_map.md
assets/evidence_boundary_audit.md
assets/reader_question_bank.md
assets/true_contribution.md
assets/visual_evidence_spine.md
assets/logic_figure_alignment.md
```

## Step 6. Build `argument_spine.md`

Use these six nodes, but write in prose rather than filling a shallow table:

```text
1. Entry Frame
2. Author's Move
3. Concrete Realization
4. Why It Might Work
5. Evidence Chain
6. Takeaway
```

For each node, answer:

```text
What problem pressure exists here?
What choice did the authors make?
Why is this choice nontrivial?
What would a skeptical reader ask at this point?
Which evidence, if any, reduces that skepticism?
```

The Entry Frame should be short. Do not write a general literature review. It should explain why the author's move is necessary.

## Step 7. Build `claim_pressure_map.md`

This is the most important analysis asset.

For each main claim, include:

```text
Claim:
Why the paper needs this claim:
What would make the claim meaningful:
What would make the claim weak or misleading:
Author's evidence:
Evidence boundary:
Likely reader/advisor objection:
How the final explanation should phrase it:
Forbidden overclaim:
```

Include at least three main claims unless the paper is extremely short.

High-quality pressure points are paper-specific. Avoid generic objections such as "more experiments are needed" unless you specify exactly which missing experiment matters and why.

## Step 8. Build `evidence_boundary_audit.md`

Audit each important evidence unit, not only each figure.

Use this structure:

```text
Evidence unit:
What it directly shows:
What claim it can support:
What it cannot support:
Does the paper lean too hard on it? yes/no, with reason
Confidence: high / medium / low
How to use it in the final story:
```

Evidence units may include:

```text
figures
tables
equations
ablations
simulations
experiments
case studies
benchmark comparisons
theoretical derivations
supplementary claims
```

Separate mechanism evidence from performance evidence. Separate proof-of-principle evidence from deployment evidence. Separate visual demonstration from formal proof.

## Step 9. Build `reader_question_bank.md`

Write questions a smart reader would actually ask.

Create three groups:

```text
Advisor questions:
Reviewer questions:
Public-facing reader questions:
```

Each group should include:

```text
Question:
Why it matters:
Best answer from the paper:
What remains unresolved:
```

For hardware/security papers, include questions about threat model, key space, attack model, scalability, and the gap between demonstration hardware and deployment claims when relevant.

For method/model papers, include questions about baselines, ablations, assumptions, dataset scope, scaling, and failure cases when relevant.

## Step 10. Build `true_contribution.md`

Distinguish the author's stated contribution from the reconstructed contribution.

Required sections:

```text
Author's stated contribution:
What the paper actually demonstrates:
What the paper suggests but does not fully demonstrate:
The real contribution in one paragraph:
What the final article must not say:
Best public-account-style core paragraph:
```

The real contribution must not be a paraphrase of the abstract. It should explain the paper's move after accounting for evidence boundaries.

## Step 11. Build `visual_evidence_spine.md`

For each major figure:

```text
Figure ID:
File path:
Visible content:
Narrative role:
Claim it can support:
Critique or boundary it reveals:
Where it should appear if rendered:
Use full figure or subpanel:
Do not use for:
```

Narrative roles:

```text
overview-concept
implementation
mechanism-characterization
result-validation
comparison-extension
limitation-boundary
```

Do not make figures the skeleton. Figures are evidence, not the argument.

## Step 12. Build `logic_figure_alignment.md`

For each claim that needs visual support:

```text
Claim under discussion:
Why visual evidence is needed:
Best figure or evidence unit:
Before-figure prose:
Caption intent:
After-figure interpretation:
Boundary statement to include:
Transition to next pressure point:
```

The figure should appear only where the reader needs it to understand or evaluate a claim.

## Mandatory Five Questions

Before ending Phase B, answer these explicitly in `true_contribution.md` or `content_quality_review.md`:

```text
1. What does this paper most want the reader to believe?
2. Where is that claim most fragile?
3. At what level did the authors truly change the problem: concept, mechanism, device, method, evaluation, or packaging?
4. Which step in the evidence chain is weakest?
5. If reporting to an advisor, what boundary should be admitted proactively?
```

## Domain-Specific Concept Risk Audit

Identify field-specific traps. Examples:

For photonic integrated stream cipher papers:

```text
Is "stream cipher" being used in a strict cryptographic sense or as an optical bit-mapping analogy?
Does visual scrambling prove security, or only perceptual/statistical disruption?
How large is the demonstrated key/mapping space?
Is the physical key a security feature or partly security-by-obscurity?
Does proof-of-principle modulation support high-speed optical I/O claims?
```

For AI/model papers:

```text
Do benchmarks test the claimed mechanism or only report improved scores?
Are ablations sufficient to isolate the proposed component?
Does the method generalize outside the tested data distribution?
Are compute, data, and tuning costs included in the comparison?
```

For materials/device papers:

```text
Does characterization prove mechanism or only correlate with performance?
Are stability, fabrication tolerance, yield, and scalability demonstrated?
Does a single device/result support the broader platform claim?
```

Add analogous traps for the paper's actual field.

## Phase B Quality Standard

This phase is successful only if another reader could use the assets to write a strong article without rereading the entire paper.

It fails if the outputs merely say:

```text
Fig. 1 shows the system.
Fig. 2 validates the mechanism.
Fig. 3 shows results.
The paper is important because it improves performance.
```
