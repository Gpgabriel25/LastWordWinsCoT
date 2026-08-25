# Independent Blind Review

## ⚠ DESK-REJECT RISK

- **Anonymity violation (HIGH-RISK)**: The "Reproducibility" section provides a direct GitHub URL: `https://github.com/Gpgabriel25/CoTRationalizattion`. This de-anonymizes the submission and is a clear ICLR 2027 desk-reject trigger.
- **Page limit**: Cannot be definitively verified without the rendered PDF, but the main text appears to comfortably fit within 9 pages. No flag.
- **AI use statement**: Present. No flag.
- **Style files**: Uses `iclr2027_conference` style. No flag.

---

## 1) Core Thesis & Significance

The paper claims that **corruption studies of chain-of-thought (CoT) faithfulness — long used to assign causal credit to reasoning steps — contain a systematic confound: when chains terminate with explicit answer statements (e.g., "the answer is X"), positional corruption effects track the *placement of the answer text* rather than the *computational depth* of the steps.** The authors demonstrate that removing this terminal statement collapses suffix sensitivity by ~19× at 3B and that conflicting-answer experiments push accuracy to near zero at 7B across multiple architecture families. They propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as the minimal standard.

- **Practical relevance**: High. Corruption studies underpin PRM training and faithfulness claims for CoT; if the dominant benchmark format is confounded, this affects a large body of work.
- **Novelty level**: Component-level. The general observation that models defer to explicit answer text has been made in adjacent contexts (Turpin et al. 2023 on unfaithfulness; Perez et al. on sycophancy; Lanham et al. themselves note later-step importance). What is genuinely new is the *isolation of answer-placement as the mechanism* via within-dataset format ablation, and the explicit protocol prescription.
- **Summarizability**: Yes — a reviewer can state the contribution unambiguously.

## 2) Technical Soundness

**Strengths**:
- The within-dataset format ablation (same examples, only the answer statement removed) is the right design for isolating the confound.
- Conflicting-answer experiments are extraction-invariant at the primary endpoint (CC accuracy = 0.00 under both strict and magnitude-corrected extraction), which is well-documented.
- The 2×2 factorial at 3B and 8B provides orthogonal evidence for answer-text dominance.
- Generation-time ECR < 5% appropriately bounds the interpretation (step-causal generation, readout confounded).

**Concerns**:

- **(b) Significant concern — Protocol inhomogeneity threatens the scale-gradient claim.** The paper repeatedly asserts a "scale gradient" (7B → 14B → 32B attenuation of override), but the supporting runs use *different* protocols (GSM8K-v1 vs. v2, $N$=100 vs. $N$=200, conflicting-answer construction details differ between v1 and v2). The paper acknowledges this in places (e.g., the 14B directional caveat: "with FW near zero, the sign test of H₀: FW=0 is expected to be non-significant"), but the headline scale-gradient narrative is built on cross-protocol comparisons. The conditioning logic (FW−QO plot) is a reasonable fix but is buried in an appendix.

- **(b) Significant concern — Selection of evidence within "pre-specified" experiments.** Multiple footnote symbols (^†, ^‡, ^♦, ^§, ^¶) and the constant invocation of "directional" vs. "confirmatory" language make it hard to distinguish a priori hypotheses from post-hoc reinterpretations. For instance, the "full $N$=300 inverts from $-0.643$ to $+0.117$ but is directional under baseline-drop caveat" is a genuine result being reclassified as non-confirmatory without a clear pre-specified rule. The "baseline-drop caveat" is invoked only when results don't fit the hypothesis.

- **(b) Significant concern — Magnitude correction is consequential and not fully neutral.** The sign-negation artifact is a real concern, but the decision to use magnitude-corrected extraction as the primary metric inflates FW at 7B from 0.30 to 1.00. This is a large methodological choice that affects headline numbers but is presented as a sensitivity check. The 7B override "FW=1.00" depends entirely on this choice.

- **(c) Typical limitation — Mechanism not fully separated.** The paper honestly admits in §"Open Interpretive Questions" that it cannot distinguish instruction-following, template completion, or recency-weighted readout. This is fine, but the "rationalization" framing in the GitHub URL hints at a specific mechanistic claim (post-hoc rationalization of implicit computation) that the paper cannot fully support.

- **(c) Typical limitation — Confounding of "consumption-time override" with chain provenance.** The self-generated chain experiment (300 examples) addresses this, but the Fisher exact $p$=0.240 against pre-written chains means the two rates are *statistically indistinguishable*, which is presented as ruling out the consumption objection. Indistinguishability does not rule out; it merely shows no detectable difference at this $N$. This is an appropriate limitation but is framed slightly too strongly.

