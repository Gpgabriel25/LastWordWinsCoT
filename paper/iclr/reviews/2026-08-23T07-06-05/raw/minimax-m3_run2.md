# Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK

No formal desk-reject risks identified:
- **Anonymity**: "Anonymous authors, Paper under double-blind review" appears; references are in standard third person; no obvious author-identifying information in main text.
- **Page limit**: Main text appears to fit within 9 pages; appendix is separate.
- **AI use statement**: Present at the end of the main text.
- **Style files**: Uses `iclr2027_conference.sty` (official ICLR 2027 style).

---

## 1) Core Thesis & Significance

The paper claims that corruption studies on chain-of-thought reasoning — the dominant empirical tool for evaluating CoT faithfulness — are systematically confounded when chains end with explicit terminal answer statements (e.g., "the answer is $X$"): positional sensitivity tracks where the answer text *appears* in the chain rather than where computation occurs. The authors propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a methodological standard.

**Problem relevance**: Highly relevant. Corruption studies underpin a substantial body of work on CoT faithfulness and process reward models. Identifying a specific, controllable confound in this methodology has practical impact.

**Novelty type**: Integration-level with one genuinely novel component. The format confound has been noted tangentially in prior work (Turpin et al. 2023, Lanham et al. 2023, Pfau et al. 2024), but the clean isolation via within-dataset ablation and 2×2 factorial is new. The scale-dependent attenuation gradient (3B–7B strong → 14B partial → 32B near-zero) is genuinely novel and not previously documented in this form.

**Summarizability**: Yes. A reviewer could summarize the contribution as: "Corruption studies on suffix-bearing CoT chains detect answer-text placement, not computational depth, unless explicit format controls are used; the effect attenuates with scale."

---

## 2) Technical Soundness

**Strong elements**:
- The within-dataset format ablation (Qwen 2.5-3B, N=300) is a clean experimental design: same examples, same model, only the explicit answer statement is removed. The 19× collapse in suffix sensitivity (Δ: -0.760 → -0.040) is striking and convincing.
- The 2×2 factorial (reasoning × answer-line) cleanly isolates the mechanism: at 3B and 8B, accuracy tracks answer-line content rather than reasoning quality (A≈C >> B>D).
- The answer-relocation control (FW drops 0.570 when wrong answer is moved from suffix to prefix header, p<10⁻¹⁰) is a strong direct mechanistic test.
- The extraction-invariance discussion (Appendix on sign-negation artifact) is thorough and the CC-accuracy-to-zero conclusion holds under both strict and magnitude-corrected extraction.

**Methodological gaps**:

- **(b) Significant concern**: The sample sizes are heterogeneous and sometimes small for the strongest claims. N=60 (Hard-v3), N=100 (most 14B/32B points), N=200 (some 7B), N=300 (some 3B), N=500 (Qwen-7B CC). The 7B N=1000 result is in the appendix. Several "directional" results rely on small samples. The paper acknowledges this but it moderates confidence.

- **(b) Significant concern**: Heavy reliance on the Qwen family. The strongest results (3B format ablation, 7B conflicting-answer, 8B factorial) are predominantly on Qwen 2.5/3 models. Cross-family replication is reasonable (Phi-3-mini, Mistral-7B, Phi-4, DeepSeek-R1-Distill-7B) but the cleanest evidence for several core claims comes from a single model lineage.

- **(c) Typical limitation**: The paper acknowledges many open mechanistic questions (instruction-following vs. template completion vs. recency-weighted readout) without resolving them. This is honest but limits mechanistic certainty.

- **(c) Typical limitation**: The "extraction-invariance" claim relies on magnitude correction for the 7B results. While the CC-accuracy-to-zero conclusion is robust under both extraction policies, the FW=1.00 headline number depends on the correction choice. The paper handles this transparently but it complicates interpretation.

---

## 3) Empirical Rigor

**Strengths**:
- Pre-specified hypotheses with hierarchical inferential plan (H1: CC accuracy collapse; H2: FW rate; H3: position-specific deltas).
- Honest treatment of protocol heterogeneity (v1, v2, neutral-stripped, NS-stripped) with explicit non-pooling.
- Multiple control conditions per experiment (question-only, prefix, middle, suffix).
- Statistical tests use exact paired sign tests and bootstrap CIs.
- Cross-family replication at 7B (Qwen, Mistral, Phi, DeepSeek-R1).
- Scale gradient (3B → 7B → 14B → 32B) with cross-family confirmation at 14B.

**Weaknesses**:
- The commonsense replication (N=150) and self-generated chain experiment (N=147 after filtering) are useful but rest on the same Qwen 2.5-3B model.
- Some appendix experiments are marked "directional" rather than "confirmatory" (e.g., Qwen 2.5-7B neutral-stripped full N=300), which is honest but reduces the certainty of cross-scale claims.
- The "previously undocumented confound" framing overstates novelty; related phenomena have been reported in various forms. The paper's contribution is the clean isolation, not the existence of the effect.

