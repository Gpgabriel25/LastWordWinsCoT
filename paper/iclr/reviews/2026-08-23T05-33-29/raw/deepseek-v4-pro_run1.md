# ICLR 2027 Review

## 1) Core Thesis & Significance
The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: for chains with explicit terminal answer statements, positional sensitivity tracks *answer-text placement* rather than *computational depth*. Through a series of causal experiments (format ablation, 2×2 reasoning×answer-line factorial, conflicting-answer tests, and answer-placement controls), the authors demonstrate that suffix corruption effects vanish when the answer statement is removed, and that models overwhelmingly follow a wrong answer line even when intermediate reasoning is correct. The paper proposes a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a minimal standard for faithfulness evaluations.

The problem is practically relevant: corruption studies are widely used to evaluate faithfulness, and the identified confound directly affects their interpretation. The contribution is both conceptual (identifying a previously undocumented confound) and methodological (providing a concrete protocol). The novelty is at the *integration level*—the individual pieces (format dependence, answer-copying, positional effects) have been noted, but the paper’s causal isolation of answer placement as the *decisive* variable and its demonstration across multiple model families and scales is a significant step forward. The thesis is clear and unambiguously summarizable.

## 2) Technical Soundness
The methodology is generally sound. The core experiments are pre-specified and use paired designs (within-subject) where possible, with appropriate statistical tests (exact sign tests, bootstrap CIs). The conflicting-answer test is extraction-invariant, and the magnitude-correction for sign-negation artifacts is well-motivated. The factorial design cleanly separates reasoning quality from answer-line content. The answer-placement controls (relocation to context-header prefix, neutral-filler ablation) strengthen the causal claim.

However, a few concerns exist:
- **(a) Fatal flaw:** None that would reject the paper outright.
- **(b) Significant concern:** The reliance on $N{=}100$ for several scale-point comparisons (e.g., Qwen 14B, 32B, Phi-4 14B, and the 7B conflicting-answer runs) is borderline. While the effect sizes are large, the statistical power is limited for precise scale-attentuation claims. The paper acknowledges this by using cross-family replications and Wilson confidence intervals, but the uncertainty around the 14B and 32B override rates should be more prominently discussed. The $N{=}100$ for the protocol-uniform Qwen 14B conflicting-answer result yields a non-significant FW with a $p$-value of $0.384$, which is treated as a directional result; this is acceptable but the paper’s reliance on a cross-family Phi-4 replication for significance somewhat weakens the within-family gradient claim.
- **(c) Typical limitation:** The experiments are all on open-weight models up to 32B; the confound may behave differently at frontier scales (e.g., 70B+). The authors acknowledge this and note that format controls remain necessary. Also, the scope is limited to explicit-answer-line formats—this is a deliberate choice, but the paper’s title and abstract could be slightly more precise about this boundary.

## 3) Empirical Rigor
The experiments are comprehensive and well-structured. The within-dataset format ablation is a clean demonstration of the confound (19× collapse at 3B). The 2×2 factorial is compelling: answer‑text dominance is stark. The conflicting-answer experiments across five architecture families (3B–7B) show near-zero CC accuracy, and the attenuation at 14B and 32B is documented. The generation-time probe (ECR<5%) distinguishes generation from consumption. The re-analysis of a published-style protocol under format control shows that qualitative conclusions differ. The baselines and controls (question-only, neutral‑stripped, filler variants, counterbalanced placement) are thorough.

**Overclaiming check:** The paper is careful with language. The scale-attentuation claims are qualified (“strongest at 3B–7B, attenuates at 14B, approaches zero at 32B”) and supported by the data. The paper does not claim that the confound invalidates all prior work, only that it must be controlled. There is no overclaiming.

**Trade‑offs:** The paper does not quantify trade-offs (e.g., cost vs. fidelity), but that is not required for this type of methodological contribution.

## 4) Competitive Realism Check (Calibrated)
Compared to accepted ICLR papers, this work is well above the poster acceptance mean (5.35). The empirical evidence is substantial, the causal identification is strong, and the methodological contribution is actionable. The weaknesses (small N for some scale points, limited to explicit-answer formats) are within the typical range of accepted papers—many ICLR papers have similar scope constraints. The paper provides a clear, memorable finding (the “last word often wins”) and a practical protocol. I would expect at least two reasonable reviewers to score this ≥5. It is likely to be accepted as a strong poster or even an oral if the presentation is polished.