- **(a) Potentially fatal — Internal inconsistency in the headline "19× collapse" claim.** The 3B format ablation result ($\Delta$ suffix $-0.760 \to -0.040$) is robust and pre-specified, but the paper also reports that the "full $N$=300" Qwen-7B ablation on neutral-stripped format shows suffix *improving* accuracy by $+0.117$. This is presented as "directional corroboration" rather than a competing finding, but a $19\times$ attenuation in one direction and a $+11.7\%$ inversion in the other deserve a unified treatment rather than selective framing.

## 3) Empirical Rigor

- **Sample sizes**: The strongest experiments ($N$=300–1000 for the within-format ablation and conflicting-answer at 7B) are adequate. The exploratory cross-scale comparisons often use $N$=100–200, with appropriately caveated language. The commonsense replication at $N$=150 with five domains is fine for a directional replication.
- **Baselines**: The "baseline" is always the model's own standard-chain accuracy, not an external reference. This is appropriate for the within-model comparison but means absolute accuracy claims should be interpreted carefully.
- **Statistical tests**: Exact paired sign tests for primary endpoints, bootstrap 95% CIs (2000 resamples) for accuracy differences, Bonferroni awareness noted. Reasonable.
- **Trade-offs quantified**: The paper quantifies the format-ablation effect size (19×), the answer-relocation effect ($\Delta$FW = 0.57 between suffix and prefix), and the scale attenuation. Cost/speed not relevant here.
- **Overclaiming check**: The phrase "qualitatively different positional conclusions" in the prior-work re-analysis is supported by the within-format ablation. The "scale-dependent gradient" claim is the most over-extended assertion given the protocol inhomogeneity noted above.
- **Missing baselines**: No comparison to PRM-trained step-attribution methods, no comparison to attention-based faithfulness probes. These would strengthen the "this matters in practice" claim but are not strictly required.
- **Pre-registration discipline**: The paper claims "pre-specified" experiments but provides no registry. The pre-specification is reconstructed from the writing, and the frequent reclassification of results as "directional" vs. "confirmatory" post-hoc weakens this claim.

## 4) Competitive Realism Check

This paper has the structure of a credible methodological contribution:
- A clearly identified confound with a clean within-dataset ablation as the core evidence.
- Multiple corroborating experiments (factorial, conflicting-answer, answer-relocation, generation-time probe).
- A concrete protocol recommendation.
- Honest acknowledgment of mechanism-level open questions.

At ICLR 2026, papers at the borderline accept/poster tier routinely:
- Identify methodological issues in widely-used evaluation protocols.
- Provide within-dataset ablations as primary evidence.
- Report $N$=100–500 experiments with appropriate uncertainty quantification.
- Offer prescriptive protocols without mechanistic ground truth.

The contribution is comparable in scope to other "evaluation pitfall" papers that have been accepted at ICLR (e.g., work identifying specific prompt-format sensitivities). It does not reach the level of field-shaping contribution but is a legitimate methodological contribution.

A reasonable reviewer would likely score this 5–6; two reasonable reviewers would likely both score $\geq 5$.

## 5) Weakest Link Analysis

**The single issue most likely to flip accept/reject: protocol inhomogeneity in the scale-gradient narrative.**

The headline story is "the confound is strong at 3B–7B, attenuates at 14B, near-zero at 32B." But:
- 7B evidence is robust ($N$=200, GSM8K-v2, magnitude-corrected).
- 14B within-Qwen result is non-significant ($p$=0.384); the paper itself notes this is "expected given near-zero FW."
- 14B within-Qwen3 result is significant ($p<10^{-10}$, $N$=200).
- Phi-4 14B result is significant ($p<10^{-8}$, $N$=100).
- 32B result is on Qwen-2.5-32B at $N$=100 with very high QO (0.30), and the conditioning analysis is buried in the appendix.

The paper does *enough* work to make this defensible, but a skeptical reviewer could reasonably argue that the cross-architecture, cross-protocol scale-gradient is asserted more strongly than the underlying within-protocol evidence supports.

This is **addressable in revision**: a single protocol-uniform run at $N$=200–300 for each of {3B, 7B, 14B, 32B} on matched examples would tighten the scale-gradient narrative substantially. This is achievable in 1–2 GPU-days with these models.

## 6) Convergence Test

