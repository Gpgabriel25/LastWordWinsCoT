## Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

### 1) Core Thesis & Significance

The paper argues that corruption studies (the primary tool for evaluating CoT faithfulness) contain a systematic confound: when chains end with explicit answer statements, measured positional sensitivity tracks where the answer text appears rather than where computation occurs. The authors demonstrate this through a within-dataset format ablation (removing "the answer is X" collapses suffix sensitivity ~19×), a 2×2 factorial crossing reasoning correctness with answer-line content, conflicting-answer experiments across multiple model families and scales, and answer-placement relocation controls. They propose a three-prerequisite protocol for future corruption studies.

This is a clear, crisply articulated contribution. The problem is practically relevant: CoT faithfulness evaluation is an active and consequential research area, and corruption studies inform process reward models, faithfulness benchmarks, and mechanistic interpretability. The novelty is both identification of the confound and the systematic experimental dissection of it. Any reviewer who works on reasoning faithfulness or process supervision would be able to summarize this contribution unambiguously.

---

### 2) Technical Soundness

The experimental design is methodologically rigorous and unusually well-structured for this type of behavioral analysis:

**Strengths:**
- Pre-specified inferential hierarchy (H1/H2/H3) with clear endpoint definitions.
- The format ablation is a clean within-subject design: same questions, same models, same reasoning chains, only the answer statement manipulated.
- The 2×2 factorial provides orthogonal evidence not dependent on the positional corruption protocol.
- Conflicting-answer experiments are extraction-invariant (CC accuracy = 0.00 under both strict and magnitude-corrected extraction at 7B), which is a genuine methodological strength.
- The answer-relocation experiment (Expt 4) properly controls for position vs. content.
- The neutral-filler control in the counterbalanced placement analysis (Section C.4 appendix) cleanly distinguishes answer-content from end-of-chain recency.

**Concerns:**
- **(b) Significant concern — sample sizes.** The primary 3×3 GSM8K ablation at 3B uses N=100 per condition (the N=300 figure is total across conditions). N=100 exact paired tests paired with p-values like 0.022 are borderline for a single comparison. The effect sizes are large enough that this is unlikely to be a false positive, but the authors should clarify N per condition more precisely in the main text and acknowledge that the stripped-format suffix drop (Δ=−0.040, p=0.022) is modest in absolute terms.

- **(b) Significant concern — magnitude-corrected extraction.** The 7B results rely substantially on magnitude-corrected extraction to establish the magnitude of the effect (especially FW at 1.00 vs. 0.30 under strict). The authors are transparent about this, and the CC-accuracy-to-zero result is invariant to extraction choice — which is correct. However, the "followed-wrong rate" of 1.00 under magnitude correction deserves more scrutiny: if the model outputs "−520" instead of "520," counting this as "following the wrong answer" conflates sign-negation artifacts with genuine answer-tracking. The authors acknowledge this but could be more careful about distinguishing the CC-accuracy invariant (strong evidence) from the FW magnitude (more artifact-sensitive).

- **(c) Typical limitation — mechanistic uncertainty.** The paper is transparent that behavioral evidence alone cannot identify the precise internal mechanism (instruction following vs. template completion vs. recency-weighted readout). This is appropriately acknowledged.

- **(c) Typical limitation — prompt specificity.** Results are obtained with one fixed prompt template. The authors flag this as a known limitation. This is standard in the literature.

---

### 3) Empirical Rigor

The empirical program is extensive and well-designed:

- **Breadth of models:** Qwen 2.5 (3B/7B/14B/32B), Phi-3-mini, Phi-4, Mistral-7B, DeepSeek-R1-Distill-7B, and Qwen3 (8B/14B) — spanning three architecture families and a five-point scale gradient.
- **Breadth of tasks:** GSM8K, MATH, and commonsense reasoning — the commonsense replication with text answers is particularly effective at ruling out digit-matching explanations.
- **Self-generated chain experiment:** Demonstrates the effect persists even when consuming model's own chains, ruling out the "consumption objection."
- **Base model comparison:** Shows instruction tuning partially mitigates rather than creates the confound, ruling out RLHF as the primary driver.
- **Clean scaling narrative:** The three-stage dissociation (strong override at 3B–7B, attenuation at 14B, near-zero at 32B) is compelling and well-documented.

**Remaining gaps:**
- All experiments use greedy decoding. Temperature sensitivity is noted but unexplored.
- The commonsense domains (5 domains, N=150 total) are not individually powered for fine-grained per-domain analysis.
- The re-analysis of Lanham et al. (2023) is appropriately indirect (own code/data/models), but quantitative claims about "qualitatively different positional conclusions" would be stronger with a direct side-by-side comparison against original reported numbers.

**Overclaiming check:** The core claim — that corruption studies detect answer-text placement rather than computational depth in explicit-answer formats — is well-supported. The qualification that this effect "approaches zero at 32B" and that the protocol "remains advisable at every scale" is appropriately hedged. The claim that generation is "step-causal" (ECR <5%) is supported by the generation-time probes. No clear overclaiming.

---

### 4) Competitive Realism Check (Calibrated)

Relative to typical ICLR accepted papers in reasoning/interpretability:
- The identification of a systematic confound in a widely-used evaluation protocol is more impactful than incremental benchmarking or architecture modifications that routinely get accepted.
- The experimental program (multiple model families, scale gradient, six core experiments plus extensive controls) is unusually thorough for this type of methodological contribution.
- The three-prerequisite protocol is a concrete, actionable deliverable.

