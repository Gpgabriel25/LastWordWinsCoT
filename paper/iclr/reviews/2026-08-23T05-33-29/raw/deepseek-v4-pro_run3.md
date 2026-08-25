# ICLR 2027 Review

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought (CoT) faithfulness studies: for chains that end with an explicit terminal answer statement (e.g., “The answer is X”), standard corruption-based probes predominantly measure sensitivity to *where the answer text is placed* rather than to *where the actual computation occurs*. Through a sequence of controlled experiments, the authors demonstrate that (i) removing only the answer statement collapses suffix-position sensitivity by ~19× at 3B, (ii) a 2×2 factorial shows answer-line content dominates reasoning quality in determining the model’s final output, and (iii) conflicting-answer tests yield near-zero accuracy at 7B across five model families, with the override effect attenuating at larger scales. The paper concludes with a practical three-prerequisite protocol (question-only control, format characterization, all-position sweep) that should become standard for any corruption-based faithfulness evaluation.

**Significance:** The problem is highly relevant to the growing community studying CoT faithfulness, process-supervision, and interpretability. The confound is concrete and actionable, and the proposed protocol is simple to adopt. The contribution is primarily at the integration level—cleverly combining existing corruption paradigms with a precise format manipulation to isolate the answer-placement effect—but this integration yields a novel and important insight that challenges a whole class of prior work. The central finding (“the last word often wins”) is memorable and will likely influence future evaluation practices.

## 2) Technical Soundness

The paper is technically very sound. The experimental designs are carefully chosen to provide converging causal evidence:

- The **within-dataset format ablation** (removing only the answer statement) is a direct, clean intervention that isolates the confound.
- The **2×2 factorial** (reasoning correctness × answer-line content) provides an orthogonal test of answer-text dominance.
- The **conflicting-answer** experiments are extraction-invariant (the zero-accuracy result holds under both strict and magnitude-corrected extraction) and are replicated across multiple model families.
- **Answer-relocation controls** (placing the answer in a prefix header) confirm that the override is specific to answer text at the readout position, not just recency.
- **Generation-time probes** show low early-commitment rates (ECR < 5%), ruling out the alternative explanation that the answer is already determined early in the chain.

Statistical analyses are appropriate (paired sign tests, bootstrap CIs, Fisher exact tests) and the inference hierarchy is pre-specified. The paper is careful to distinguish between extraction-invariant primary endpoints (CC accuracy) and extraction-sensitive secondary endpoints (FW), and it provides raw vs. corrected results for the sign-negation artifact.

**Genuine methodological gaps:** None that I would consider fatal. The main limitations are:
- (a) **Fatal flaws:** None.
- (b) **Significant concern:** The evidence for scale-dependent attenuation (14B → 32B) relies on relatively small sample sizes (N=100) and is partly directional. The protocol-uniform within-family gradient for Qwen 2.5 shows a non-significant drop from 7B to 14B (FW 0.590 → 0.060, p=0.384), so the attenuation claim leans heavily on the cross-family Phi-4 14B result. While the overall pattern is convincing, the 14B–32B range would benefit from larger N for a more precise characterization.
- (c) **Typical limitations:** The paper focuses on explicit-answer-line formats; the extent to which the confound applies to more natural CoT styles (e.g., without a fixed “The answer is” template) is not investigated. The behavioral nature of the study leaves open the question of the underlying mechanism (instruction-following vs. recency-weighted readout vs. template completion). These are acknowledged in the limitations and do not detract from the core contribution.

## 3) Empirical Rigor

The experiments are thorough and well-motivated. The core claims are supported by multiple independent lines of evidence, each with sufficient statistical power where it matters most (e.g., N=300 for the 3B format ablation, N=500 for conflicting-answer at 3B, N=1000 for the 7B GSM8K-v1 corruption). The 2×2 factorial is replicated at two scales (3B, 8B) and across model families (Qwen, Phi) for the main corruption patterns. The commonsense and MATH extensions demonstrate that the confound is not limited to arithmetic.

**Baselines:** The paper uses standard-chain, question-only, and position-wise corruption baselines, which are appropriate. The “neutral-stripped” format (answer replaced with a placeholder) is a well-chosen control.

**Trade-offs:** The paper discusses the trade-off between extraction robustness and the sign-negation artifact, and it shows that the primary conclusion (CC accuracy → 0) is invariant to the extraction choice. The effect-size changes (FW) are reported under both strict and corrected extraction, which is transparent.

