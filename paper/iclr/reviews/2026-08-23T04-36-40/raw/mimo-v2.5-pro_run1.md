# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## ⚠ DESK-REJECT RISK

**Anonymity violation**: The Reproducibility section contains a GitHub link (`https://github.com/Gpgabriel25/CoTRationalizattion`) with a username that could identify the authors. Under ICLR 2027's strict double-blind policy, this is a desk-reject risk. The link should be anonymized (e.g., via an anonymous repository or removed and provided during rebuttal).

Other items: Page limit appears compliant (main text ≤9 pages; appendices clearly demarcated). AI use statement is present. Official ICLR 2027 style file (`iclr2027_conference`) is used.

---

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought corruption studies: for chains ending with explicit terminal answer statements (the dominant benchmark format), positional sensitivity in corruption experiments tracks *where the answer text appears* rather than *where computation occurs*. The authors demonstrate this through four pre-specified experiments of increasing causal strength—format ablation, a 2×2 reasoning×answer-line factorial, conflicting-answer override, and answer-relocation controls—and propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a minimal standard for faithfulness evaluation.

The problem is practically relevant: corruption studies underpin process reward models, faithfulness evaluations, and step-level credit assignment. The novelty is integration-level—combining a known observation (positional sensitivity) with a previously undocumented mechanism (answer-text placement) into a coherent causal story with a concrete methodological deliverable. A reviewer can summarize the contribution unambiguously: "format confound in CoT corruption; answer text, not computation, drives suffix sensitivity; three-prerequisite protocol proposed."

## 2) Technical Soundness

The experimental design is generally sound and well-structured:

- **Pre-specified inferential hierarchy** (H1: CC accuracy collapse; H2: follow-wrong rate; H3: position deltas) with clear endpoint ordering is good practice and reduces garden-of-eden concerns.
- **Within-dataset format ablation** is a clean causal design: same examples, same model, same reasoning—only the answer statement is removed. The 19× collapse (Δ = −0.760 → −0.040) is striking and well-powered at N=300.
- **2×2 factorial** provides orthogonal evidence: Condition C (wrong reasoning + correct answer) achieving near-ceiling accuracy is a strong result.
- **Answer-relocation controls** (prefix-context header vs. suffix) establish that the decisive variable is answer content at the readout position, not position per se.

**Concerns:**

**(b) Sign-negation artifact and magnitude correction.** At 7B, the model produces "−x" instead of "x" on a substantial fraction of trials. Under strict extraction, Qwen-7B SC accuracy is 0.655 and FW is 0.30; under magnitude-corrected extraction, SC accuracy is 0.990 and FW is 1.00. The authors argue CC accuracy = 0.00 under both policies, which is correct and is the primary endpoint. However, the FW rate—which is the primary effect-size endpoint (H2)—changes by 3.3× depending on extraction policy. The paper is transparent about this and provides Table comparing both policies, but the magnitude correction deserves more scrutiny: it assumes all sign-inverted outputs are "following the wrong answer," which conflates a generation artifact with the behavioral phenomenon of interest. The paper would benefit from reporting both metrics side-by-side in the main text rather than relegating strict-extraction results to the appendix.

**(c) Moderate sample sizes.** Many core conditions use N=100 (GSM8K-v1 format ablation at 7B, 14B, 32B; Qwen3-8B neutral-stripped). Effect sizes are large enough that statistical significance is achieved, but confidence intervals are wide (±0.10 at N=100), limiting precision for cross-condition comparisons. The N=500 conflicting-answer experiments and N=300 format ablations are better powered.

**(c) Scale-attenuation evidence at 14B and 32B.** The 14B within-family result (Qwen-14B, FW=0.060, p=0.384) is non-significant, and the load-bearing 14B evidence comes from a cross-family replication (Phi-4, N=100). The 32B result (FW=0.010, N=100) is based on a single model. The scale gradient is directionally clear but the 14B and 32B points rest on thin evidence.

## 3) Empirical Rigor

Experiments are generally sufficient to support the core claim. Key strengths:

- **Multiple converging experiments**: format ablation, factorial, conflicting-answer, relocation, self-generated chains, commonsense replication, counterbalanced placement, filler robustness. This is unusually thorough for a methodology paper.
- **Extraction robustness analysis** (Appendix) shows CC accuracy is invariant to extraction policy—a genuine strength of the conflicting-answer design.
- **Self-generated chain experiment** (FW=0.69, indistinguishable from pre-written FW=0.63, p=0.240) rules out the consumption-artifact objection.
- **Counterbalanced placement** with neutral-filler control (0/100 FW for content-free suffix vs. 32/100 for conflicting suffix) cleanly separates content from position.
- **Commonsense replication** (FW=0.76 on text-based answers) extends beyond arithmetic digit-matching.

**Overclaiming check**: The abstract states "CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)." This is slightly misleading: the N=500 applies to Qwen-3B; other families have N=100–500. The "extraction-invariant" qualifier is accurate for CC accuracy but not for FW rates. The claim "the effect is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B" is directionally supported but the 14B attenuation rests primarily on a single cross-family model (Phi-4, N=100).

