# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## ⚠ DESK-REJECT RISK

**Anonymity violation**: The Reproducibility section contains a GitHub URL (`https://github.com/Gpgabriel25/CoTRationalizattion`) with what appears to be a personal username ("Gpgabriel25"), which could identify the author. Under ICLR 2027's strict double-blind policy, this is a violation. The authors should replace this with an anonymous repository (e.g., an anonymous GitHub or OpenReview-hosted link) or remove it until camera-ready.

No other desk-reject issues detected: the paper uses the `iclr2027_conference` style file, includes an AI Use Statement, and the main text appears within the 9-page limit (references and appendices excluded).

---

## 1) Core Thesis & Significance

The paper identifies a systematic confound in Chain-of-Thought corruption studies: for chains ending with explicit terminal answer statements (the dominant benchmark format), positional corruption sensitivity tracks *where the answer text appears* rather than *where computation occurs*. The authors provide four pre-specified experiments of increasing causal strength—format ablation, a 2×2 reasoning×answer-line factorial, conflicting-answer override, and answer-relocation controls—alongside a practical three-prerequisite protocol for future corruption-based faithfulness evaluations.

The problem is practically relevant: corruption studies (Lanham et al., 2023; Turpin et al., 2023; Pfau et al., 2024) are the *primary empirical tool* for CoT faithfulness evaluation, and process reward models depend on them. The novelty is at the integration level—connecting a known behavioral tendency (following explicit text) to a specific methodological confound in a widely-used evaluation paradigm, then providing a concrete corrective protocol. A reviewer can summarize the contribution unambiguously: "answer-line placement confounds positional corruption studies; here is the evidence and a fix."

---

## 2) Technical Soundness

**Theoretical claims**: The paper makes no strong theoretical claims; it is an empirical methods paper. The core prediction—that positional sensitivity should track answer placement—is simple, falsifiable, and cleanly tested.

**Methodological assessment**:
- The within-subject format ablation (same examples, same model, only answer statement removed) is an excellent causal design that eliminates question-difficulty confounds.
- The 2×2 factorial cleanly separates reasoning quality from answer-line content.
- The conflicting-answer test is extraction-invariant by design (sign-negation setting), which the authors carefully verify in Appendix B.
- The answer-relocation control (prefix-context header vs. suffix) isolates position from content.
- Pre-specified inferential hierarchy (H1→H2→H3) with exact paired tests and bootstrap CIs is appropriate.

**Genuine concerns**:
- **(b) Significant concern**: The mechanism is not fully separated. The paper acknowledges this (§8.2) but cannot distinguish instruction-following, template completion, and recency-weighted readout. The base-model comparison (Appendix F.6) partially addresses this by showing the effect exists pre-RLHF, but the mechanistic question remains open. This is fixable with future mechanistic interpretability work but is a real gap for the current paper.
- **(c) Typical limitation**: Sample sizes for some conditions (N=100) are moderate, though effect sizes are large enough that paired tests reject at p<10⁻¹² for primary comparisons. The authors address this explicitly in Appendix D.
- **(c) Typical limitation**: Heavy reliance on Qwen family models, though Phi-3-mini, Phi-4, Mistral-7B, and DeepSeek-R1-7B replications provide cross-family evidence.

No fatal flaws identified.

---

## 3) Empirical Rigor

The empirical evidence is extensive and well-controlled:

- **Cross-model breadth**: 9 model variants across 5 architecture families (Qwen 2.5, Qwen3, Phi, Mistral, DeepSeek).
- **Cross-scale gradient**: 3B → 7B → 8B → 14B → 32B, showing monotonic attenuation of the override effect.
- **Cross-task generalization**: GSM8K, MATH, and commonsense reasoning (5 domains, text-based answers).
- **Extraction robustness**: Side-by-side strict vs. magnitude-corrected extraction (Appendix B), with CC-accuracy conclusions invariant to policy.
- **Self-generated chain control**: Rules out chain-provenance confound (SG-CC FW statistically indistinguishable from pre-written CC FW, p=0.240).
- **Counterbalanced placement**: Neutral-filler control confirms suffix override is content-driven, not position/recency-driven.
- **Filler robustness**: Three neutral filler variants confirm accuracy reduction is from answer removal, not specific replacement text.

**Overclaiming check**: The paper is generally careful. Claims are qualified by scale ("strongest at 3B–7B, attenuates at 14B, approaches zero at 32B"). The abstract's "five architecture families" claim at 7B is accurate (Qwen, Phi-3, Mistral, DeepSeek-R1, Qwen3). The protocol recommendation is appropriately scoped to "explicit-answer-line settings."

One minor concern: the 7B conflicting-answer experiments use magnitude-corrected extraction for FW rates, which the authors justify well but which introduces a judgment call. The extraction-invariance of CC accuracy (0.00 under both policies) is the right primary endpoint.

