# ICLR 2027 Peer Review

## 1) Core Thesis & Significance

The paper identifies a systematic confound in CoT corruption studies: for chains ending with explicit terminal answer statements, positional sensitivity from step-level corruption tracks answer-text placement rather than computational depth. The proposed methodological remedy is a three-prerequisite protocol (question-only control, format characterization, all-position sweep). The problem is practically relevant — corruption-based faithfulness evaluation is widely used in process-supervision and mechanistic interpretability work. Novelty is **integration-level** rather than component-level: the individual ingredients (instruction-following, recency bias, format-sensitive behavior in smaller models) are partially known, but the systematic framing as a *protocol confound* and the prescribed mitigation are new. A reviewer can summarize the contribution unambiguously.

## 2) Technical Soundness

**Strengths.** The within-dataset format ablation (matched examples, only the answer statement removed) is a clean causal test. The 2×2 factorial crosses reasoning correctness with answer-line content and isolates answer-text dominance. The generation-time ECR probe appropriately bounds the interpretation to a generation/consumption dissociation. The conflicting-answer test is largely extraction-invariant in the sign-negation setting for the primary endpoint (CC accuracy = 0.00 under both policies).

**Concerns.**

- **(b) Sign-negation artifact dominates the FW interpretation.** At 7B, the followed-wrong rate under magnitude-corrected extraction is FW = 1.00 (Qwen) and 0.98 (Mistral). This is essentially a trivial result — the model produces sign-flipped versions of the planted answer, and the magnitude matches $|a^-|$. The headline claim of "explicit wrong-answer override" at 7B is largely an artifact of the model copying the digit and flipping a sign. While CC accuracy = 0.00 is genuinely invariant, the FW interpretation should be hedged more.
- **(b) Inconsistent N and protocol across scale-gradient claims.** The paper draws directional conclusions from runs with N = 100, 150, 200, 300, 500, and 1000 across non-identical protocol branches. The within-family Qwen gradient is built partly from v1 (N=100) and partly from v2 (N=200) runs; the cross-family Phi-4 14B (N=100) is treated as the load-bearing 14B evidence while the same-protocol Qwen-14B run is "directional." The inferential hierarchy is pre-specified in text but the *protocol-uniform conditioning logic* is post-hoc rationalization.
- **(b) "Same protocol" claims across experiments.** Some scale-comparison tables conflate GSM8K-v1 and GSM8K-v2; the appendix acknowledges earlier v2 runs were confounded but the scale gradient narrative in §4 sometimes still references v2 numbers.
- **(c) Heavy reliance on small N.** Many primary tests use N = 60–100; the 19× collapse at 3B (N=300) is the strongest within-dataset evidence and is appropriately sized, but the cross-model comparisons are sometimes underpowered.
- **(c) Generation-time probe bounded but underexplored.** ECR <5% is reported but no mechanism for *why* generation is step-causal while consumption tracks answer text is offered; the "open interpretive questions" section acknowledges this.

## 3) Empirical Rigor

- **Baselines:** Appropriate — standard corruption protocol (Lanham 2023 style), question-only control, conflicting-answer. The replication of Lanham-style protocol under two formats is a strong demonstration.
- **Ablations:** Strong — within-dataset format ablation, 2×2 factorial, answer-relocation controls, counterbalanced placement, neutral-filler controls, base vs. instruct, distillation probe. This is above-average ablation density for a methodological paper.
- **Trade-offs:** Reported both accuracy and FW; CI coverage is provided for key comparisons; Bonferroni-aware labels are used for multi-comparison contexts.
- **Overclaiming check:**
  - "The original conclusion — that suffix steps are the computational locus — is an artifact of answer-text placement, not a property of the reasoning structure." This is too strong; the paper shows positional sensitivity *tracks* answer placement, not that intermediate computation is absent. The original conclusion may be partially correct for non-answer positions.
  - "Format controls remain necessary for causal interpretation" at 32B where max $|\Delta| = 0.020$ and FW $\approx 0$. The data actually supports "format controls remain advisable" rather than "necessary."
  - The "three-prerequisite protocol should be standard" is reasonable but the paper overstates how rarely this is already done.

## 4) Competitive Realism Check

This sits between a methodological note and a multi-model empirical study. Compared to typical ICLR poster-track work:

- Experimental density is above average for the contribution size.
- The scope is wide but each experiment is short on detail; the appendix material is essential but reviewers are not required to read it.
- A paper with strong controlled ablations + cross-family replications + actionable protocol recommendation routinely scores 5–6 at ICLR. This paper fits that band, though with reservations.

Would two reasonable reviewers score ≥5? Likely yes, with one pushing toward 6 and the other toward 4. The proposal is decision-relevant and reproducible.