## 5) Weakest Link Analysis
The single issue most likely to flip accept/reject is the **limited sample size for some scale‑point comparisons** (e.g., $N{=}100$ for the 14B and 32B conflicting-answer runs). While the cross-family Phi-4 replication mitigates this, a reviewer might argue that the within‑family gradient from 7B to 32B is not fully established with only 100 examples per point. The paper acknowledges this and uses Wilson intervals, but a more explicit discussion of the power and the robustness of the conclusion would strengthen it.

**Assessment:** Addressable in revision. The paper could add a brief power analysis or note that the effect sizes are large enough to be detected with $N{=}100$ for the primary claim. Alternatively, the authors could aggregate the multiple 14B points (Qwen, Phi‑4, Qwen3) to increase confidence, though they already present a combined picture. This is unlikely to change the outcome, as the core mechanism is already demonstrated with larger samples at 3B and 7B.

## 6) Convergence Test (Minimal-Change Threshold)
If the authors made no further changes, does this paper have ≥50% acceptance chance at ICLR? **Yes.** The evidence for the confound is strong, and the methodological contribution is clear. The paper would likely be accepted even without further experiments.

The minimal change that would push it over the threshold (if necessary) would be to **increase the sample size for the 14B and 32B conflicting‑answer runs** to $N{=}200$ or $300$ to solidify the scale‑attenuation claims. However, this is not required for acceptance; the existing evidence is already sufficient.

## 7) Structural Sharpness & Scope Control
The paper is centered on one dominant contribution: the format confound and its resolution. The presentation is dense, with many experiments and macros that can be overwhelming. The main text could be streamlined by moving some of the extended replication details (e.g., the full cross-model table, fragrance analysis) to the appendix, which is already done. The current structure is acceptable.

Content that strengthens the core argument:
- The format ablation, factorial, conflicting‑answer, and placement controls are all essential.
- The generation-time probe and the re-analysis of a published protocol add crucial validation.

Neutral content:
- The extensive details on sign-negation artifact extraction are necessary but could be condensed.

New attack surface:
- The distillation and base-model comparisons (Appendix) are exploratory and could be seen as speculative, but they are clearly labeled as such and do not undermine the main claims.

I recommend no major structural changes; the paper is well-organized.

## 8) ICLR Formal Scores
- **Soundness (4):** The experimental design is rigorous, with appropriate controls, pre‑specified hypotheses, and statistical tests. The main findings are robust to extraction choices. The only minor concern is the sample size for a few scale points, but the overall evidence is solid.
- **Presentation (3):** The paper is well‑written and clearly structured, though the abundance of macros and tables can be slightly dense. The figures are helpful. The protocol schematic is informative.
- **Contribution (4):** The identification of a specific, previously undocumented confound and the provision of a concrete, actionable protocol represent a significant contribution to the faithfulness evaluation literature. The causal isolation is novel.
- **Significance (3):** The confound is directly relevant to a large body of work on CoT faithfulness and process reward models. The protocol is easy to adopt. The effect is somewhat limited to explicit‑answer‑line formats, but that is the dominant evaluation paradigm today. The paper will likely be cited and influence future evaluation standards.
- **Overall (7):** A strong accept. The paper is well above the ICLR poster mean, with a clear, well‑supported claim and a useful methodological contribution. It is not quite a landmark (score 8–9) because the confound is specific to a particular format and the scale‑attenuation story is not yet complete, but it is a very solid ICLR paper.
- **Confidence (4):** I am confident in this assessment, having reviewed the experimental design and statistical evidence carefully.

## 9) Final Recommendation (Venue-Calibrated)
**ICLR: Accept (score 7).** The paper presents a compelling, well‑controlled study that identifies a systematic confound in CoT corruption studies. The empirical evidence is thorough, the causal identification is strong, and the proposed three‑prerequisite protocol is directly actionable. The limitations (small $N$ for some scale points, format specificity) are typical of accepted work and do not undermine the core contribution. The paper will likely influence how faithfulness is evaluated and is a clear fit for ICLR.