The weaknesses (moderate N per cell, extraction correction concerns, single prompt template) are within the variance of accepted ICLR papers in this area. The contribution is not a new method or architecture but is instead an empirical finding with methodological implications — this type of paper is accepted at ICLR when well-executed, and the execution here is solid.

Would at least two reasonable reviewers score this ≥5? Yes — the clarity of the finding, the breadth of evidence, and the practical significance for the faithfulness evaluation community make this a straightforward poster accept.

---

### 5) Weakest Link Analysis

The single issue most likely to flip accept/reject: **the generalizability concern — whether the confound identified specifically for explicit-answer-line formats materially affects published conclusions beyond the one Lanham et al. re-analysis shown.**

The paper demonstrates the confound exists and is strong at 3B–7B, but only shows one concrete case where it changes published-style conclusions. If a reviewer argues "this is a real effect but only matters for small models on a particular format, and most interesting reasoning work uses larger models or less rigid formats," the paper's significance could be challenged.

However: the authors preempt this well by (a) showing the effect persists at 14B through format-determination controls, (b) noting that GSM8K/MATH — the dominant benchmarks — use exactly the format they identify as confounded, and (c) providing the protocol as a scalable check rather than claiming all prior work is wrong.

This is **addressable in revision** (e.g., by quantifying how many published corruption studies use the confounded format) and is **unlikely to change the outcome** given the current evidence strength.

---

### 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

Yes. The paper has a clear, well-defined contribution, substantial experimental evidence across multiple model families and scales, appropriate statistical methodology, and a concrete methodological deliverable. The writing is focused and the claims are well-qualified. This is above the poster-accept bar as-is.

**What minimal change would strengthen it most?** If the authors could add a brief quantitative audit of how many recent corruption-study papers (2023–2025) use explicit-answer-line formats without the proposed controls, this would substantially strengthen the significance argument and convert an interesting methodological finding into one with clear community urgency.

---

### 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: identifying and experimentally isolating the answer-placement confound. The structure is well-organized with four escalating core experiments, each providing orthogonal evidence.

**(a) Strengthens core argument:**
- Format ablation (within-subject, direct manipulation)
- 2×2 factorial (orthogonal to positional corruption)
- Conflicting-answer override (extraction-invariant)
- Answer-relocation controls
- Scale gradient across five model sizes
- Commonsense replication with text answers

**(b) Neutral:**
- Self-generated chain experiment (useful but the consumption objection could be noted without the full experiment)
- Base model comparison (supports but doesn't change the main claim)

**(c) Introduces new attack surface:**
- The distillation analysis is labeled "exploratory" and "preliminary" appropriately — it genuinely conflates scale with training distribution and could be cut without loss.
- The excess of macro definitions in the LaTeX source (100+ \newcommand definitions) suggests some experiments may be under-powered exploratory runs included for completeness rather than necessity. The paper would be tighter if some supplementary analyses were either fully powered or removed.

No specific scope reduction is needed — the core argument is sufficiently focused, and the appendices provide appropriate depth without cluttering the main text.

---

### 8) ICLR Formal Scores

- **Soundness (3):** Good. The experimental design is methodologically rigorous with appropriate controls, pre-specified hypotheses, and transparent reporting of extraction artifacts. The moderate N per-cell and the reliance on magnitude-corrected extraction at 7B are noted but within acceptable bounds for behavioral science work.

- **Presentation (3):** Good. The paper is well-organized with escalating evidence levels, clear experimental descriptions, and appropriate transparency about limitations. Some tables are dense with footnotes, and the LaTeX macros obscure the actual numbers during reading, but the narrative is clear. The protocol schematic figure is helpful.

- **Contribution (3):** Good. Identifying a systematic confound in a widely-used evaluation paradigm is a genuine contribution. The three-prerequisite protocol is actionable. The contribution is not "novel architecture" novel, but it is a meaningful empirical finding with direct methodological implications for an active research community.

- **Significance (3):** Good. CoT faithfulness evaluation is an active area, and the finding that the primary evaluation tool has a systematic confound is impactful. The scaling analysis (effect attenuates at 32B) adds nuance. The practical deliverable (format-aware protocol) increases the likelihood others will build on this work. However, the finding is primarily relevant to a specific (though common) format, limiting the "holy shit" factor.

- **Overall (6):** Clear accept. The paper is above the poster mean (5.35): it has a well-defined contribution, thorough experimentation across model families and scales, appropriate statistical methodology, and a concrete methodological deliverable. It is not oral-tier (top 1–2%) — the contribution is methodological correction rather than a new paradigm — but it is a solid, well-executed paper that the faithfulness evaluation community should engage with.

- **Confidence (4):** Confident. The core experimental design is sound and the claims are well-qualified. Minor concerns about sample size and extraction correction do not undermine the main findings.

---

### 9) Final Recommendation

**Accept (6)**

This paper identifies a real and previously undocumented confound in CoT corruption studies — the dominant empirical tool for evaluating reasoning faithfulness. The evidence is extensive and well-structured: a within-dataset format ablation, a 2×2 factorial, conflicting-answer experiments across five architecture families and four model scales, answer-relocation controls, commonsense replication, and self-generated chain tests. The three-prerequisite protocol is a concrete, actionable deliverable that the process-supervision and faithfulness communities should adopt. The main weaknesses — moderate per-condition N, magnitude-corrected extraction reliance at 7B, and single-prompt-template scope — are within the variance of accepted ICLR behavioral evaluation work. This is a solid poster accept with a clear methodological contribution.