# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**⚠ DESK-REJECT COMPLIANCE CHECK**
- **Anonymity**: No violations found. Authors anonymized; Lanham et al. replication discussed in appropriately third-person terms; supplementary described as anonymized. (LaTeX comments reference internal experiment IDs and hardware/dates, but comments do not render.)
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` style used; manual `thebibliography` appears compatible. ✓
- **Page limit**: **Cannot verify from source.** The main text (Intro through Conclusion, with 2 figures and 3 large tables) is voluminous; there is a material risk the compiled main text exceeds 9 pages. Authors should verify; note that several load-bearing analyses (scale gradient, extraction robustness, QO-conditioning) currently live in the appendix, and reviewers are not required to read appendices.

---

## 1) Core Thesis & Significance

The paper argues that corruption studies — the standard tool for evaluating CoT faithfulness (Lanham et al., Turpin et al., Pfau et al.) — suffer a systematic confound: when chains end in an explicit answer statement (the dominant GSM8K/MATH format), positional sensitivity profiles track *where the answer text is placed*, not where computation occurs. Evidence: (i) a within-dataset format ablation removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial showing answer-line content dominates reasoning quality (C≈A≫B>D at 3B and 8B); (iii) conflicting-answer override experiments across families and scales; (iv) answer-relocation controls; plus a three-prerequisite protocol proposal and a demonstration that a published-style protocol yields reversed conclusions under format control.

The problem is practically relevant and the thesis is unambiguous — I can state the contribution in one sentence, which is a good sign. Novelty is best described as a new *isolation* of a mechanism (answer-line readout dominance) that has kin in sycophancy and demonstration-insensitivity literature, but has not been systematically connected to corruption-study methodology. The factorial result (fully corrupted reasoning + correct answer line → 0.95–0.99 accuracy) is a genuinely memorable demonstration.

## 2) Technical Soundness

The experimental logic is sound and the design is unusually careful for this genre: within-subject format ablation with matched examples, pre-specified endpoint hierarchy (H1/H2/H3), exact paired tests, bootstrap CIs, a disclosed sign-negation extraction artifact with invariance analysis, QO-conditioning checks at 32B, within-stable subsampling when baselines shift, and a neutral-filler control distinguishing content from recency. The 3B ablation has baseline stability (0.970 vs. 0.960), which is what makes the 19× collapse interpretable.

Issues, classified:

**(a) Fatal flaw**: None that I can identify in the core claim.

**(b) Significant concerns (decision-relevant, fixable):**
1. **Baseline instability in the headline format-ablation table (Table 2), incompletely disclosed.** For Qwen-7B the baseline drops from 0.606 (original) to 0.273 (neutral-stripped) — the paper flags this — but for Phi-3-mini the baseline moves from 0.340 to 0.900, which is *not* flagged, and 0.340 for Phi-3-mini on GSM8K with gold chains is itself anomalous (suggesting extraction problems on the original format). Relatedly, the paper never states *which extraction policy* (strict vs. magnitude-corrected) applies to each row of Table 2; the 7B row (0.606) is suspiciously close to the disclosed raw-artifact SC accuracy (0.655). The format ablation is baseline-stable for only 3 of 5 model rows (3B, 8B, 14B). The core claim survives on the stable rows, but the table as presented mixes comparable and incomparable rows without a per-row baseline-stability audit.
2. **Abstract/intro factual inconsistency**: "at 7B, CC accuracy drops to ≤ 0.02 across five architecture families (N=500)". By my count of Table 3, models with CC ≤ 0.02 are four families (Phi-3-mini at 3.8B, Qwen-7B, Mistral-7B, DeepSeek-R1-Distill-7B), only three of which are 7B-class; the conflicting-answer section itself says "three architecture families." Qwen3-8B (CC=0.27) and Phi-4 (CC=0.39) contradict the ≤0.02 framing. This must be corrected.
3. **Contribution (iv) — the generation-time ECR claim — is unsupported in the manuscript body.** ECR is used in the abstract, contributions, and conclusion but is never *defined* in the main text, and the supporting data (early-stop probe, prefix-branch probe — visible only as unused LaTeX macros) appear nowhere in the rendered paper. Two sentences in §Generation-Time Evidence is not adequate support for a listed contribution.
4. **Scale-gradient framing is cleaner than the data.** The abstract's "attenuates at 14B" rests primarily on Phi-4 (FW=0.30) and Qwen3-14B (FW=0.48); the within-family Qwen-14B comparison is non-significant (p=0.384), which the paper honestly acknowledges, but Qwen3-14B's FW=0.48 is a substantial override, so "attenuation at 14B" is family-dependent and should be softened.

**(c) Typical limitations**: greedy decoding only; prompt-template sensitivity; behavioral (not mechanistic) evidence; single benchmark family (GSM8K variants) for the core ablation, with MATH and commonsense replications; N=100 cells at 14B/32B where small deltas are hard to detect (the 32B "format-determination vanishes" claim is absence-of-evidence at N=100).

## 3) Empirical Rigor

**Strengths (above the acceptance bar):** The evidence chain for the core claim is genuinely strong: the within-subject ablation with matched baselines at 3B, the factorial with N=300/cell replicated at 8B with N=150/cell, the relocation control (FW 0.59 → 0.02, p<10⁻¹⁰), the neutral-filler suffix control (FW 0.32 vs. 0.00), self-generated-chain control (ruling out chain-provenance artifacts), base-model control (ruling out RLHF as driver), commonsense replication with text answers (ruling out digit-copying), and cross-family 7B replication. This control density is well above typical accepted methodology papers.

**Weaknesses:** (i) The proliferation of format variants (GSM8K-v1, v2, strong-suffix, stripped, neutral-stripped) is never taxonomized; Table 3 mixes protocols across rows (v1/v2/strong-suffix, N=100–500) in a single table, which invites apples-to-oranges FW comparisons. The protocol-uniform scale analysis exists but is buried in the appendix. (ii) There is an unexplained internal tension: the multi-filler analysis reports filler accuracies of 0.61–0.75 vs. chain 0.95, while the stripped-format 3B baseline is 0.96 — presumably a v1/v2 difference, but the reader cannot reconstruct this. (iii) The ECR gap (§2, item 3). (iv) Overclaiming check: the "five architecture families" statement is factually incorrect as written; the "dominant benchmark format" claim is asserted without a survey; otherwise claims are scoped with unusual care (the sign-artifact disclosure is a model of transparency).

## 4) Competitive Realism Check

Relative to accepted ICLR papers: the experimental substance is *above* average for a methodology/evaluation paper; the presentation is *below* average. The 4–5 zone is where papers with strong findings but serious presentation debt and 1–2 evidentiary gaps land. This paper's core evidence is more controlled than most, and the finding is directly actionable for a community that actively uses corruption protocols (faithfulness evals, PRM credit assignment). The main risks to acceptance are reviewer frustration with the disorganized structure and the unsupported ECR claim, not doubts about the central result. I judge that at least two reasonable reviewers would score ≥5.

## 5) Weakest Link Analysis

**Weakest link: extraction-policy opacity and baseline instability in the headline format-ablation table (Table 2), particularly the 7B row.** A skeptical reviewer can argue the 7B corruption sweep is contaminated by the same sign-negation artifact the authors document elsewhere, and that Phi-3-mini's row is uninterpretable due to baseline movement. This is **addressable in revision** (state per-row extraction policy; re-run or re-score the 7B/Phi-3 rows under uniform extraction; add a baseline-stability column). It is **not fundamental**, because the 3B (N=300), Qwen3-8B (N=300), and 14B rows carry the claim with stable baselines, and the factorial/relocation/conflicting-answer evidence is independent of it. Secondary link: the unsupported ECR contribution, also addressable (the data evidently exists — the macros are defined).

## 6) Convergence Test

- **With no further changes**: I estimate a ~50–60% acceptance chance — the core result would likely carry it past the bar, but the presentation chaos and the incorrect abstract claim give dissenting reviewers legitimate ammunition.
- **Minimal changes to push it comfortably over the threshold**: (1) fix the "five architecture families"/"N=500" abstract-intro inaccuracies; (2) either present the generation-time probe data in a compact main-text table (the numbers exist) or remove ECR from the abstract/contributions/conclusion; (3) add a format/protocol taxonomy table with per-row extraction policy and baseline-stability flags; (4) state whether Table 2's 7B and Phi-3 rows use strict or corrected extraction, and re-score if inconsistent. All are evidence-based or correctness fixes, not editorial polish.

## 7) Structural Sharpness & Scope Control

The paper *is* centered on one dominant contribution — good. But the manuscript reads like an accumulated experiment log compressed into paper form: internal experiment IDs (EXP-28A, EXP-29, EXP-36) leak into prose; "Core Experiment 3" and "Core Experiment 4" are nested as subsections under the protocol-proposal section; format-ablation results appear as §5.3 under the factorial section; defined-but-unused macros (early-stop probe, prefix-branch probe, bidirectional ablation) reveal content cut without integrating it.

- **(a) Strengthens the core argument**: the 3B ablation, factorial, relocation + neutral-filler controls, self-generated-chain control, base-model control, commonsense replication, protocol re-analysis of Lanham-style analysis. Keep all.
- **(b) Neutral**: distillation analysis, 32B QO-conditioning, multi-filler robustness — fine as appendix material.
- **(c) Introduces new attack surface**: (i) the generation/consumption dissociation (ECR) — currently an unsupported assertion listed as a headline contribution; either evidence it in the main text or demote it to a remark; (ii) the scale-gradient narrative — the family heterogeneity (Qwen3-14B FW=0.48 vs. Phi-4 FW=0.30) invites "the gradient is not clean" objections; tighten to "strong at 3B–8B, heterogeneous at 14B, near-zero at 32B within Qwen 2.5"; (iii) the 7B and Phi-3 rows of Table 2 — either repair or clearly mark as non-baseline-stable replications.

**Scope recommendation**: restructure as four sequential top-level "Core Experiment" sections followed by the protocol proposal; move the scale analysis to one consolidated main-text subsection with the appendix figure; delete internal experiment IDs from all prose.

## 8) ICLR Formal Scores

- **Soundness: 3** — Core claims are well-supported by baseline-stable, well-controlled experiments with above-average statistical hygiene; docked for extraction-policy opacity in Table 2, unflagged Phi-3 baseline instability, one factually incorrect abstract claim, and an asserted-but-unpresented contribution (ECR).
- **Presentation: 2** — Serious organizational problems: misnested sections, undefined terms used in headline claims (ECR), unexplained protocol-variant proliferation, lab-notebook artifacts, load-bearing content in appendix. Reproducibility details are otherwise adequate.
- **Contribution: 3** — A novel, cleanly isolated methodological confound with an actionable protocol; the factorial (C≈A) is a memorable demonstration. Novelty is isolation/integration-level rather than conceptually new.
- **Significance: 3** — Directly relevant to a widely used evaluation methodology (corruption-based faithfulness, PRM credit assignment); likely to be cited and to change protocol design. Impact is tempered by scale attenuation and by the partial intuitiveness of "models copy the final answer."
- **Overall: 6** — Clear accept. The experimental substance — four pre-specified experiment families, cross-family and cross-scale replication, and an unusually thorough set of controls — is comfortably above the poster mean. The gaps (ECR support, abstract inaccuracy, Table 2 extraction opacity, structure) are real but addressable and do not undermine the central finding.
- **Confidence: 4** — I am confident in the assessment of the core experiments and the flaws identified; I could not verify compiled page count, figure contents, or supplementary materials.

## 9) Final Recommendation

**Accept (6).** This is the kind of evaluation-methodology paper ICLR usefully publishes: it identifies a specific, controllable confound in a standard protocol, demonstrates it with a within-subject intervention whose baselines are stable exactly where it matters, and ships a concrete three-prerequisite fix. The current manuscript undersells its own rigor through disorganized presentation, one incorrect abstract claim, and one unsupported contribution; these would draw reviewer criticism in the 4–5 range from some, but the evidence base is strong enough that I expect the paper to clear the bar, and the required fixes are bounded and concrete.