## 5) Weakest Link Analysis

**Weakest link:** The interpretive framing of FW = 1.00 at 7B as evidence of "explicit wrong-answer override" when the underlying behavior is the model copying the digit and flipping the sign. This is the most quotable result and the one most likely to be challenged by reviewers who see magnitude-correction as laundering a generation artifact into a clean answer-tracking claim.

- Addressable in revision? Yes — reframing the 7B FW as "magnitude-matched prediction of the wrong answer's value" rather than "the model follows the wrong answer as reasoning" would tighten the claim without sacrificing the CC accuracy = 0.00 result (which is genuinely invariant).
- Fundamental? No.
- Outcome-changing? Probably not, but it would flip the score from 5 to 6.

## 6) Convergence Test

- If the authors made no further changes, ≥50% acceptance chance at ICLR? Borderline — likely 45–55%.
- Minimal change to push over the threshold: (i) soften the 7B FW interpretation to acknowledge the sign-flipping artifact rather than presenting magnitude-corrected FW = 1.00 as the cleanest override evidence; (ii) collapse the macro proliferation in the appendix and bring the strongest single-cell comparison (e.g., 3B format ablation N=300 with all CIs) into the main text with a forest-style figure; (iii) tighten the "necessary" claim at 32B to "advisable" to match the data.

## 7) Structural Sharpness & Scope Control

The paper is **overextended for its core contribution**. The strongest single result is the 19× collapse at 3B; the supporting evidence (commonsense, distillation, base-model, prefix-relocation, multi-filler, MATH replication, generation-time probes, factorial, conflicting-answer across 9 models) is a high-quality but over-broad empirical platform.

- **(a) Strengthens core:** Within-dataset format ablation, 2×2 factorial at two scales, conflicting-answer across families, generation-time ECR probe, scale gradient within Qwen family.
- **(b) Neutral:** Self-generated chain experiment, commonsense replication, base-vs-instruct, distillation analysis.
- **(c) Introduces attack surface:** The magnitude-corrected FW = 1.00 framing, the bidirectionality of the "necessary at every scale" claim at 32B where the effect is essentially zero, the slice development narrative appendix.

**Recommended scope reductions:** (i) keep the strongest 3B format ablation as the headline; (ii) one scale point per claim (no need for 5 model families × 3 conditions × 2 benchmarks); (iii) cut the distillation and base-vs-instruct sections to one paragraph each.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Methodology is sound for the core ablation and factorial; concerns are about overclaiming at FW=1.00 framing and inconsistent N/protocol across the scale gradient, not about fundamental errors.
- **Presentation (1-4): 2** — Main text is reasonably organized but the macro proliferation, scattered protocol footnotes, and reliance on appendix material for essential details make the paper hard to evaluate. Figures referenced but not provided reduce readability.
- **Contribution (1-4): 3** — Genuinely useful reframing of a known phenomenon as a protocol confound, plus an actionable three-prerequisite protocol. Not transformative but well-executed.
- **Significance (1-4): 2** — Relevant to the CoT faithfulness and process-supervision communities; some "holy shit" factor at the 19× collapse at 3B; unlikely to be a landmark citation outside the niche.
- **Overall (1-10): 5** — Solid poster-tier work. The contribution is real and the evidence is substantial, but the overclaiming at FW=1.00, the scope creep, and the under-acknowledged confounds in the scale-gradient evidence prevent a 6.
- **Confidence (1-5): 4** — Confident in the score; the paper is well-executed for what it is, and the boundary between 4 and 5 depends on how a reviewer weights the FW=1.00 framing concern.

## 9) Final Recommendation

**Accept (borderline, leaning poster).** This is a poster-tier methodological contribution that identifies a real and actionable confound in corruption-based CoT faithfulness evaluation, supports it with strong within-dataset ablation and a 2×2 factorial, and proposes a concrete three-prerequisite protocol. The paper would benefit from softening the magnitude-corrected FW = 1.00 framing at 7B, tightening the "necessary at every scale" claim against the 32B near-zero evidence, and trimming scope in favor of depth on the strongest experiments. The core result deserves to be in ICLR, but the current presentation sits at the borderline of the acceptance band rather than comfortably above it.

---

⚠ **DESK-REJECT RISK CHECK**
- Anonymity: Author list reads "Anonymous authors"; no identifying affiliations or self-citations in first person. **Pass.**
- Page limit: Main text appears to fit within 9 pages; references and appendix excluded. **Pass** (visual inspection only; cannot verify precisely without rendered PDF).
- Required AI use statement: Present at end of main text. **Pass.**
- Style files: Uses `\usepackage{iclr2027_conference}`. **Pass.**

No desk-reject risk items flagged.