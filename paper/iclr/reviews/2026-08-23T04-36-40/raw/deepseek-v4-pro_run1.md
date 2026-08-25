# Review

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: when chains contain an explicit terminal answer statement (e.g., “the answer is X”), corruption-based probes measure sensitivity to the *position* of that answer text rather than the *computational depth* of the reasoning. The authors show that removing or relocating the answer statement dramatically changes the measured positional importance, that conflicting answer lines can override correct reasoning, and they propose a three‑prerequisite protocol (question‑only control, format characterization, all‑position sweep) as a minimal standard for faithfulness evaluations. The problem is practically relevant because corruption studies are widely used to interpret CoT reasoning in safety‑critical and alignment contexts. The novelty is at the integration level: the confound itself is simple, but the paper provides a systematic experimental dissection and a concrete methodological fix that prior work has not formalized.

## 2) Technical Soundness

- **Theoretical claims**: The paper makes no formal theoretical claims; it is purely empirical. The predictions are clearly stated and testable.
- **Methodological gaps**: Minor. The statistical tests are appropriate (paired sign tests, bootstrap CIs, Fisher exact tests) and the inferential hierarchy is pre‑specified. The main experiments are well‑controlled.
- **Issue classification**:
  - (a) Fatal flaw: None.
  - (b) Significant concern: The primary evidence for the format‑determination effect is most convincing at 3B–7B scales; at 14B the effect persists but weakens, and at 32B it nearly vanishes. The paper acknowledges this and argues the protocol remains advisable, but some readers may question whether the confound is a first‑order concern for frontier models. This is a limitation, not a flaw.
  - (c) Typical limitation: The experiments are confined to explicit‑answer‑line formats (GSM8K, MATH, commonsense templated answers). Extending to more natural, free‑form CoT would strengthen the claim, but the current scope is adequate for the contribution.

The soundness is high; the experimental design isolates the confound cleanly.

## 3) Empirical Rigor

- **Sufficiency of experiments**: Yes. The four‑experiment arc (format ablation, 2×2 factorial, conflicting‑answer, answer‑placement controls) provides converging evidence. The cross‑model, cross‑scale, and cross‑task replications are thorough.
- **Baselines and fairness**: The question‑only control is essential and properly used. The conflicting‑answer condition is a strong causal test. The 2×2 factorial neatly separates reasoning quality from answer‑line content.
- **Trade‑offs quantified**: The paper quantifies the collapse in suffix sensitivity (19× at 3B), the answer‑text dominance in the factorial (Δacc ≈ 0.56–0.94 for answer line vs. ≤0.05 for reasoning), and the scale‑dependent attenuation of the override.
- **Overclaiming check**: The authors are careful to bound their claims (“our evidence is strongest for chains ending in an explicit terminal answer statement”, “the protocol remains advisable at every scale where explicit‑answer‑line formats are used”). No overclaiming.

The empirical section is the paper’s strongest asset.

## 4) Competitive Realism Check (Calibrated)

Compared to typical ICLR accepted papers, this work is above average in experimental depth and clarity. The confound is not earth‑shattering, but it is a genuine methodological insight that could affect the interpretation of many existing faithfulness studies. The paper would likely be cited by future work on CoT evaluation. The weaknesses (scale‑dependence, limited to explicit‑answer formats) are within the acceptance variance for a strong empirical paper. I would expect at least two reasonable reviewers to score this ≥5 (Accept/Poster), and many would score 6–7.

## 5) Weakest Link Analysis

The weakest link is the **declining effect size at larger scales**. At 32B, the direct override is near zero and the format‑determination effect vanishes. While the paper argues that the protocol is still needed for correctness, some readers may view the confound as a small‑model phenomenon that is less relevant to current frontier evaluations. This issue is significant but **addressable in revision** (e.g., by discussing whether the confound re‑emerges in other formats or with different prompting styles, or by clarifying that many safety‑critical evaluations still use models where the effect is strong). It is unlikely to flip the decision on its own, but it could downgrade the significance score.

## 6) Convergence Test

- **If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?** Yes. The paper already makes a clear, well‑supported contribution with sufficient evidence.
- **Minimal change to push over the threshold** (if needed): The current version already meets the acceptance bar. If anything, adding a short discussion of how the confound might interact with more advanced prompting techniques (e.g., scratchpad, step‑by‑step without explicit answer) would strengthen the generality.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: the format confound and the proposed protocol. The experiments are logically ordered. The appendix provides extensive supporting details without bloating the main text. The only potential “attack surface” is the prior‑work re‑analysis (Section 5.2), which replicates only one protocol on one model. While it is a useful demonstration, it does not add essential new evidence; the core claim already stands without it. This section could be shortened or moved to the appendix without harming the paper.

## 8) ICLR Formal Scores

- **Soundness (4/4)**: The experiments are well‑designed, the statistical analysis is appropriate, and the claims are well‑supported by the data.
- **Presentation (4/4)**: The paper is clearly written, well‑organized, and includes helpful schematics. The figures and tables are informative.
- **Contribution (4/4)**: The identified confound is novel, and the three‑prerequisite protocol provides a concrete, actionable standard for future work. The systematic experimental validation lifts the contribution beyond a simple observation.
- **Significance (4/4)**: The finding is likely to influence how CoT faithfulness is evaluated, especially in process‑reward models and safety audits. The community will notice and cite this work.
- **Overall (7/10)**: Strong accept. The paper is a well‑executed empirical study that fills a genuine gap in CoT evaluation methodology. It is not a landmark paper (score 8‑9), but it is clearly above the typical poster threshold.
- **Confidence (4/5)**: Confident in the evaluation; the experiments are thorough and the conclusions are well‑justified.

## 9) Final Recommendation

**ICLR: Strong Accept (7)**. The paper identifies a systematic and previously under‑appreciated confound in CoT corruption studies, provides rigorous causal evidence across multiple models and scales, and proposes a practical protocol to mitigate it. The scope is somewhat narrow (explicit‑answer‑line formats) and the effect attenuates at larger scales, but the contribution is important for the faithfulness evaluation community and will likely inspire follow‑up work. I recommend acceptance.