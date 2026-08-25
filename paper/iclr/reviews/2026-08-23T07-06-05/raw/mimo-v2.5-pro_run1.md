# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## 1) Core Thesis & Significance

The paper argues that corruption-based evaluations of chain-of-thought faithfulness contain a systematic confound: for chains ending with explicit terminal answer statements (e.g., "The answer is X"), positional sensitivity in corruption studies tracks where the answer text appears rather than where computation occurs. The authors support this with four experiments of increasing causal strength: a format ablation (removing the answer statement collapses suffix sensitivity ~19×), a 2×2 factorial (answer-line content dominates reasoning quality), conflicting-answer tests (CC accuracy drops to ≤0.02 at 7B across five families), and answer-relocation controls. They propose a three-prerequisite protocol for future corruption studies.

The problem is practically relevant: corruption studies are the primary empirical tool for CoT faithfulness evaluation, and process reward models depend on them. The novelty is at the mechanism level — identifying a specific, controllable confound and demonstrating it with converging evidence. A reviewer could summarize the contribution unambiguously.

## 2) Technical Soundness

**Theoretical claims:** The paper is primarily empirical and does not make strong theoretical claims. The core prediction — that positional sensitivity tracks answer placement in explicit-answer-line formats — is well-defined and falsifiable.

**Methodological assessment:**

- **(c) Typical limitation:** The paper acknowledges that behavioral evidence alone cannot fully separate mechanisms (instruction-following, template completion, recency-weighted readout). This is honest and common in accepted work.
- **(c) Typical limitation:** The primary experiments use greedy decoding only; temperature sensitivity is left for future work.
- **(c) Typical limitation:** Prompt wording is fixed throughout; sensitivity to phrasing variants is acknowledged.
- **(b) Significant concern:** The sign-negation artifact at 7B is handled via magnitude correction, which is reasonable but introduces a non-trivial extraction decision. The authors are transparent about this and show invariance, but the artifact itself is somewhat concerning — it suggests the models are doing something more complex than simple answer copying at 7B.
- **(c) Typical limitation:** Some cells in Table 1 use N=100 while others use N=300 or N=1000. The authors are transparent about this, and the primary claims rest on adequately powered comparisons.

The inferential hierarchy (H1→H2→H3) is pre-specified and well-structured. Statistical methods (exact paired sign tests, bootstrap CIs) are appropriate. The extraction robustness analysis (Appendix) is thorough.

## 3) Empirical Rigor

**Sufficiency of evidence:** The four core experiments provide converging evidence from different angles, which is a strength. The format ablation is the cleanest causal test (within-subject, single manipulation). The 2×2 factorial provides orthogonal evidence. The conflicting-answer test is the most dramatic. The relocation controls pin down position vs. content.

**Baselines:** Question-only controls are consistently reported, which is important for interpretability. The paper explicitly flags when QO accuracy is high enough to compromise interpretability (e.g., Qwen-32B).

**Trade-offs quantified:** The paper clearly quantifies the magnitude of the confound (19× collapse, 9.3× within-stable attenuation) and the scale-dependent gradient (FW ≈ 1.00 at 7B → 0.300 at 14B → 0.010 at 32B).

**Overclaiming check:** The abstract claims "five architecture families" at 7B with CC accuracy ≤ 0.02. Checking the table: Qwen-2.5-7B (0.00), Mistral-7B (0.02), DeepSeek-R1-7B (0.02), Qwen3-8B (0.27), Phi-3-mini (0.00). The Qwen3-8B result (0.27) does not meet the ≤0.02 threshold stated in the abstract. This is a factual overclaim — Qwen3-8B is 8B, not 7B, and its CC accuracy is 0.270, not ≤0.02. The abstract's "five architecture families" at "7B" with "≤0.02" appears to conflate the 7B results with the 8B result. This should be corrected, though it does not undermine the core finding since the 8B result still shows strong override (FW=0.730).

**Scale gradient:** The within-family Qwen gradient (3B→7B→14B→32B) is well-documented with matched protocols. The cross-family Phi-4 14B replication strengthens the 14B attenuation claim. The Qwen3-14B result (FW=0.480) is interesting but uses a different protocol (GSM8K-v2 vs. v1), which the authors acknowledge.

**Commonsense replication:** Extending beyond arithmetic to text-based commonsense answers (FW=0.76) is valuable and rules out digit-specific artifacts.

**Self-generated chain experiment:** The SG-CC FW rate (0.69) matching the pre-written CC rate (0.63) is an important control ruling out chain-provenance artifacts.

## 4) Competitive Realism Check (Calibrated)

This paper identifies a methodological confound in a widely-used evaluation paradigm and provides converging experimental evidence with a concrete protocol fix. This type of contribution — methodological critique with empirical demonstration — has precedent at ICLR (e.g., papers identifying benchmark artifacts, shortcut features, or evaluation confounds).

**Strengths relative to typical accepted work:**
- Clean experimental design with pre-specified hypotheses
- Converging evidence from multiple experimental angles
- Practical protocol recommendation
- Cross-model, cross-scale replication
- Honest acknowledgment of limitations

**Weaknesses relative to typical accepted work:**
- The core finding is somewhat narrow: it applies specifically to explicit-answer-line formats, which the authors acknowledge
- The mechanistic explanation remains behavioral — no probing of internal representations
- Some sample sizes are moderate (N=100 for several conditions)
- The paper is dense with many experiments, some of which are exploratory (distillation, base model) and add complexity without strengthening the core argument

