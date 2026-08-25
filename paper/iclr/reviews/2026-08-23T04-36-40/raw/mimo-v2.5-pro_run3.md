# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## ⚠ DESK-REJECT RISK

The **Reproducibility** section contains a GitHub URL (`https://github.com/Gpgabriel25/CoTRationalizattion`) that includes what appears to be a personal username (`Gpgabriel25`), which is author-identifying information. Under ICLR 2027's strict anonymity enforcement, this constitutes a desk-reject risk. The authors should replace this with an anonymous repository link (e.g., an anonymous GitHub or OpenReview-hosted artifact) or remove it and provide the link during rebuttal/camera-ready.

---

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought corruption studies: for chains ending with explicit terminal answer statements (the dominant benchmark format), positional sensitivity in corruption experiments tracks **where the answer text appears** rather than where computation occurs. The authors demonstrate this through a format ablation (removing the answer statement collapses suffix sensitivity ~19× at 3B), a 2×2 factorial showing answer-text dominance over reasoning quality, and conflicting-answer experiments showing near-zero accuracy at 7B when wrong answers are appended. They propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a minimal standard.

This is a **methodological contribution** of high practical relevance. Corruption studies underpin CoT faithfulness evaluation, process reward model training, and step-level credit assignment. If the dominant positional sensitivity finding in this literature is substantially an artifact of answer-line placement, this materially affects how the community should interpret and design such studies. The novelty is integration-level: the individual observations (models attend to nearby text, suffix positions matter) are not new, but the systematic isolation of answer-placement as the mechanism, the converging experimental evidence, and the actionable protocol are genuinely novel contributions.

A reviewer could summarize this unambiguously: "Corruption studies confound answer-text placement with computational importance; format controls are necessary."

---

## 2) Technical Soundness

**Strengths:**
- The experimental design is rigorous: pre-specified hypotheses (H1/H2/H3), paired exact tests, bootstrap CIs, and a clear inferential hierarchy.
- The converging evidence structure is well-chosen: format ablation (direct manipulation), factorial (orthogonal evidence), conflicting-answer (cleanest causal test), and placement controls (position vs. content disambiguation).
- The extraction robustness analysis (strict vs. magnitude-corrected) is thorough and honest—the CC-accuracy-to-zero result is invariant to extraction policy.
- The scale-dependent attenuation (strong at 3B–7B, attenuated at 14B, near-zero at 32B) is a nuanced and well-documented finding.

**Concerns:**
- **(c) Typical limitation**: The paper cannot fully separate instruction-following, template-completion, and recency-weighted readout as mechanisms. The authors acknowledge this, which is appropriate.
- **(b) Significant concern**: Some key comparisons use different datasets or protocols across scales (e.g., GSM8K-v1 vs. GSM8K-v2, different N). The authors attempt to address this with "protocol-uniform" runs, but the primary tables still mix protocols. The 14B within-family comparison is non-significant (p=0.384), with the load-bearing evidence coming from the cross-family Phi-4 result—this is acknowledged but worth noting.
- **(c) Typical limitation**: The corruption methodology (100% of eligible steps within a region) maximizes signal at small N but may not reflect naturalistic corruption patterns. This is standard for the literature.

No fatal flaws identified. The core claims are well-supported by the evidence.

---

## 3) Empirical Rigor

The experiments are **substantial and well-designed**:

- **Format ablation**: Within-subject design (same examples, same model, only answer statement removed) is the gold standard for causal claims. The 19× collapse at 3B is striking. The 7B within-stable result (9.3× attenuation, N=76, p=7.8×10⁻³) is confirmatory.
- **2×2 factorial**: Clean orthogonal evidence. The A≈C≫B>D ordering at both 3B and 8B is compelling. The answer-line effect (~0.56–0.94 Δacc) dwarfs the reasoning effect (~0.01–0.05 Δacc).
- **Conflicting-answer**: The primary causal test. CC accuracy ≤0.02 across five 7B families (N=500) is strong. The extraction-invariance argument is well-made.
- **Placement controls**: The relocation experiment (suffix→prefix header) cleanly separates position from content. The neutral-filler control (0/100 follow-wrong vs. 32/100 with conflicting content) is particularly convincing.
- **Self-generated chains**: FW rate indistinguishable from pre-written chains rules out the "consumption objection."
- **Commonsense replication**: Extends beyond arithmetic to text-based answers, strengthening generalizability.

**Baselines are appropriate**: question-only, standard-chain, and conflicting-chain conditions form a natural comparison set. The QO control is essential and consistently reported.

**Trade-offs are quantified**: The paper carefully reports both accuracy and follow-wrong rates, with confidence intervals and p-values for all primary comparisons.

**Overclaiming check**: The abstract's claim that "the effect is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B" is well-supported. The claim that "generation is step-causal (ECR < 5%)" is supported by the generation-time probes. No clear overclaiming detected.

---

## 4) Competitive Realism Check

This paper is **above the ICLR poster mean** and competitive for a strong poster or oral:

- **Methodological clarity**: The three-prerequisite protocol is a concrete, actionable deliverable that the community can immediately adopt. This is the kind of contribution that changes how people do experiments.
- **Converging evidence**: Four pre-specified experiments of increasing causal strength, plus extensive replications across model families and scales. This level of experimental thoroughness exceeds what is typical for accepted ICLR papers.
- **Community relevance**: CoT faithfulness is a hot topic; process reward models and faithfulness evaluations are actively used. Identifying a systematic confound in the primary evaluation methodology is significant.
- **Honest scope limitation**: The paper is careful to qualify claims by scale and format type, which is a strength.