**Overclaiming check:** The paper is careful to qualify its claims. It states that the confound is strongest for explicit-answer-line formats and that the protocol is advisable at every scale where such formats are used. The attenuation at larger scales is described as directional, and the 32B result is presented with the caveat that the model can answer from the chain alone. I see no overclaiming.

## 4) Competitive Realism Check (Calibrated)

Compared to typical accepted ICLR papers, this submission is well above average in terms of empirical rigor, clarity, and practical impact. The experimental design is crisp, the effect sizes are large and replicable, and the proposed protocol is immediately useful. The weaknesses (modest N for larger-scale attenuation, behavioral-only evidence) are well within the variance of accepted work. I would expect at least two reasonable reviewers to score this ≥5 (Accept/Poster), and many would likely give a 6 or 7. The paper does not need to dominate SOTA; it contributes a methodological insight that is clearly supported by the experiments, which is sufficient for acceptance at ICLR.

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is the **scale-dependent attenuation evidence**. The main finding (the confound exists and is severe at 3B–7B) is rock-solid. However, the claim that the override effect “attenuates at 14B and approaches zero at 32B” is less rigorously established, partly because the sample sizes are small (N=100) and the within-family Qwen-2.5 gradient is not statistically significant at 14B. The cross-family Phi-4 result rescues the 14B claim, but the 32B point remains a single model with N=100. A reviewer who expects a fully characterized scale law might consider this a gap.

**Type:** Decision-relevant but fixable. The authors could strengthen this by adding more 14B/32B data or by framing the attenuation as a secondary observation with heavier caveats (which they already do to some extent). Even without further data, the core confound claim is unaffected, and the protocol’s utility persists regardless of scale. I do not believe this issue would change the accept/reject decision for a paper whose primary contribution is the identification of the confound.

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?** Yes. The paper already presents a clear, well-supported central finding with multiple independent replications. The minor weaknesses are unlikely to prevent acceptance.

The minimal change that would push it from borderline to clearly secure would be to report the scale-dependent attenuation with explicit acknowledgment that the 14B–32B evidence is based on limited N and should be treated as preliminary, and perhaps to add a few more models at those scales. But even without that, the paper is already well above the accept threshold.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: the format confound and its practical implications. The many appendices with extended replications, filler robustness, counterbalanced placement, etc., are supportive and do not distract from the main narrative. The main text is somewhat dense with macros, but the argument is clear and well-paced.

**Content that strengthens the core argument:** The within-dataset format ablation, the 2×2 factorial, and the conflicting-answer experiments are essential.
**Neutral content:** The detailed distillation analysis and base-model comparison are interesting but not load-bearing; they could be shortened or moved to the appendix without harming the core story.
**New attack surface:** The scale-attenuation discussion is the only part that introduces a vulnerability (due to small N). The paper already handles this with appropriate caveats, so it is not a serious problem.

I would not recommend scope reductions; the paper is already focused.

## 8) ICLR Formal Scores

- **Soundness (4):** The experimental designs are clean, causal, and well-controlled. Statistical methods are appropriate, and the primary conclusions are robust to extraction choices and model family.
- **Presentation (4):** The paper is clearly written and logically organized. The figures and tables are well-designed (though the raw LaTeX is heavy with macros, the intended output is informative). The protocol schematic (Fig. 1) is especially helpful.
- **Contribution (3):** The identification of the answer-placement confound is novel and fills a specific gap in the faithfulness evaluation literature. It is not a paradigm shift, but it is a highly actionable and nontrivial insight.
- **Significance (3):** The finding directly impacts a widely used class of evaluation methods. The proposed three-prerequisite protocol is likely to be adopted by researchers and benchmark developers. The paper will be influential within the CoT faithfulness subcommunity.
- **Overall (7):** A strong accept. The paper provides a clear, well-supported discovery that resolves a methodological blind spot. The experimental evidence is thorough, and the practical recommendations are valuable. The few limitations (small N for larger scales, behavioral-only scope) are minor and do not detract from the main contribution.
- **Confidence (4):** I am confident in my assessment, having reviewed the experimental design, results, and statistical analyses in detail.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR Accept (7).** This paper makes a solid, well-executed contribution to the evaluation of CoT faithfulness. The identified confound is real, the experiments are convincing, and the proposed protocol is a practical improvement. The work is likely to be cited and will influence future faithfulness studies. The minor concerns about scale-dependent attenuation do not undermine the core message, and the paper is clearly above the acceptance bar for ICLR.