**Overclaiming check**: The claims about scale-dependent attenuation are appropriately qualified by sample size and protocol heterogeneity. The three-prerequisite protocol is presented as a recommendation, not a discovery. No major overclaiming.

---

## 4) Competitive Realism Check

**Compared to typical accepted ICLR papers**:
- The methodology is cleaner than average (within-dataset ablation, factorial design).
- The effect sizes are large (19× collapse, CC accuracy to zero).
- The cross-family replication is reasonable but not exhaustive.
- The protocol recommendation is practical but somewhat obvious in retrospect.

**Weaknesses relative to typical accepted work**: Sample size heterogeneity is worse than average; some evidence is "directional" rather than confirmatory; the core finding has precedents in the literature.

**Likely reviewer distribution**: Two reasonable reviewers would likely score this 5-6. The work is solid and publishable, but not paradigm-shifting. It does not dominate SOTA but provides a useful methodological contribution.

---

## 5) Weakest Link Analysis

**The single issue most likely to flip accept/reject**: The sample size heterogeneity and the "directional" status of some key results (e.g., Qwen 2.5-7B full N=300 inversion). If a reviewer focuses on the N=100 results that drive the scale gradient, they may discount the attenuation claim.

**Status**: Addressable in revision. Larger N runs at 14B and 32B would strengthen the scale-gradient claim. The format ablation and factorial results are robust even at current sample sizes.

**If no single issue dominates**: The decision is relatively stable at the 5-6 boundary.

---

## 6) Convergence Test (Minimal-Change Threshold)

- **≥50% acceptance chance with no changes**: Borderline. Probably 40-55%.
- **Minimal change to push over threshold**: (1) Increase N for the 14B and 32B conflicting-answer runs to N=300+ and report full statistical details in main text. (2) Add a second architecture family (e.g., Llama or Gemma) at 3B-7B for the format ablation to reduce Qwen-family reliance. (3) Move the Qwen-7B N=1000 result from appendix to main text.

These are experimental changes, not editorial ones.

---

## 7) Structural Sharpness & Scope Control

**Content classification**:
- **(a) Strengthens core argument**: Format ablation (Sec 5), 2×2 factorial (Sec 6), conflicting-answer (Sec 7), answer relocation (Sec 8), scale gradient discussion.
- **(b) Neutral**: Commonsense replication, self-generated chain experiment, filler robustness, counterbalanced placement analysis.
- **(c) Introduces new attack surface**: The distillation analysis (Appendix) is exploratory and somewhat speculative; the Hard-v3 slice narrative (Appendix) is interesting but adds complexity without strengthening the main argument.

**Scope control**: The paper is long and somewhat repetitive. The main contribution could be stated more concisely. The three-prerequisite protocol is clear but the justification sprawls across multiple sections. Some reduction in appendix detail (or moving more to main text) would improve focus.

**Recommendation**: Move the Qwen-7B N=1000 result to main text (it's the strongest single-scale evidence). Reduce the distillation section in appendix to a brief note. Consolidate the commonsense and self-generated experiments into a single supplementary table.

---

## 8) ICLR Formal Scores

- **Soundness (3/4)**: Methodology is sound; within-dataset ablation and factorial designs are clean. Concerns about sample size heterogeneity and Qwen-family reliance prevent a 4.

- **Presentation (3/4)**: Well-organized with clear sections, helpful protocol schematic, and detailed tables. The paper is somewhat long and repetitive; some appendix detail could be consolidated.

- **Contribution (3/4)**: Clean isolation of a previously noted confound, useful protocol recommendation, and novel scale-dependent attenuation finding. The contribution is incremental over prior work but well-executed.

- **Significance (3/4)**: Will impact how corruption studies are conducted and interpreted. The protocol recommendation is practical and likely to be adopted. The "memorable finding" is the 19× collapse of suffix sensitivity with format ablation.

- **Overall (5/10)**: Solid empirical work that meets the ICLR bar. The methodology is sound, the effects are large, and the contribution is meaningful but incremental. Not exceptional enough for clear accept (6+), but well above reject threshold.

- **Confidence (4/5)**: Confident in the assessment. The paper is well-executed and the core findings are robust. Some uncertainty about whether the contribution is sufficient for a higher score.

---

## 9) Final Recommendation

**Borderline Accept (5)**

This is a solid empirical paper that cleanly identifies and isolates a format confound in CoT corruption studies through well-designed within-dataset ablations and a 2×2 factorial. The 19× collapse of suffix sensitivity and the answer-relocation control (FW drops 0.570 when wrong answer is moved from suffix to prefix) are convincing mechanistic evidence. The scale-dependent attenuation finding is novel. However, the contribution is incremental over prior work (Turpin et al., Lanham et al., Pfau et al.), sample sizes are heterogeneous, and the protocol recommendation is somewhat obvious in retrospect. The work meets the ICLR bar for poster acceptance but does not clearly exceed it. The most impactful revision would be larger-N runs at 14B and 32B to strengthen the scale-gradient claim and reduce directional-only evidence.