The weaknesses (moderate sample sizes for some conditions, mixing of protocols across scales, inability to identify internal mechanisms) are **within the variance of accepted ICLR work**. The paper does not need dominant SOTA—it identifies and characterizes a confound, which is a different kind of contribution.

Would at least two reasonable reviewers score this ≥5? **Yes.** The experimental evidence is strong, the methodological contribution is clear, and the paper is well-positioned for the CoT faithfulness community.

---

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is the **desk-reject risk from the GitHub link**. This is not a scientific weakness but a procedural one that could prevent the paper from being reviewed at all.

Scientifically, the weakest link is the **mixing of protocols across scales** (GSM8K-v1 vs. v2, different N values, different extraction policies). While the authors attempt to address this with "protocol-uniform" runs, the primary evidence tables still contain heterogeneous protocols, and some key scale comparisons (e.g., 14B within-family) are non-significant. However, this is **addressable in revision** by clearly separating primary protocol-uniform results from supporting replications, and it is unlikely to change the outcome given the strength of the converging evidence.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

**Yes, conditionally.** The scientific contribution is strong enough for acceptance. However, the GitHub link is a desk-reject risk that must be fixed. If the anonymity issue is resolved (e.g., by anonymizing the repository), the paper has a clear path to acceptance.

**Minimal change to push over threshold**: Anonymize the GitHub link. No scientific changes are required, though tightening the protocol-uniform presentation would strengthen the paper.

---

## 7) Structural Sharpness & Scope Control

The paper is **centered on one dominant contribution**: identifying and characterizing the answer-placement confound in CoT corruption studies.

**Content that strengthens the core argument:**
- Format ablation (§5/§6): Direct causal evidence. Essential.
- 2×2 factorial (§6): Orthogonal evidence. Essential.
- Conflicting-answer experiments (§7.1): Cleanest causal test. Essential.
- Placement controls (§7.2): Position vs. content disambiguation. Essential.
- Three-prerequisite protocol (§5): Actionable deliverable. Essential.
- Prior work re-analysis (§9): Demonstrates real-world impact. Essential.

**Content that is neutral:**
- Generation-time probes (§7.3): Bounds interpretation but is not load-bearing.
- Commonsense replication (Appendix): Strengthens generalizability but could be shortened.

**Content that introduces new attack surface:**
- The distillation analysis is explicitly labeled "exploratory" and "preliminary," which is appropriate, but it adds complexity without strengthening the core argument.
- The base model comparison is interesting but tangential.

**Recommendation**: The paper is dense but not overextended. The core experiments are tightly integrated and mutually reinforcing. The appendix content is appropriately relegated. Minor scope reduction (moving distillation and base model analysis to a shorter mention) would improve readability but is not necessary for acceptance.

---

## 8) ICLR Formal Scores

**Soundness (1-4): 4.** The experimental design is rigorous, with pre-specified hypotheses, appropriate statistical tests, extraction robustness analysis, and converging evidence across multiple paradigms. The authors are transparent about limitations (behavioral evidence, mechanism ambiguity, protocol mixing). No technical errors identified.

**Presentation (1-4): 3.** The paper is well-organized with a clear narrative arc (identify confound → demonstrate mechanism → propose protocol → show impact on prior work). The teaser figure is effective. However, the paper is dense with many experiments, the macro-heavy notation can be hard to follow, and some tables require careful parsing. The appendix is extensive but appropriately structured.

**Contribution (1-4): 4.** Identifying a previously undocumented confound in a widely-used evaluation methodology, providing converging experimental evidence, and proposing a concrete protocol is a significant contribution. The format ablation and factorial design are particularly well-chosen experimental paradigms.

**Significance (1-4): 4.** Corruption studies are foundational to CoT faithfulness evaluation, process reward models, and step-level credit assignment. If positional sensitivity findings are substantially artifacts of format, this materially affects a growing body of work. The three-prerequisite protocol is immediately actionable. The scale-dependent attenuation finding adds important nuance.

**Overall (1-10): 7.** This is a strong paper that identifies a genuine and previously undocumented confound in a widely-used methodology, provides thorough experimental evidence across multiple model families and scales, and proposes a concrete protocol. The contribution is above the poster mean (5.35) and competitive for oral tier. The paper is not a 8+ because the effect is strongest at smaller scales (3B–7B), the mechanism is not fully identified, and the paper is dense—but these are typical limitations, not fatal flaws.

**Confidence (1-5): 4.** I am confident in this assessment. The experimental design is sound, the evidence is converging, and the contribution is clear. I may have missed nuances in the statistical analysis due to the density of the paper, but the core claims are well-supported.

---

## 9) Final Recommendation

**Accept (7).** This paper makes a clear and important methodological contribution: it identifies a systematic confound in CoT corruption studies—the primary tool for evaluating chain-of-thought faithfulness—and provides converging experimental evidence across multiple model families, scales, and tasks. The three-prerequisite protocol is a concrete, actionable deliverable that the community should adopt. The experimental evidence is thorough, the statistical analysis is rigorous, and the authors are honest about limitations. The paper is above the ICLR poster mean and competitive for a strong poster or oral presentation.

**Justification**: The paper's core contribution—identifying that positional sensitivity in corruption studies tracks answer-text placement rather than computational depth—is a finding that will materially affect how the community designs and interprets faithfulness evaluations. The converging evidence (format ablation, factorial, conflicting-answer, placement controls) is unusually thorough for a methodological contribution. The scale-dependent attenuation (strong at 3B–7B, attenuated at 14B, near-zero at 32B) adds nuance and prevents overclaiming. The primary weakness (desk-reject risk from the GitHub link) is procedural and easily fixable; the scientific contribution is strong enough for acceptance.