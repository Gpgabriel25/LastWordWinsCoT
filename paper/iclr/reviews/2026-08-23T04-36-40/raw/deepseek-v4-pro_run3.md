# ICLR 2027 Blind Review

⚠ **DESK-REJECT RISK (Anonymity)**  
The paper includes a non-anonymous GitHub link (`https://github.com/Gpgabriel25/CoTRationalizattion`) in the Reproducibility section. The username `Gpgabriel25` likely reveals author identity, violating ICLR’s strict anonymity policy. The authors must replace this with an anonymous repository link (e.g., via OpenReview hosting) or remove it entirely. This is a mandatory desk-reject criterion; if the submission is not fixed, it will be rejected before review.

*(Other compliance checks: Page limit appears to be within 9 pages for main text; AI use statement is present; style files are correct; no other obvious violations.)*

---

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: for chains ending with explicit terminal answer statements (e.g., “The answer is *X*”), positional sensitivity measured by corruption probes tracks *where the answer text appears* rather than where computation occurs. The authors provide a suite of experiments (format ablation, factorial, conflicting-answer, placement controls) to demonstrate this, and propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) to mitigate the confound. The problem is practically relevant, as corruption studies are widely used to evaluate faithfulness and process reward models. The contribution is primarily conceptual and methodological—identifying an overlooked confound and offering a concrete correction—rather than a new architecture or algorithm. The core claim is unambiguous and well-motivated.

## 2) Technical Soundness

The experimental design is thoughtful and multi-pronged. The format ablation (within-dataset removal of answer statement) is a clean, direct test of the confound. The 2×2 factorial crossing reasoning correctness with answer-line content provides orthogonal evidence. The conflicting-answer experiments are the strongest causal test, showing that models follow the explicit wrong answer with high probability when it appears at the chain’s end. The answer-relocation control (prefix vs. suffix) convincingly isolates answer-text position as the key variable. Statistical methods (paired sign tests, bootstrap CIs, pre-specified hypotheses) are appropriate and largely pre-registered. The paper also addresses extraction robustness (sign-negation artifact) and shows that the key finding (CC accuracy collapse) is invariant to extraction choice.

**(a) Fatal flaws:** None. The core claims are well-supported.  
**(b) Significant concerns:** The paper’s primary claims are bounded to *explicit terminal answer statement* formats. While this is made clear, some readers may overgeneralize; the authors should be even more explicit that the confound is not universal for all CoT formats.  
**(c) Typical limitations:** Sample sizes for some sub-experiments are modest (e.g., N=100 for some scale comparisons), but effect sizes are large and consistent, and key results are replicated across models. The behavioral nature of the evidence does not provide mechanistic insight, but this is acknowledged. The paper does not explore sensitivity to prompt wording or temperature, but these are standard limitations.

## 3) Empirical Rigor

The experiments are sufficient to support the core claim. The format ablation demonstrates a 19× collapse in suffix sensitivity when the answer statement is removed. The conflicting-answer experiments show near-zero CC accuracy at 7B across multiple families, with attenuation at larger scales. The 2×2 factorial shows answer-text dominance over reasoning quality. Multiple tasks (GSM8K, MATH, commonsense) and model families (Qwen, Phi, Mistral, DeepSeek) are tested. Baselines are appropriate (question-only, standard chain). Trade-offs are not directly quantified (the paper is not about a new method), but the cost of the proposed protocol (extra evaluations) is minimal. The paper does not overclaim; it carefully states the scope of the confound and the attenuation at larger scales. The re-analysis of a published protocol (Lanham et al.) is a valuable demonstration of the practical impact, though it is a replication rather than using the original code/data (which is acceptable).

Minor issues: The paper could benefit from a more explicit discussion of when the confound is *not* present (e.g., chains without explicit terminal answers). The scale-dependent attenuation is presented with some minor inconsistencies (e.g., Qwen-14B shows a non-significant within-family FW drop, but the Phi-4 cross-family replication provides the significant evidence). The authors handle this transparently, but the narrative could be tightened.

## 4) Competitive Realism Check