**Would at least two reasonable reviewers score this ≥5?** Yes. The core finding is clear, well-supported, and practically relevant to the CoT faithfulness community. The methodological recommendation is concrete and actionable. The experiments are well-designed with appropriate controls.

**Is this worse than average accepted work?** No. The experimental rigor exceeds many accepted papers. The contribution is focused and well-supported.

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is **the scope/narrowness of the finding**. The paper demonstrates that explicit-answer-line formats create a confound, but the dominant CoT usage in practice involves models generating their own chains (not consuming pre-written ones). The paper addresses this partially with the self-generated chain experiment, but that experiment still operates in a consumption setting (the model consumes its own chain with a modified suffix). A reviewer could argue that the finding, while valid, applies to a specific experimental paradigm (corruption studies on pre-written chains) rather than to CoT reasoning in general.

However, this is **addressable in revision** — the authors could strengthen the framing to emphasize that the finding is specifically about corruption-based evaluation methodology, not about CoT reasoning per se. The current framing already does this, but could be sharpened.

This issue is **unlikely to change the outcome** for most reviewers, as the paper is already scoped to corruption studies.

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

Yes, I believe so. The paper presents a clear, well-supported methodological finding with converging evidence, practical recommendations, and cross-model replication. The experimental design is rigorous, the statistical methods are appropriate, and the limitations are honestly acknowledged. The core claim is narrow but well-justified.

**What minimal change would push it over the threshold?**

The factual overclaim in the abstract regarding "five architecture families" at "7B" with "≤0.02" should be corrected to accurately reflect that Qwen3-8B shows CC accuracy of 0.270. This is a minor fix but important for accuracy.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: identifying and experimentally isolating the answer-placement confound in corruption studies.

**Content that strengthens the core argument:**
- Format ablation (§5/§6.1): Direct causal test
- 2×2 factorial (§6): Orthogonal evidence
- Conflicting-answer override (§6.3): Dramatic demonstration
- Answer-relocation controls (§6.4.1): Pins down position vs. content
- Commonsense replication (Appendix): Generalization beyond arithmetic
- Self-generated chain experiment (Appendix): Rules out provenance artifact
- Protocol re-analysis (§9.2): Demonstrates practical impact

**Content that is neutral:**
- Generation-time probes (§6.4.2): Bounds interpretation but is not central
- Extraction robustness (Appendix): Necessary but adds complexity

**Content that introduces new attack surface:**
- Distillation analysis (Appendix): Exploratory, single-pair comparison, acknowledged as preliminary. Adds complexity without strengthening core claims.
- Base model comparison (Appendix): Interesting but tangential to the main argument.
- The slice development narrative (Appendix A): Reveals extensive iteration on experimental design, which could invite scrutiny about researcher degrees of freedom, though the authors are transparent about this.

**Overextension assessment:** The paper is somewhat dense but not overextended. The core experiments are well-structured. The appendix material is appropriately relegated. The distillation and base model analyses could be cut or shortened to reduce attack surface without weakening the paper.

## 8) ICLR Formal Scores

**Soundness (3-4):** The experimental design is rigorous with pre-specified hypotheses, appropriate statistical methods, and converging evidence. The sign-negation artifact is handled transparently. Minor concerns about sample sizes in some cells and the Qwen3-8B overclaim in the abstract. I lean toward **3** — good, with minor issues.

**Presentation (3):** The paper is generally well-organized with clear experimental structure. The dense macro system in the LaTeX source suggests extensive experimentation, and the paper manages to present this coherently. Some tables are complex with many footnotes. The abstract is dense but accurate (modulo the overclaim noted). The protocol schematic figure is helpful. **3** — good.

**Contribution (3):** The identification of a specific, controllable confound in a widely-used evaluation paradigm, supported by converging evidence and a concrete protocol fix, constitutes a meaningful contribution. The novelty is at the mechanism level — not a new method but a critical methodological insight. **3** — good.

**Significance (3):** The finding is relevant to anyone using corruption-based CoT faithfulness evaluation, which includes process reward model development and faithfulness research. The three-prerequisite protocol is actionable. The scale-dependent gradient is informative. However, the finding is somewhat narrow (explicit-answer-line formats) and the community using corruption studies, while important, is a subset of the broader ML community. **3** — good.

**Overall (6):** This is a solid paper that meets the ICLR bar. The experimental design is rigorous, the finding is clear and well-supported, and the practical recommendation is concrete. It is comfortably above the poster mean but not exceptional enough for oral tier. The core contribution — identifying a specific confound with converging evidence — is the kind of methodological work that improves the field. **6** — clear accept.

**Confidence (4):** I am confident in this assessment. The experimental design is transparent, the statistical methods are appropriate, and the claims are well-calibrated to the evidence. The main uncertainty is about how the broader ICLR community would weight a methodological critique paper vs. a methods paper.

## 9) Final Recommendation

**Accept (6)**

This paper presents a clear, well-supported methodological finding: corruption-based CoT faithfulness evaluations contain a systematic confound when chains use explicit answer-line formats. The experimental evidence is converging (format ablation, 2×2 factorial, conflicting-answer tests, relocation controls), cross-model and cross-scale, and the authors provide a concrete three-prerequisite protocol for future work. The core experiments are well-designed with appropriate controls and statistical methods. While the finding is scoped to explicit-answer-line formats and the mechanistic explanation remains behavioral, these are typical limitations for this type of contribution. The paper would strengthen the ICLR program by alerting the community to a previously undocumented confound in a widely-used evaluation paradigm.