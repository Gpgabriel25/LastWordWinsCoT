Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## 1) Core Thesis & Significance

The paper argues that corruption-based CoT faithfulness studies contain a systematic confound: for chains ending with explicit terminal answer statements (e.g., "The answer is 42"), positional corruption sensitivity tracks where the answer text appears, not where computation occurs. The authors provide four experiments of increasing causal strength — format ablation, reasoning×answer-line factorial, conflicting-answer override, and answer-relocation controls — and propose a three-prerequisite protocol for future corruption studies.

This is a methodological critique of a widely-used evaluation technique, which is a valuable contribution type. The problem is practically relevant: corruption studies underpin claims in Lanham et al. (2023), Turpin et al. (2023), Pfau et al. (2024), and process reward models (Lightman et al., 2023). The core insight — that an explicit answer statement at a fixed position creates an observation-level artifact — is clean, testable, and non-trivially informative. A reviewer could summarize the contribution unambiguously: "corruption studies in CoT detect answer placement, not computation, unless format controls are used; the effect is strongest at 3B–7B and attenuates at larger scales."

---

## 2) Technical Soundness

**Strengths:**
- The within-dataset format ablation is methodologically excellent: same models, same examples, same reasoning, only the answer statement removed or replaced. This eliminates confounds from question difficulty or model variation.
- The conflicting-answer design is extraction-invariant (CC accuracy = 0.00 under both strict and magnitude-corrected extraction for 7B models), which makes the primary endpoint robust.
- The factorial design cleanly separates reasoning correctness from answer-line content, providing orthogonal evidence.
- The answer-relocation control (moving the conflicting answer from suffix to a prefix header) tests position sensitivity directly and finds the effect is content-at-answer-position, not pure recency.
- The pre-specified inferential hierarchy (H1 → H2 → H3) is sound and prevents post-hoc hypothesis fishing.

**Concerns — all (b)-(c), none fatal:**
- **(b) Sample size-precision interleaving**: Many conditions are N=100 (QO-conditioned subsamples as small as 70 examples for 32B). While effect sizes are often large enough that CIs are informative, the power at N=100 is limited for detecting moderate effects. The 14B within-family gradient (Qwen-14B: p=0.384, FW=0.06) is indistinguishable from noise at this N; the significance for 14B attenuation relies critically on Phi-4 cross-family replication.
- **(b) The "RM-stripped" manipulation functions as two concurrent changes**: removing the answer-bearing final sentence and shortening/distorting the chain. While the neutral-stripped variant attempts to address this, the results are directionally mixed across models at mid-scale (Qwen-7B: suffix Δ=+0.117; Qwen3-8B: suffix Δ=-0.027). The 19× collapse claim for Qwen-3B (headline Figure 1) is clean, but the Qwen-7B "9.3× within-stable attenuation" is computed on N=76 with a directional Qwen-7B N=300 result that flips sign — the paper's own caveat language ("directional under baseline-drop caveat") suggests this result is less decisive than the abstraction implies.
- **(c) Common-sense replication protocol differences**: The commonsense chains are constructed differently (text-based answers, single-step corruption rather than 100% region corruption), which limits direct comparability with the GSM8K results. This is non-fatal but worth noting.
- **(c) The 32B high-B outcome-base rate complicates interpretation**: QO=0.30 for Qwen-2.5-32B, but the authors appropriately QO-condition via a 70-example subsample, showing FW remains near zero. This is correctly handled but makes the gradient less clean.

---

## 3) Empirical Rigor

**Strengths:**
- Experiments are pre-specified (four core experiments), with inferential endpoints fixed a priori.
- Statistical methodology is correct: exact paired sign tests, bootstrap 95% CIs, Fisher exact tests where appropriate, Bonferroni-aware interpretation for multiple comparisons.
- The gradient across model scales (3B → 7B → 8B → 14B → 32B) is well-documented with increasing N at key scale points.
- The commonsense replication and self-generated chain replication address plausible objections (digit-specific extraction, chain-provenance effects).
- Filler robustness analysis (three neutral fillers, N=500) and counter-balanced placement analysis (prefix/middle/suffix, N=500 each) are thorough.