---

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers:
- The experimental rigor (pre-specified hypotheses, within-subject designs, cross-model replications, extraction robustness) exceeds the median accepted paper.
- The contribution is methodological rather than proposing a new model or technique, which is a valid and valued contribution type at ICLR.
- The finding is memorable and actionable: anyone doing CoT faithfulness work will need to cite and engage with this paper.
- The weaknesses (incomplete mechanism identification, some N=100 conditions) are within the variance of accepted work.

Would at least two reasonable reviewers score this ≥5? Yes—the experimental substance is strong, the practical contribution is clear, and the finding directly affects a high-profile research area. The paper is comfortably above the poster mean.

---

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is the **anonymity violation** (GitHub link). Scientifically, the weakest link is the **incomplete mechanistic separation**—the paper establishes the confound behaviorally but cannot fully distinguish template-completion from recency-weighted readout from instruction-following. However, this is:
- Acknowledged explicitly
- Partially addressed by the base-model comparison and relocation controls
- Not necessary for the core methodological claim (the confound exists regardless of mechanism)
- **Unlikely to change the outcome**: the paper's value is in identifying and controlling for the confound, not in fully explaining its internal mechanism.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

Yes, conditional on fixing the anonymity violation. The experimental evidence is strong enough and the contribution clear enough that the paper would likely be accepted at poster level. The mechanism gap is acknowledged and does not undermine the core claim.

**Minimal change to push over threshold**: Fix the GitHub URL for anonymity. Beyond that, the paper is ready. A minor presentation improvement—tightening the dense §6 (Extended Replications) appendix into a cleaner narrative—would help readability but is not necessary for acceptance.

---

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: identifying and experimentally isolating the answer-placement confound. The three-prerequisite protocol is a natural and valuable corollary.

**Content assessment**:
- **(a) Strengthens core argument**: Format ablation (§5), 2×2 factorial (§6), conflicting-answer experiments (§7.3), answer-relocation controls (§7.4), self-generated chain experiment (Appendix E), commonsense replication (Appendix E.4). All provide converging evidence.
- **(b) Neutral**: Generation-time probes (§7.5) are interesting but secondary; the ECR<5% finding bounds interpretation without being load-bearing.
- **(c) Introduces new attack surface**: The slice development narrative (Appendix A) reveals iterative pilot refinement that could invite questions about researcher degrees of freedom, though the authors state the main slice was frozen before evaluation. The distillation analysis (Appendix E.5) is explicitly labeled exploratory and adds limited value.

**Scope recommendation**: The paper is already well-scoped. The appendix material on slice development could be trimmed or moved to supplementary to reduce attack surface, but this is minor.

---

## 8) ICLR Formal Scores

- **Soundness (4)**: Excellent. Pre-specified hypotheses, within-subject designs, extraction robustness analysis, cross-model/cross-scale replications. Statistical methodology is appropriate and carefully applied. The extraction-invariant CC-accuracy endpoint is a strong design choice.

- **Presentation (3)**: Good. The paper is well-organized with a clear logical progression from problem identification through increasingly strong experiments to a practical protocol. However, the density of macro-defined numbers makes verification difficult for readers, some tables are hard to parse (especially Table 2 with its complex multi-panel layout), and the appendix is very long. The prose is clear but occasionally repetitive across sections.

- **Contribution (4)**: Excellent. Identifies a previously undocumented confound in the primary empirical tool for CoT faithfulness evaluation, provides extensive experimental evidence across models/scales/tasks, and delivers a concrete corrective protocol. The contribution is both novel and practically valuable.

- **Significance (4)**: Excellent. This paper will directly affect how CoT corruption studies are designed and interpreted. Process reward model evaluations, faithfulness benchmarks, and positional attribution studies will all need to engage with these findings. The three-prerequisite protocol is immediately actionable. High citation potential.

- **Overall (7)**: Strong accept. This paper is well above the ICLR poster mean (5.35). It identifies a genuine methodological confound with extensive, well-controlled evidence and delivers a practical corrective protocol. The experimental rigor exceeds the median accepted paper. The core finding is memorable and will shape future work in CoT faithfulness evaluation.

- **Confidence (4)**: Confident. The experimental design is transparent, the statistical methods are appropriate, and the claims are well-calibrated to the evidence. I have moderate uncertainty about the mechanistic interpretation but this does not affect the core methodological contribution.

---

## 9) Final Recommendation

**Accept (6-7)**. This paper identifies a genuine and previously undocumented confound in the primary empirical tool for evaluating Chain-of-Thought faithfulness. The experimental evidence is unusually thorough—within-subject format ablations, 2×2 factorials, extraction-invariant conflicting-answer tests across 9 model variants and 5 architecture families, self-generated chain controls, and commonsense replications. The practical three-prerequisite protocol is immediately actionable and will likely become a standard reference. The main weaknesses (incomplete mechanism identification, some moderate sample sizes) are within the variance of accepted ICLR work and do not undermine the core contribution. The anonymity violation (GitHub link) must be fixed but is not a scientific issue.