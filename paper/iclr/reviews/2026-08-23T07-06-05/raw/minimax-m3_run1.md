# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## 1) Core Thesis & Significance

The paper argues that corruption-style CoT faithfulness evaluations are confounded by chain format: when gold chains end with an explicit terminal answer statement (the dominant benchmark format), positional sensitivity tracks *where the answer text appears*, not where computation occurs. The authors propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) and demonstrate the confound via within-dataset format ablation, a 2×2 factorial crossing reasoning correctness with answer-line content, and conflicting-answer overrides across multiple model families and scales.

The problem is methodologically relevant and practically important for the CoT-faithfulness community; this is not a niche concern. Novelty is largely integration- and reframing-level (the underlying recency/instruction-following mechanism is known in adjacent literatures on sycophancy and prompt-format sensitivity, but its specific role in CoT *corruption* studies had not been systematically isolated). The contribution can be summarized unambiguously: positional conclusions in corruption studies are partially attributable to answer-text placement, and a small protocol change (controlling for that placement) qualitatively changes results.

## 2) Technical Soundness

**Methodological issues, ranked:**

**(a) Significant concern (decision-relevant, fixable): Protocol inconsistency between v1/v2.**
The paper silently alternates between GSM8K-v1 and GSM8K-v2 formats, with the strongest 7B conflicting-answer claims drawn on v2 ("strong-suffix") and the format-ablation claims drawn on v1. Cross-protocol comparison (e.g., "FW drops 1.00 → 0.060 → 0.010 across 7B/14B/32B") is only clean when restricted to v1 N=100 runs, but the abstract and headline numbers mix protocols. This warrants explicit protocol-uniform re-statement of the headline claim.

**(b) Significant concern: Overclaim in the abstract.**
The abstract states "CC accuracy drops to ≤ 0.02 across five architecture families (N=500, extraction-invariant)" at 7B. Inspection of Table \ref{tab:conflicting} shows: Qwen-2.5-7B CC=0.00 (v2, magnitude-corrected), Mistral-7B CC=0.02 (v2, N=500), Phi-3-mini CC=0.00 (3.8B, not 7B; v2, N=200), DeepSeek-R1-Distill-7B CC=0.02 (v1, N=100), and Qwen3-8B CC=0.27 (8B, not 7B; v1, N=100). The "≤0.02 across five families at 7B" claim is therefore wrong on both scale-counting (Phi-3-mini is 3.8B; Qwen3-8B is 8B) and on Qwen3-8B's actual value (0.27). This is a verifiable factual error in the abstract.

**(c) Significant concern: Magnitude correction for sign-negation.**
The 7B conflicting-answer result leans on magnitude-corrected extraction (FW=1.00 corrected vs. 0.30 strict). The justification is reasonable but underspecified: when the conflicting suffix specifies "$a^- = -520$" and the model emits $-520$, this is a faithful *behavioral* response to the conflicting answer. But the choice materially changes the FW interpretation and is asymmetric across conditions (e.g., does SC accuracy also get corrected when the model emits $-260$ for an answer of $260$ in standard chains?). The paper should report CC accuracy directly under both policies (it does: both 0.00) but should not present the magnitude-corrected FW as the primary effect-size metric without stronger justification.

**(d) Typical limitation: Mechanism remains ambiguous.**
The paper correctly acknowledges it cannot distinguish instruction-following, template completion, or recency-weighted readout. This is fine for a methodology paper, but the title ("The Last Word Often Wins") implies a specific mechanism (recency) that is not isolated by the experiments.

**(e) Typical limitation: N=100 / N=200 sample sizes.**
Most rows in the headline tables are N=100. The Qwen-2.5-7B N=1000 GSM8K-v1 result (suffix Δ=-0.595) is the strongest individual data point, but smaller-N replications are used to support scale claims. The paired-sign / bootstrap analysis is appropriate, but the 14B and 32B scale gradient (FW: 1.00 → 0.060 → 0.010) rests partly on N=100 cells where the binomial CI on FW is wide.