**Baselines**: Question-only controls are consistently reported, which is essential for the argument. The paper correctly identifies that high QO accuracy at 32B (0.300) could confound the FW interpretation and provides a QO-conditioned analysis (FW=0.014 on QO=0 subset).

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers:

- The experimental rigor (pre-specified hypotheses, multiple converging experiments, extraction robustness, filler controls) exceeds the median poster accept.
- The contribution is primarily negative/methodological—identifying a confound and proposing a protocol—rather than introducing a new method or achieving SOTA. This is a legitimate and valued contribution type at ICLR, but typically scores in the 5–6 range rather than 7+.
- The finding that a published-style protocol produces qualitatively different conclusions under format control (suffix-dominant → no-dominant-position) is a memorable result that reviewers would find compelling.
- The weaknesses (sign-negation artifact, moderate sample sizes at scale points, Qwen-heavy evaluation) are within the variance of accepted work and do not fundamentally undermine the core claim.

Would at least two reasonable reviewers score this ≥5? Yes—the experimental design is rigorous, the finding is practically relevant, and the protocol proposal is a concrete deliverable. The anonymity issue is the primary risk to acceptance.

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is the **anonymity violation** (GitHub link with identifiable username). This is a procedural issue, not a scientific one, but ICLR enforces it strictly.

Scientifically, the weakest link is the **sign-negation artifact at 7B**: the FW rate (primary effect-size endpoint) changes by 3.3× depending on extraction policy. The authors handle this transparently, but a skeptical reviewer could argue that the magnitude correction is post-hoc and inflates the effect. This is **addressable in revision** by providing a more principled justification for the correction and reporting both metrics prominently in the main text.

## 6) Convergence Test

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

No—primarily due to the anonymity violation (GitHub link). If the link is anonymized, the acceptance probability rises to approximately 55–60%. The scientific contribution is solid enough for acceptance, but the procedural violation is a hard blocker.

**Minimal change to push over threshold**: Anonymize the GitHub repository link. Beyond that, reporting strict-extraction FW rates alongside magnitude-corrected rates in the main text (Table for conflicting-answer results) would strengthen the paper against extraction-artifact objections.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: identifying and experimentally isolating the answer-placement confound. The structure is tight:

- **Strengthens core argument**: Format ablation (§5), factorial (§6), conflicting-answer (§7.1), relocation controls (§7.2), and the protocol proposal (§6) form a coherent causal chain.
- **Neutral**: Generation-time probes (§7.3) provide useful bounding information but are not load-bearing. The commonsense replication (Appendix) extends scope appropriately.
- **Introduces new attack surface**: The distillation analysis (Appendix) is explicitly labeled "exploratory" and "preliminary," which is appropriate. The base model comparison is a single-pair comparison that could invite criticism but is clearly scoped.

The paper is not overextended. The main text stays focused on the four core experiments and the protocol proposal. Supporting evidence is appropriately placed in appendices.

## 8) ICLR Formal Scores

**Soundness (3/4)**: The experimental methodology is rigorous with pre-specified hypotheses, appropriate statistical tests, and multiple converging experiments. The sign-negation artifact is handled transparently but the magnitude correction deserves more scrutiny. Moderate sample sizes at 14B/32B scale points are a limitation but not a flaw.

**Presentation (3/4)**: Well-organized with clear section structure. Tables and figures are informative. The dense macro-based results reporting is unusual but functional. Some claims in the abstract slightly overstate the evidence (N attribution across families). The paper is dense but readable.

**Contribution (3/4)**: Novel identification of a previously undocumented format confound in CoT corruption studies. The three-prerequisite protocol is a concrete, actionable deliverable. The contribution is primarily negative/methodological, which is legitimate but typically scores in the 3 range rather than 4.

**Significance (3/4)**: Practically relevant to the CoT faithfulness community—corruption studies underpin process reward models and faithfulness evaluations. The demonstration that published conclusions reverse under format control is memorable. However, the scope is narrow (explicit-answer-line formats) and the effect attenuates at larger scales, limiting impact for frontier-model evaluation.

**Overall (6/10)**: Clear accept, comfortably above the poster mean (5.35). The experimental design is unusually thorough for a methodology paper, the finding is practically relevant, and the protocol proposal is a concrete deliverable. The concerns (sign-negation artifact, moderate scale-point samples, anonymity) are addressable and do not undermine the core claim.

**Confidence (4/5)**: Confident. The experimental design is clear, results are well-tabulated, and the statistical methodology is appropriate. I have not independently verified the macro values against raw data, but the internal consistency is high.

## 9) Final Recommendation

**Accept (6–7 range).** This paper identifies a systematic confound in a widely-used evaluation methodology with unusually rigorous experimental evidence. The four-experiment causal chain (format ablation → factorial → conflicting-answer → relocation) is well-designed, and the three-prerequisite protocol is a concrete methodological deliverable. The finding that published-style protocols produce qualitatively different positional conclusions under format control is a result the CoT faithfulness community should see. The primary risk to acceptance is the anonymity violation (GitHub link), which must be fixed. Scientifically, the sign-negation artifact and moderate scale-point sample sizes are within the variance of accepted work and are handled transparently.