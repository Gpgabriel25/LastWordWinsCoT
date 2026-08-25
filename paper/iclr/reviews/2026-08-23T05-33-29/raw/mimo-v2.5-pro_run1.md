## Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

### 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought corruption studies: for chains ending in explicit answer statements (the dominant format in GSM8K, MATH, etc.), positional sensitivity tracks *where the answer text appears* rather than where computation occurs. This is experimentally demonstrated via format ablation (19× suffix-sensitivity collapse at 3B), a 2×2 factorial design (answer-text dominance over reasoning at 3B and 8B), conflicting-answer experiments (near-zero CC accuracy at 7B across five architecture families), and answer-relocation controls. The paper proposes a three-prerequisite protocol as a minimal standard for future faithfulness evaluations.

The problem is practically relevant: corruption studies are the primary tool for CoT faithfulness evaluation and directly inform process reward model design. The contribution is methodological—it reframes prior positional findings as potentially artifactual and provides concrete corrective controls. This is a well-scoped negative/methodological result.

---

### 2) Technical Soundness

**Strengths:**
- The core causal claim is well-supported by a converging battery of experiments designed to isolate the confound: format ablation, 2×2 factorial, conflicting-answer override, answer-relocation, counterbalanced placement, and generation-time probes.
- Statistical methodology is transparent: pre-specified inferential hierarchy (H1/H2/H3), exact paired sign tests, bootstrap CIs, and honest treatment of directional vs. confirmatory results.
- The extraction-robustness analysis (Appendix E) transparently addresses a sign-negation artifact in 7B models and shows conclusions are invariant.
- Scale attenuation is honestly reported: the confound is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B, with appropriate conditioning on QO predictions.

**Concerns (typical limitations):**
- The 32B result (CC accuracy 0.94, FW ≈ 0.01) rather strongly qualifies the headline claim. The abstract states "the protocol remains advisable at every scale where explicit-answer-line formats are used," which is reasonable but the practical import shrinks at scale. This is a limitation rather than a flaw—the authors are transparent about it.
- The 14B within-family comparison (Qwen-2.5-14B, p=0.384) is non-significant, with the load-bearing 14B evidence coming from the cross-family Phi-4 result. This is handled appropriately but the reliance on a single cross-family point makes the precise attenuation trajectory less certain than the family-wide picture suggests.

No fatal flaws identified. Methodology is sound.

---

### 3) Empirical Rigor

**Sufficiency:** The experiments are carefully designed and cumulatively convincing. The 2×2 factorial is particularly clean—Condition C (wrong reasoning + correct answer) achieving 0.95 accuracy at 3B and 0.92 at 8B while Condition B (correct reasoning + wrong answer) achieves only 0.40/0.35 accuracy is striking evidence of answer-text dominance.

**Baselines:** Appropriate and well-controlled. The question-only condition, base-model comparison (showing instruction tuning mitigates rather than creates the effect), and content-free filler controls all strengthen the analysis.

**Trade-offs quantified:** Yes—the scale gradient (3B→7B→14B→32B) quantifies how the effect attenuates, and the format ablation quantifies the magnitude of the confound (19× collapse).

**Overclaiming:** Minimal. One minor point: the abstract says "five architecture families at 7B (N=500, extraction-invariant)," but looking at Table 1, the families at 7B are Qwen-7B (N=200), Mistral-7B (N=500), and DeepSeek-R1-7B (N=100)—three families at 7B, not five. The "five families" likely refers to the full scale range. The table caption says "N=500" for Qwen-3B which is the largest single-model sample. This is slightly imprecise but does not misrepresent the core finding.

**Sample sizes:** N=100–500 per condition is adequate given the large effect sizes observed, and the paper is transparent about what each N covers. The N=76 condition for the 7B within-stable format ablation is acknowledged as having a caveat.

---

### 4) Competitive Realism Check

This paper falls squarely in the "solid poster" range at ICLR. It is:
- A well-executed methodological investigation with a clear finding
- Actionable—it provides a concrete protocol that could change how the community evaluates CoT faithfulness
- Replicates across model families and scales with honest reporting of where effects weaken

Compared to typical accepted ICLR papers, this has:
- **Above-average experimental design** for an empirical/behavioral analysis paper—multiple converging experiments rather than a single study
- **Clear practical contribution**—the three-prerequisite protocol
- **Moderate novelty**—the individual techniques (corruption, conflicting answers) are known, but the specific isolation of format confound is new and the factorial/relocation designs are well-conceived

It is *not* a paper that introduces a new model, achieves new SOTA, or demonstrates a mechanistic understanding (the behavioral evidence doesn't identify internal mechanism). These are the typical attributes of 7+ scores at ICLR.

Would at least two reasonable reviewers score this ≥5? Yes. The experimental quality and practical significance meet the accept bar. The main risk is any reviewer who views methodological/negative results as inherently less important.

---

### 5) Weakest Link Analysis

The single issue most likely to flip the decision:

**The effect attenuates dramatically at scale.** At 32B, encountered with a O3?(?): (1) encountered with a O4(?)? (2) encountered with a O5(?): (3) encountered with a O6(?): (4) encountered with a O7(?): (5) encountered with a O8(?): (6) encountered with a O9(?): a considerable part