**Concerns:**
- **Bayesian intervals and error bars throughout would strengthen claims**: The paper relies mostly on frequentist p-values and bootstrap CIs, but many comparisons would benefit from effect-size intervals to distinguish "the effect is exactly zero" from "we can't tell at N=100." The Qwen-14B p=0.384 for FW=0.06 is ambiguous — the paper navigates this correctly by leaning on Phi-4, but the presentation sometimes overstates certainty at individual scale points.
- **Common-sense replication could be more clearly situated**: The five domains are natural, but N=150 total (30 per domain) is thin for per-domain claims. The aggregate test is adequate; per-domain breakdowns would strengthen external validity.
- **Overclaiming check**: Most claims are appropriately hedged. The strongest claim — that positional sensitivity "tracks answer placement, not computational depth" — is well-supported at 3B–7B. The attenuation at 14B and near-zero override at 32B are correctly characterized as scaling behavior rather than as evidence against the effect. The paper does not overclaim generality to frontier models or non-explicit-answer-line formats.

---

## 4) Competitive Realism Check (Calibrated)

Compared to typical ICLR poster-accept papers, this contribution has the following profile:
- **Above average** on experimental design and methodological rigor: the factorial design, extraction-invariant inference, and pre-specified inferential hierarchy are better than average for ICLR.
- **Average** on novelty: identifying a format confound is valuable but not transformative — it doesn't change how models work, it changes how we should interpret existing evaluation protocols.
- **Below average** on demonstrated impact: the paper demonstrates the effect exists but does not show it has propagated into published (mis)conclusions. The §8.2 "prior work reanalysis" is informative but uses only one model (Qwen-3B), one benchmark (GSM8K), and a self-reconstructed version of Lanham et al.'s protocol, not the actual original code/data.
- **Strengthens with scale**: The scale-dependent attenuation (effect strong at 3B–7B, near zero at 32B) makes the practical relevance more nuanced but also more scientifically interesting.

Would at least two reasonable reviewers score this ≥5? Yes — the methodological novelty, rigor of pre-specified experiments, and concrete deliverable (three-prerequisite protocol) would likely secure borderline-or-better scores from most reviewers. The paper compares favorably to other "measurement artifact" papers accepted at ICLR/NeurIPS.

---

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is: **the gap between demonstrating the effect exists and showing concrete downstream impact on published conclusions.** The paper's most compelling claim — that corruption studies should adopt new methodological controls — would be significantly stronger with even one case where applying these controls to a published study reverses a substantive claim. The §8.2 reanalysis attempts this but uses a different model and dataset than the original study, weakening the punch. This is addressable in revision by applying the full three-prerequisite protocol to Lanham et al.'s or Turpin et al.'s original data/models (if available), or by showing the effect on a process reward model evaluation pipeline. This is **addressable** and **unlikely to change the outcome** (the current evidence suffices for a poster), but would push the score upward.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?** Yes — likely slightly above 50% at the ICLR poster bar. The experimental rigor, clear pre-registration, multi-scale replication, and concrete methodological deliverable position this as a solid measurement-methodology contribution. The N=100 limitations and restricted scope (mostly GSM8K, explicit-answer-line formats) keep it from being a strong accept but would not block acceptance.

**Minimal change to push it over:** Adding one result showing the three-prerequisite protocol applied to a published corruption study with the original models/data, demonstrating a qualitative shift in the reported conclusions. This transforms the contribution from "here is a confound" to "here is evidence the confound has affected published science."

---

## 7) Structural Sharpness & Scope Control

**Strengths:**
- The paper centers on one dominant contribution (the format confound) with a clear actionable protocol.
- The four core experiments build logically in causal strength.
- The commonsense replication and self-generated chain experiments are well-motivated as "does it generalize?" controls.