Compared to typical ICLR accepted papers in the faithfulness/interpretability area, this paper is above average. The experimental design is rigorous, the confound is clearly demonstrated, and the methodological contribution is actionable. The paper does not propose a new high-performance model, but it makes a clean, important methodological point with strong empirical evidence. The weaknesses (small sample sizes in some cells, limited to one format type) are within the typical acceptance variance. I would expect at least two reasonable reviewers to score this ≥5 (Accept/Poster). The paper’s main strength is its clarity and the convincing nature of the central experiments. It is not a “landmark” paper, but a solid, well-executed contribution that will influence how faithfulness evaluations are conducted.

## 5) Weakest Link Analysis

The weakest link is the **limited scope to explicit-answer-line formats**. The paper’s central claim is that the confound exists *when the answer is explicitly stated at the end*. While the authors argue this is the dominant format in popular benchmarks (GSM8K, MATH), the paper would be stronger if it discussed how the three-prerequisite protocol applies to other CoT styles (e.g., implicit answer, scratchpad, or distillation traces). The confound may not generalize to all faithfulness studies, and some readers may dismiss the contribution as “only for a narrow format.” However, the paper’s own framing is appropriately cautious, and this limitation is addressable through additional discussion or future work. It is unlikely to flip the decision, as the evidence for the confound *within that format* is robust and the prevalence of such formats makes the finding significant.

**Decision-stable.**

## 6) Convergence Test

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**  
Yes. The paper is well-written, the experiments are thorough, and the contribution is both novel and practically meaningful. The main weakness (scope) is already acknowledged, and the paper offers a clear protocol. I would expect a competent set of reviewers to recognize its value and recommend acceptance.

If a minimal change were needed to push a borderline paper over the threshold, it would be to include a **short discussion of how the protocol applies to other common CoT formats** (e.g., chains without explicit answer statements) and to explicitly state that the confound is *not* universal. This would preempt a common criticism and broaden the paper’s impact. However, the current version already notes this limitation, so it is not essential.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: the identification and mitigation of the format confound. The structure is clear: four core experiments, a proposed protocol, and implications. The appendix provides extensive replications and controls, which strengthen the core argument without distracting. There is no obvious over-extension; the paper avoids claiming too much about mechanistic causes. The re-analysis of prior work is well-placed and adds weight. I see no content that introduces unnecessary attack surface; the paper is appropriately scoped.

## 8) ICLR Formal Scores

- **Soundness (4)**: The experimental design is rigorous, with multiple lines of evidence, pre-specified hypotheses, and careful handling of statistical artifacts. The core claims are well-supported by the presented data.
- **Presentation (4)**: The paper is exceptionally clear, well-organized, and uses figures and tables effectively. The protocol schematic is helpful. The appendix is detailed. The writing is concise and precise.
- **Contribution (3)**: Identifying a systematic confound in a widely used evaluation methodology is a novel and valuable contribution. The three-prerequisite protocol is a pragmatic, actionable outcome. The contribution is not a new algorithm or model, but a methodological insight with immediate practical relevance.
- **Significance (3)**: The finding will likely influence how faithfulness evaluations are conducted, especially in the process-supervision community. The paper provides a concrete checklist that can be adopted. The impact is moderate but real; researchers will build on this by applying the protocol to other benchmarks and models. The “holy shit” factor is low, but the work is solid and memorable.
- **Overall (6)**: A clear accept. The paper is well above the poster mean, with a clean, well-executed contribution. It is not a landmark oral, but it is a strong poster paper that addresses a genuine gap in methodology. The evidence is convincing, and the implications are broad enough to merit acceptance at ICLR.
- **Confidence (4)**: I am confident in the assessment. The paper is within my area of expertise, and the experiments are clearly presented.

## 9) Final Recommendation

**ICLR: Accept (6)** – This paper identifies a critical confound in CoT faithfulness evaluations and backs it with a thorough, multi-experiment causal analysis. The findings are robust and the proposed protocol is practical. While the scope is limited to explicit-answer-line formats, this is the dominant setting for many benchmarks, and the paper’s contribution is both novel and impactful. The scientific quality is high, and the paper deserves to be shared with the community. The desk-reject risk due to the non-anonymous GitHub link must be addressed immediately, but the scientific merit is strong.