- **If authors made no further changes**: ~50% acceptance chance. The contribution is real and well-supported at the 3B–7B range; the protocol recommendation is concrete and useful. The main risks are (i) the anonymity violation, which is a hard desk-reject trigger, and (ii) the protocol-inhomogeneity in the scale-gradient section, which a skeptical reviewer might use to question the breadth of the claim.
- **Minimal change to push over the threshold**:
  1. **Mandatory**: Remove the GitHub URL or move it to a properly anonymized supplementary repository link.
  2. **High-value**: Tighten the scale-gradient section to use a single matched protocol across all four scales, with a single primary hypothesis test.
  3. **Helpful**: Move the conditioning analysis (FW−QO) into the main text as the primary diagnostic rather than burying it.

## 7) Structural Sharpness & Scope Control

The paper is reasonably focused on one dominant contribution. The structure is:
- Core: format-ablation and conflicting-answer evidence + protocol prescription.

**Content classification**:
- **(a) Strengthens core**: §4.1–4.4 (the four core experiments), §6 (the protocol prescription), the within-dataset format ablation.
- **(b) Neutral**: the cross-model replication tables, the commonsense replication (useful but tangential).
- **(c) Introduces new attack surface**: 
  - The scale-gradient discussion is over-extended and tries to do too much across protocols.
  - The "prior-work re-analysis" (§6) claims to replicate Lanham et al.'s protocol, but uses Qwen-2.5-3B and the authors' own GSM8K dataset — this is *not* a replication of Lanham et al. and the paper acknowledges this in a footnote, but the framing invites reviewers to question the validity of the comparison.
  - The self-generated chain experiment (§sec:generation) adds attack surface — the Fisher $p$=0.240 is presented as "ruling out the consumption objection" when it merely fails to detect a difference.

**Recommended scope reductions**:
- Cut or compress the scale-gradient narrative to focus on the robust 3B–7B finding.
- Move the base-model and distillation comparisons to a single appendix paragraph.
- The "prior-work re-analysis" should be reframed as "an illustrative example of how the confound would affect a standard corruption protocol" rather than a "replication of Lanham et al."

## 8) ICLR Formal Scores

- **Soundness (3)**: The core within-dataset format ablation is technically sound and the conflicting-answer results are extraction-invariant at the primary endpoint. The protocol-inhomogeneity in the scale-gradient narrative and the frequent reclassification of results as "directional" vs. "confirmatory" prevent a 4. The 19× collapse claim is well-supported.

- **Presentation (3)**: The paper is clearly written and well-organized. The use of pre-specified inferential hierarchy and explicit statistical reporting is good. The dense footnote symbols and frequent reclassification of results hurt readability. The main figures are informative.

- **Contribution (3)**: The identification of the answer-placement confound and the within-dataset ablation that isolates it are genuine methodological contributions. The protocol prescription is concrete and actionable. The phenomenon itself has been partially noted in adjacent work (Turpin et al., sycophancy literature), so this is a refinement/isolation rather than a discovery — but a useful one.

- **Significance (2–3)**: The paper is likely to be cited by anyone running CoT faithfulness evaluations going forward, and the three-prerequisite protocol could become a community standard if the authors push it through workshops/PRM training pipelines. The mechanistic interpretation is genuinely unclear (the paper admits this). I lean toward 2 here — the result is *important if true* and the confound is *demonstrated*, but the breadth of the scale claim and the inability to fully separate mechanisms limit the immediate downstream impact.

- **Overall (5)**: Borderline accept. Real methodological contribution with a clean core experiment, but the anonymity violation is a hard desk-reject trigger, and the over-extended scale-gradient narrative introduces unnecessary attack surface. After fixing the anonymity issue and tightening the scale discussion, this would be a clear 5–6.

- **Confidence (4)**: Confident in the assessment. The GitHub URL anonymity issue is clear-cut. The soundness concerns are well-supported by the paper's own text.

## 9) Final Recommendation

**Borderline Reject (4), conditional on desk-reject risk.**

Two issues dominate: (1) the GitHub URL in the reproducibility section is an anonymity violation that would likely trigger a desk reject under ICLR 2027 policy; (2) the scale-gradient narrative is built on cross-protocol comparisons in ways that an attentive reviewer can exploit. The core contribution — the within-dataset format ablation showing that suffix sensitivity tracks answer placement rather than computation, plus the extraction-invariant conflicting-answer collapse at 7B — is genuine and well-supported. If the authors anonymize the submission, tighten the scale-gradient to a single protocol-uniform comparison, and clarify which results are confirmatory vs. directional, this paper has a reasonable path to a poster acceptance. As submitted, the methodological contribution is real but the presentation introduces avoidable decision-flips.