**Content classification:**
- (a) Strengthens core argument: format ablation, factorial, conflicting-answer override, answer-relocation control, scale gradient.
- (b) Neutral: filler robustness, counter-balanced placement, numbered-only ablation, generation-phase probes, base model comparison, distillation analysis.
- (c) Introduces attack surface: Appendix H (Cross-Model and Cross-Scale Replication) has some notation confusion (Figure 1 caption says "300" samples but panel annotations read "100"); the commonsense-format ablation (§H.6) is newer and less thoroughly developed; the distillation-analysis (§H.1 and §H.8) is explicitly preliminary and brings little load-bearing evidence while introducing scale vs. training-distribution conflation.

**Overextended content:** The distillation analysis (both §2.1/H.1 and §H.8) adds marginal value at megaloss of clarity. The number-only ablation (§H.2) is interesting but tangential. Removing these and tightening appendices would reduce page space for the core experiments without sacrificing substance.

---

## 8) ICLR Formal Scores

- **Soundness (3/4)**: Well-designed pre-specified experiments with correct statistical methodology. Extraction-invariant primary endpoint is a strength. Minor concerns: some N=100 limits, sign-negation artifact complicating 7B extraction, directionally inconsistent results at 7B neutral-stripped format. Claims are generally well-supported but the strength of evidence varies across scale points.

- **Presentation (3/4)**: Clear narrative structure, good use of tables and ablation comparisons. The LSM-style chunks (one Big Word, then Long Macro Blob pattern in the LaTeX macros) are occasionally confusing in the source; Table 5 (RM) is hard to parse. The appendices are too long and include exploratory material (distillation, number-only) that dilutes the message. Core experimental claims are clearly stated. AI use statement is present.

- **The appendix length is significant**: Main text is approximately 9 pages, which is at the page limit. The supplementary material is extensive (7+ appendices). I suspect the paper would benefit from significant appendix trimming — much of the distillation material and the number-only ablation could be moved to a supplementary PDF or eliminated entirely. Verifying that the supplementary materials are properly anonymized would require opening those files.

- **Contribution (3/4)**: Identifies a previously undocumented methodological confound in an active area of research. The insight is clean and testable, and the proposed protocol is concrete and actionable. Novelty is integration-level (connecting format properties to corruption sensitivity) rather than component-level. The contribution would be stronger if the effect were shown to reverse published conclusions using original models.

- **Significance (2/4)**: The demonstrated impact is limited: the effect is restricted to explicit-answer-line formats (acknowledged), strongest at 3B–7B (acknowledged), and near zero at 32B (acknowledged). The methodological only-one-tool approach (corruption studies) and the narrow evaluation scope (mostly GSM8K) limit broad community impact. For the builders of process reward models and faithfulness evaluation pipelines — the stated audience — the practical guidance is "add format controls," which is actionable but not transformative.

- **Overall (5/10)**: Positioned clearly within the poster-accept range. A solid measurement-methodology paper with clean experiments, pre-specified hypotheses, and a concrete protocol deliverable. It meets the ICLR bar — there is genuine novelty (the format confound), the evidence is multi-pronged, and the inferential standard is above average. The restricted scope (explicit-answer-line formats, 3B–7B engines) and the limited demonstration of impact on published work prevent a higher score. Approximately top 27%, poster tier.

- **Confidence (4/5)**: Confident in this assessment. The experimental design is clearly described and the statistics are straightforward to evaluate. The ambiguity in the presentation of some secondary results (directional-vs-confirmatory, N=100 vs. N=300 vs. N=1000 in different claims) introduces noise but does not materially affect the core conclusions.

---

## 9) Final Recommendation

**Borderline Accept (5/10)** — ICLR poster tier.

This paper identifies a genuine and non-obvious format confound in CoT corruption studies, provides multi-pronged evidence across model scales and families, and delivers a concrete three-prerequisite protocol. The methodology is above average for ICLR and the inferential approach is carefully pre-specified. However, the limited scope (mostly explicit-answer-line formats, strongest at 3B–7B), the absence of direct evidence that published faithfulness claims are substantively wrong under format controls, and the absence of practical evaluation on frontier models constrain significance. Two reasonable reviewers would likely score this 5–6 (poster accept) based on the rigor and novelty; the narrower scope and scaling limitations would keep the average near 5.