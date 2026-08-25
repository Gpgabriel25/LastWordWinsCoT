# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**⚠ DESK-REJECT RISK CHECK (ICLR 2027)**
- **Anonymity**: No violations found. Author block is anonymized; supplementary materials described as anonymized; no self-identifying links. (A stray LaTeX comment referencing "TPU v5litepod-64" and experiment dates is sloppy but not identity-revealing.)
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` is used. ✓
- **Page limit**: **Cannot verify from source** — the main text is voluminous (multiple full-width tables, three figures, ~19 sections/subsections before references); authors should confirm compiled main text is ≤9 pages. Referenced figure PDFs (`fig_protocol_schematic.pdf`, etc.) are not visible to me, so figure rendering cannot be verified.

---

## 1) Core Thesis & Significance

The paper argues that CoT corruption studies — the standard tool for testing whether reasoning steps are computationally meaningful — are confounded when chains end with an explicit terminal answer statement: positional "sensitivity" tracks *where the answer text sits*, not where computation happens. Evidence: (i) removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial (reasoning correctness × answer-line content) shows answer text dominates reasoning quality; (iii) conflicting-answer chains drive accuracy to ~0 at 3B–7B across model families, attenuating by 14B and vanishing at 32B; (iv) relocation/counterbalancing controls show the override is content-based but position-gated.

The problem is practically relevant: corruption protocols underlie faithfulness evaluation and process-reward research. Novelty is integration-level — the constituent phenomena (models defer to stated answers; recency bias; post-hoc reasoning) are each known (and the sycophancy literature is cited), but the isolation of answer-line placement as a systematic confound in *positional corruption methodology*, plus the scale gradient, is a genuinely useful new contribution. The contribution is summarizable in one sentence, which is a strength.

## 2) Technical Soundness

The core experimental designs are sound and unusually well-controlled for a behavioral paper: within-example format ablation, a proper factorial, extraction-invariance checks for the sign-negation artifact, neutral-filler and counterbalanced-placement controls, a base-model control for the instruction-tuning confound, and self-generated-chain controls for the provenance objection. The factorial Condition C result (corrupted reasoning + correct answer line → 0.95–0.99 accuracy) is a clean, memorable demonstration.

Issues:

**(a) Fatal flaws**: None identified.

**(b) Significant concerns (decision-relevant, fixable):**
1. **The abstract contains a checkable factual inaccuracy**: "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500)". Table 3 shows CC ≤ 0.02 for four models — Qwen-2.5-7B, Mistral-7B, DeepSeek-R1-Distill-7B (Qwen architecture), and Phi-3-mini (3.8B, not 7B). Qwen3-8B has CC=0.27 and Qwen-14B has CC=0.93, so they do not satisfy the claim. The N=500 applies only to Mistral. This must be corrected.
2. **Generation-time evidence is asserted but not shown.** Contribution (iv) ("generation is step-causal, ECR < 5%") rests on prefix-branch/early-stop probes whose numbers, design, and analysis do not appear anywhere in the provided manuscript (macros are defined but never used). As written, this is an unsupported claim in the contributions list.
3. **Protocol heterogeneity with unverifiable pre-specification.** The evidence base spans GSM8K-v1, GSM8K-v2, "strong-suffix" variants, stripped vs. neutral-stripped formats, N from 60 to 1000, and strict vs. magnitude-corrected extraction. The "strong-suffix" protocol — which carries the 7B headline results and induces a bizarre 22% sign-negation rate even in the standard-chain condition — is never described in the main text. The paper repeatedly invokes a "pre-specified" H1/H2/H3 hierarchy, but no registration exists and the appendix's EXP-27D/28A/29/30/31/32/36 archaeology strongly suggests protocol evolution. The authors self-flag confounded readings (e.g., the 14B v2 result), which is honest, but the claim that the within-family scale gradient "is now established" overstates: the Qwen-14B within-family comparison is non-significant (p=0.384) and the 14B claim leans entirely on the cross-family Phi-4 result.
4. **The "prior work re-analysis" does not analyze prior work.** It is a re-implementation of a *published-style* protocol on the authors' own data and models, with a different corruption operator than Lanham et al.'s. No audit establishes which actual published findings are affected. The framing ("a systematic confound" in "the primary tool") implies contamination of existing results that the paper does not demonstrate; the related-work section (two paragraphs) does not engage with what Lanham et al. actually did or found.

**(c) Typical limitations** (common in accepted work): greedy decoding only; single prompt template; open-weight models ≤32B; behavioral-only mechanism evidence (the authors acknowledge this); region definitions for prefix/middle/suffix not fully specified in the main text.

## 3) Empirical Rigor

Strengths well above the acceptance norm: paired exact tests with bootstrap CIs, an explicit inferential hierarchy, extraction-sensitivity side-by-side tables, QO-conditioned analysis for the 32B high-QO confound, a neutral-filler control distinguishing content from recency (suffix FW 0.39 with answer text vs. 0.00 with content-free filler), and the prefix-relocation control (FW 0.59 → 0.02 when the wrong answer moves to a header). The 2×2 factorial replication at two scales is convincing.

Weaknesses: (i) the headline 19× collapse mixes an N=100 original-format delta (−0.760) with an N=300 stripped-format delta (−0.040); the teaser figure's caption says N=300 while its panels say N=100 — confusing, though the underlying numbers are in Table 2/Appendix B. (ii) The 7B neutral-stripped baseline drops to 0.273 (vs. 0.606 original), and the "within-stable" N=76 subset conditioning used to rescue that comparison is exactly the kind of post-hoc conditioning the paper's own methodology rhetoric should avoid; the 3B result, where baseline is preserved, is the clean one and should carry the headline alone. (iii) Overclaiming check: the "five architecture families" claim (above) is the only clear factual overreach; elsewhere the abstract is appropriately hedged ("our evidence is strongest for chains ending in an explicit terminal answer statement").

## 4) Competitive Realism Check

Relative to accepted ICLR posters: the experimental program (4 core designs + ~8 control/replication studies, 10+ models, 3 task families) is above the typical accepted-paper standard in breadth and control quality; many accepted papers lack the neutral-filler or counterbalancing controls shown here. Presentation quality is below the accepted-paper norm — broken section nesting (Core Experiments 3 and 4 are subsections of the protocol section; Experiment 1's results appear as a subsection of Experiment 2's section), EXP-ID leakage into the main text ("Replicates EXP-28A within the same run"), dead macros, a `\multirow{3}` spanning five rows, and inconsistent N reporting. Would at least two reasonable reviewers score ≥5? I believe yes — the core finding is real, well-instrumented, and actionable — but the sloppiness will cost at least one reviewer's goodwill.

## 5) Weakest Link Analysis

The weakest link is **verification friction caused by protocol fragmentation and presentation**: a reviewer cannot reconstruct which of the ~15 conflicting-answer runs uses which format/extraction/N without appendix archaeology, and the abstract misstates the headline family count. This is **addressable in revision** (one protocol-uniform summary table; corrected claims; described formats) and is not fundamental — the 3B format ablation, the factorial, and the counterbalancing controls stand on their own. Not decision-stable as-is, but the flaw is editorial-infrastructural rather than evidentiary.

## 6) Convergence Test

As written: acceptance probability is roughly 50% — the substance clears the bar, the packaging undermines confidence in it. Minimal changes to push it clearly over: (1) correct the abstract's family-count/N claims; (2) restructure so the four core experiments are sequential top-level sections with their results attached; (3) define the format variants (v1/v2/strong-suffix/stripped/neutral-stripped) once, and present one protocol-uniform scale-gradient table; (4) either surface the generation-time probe data or delete contribution (iv); (5) soften "confound in prior work" to "confound in published-style protocols" unless an actual audit of published studies is added. All are evidence-presentation changes; no new experiments are strictly required.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound + protocol), and most cargo strengthens it: **(a) strengthening** — factorial, conflicting-answer override, counterbalanced placement + neutral filler, self-generated chains, base-model control; **(b) neutral** — commonsense replication, MATH replication, N=1000 7B suffix replication; **(c) new attack surface** — the exploratory distillation analysis, the hard-v3 synthetic-slice narrative, the 32B deep-dive, and the multi-paragraph scale-gradient discussion with its within-family/cross-family evidentiary bookkeeping. The scale story is genuinely interesting but is currently spread across an appendix subsection with repeated caveat loops; consolidating it into a single protocol-uniform table with a two-paragraph interpretation would remove most of the attack surface. The three-prerequisite protocol is sensible and the checklist is a concrete deliverable.

## 8) ICLR Formal Scores

- **Soundness: 3** — Core designs are correct and well-controlled with appropriate statistics; docked for the abstract's unsupported family count, the absent generation-time evidence, and pre-specification claims that cannot be verified.
- **Presentation: 2** — Broken section structure, experiment-ID leakage, inconsistent N labels between figures/tables/text, undefined protocol variants in the main text, and a two-paragraph related-work section inadequate for a paper critiquing a literature.
- **Contribution: 3** — A real, isolated methodological confound with convergent multi-design evidence and an actionable protocol; component phenomena are individually known, so this is novel combination/framing rather than a new mechanism.
- **Significance: 3** — Corruption-based faithfulness evaluation is widely practiced and this will be cited and used; the Condition-C result is memorable. Impact is tempered by override attenuation at scale (frontier-relevant models appear largely robust) and by the absence of any demonstration that a specific published finding reverses.
- **Overall: 5** — Solid accept-tier substance (above-average experimental controls for this venue) dragged to the borderline by verification friction and abstract-level inaccuracies. Per the anchors, this is poster-tier; with the packaging fixed it would be a clear 6.
- **Confidence: 4** — I am confident in the assessment of the experimental logic and the specific inconsistencies identified; I could not verify compiled page count, figure files, or supplementary materials.

## 9) Final Recommendation

**Borderline Accept (5).** The experimental substance — the within-dataset format ablation, the 2×2 factorial, the extraction-invariant conflicting-answer results, and the placement/neutral-filler controls — exceeds what typical accepted ICLR posters deliver, and the methodological message is one the community will use. However, the manuscript in its current form reads like an experiment log assembled into a paper: broken structure, protocol fragmentation that impedes verification, and at least one checkable overclaim in the abstract. None of these is fundamental; all are fixable in a revision that the authors appear capable of executing quickly.