**No fatal flaws identified.** The experiments are reproducible, the design logic is sound, and the primary effect (within-dataset format ablation) is genuinely causal.

## 3) Empirical Rigor

**Strengths:**
- The within-dataset format ablation is the cleanest single experiment in the paper (matched examples, only the answer statement removed; 19× collapse in suffix sensitivity at 3B).
- The 2×2 factorial is well-designed and produces a striking result (correct reasoning reduces wrong-answer following by only ~27 pp at 8B; answer-text effect dwarfs reasoning effect).
- The conflicting-answer protocol is extraction-invariant in CC accuracy (the paper documents this explicitly).
- Cross-family replication across Qwen-2.5 / Phi-3 / Mistral / DeepSeek-R1 / Qwen3 is substantial.
- Self-generated chain experiment (FW=0.69 vs. 0.63 for pre-written) is a useful control that addresses the consumption objection.

**Weaknesses:**
- Baseline accuracy varies wildly across rows in Table \ref{tab:ablation} (0.273 at 7B neutral-stripped vs. 1.000 at 3B stripped vs. 0.606 at 7B v1), suggesting substantial slice/probing heterogeneity that is not fully controlled.
- The 19× headline relies on N=100 (v1) vs. N=300 (stripped). A same-N replication is reported only for Qwen3-8B (N=299 within-stable, suffix Δ=-0.027) and Qwen-7B (within-stable N=76, 9.3× attenuation). The headline is therefore not the strongest available evidence.
- Multi-filler robustness: filler accuracies range 0.61–0.75 (spread 0.14); the paper claims this shows "answer removal" rather than "specific filler" drives the effect, but the 0.14 spread is non-trivial and not explained.
- Several rows are explicitly labeled "directional under baseline-drop caveat" (Qwen-7B neutral-stripped full-sample inversion), which weakens the within-stable 9.3× attenuation claim.

**Overclaiming check:** The headline claim ("the effect is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B") is actually well-supported and is appropriately stated in the abstract. The numerical error in "≤0.02 across five families at 7B" is the clearest overclaim.

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers, this submission has:
- Above-average empirical breadth (10+ model configurations across 5 families, multiple benchmarks, multiple corruption protocols).
- Below-average writing tightness (the abstract is overlong; tables are footnote-heavy; the appendix is bulkier than the main text).
- Comparable methodological rigor (pre-registered hierarchical hypothesis tests, paired sign tests, bootstrap CIs, extraction robustness analysis).
- Comparable novelty (refines and extends known phenomena; the within-dataset ablation is the most original piece).

Two reasonable reviewers would likely score this in the 4–5 range; the borderline lies on whether the empirical breadth compensates for the protocol inconsistency and the abstract-level overclaim. This is *not* in the dominant-SOTA tier; it is a methodology/empirical paper.

## 5) Weakest Link Analysis

**The single decision-flipping issue is the protocol inconsistency between v1 and v2 GSM8K formats, combined with the abstract-level overclaim about "≤0.02 across five families at 7B."**

- The v1/v2 mixing causes the strongest CC-accuracy claim to silently bundle incompatible protocols (Qwen-7B v2 vs. Qwen3-8B v1).
- The overclaim about "≤0.02 across five architecture families at 7B" is verifiable as wrong on both scale (Phi-3-mini is 3.8B; Qwen3-8B is 8B) and on Qwen3-8B's actual value (0.27, not ≤0.02).

**Addressable in revision:** Yes. Restricting headline claims to within-protocol cells, correcting the abstract number, and clearly labeling which cells are v1 vs. v2 would resolve this. This is editorial + small re-analysis, not fundamental.

If unaddressed: borderline-reject vulnerable.

## 6) Convergence Test

**Q: If no further changes, does this have ≥50% acceptance chance at ICLR?**

**A: Borderline — likely 40–55%.** The empirical work is strong enough that two reasonable reviewers could land at 5–6, but the abstract overclaim + protocol mixing + footnote-heavy presentation will cost votes with detail-oriented reviewers. Rebuttal can address most issues.

