## ⚠ DESK-REJECT RISK (Compliance Check)

From the provided LaTeX material, no desk-reject violations are apparent:
- **Anonymity**: The title and author field are anonymized (`Anonymous authors\ Paper under double-blind review`). Citations are in third person, and no author-identifying information is visible. No non-anonymous code links or acknowledgments are present.
- **Page limit**: The main text appears to be within the 9‑page limit, followed by extensive appendices; I cannot verify the exact page count from the raw LaTeX, but the structure is consistent with a compliant paper.
- **AI use statement**: Present and does not count toward the page limit.
- **Style files**: The manuscript uses `iclr2027_conference` style, as required.

No desk‑reject issues are signaled.

---

### 1) Core Thesis & Significance

The paper identifies a systematic confound in chain‑of‑thought (CoT) corruption studies. When chains contain an explicit terminal answer statement (e.g., “The answer is 5”), positional corruption sensitivity mostly tracks the placement of that answer text rather than the computational depth of reasoning steps. The authors provide a series of causal experiments (format ablation, factorial design, conflicting‑answer manipulations, answer‑placement controls) to isolate this confound and propose a three‑prerequisite protocol (question‑only control, format characterization, all‑position sweep) to avoid it.

The problem is practically relevant: corruption studies are a primary tool for evaluating CoT faithfulness, and the confound affects widely used benchmarks like GSM8K and MATH. The contribution is a clear conceptual/empirical insight packaged with a concrete methodological deliverable. The core thesis is unambiguous.

### 2) Technical Soundness

The paper is empirical; there are no heavy theoretical claims. The experimental design is rigorous: within‑dataset format ablations, a 2×2 factorial, conflicting‑answer tests, and answer‑placement crosses are applied across multiple model families and scales. Statistical tests (paired sign tests, bootstrap CIs) are pre‑specified and appropriate; the inferential hierarchy is clearly defined. Extraction robustness (e.g., sign‑negation artifact) is thoroughly addressed.

Potential issues are minor and typical of accepted work:
- (c) The phenomenon is demonstrated primarily on explicit‑answer‑line formats; the paper carefully scopes its claims.
- (c) The confound attenuates at larger scales (14B–32B), but the paper acknowledges this and argues that the protocol remains advisable.
- (c) The experiments are limited to a few open‑weight models and tasks; broader generalization is left as future work.

Overall, the claims are well‑supported, and the methodology is sound.

### 3) Empirical Rigor

The empirical evidence is extensive and convincing. The format ablation collapses suffix sensitivity by ~19×, directly supporting the answer‑placement hypothesis. The factorial design cleanly separates reasoning correctness from answer‑line content, showing answer‑text dominance. The conflicting‑answer experiments yield near‑zero accuracy with wrong answers even with correct reasoning (across families at 7B). Answer‑placement controls (relocation to prefix) confirm positional specificity, and generation‑time probes bound early‑commitment. The experiments cover multiple scales, families, and tasks (math, commonsense), with robustness checks for extraction, fillers, and counterbalancing.

The design is the correct way to test the hypothesis, not a traditional SOTA comparison. Trade‑offs are quantified (accuracy drops, followed‑wrong rates). There is no overclaiming: the paper explicitly states that the strongest evidence is for explicit‑answer‑line formats and that the effect attenuates at scale.

### 4) Competitive Realism Check (Calibrated)

Compared to typical ICLR accepted papers, this work is above average. The experiments are well‑designed, the analyses are thorough, and the implications are clearly communicated. The paper does not claim a new method with dominant results; it identifies a methodological flaw and provides a fix—a contribution type that is often accepted at ICLR when the empirical support is strong. The weaknesses (limited scale, restricted format) are within the typical variance of accepted work. At least two reasonable reviewers would likely score this ≥5, and I expect a score in the Accept range (6–7).

### 5) Weakest Link Analysis

The most significant issue is the attenuation of the confound at larger scales. The paper directly addresses this with scale‑gradient experiments showing that the override weakens and format‑determination vanishes at 32B. This does not falsify the core claim—the confound exists and the protocol is still advisable—but it may limit the practical impact for frontier‑scale evaluations. The paper acknowledges this openly. The issue is addressable with future work but does not fundamentally undermine the contribution. The paper is decision‑stable.

### 6) Convergence Test (Minimal‑Change Threshold)

If the authors made no further changes, this paper has a >50% acceptance chance at ICLR. The evidence is strong, the message is clear, and the methodology is sound. The minimal change that would push it over the threshold is already satisfied; the paper is ready for publication. Additional large‑scale experiments would be a bonus but are not required.

### 7) Structural Sharpness & Scope Control

The paper is centered on the single dominant contribution of identifying and mitigating the format confound. The main text is well‑focused, and the appendices provide extensive supplementary validation. The additional experiments (commonsense, self‑generated chains, filler robustness) strengthen the core argument without introducing new attack surfaces. The paper does not overextend; the claims are appropriately scoped. I see no unnecessary content that would weaken the paper.

### 8) ICLR Formal Scores (Mandatory)

- **Soundness (4/4)**: The experimental design is rigorous, with multiple causal manipulations, appropriate statistics, and careful robustness checks. The claims are well‑supported by the evidence.
- **Presentation (4/4)**: The paper is clearly written, well‑organized, and uses figures and tables effectively. The protocol schematic and format ablation figure are particularly informative. The paper is self‑contained and sufficient for reproduction.
- **Contribution (4/4)**: The identification of a systematic confound and the proposal of a concrete mitigation protocol is novel and valuable. The paper provides a clear conceptual advance and a practical methodological tool for the community.
- **Significance (4/4)**: The finding is likely to influence how CoT faithfulness studies are conducted, especially on benchmarks with explicit answer lines. The paper has the potential to become a standard reference for position‑sensitive corruption analyses. The “holy shit” factor is moderate but solid.
- **Overall (7/10)**: The paper is a strong accept, clearly above the ICLR poster mean. The experimental rigor, clarity, and practical relevance make it a valuable contribution to the faithfulness and interpretability literature. The score of 7 reflects that it is a well‑executed and impactful paper, though not a landmark contribution that would reshape the field.
- **Confidence (4/5)**: I am confident in the assessment, having reviewed the experimental design and statistical evidence. Minor concerns about generalizability do not reduce confidence.

### 9) Final Recommendation (Venue‑Calibrated)

**ICLR: Accept (7)**. The paper identifies a previously overlooked confound in CoT corruption studies, provides compelling causal evidence across multiple models and tasks, and offers a practical protocol for mitigation. The contribution is significant for the faithfulness evaluation community, and the paper is well‑executed. While the effect attenuates at larger scales, the central message and methodological recommendations are clear and broadly applicable. This work meets the high bar for ICLR acceptance.