**Minimal change to push over the threshold:**
1. Restrict the abstract's headline "≤0.02 across five families at 7B" to the cells where it is actually true (4 families at the 3B–8B scale range, not 5 at "7B").
2. Re-state the scale-gradient claim using protocol-uniform v1 N=100 cells only.
3. Trim the appendix by 20–30% to tighten presentation.

These are achievable in rebuttal.

## 7) Structural Sharpness & Scope Control

The paper is *overextended*. The single dominant contribution is the format-confound identification + three-prerequisite protocol. The following should be scope-reduced:

**Strengthens the core:**
- Within-dataset format ablation (§4)
- 2×2 factorial (§5)
- Conflicting-answer experiment (§6.3)
- Three-prerequisite protocol (§6)
- Scale gradient at 7B→14B→32B

**Neutral / useful supporting evidence:**
- Commonsense replication
- Self-generated chain experiment
- Counterbalanced answer-placement analysis
- Base model comparison

**Introduces new attack surface (should be cut or moved to appendix):**
- The Hard-v3 development narrative (Appendix §A.1) is interesting but irrelevant to the main claim.
- The commonsense format ablation re-opens the multi-position-vs.-single-position design question.
- Distillation analysis is correctly labeled "exploratory" but invites the question of whether R1-distilled models deserve their own paper.

**Specific recommendation:** Move the slice development narrative, distillation hypothesis, and base-model comparison into appendix (already done) but also *shorten the conflicting-answer table* (it has 9 rows; 6 would suffice for the headline).

## 8) ICLR Formal Scores

- **Soundness (1-4): 2.** Methodology is fundamentally sound, but the v1/v2 protocol mixing, the extraction-magnitude-correction asymmetry, and the abstract-level numerical overclaim are decision-relevant concerns.

- **Presentation (1-4): 2.** Densely written, footnote-heavy, and harder to navigate than necessary. The hierarchical hypothesis testing (H1/H2/H3) is a good practice but inconsistently applied. The abstract is overlong and contains a verifiable error.

- **Contribution (1-4): 3.** The within-dataset format ablation is genuinely original; the conflicting-answer extension across 5 families is substantial; the protocol proposal is methodologically valuable. The contribution is, however, more integrative than foundational — the underlying recency/instruction-following mechanism is well-known in adjacent literatures.

- **Significance (1-4): 3.** Important for the CoT-faithfulness and process-reward-model communities, especially the scale-dependent attenuation. Practitioners will likely cite and apply the three-prerequisite protocol. "Holy shit" factor is moderate (the 19× collapse and the 2×2 factorial result are memorable).

- **Overall (1-10): 5.** Borderline accept. Empirical breadth is real, the within-dataset ablation is a clean contribution, and the methodological deliverable is useful. The abstract-level error and protocol mixing prevent me from going higher; the genuine novelty of the format ablation and the cross-family replication prevent me from going lower.

- **Confidence (1-5): 4.** Confident in the empirical evaluation; somewhat less certain about the appropriate ICLR bar for this contribution type (methodology papers vs. pure empirical).

## 9) Final Recommendation

**Borderline Accept / Borderline Reject (5)**

The paper provides a clean within-dataset demonstration of a real format confound, an extensive cross-family and cross-scale replication of the conflicting-answer effect, and a usable methodological deliverable (three-prerequisite protocol). These are genuine contributions that the CoT-faithfulness community will benefit from. However, the v1/v2 protocol mixing and the abstract-level overclaim ("≤0.02 across five architecture families at 7B," where Qwen3-8B is 8B and shows CC=0.27) are verifiable concerns that should be addressed before camera-ready. Recommendation is **accept conditional on rebuttal addressing the abstract error and the protocol-uniformity of headline claims**. Without those fixes, this sits in the borderline-reject zone.

### ⚠ DESK-REJECT RISK
None identified. Anonymity appears intact (no self-revealing phrasing in main text or appendix); references are in third person; AI use statement present; ICLR 2027 style file used. Page limit appears within bounds (main text ≤9 pages including references, with appendix not counting).