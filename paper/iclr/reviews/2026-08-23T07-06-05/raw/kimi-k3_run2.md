# Blind Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ Desk-Reject Compliance Check

- **Anonymity**: Main text is anonymous ("Anonymous authors / Paper under double-blind review"). No self-identifying citations detected. ⚠ *Minor flag*: the LaTeX source contains author-side comments with dates and infrastructure details (e.g., "Phase 1 completed Apr 20 2026, TPU v5litepod-64"). These are not rendered in the PDF and are not deanonymizing, but if source files are submitted they are visible; recommend scrubbing comments before submission.
- **Page limit (⚠ RISK — cannot fully verify)**: The main text (abstract through conclusion, before references/appendix) contains 13+ sections, one `table*`, three additional tables, and two figures. From the LaTeX, this reads as likely **at or over the 9-page limit**; I cannot compile, so the authors must verify. If over, several sections (see §7) are natural candidates for appendix demotion without harming the core argument.
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` is loaded; compliance declared, cannot verify rendering. ✓ (assumed)
- **Additional flag**: The preamble contains dozens of empty result macros with comments like "update when experiment completes" — these are invisible in the PDF but signal the manuscript may have been assembled from an evolving pipeline; the authors should confirm all reported numbers are final.

---

## 1) Core Thesis & Significance

The paper claims that corruption-based CoT faithfulness studies (Lanham et al.-style step replacement) are confounded by chain format: when chains terminate in an explicit answer statement ("The answer is X"), measured positional sensitivity tracks *where the answer text lives*, not where computation occurs. The core evidence is a within-dataset ablation (removing only the terminal answer sentence collapses suffix sensitivity ~19× at 3B), a 2×2 reasoning×answer-line factorial, conflicting-answer override tests across five model families with a 3B→32B attenuation gradient, and answer-relocation controls. A three-prerequisite evaluation protocol is proposed as the deliverable.

The problem is practically relevant: corruption studies underpin faithfulness evaluation and process supervision credit assignment. Novelty is **integration/measurement-level**: the finding that "models copy an explicit trailing answer" is not individually surprising, but the demonstration that this single format feature *qualitatively reverses* the positional conclusions of a published-style protocol is a genuinely useful, non-obvious-at-the-quantitative-level contribution. A reviewer can summarize the contribution unambiguously.

## 2) Technical Soundness

- The within-subject ablation design (same questions, same model, only the answer sentence removed) is the right causal test, and the inferential hierarchy (pre-specified H1/H2/H3, paired sign tests, bootstrap CIs, Bonferroni-aware labeling of marginal results) is above the norm for empirical ICLR papers.
- The extraction-invariance analysis for the sign-negation artifact (CC accuracy = 0.00 under both strict and magnitude-corrected extraction) is handled honestly and correctly.

**Issue classification:**

- **(b) Significant concern — inconsistent/mixed reporting across tables.** Table 2 (ablation) reports Qwen2.5-7B GSM8K-v1 baseline 0.606 (apparently raw/strict extraction, cf. appendix raw SC 0.655), while Table 3 and the factorial report SC 0.99–1.00 (magnitude-corrected) for the same model on the same benchmark family. The main text never reconciles these; a reader must reverse-engineer the appendix to understand why the "same" baseline differs by ~40pp. This does not overturn conclusions (the CC-collapse endpoint is extraction-invariant), but it undermines confidence in headline numbers.
- **(b) Significant concern — 7B ablation baseline collapse.** The 7B neutral-stripped baseline drops to 0.273 (from 0.606), making the suffix "inversion" (−0.643 → +0.117) an artifact-prone comparison on a degraded baseline; the authors correctly demote it to "directional," but this means the clean ablation result is effectively a 3B (N=300) and Qwen3-8B (N=299) result, with 7B supported only by an N=76 within-stable subset.
- **(b) Significant concern — contribution (iv) is nearly unsupported in main text.** "Generation is step-causal (ECR < 5%)" is listed as a core contribution, yet §Generation-Time Evidence is two sentences with no defined ECR metric, no design, and no numbers beyond the bound. As written, this claim does not meet the evidence bar for a numbered contribution.
- **(c) Typical limitation** — heterogeneous Ns (60/100/150/200/300/500/1000) and dataset versions (v1/v2/stripped/neutral-stripped) across experiments; the authors restrict decision-critical scale claims to protocol-uniform subsets, which mitigates but does not eliminate the patchwork.
- **(c) Typical limitation** — synthetic commonsense slice (N=150, 5 domains) is thin and unverifiable in quality; the hard-v3 slice has a non-significant QO gap for Qwen-3B (p=0.18), honestly flagged.

No fatal flaws identified.

## 3) Empirical Rigor

The core claim is supported by multiple converging, mostly well-controlled experiments: the ablation is within-dataset; the factorial design (C ≈ A ≫ B > D) is compelling evidence for answer-text dominance; the placement relocation (prefix header vs. suffix, same body) and counterbalanced placement + neutral-filler control (suffix FW 0.32 vs. filler 0.00) cleanly separate content from recency; the self-generated-chain control rules out provenance objections; filler-variant ablation rules out replacement-text artifacts. Baselines and controls are appropriate for a measurement-confound paper — this is not a SOTA-comparison setting.

Trade-offs are quantified (CC vs. CT vs. QO; FW−QO conditioning for the 32B high-QO confound is a nice touch). The scale gradient (FW ≈ 1.00 at 7B → 0.30–0.48 at 14B → 0.01 at 32B) is honestly reported and appropriately bounds the claim.

**Overclaiming check**: The abstract is well-hedged ("evidence is strongest for chains ending in an explicit terminal answer statement"; "can primarily reflect"). Two items exceed evidence: (1) contribution (iv)'s "establish that generation is step-causal" from an under-described probe; (2) the implication toward prior work — the replication is of a "published-*style*" protocol on the authors' own data/models, and it is not established that Lanham et al.'s chains contained explicit terminal answer statements. The footnote hedges this, but the framing "produces qualitatively different positional conclusions" is about their own two conditions, not an actual published result being overturned. Minor, fixable with wording.

## 4) Competitive Realism Check (Calibrated)

Relative to the ICLR 2026 poster pool (mean accepted ≈ 5.35): the core experiment is cleaner and better controlled than the median accepted empirical paper; the statistical practice (pre-specified endpoints, paired tests, artifact audits) is above average. The weaknesses — structural disorder, mixed extraction reporting, thin ECR section, moderate novelty ("models follow explicit answer text" will strike some reviewers as expected) — are within acceptance variance but pull against a clear-accept. I expect reviewer scores spanning 4–6: one reviewer will find the confound unsurprising; another will value the protocol deliverable and the protocol-reversal demonstration. Two reasonable reviewers scoring ≥5 is plausible. This sits squarely in the 4–6 decision-divergence zone, and my central estimate is the lower-middle of it.

## 5) Weakest Link Analysis

The single issue most likely to flip the decision: **whether the confound is surprising enough to clear the Negative-Results/methodological-contribution bar** — i.e., a reviewer concluding "of course models copy an explicit trailing answer; this is obvious." The strongest defense already in the paper is the protocol-reversal result (§prior reanalysis: suffix-dominance conclusion disappears under format control) and the factorial's C≈A rescue effect, which are *not* obvious in magnitude. This is a **fundamental** property of the contribution (not fixable by more experiments), but it is mitigable in framing by leading harder with the reversal and de-emphasizing the expected-sounding override result. Secondary, **addressable** weakest link: the disordered structure and inconsistent extraction reporting, which raise the perceived risk of the paper without adding attack surface.

## 6) Convergence Test (Minimal-Change Threshold)

- **As-is**: I estimate acceptance probability slightly below 50% — roughly 40%. The science is poster-worthy; the execution invites 4s.
- **Minimal changes to cross the threshold** (all feasible within a revision cycle, mostly editorial-consolidation plus one small evidence fix):
  1. Unify extraction reporting: label every main-text number as strict vs. magnitude-corrected, or report both consistently (Table 2 vs. Table 3 reconciliation).
  2. Restructure: order experiments 1–4 consecutively, move the protocol recommendation *after* the evidence, move the scale-gradient narrative detail to the appendix (this also likely fixes the page-limit risk).
  3. Either expand the ECR/generation-time probe into a real section with a defined metric and full results, or delete contribution (iv) and reduce it to a one-line bound.
  4. Soften the prior-work framing to "a protocol in the style of prior work" throughout, or add one analysis on chains drawn from an actual published study.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution (answer-placement confound + protocol), which is good. Content audit:

- **(a) Strengthens core argument**: format ablation, 2×2 factorial, relocation/counterbalanced placement + neutral-filler control, filler-variant ablation, extraction-invariance audit, QO-conditioning at 32B, self-generated chains.
- **(b) Neutral**: commonsense replication (nice generality signal but thin synthetic data), base-vs-instruct comparison (answers an RLHF-confound question few would raise), Phi-3 hard-v3 narrative.
- **(c) Introduces attack surface**: the ECR claim (under-evidenced), the distillation "hypothesis" (single pair, self-labeled exploratory — invites criticism without earning credit), the appendix "slice development narrative" (pilot archaeology that raises more questions than it answers), the mixed-version dataset zoo.

**Recommendation**: cut or demote (c) items; consolidate scale-gradient material (currently split confusingly between main text and appendix with near-duplicate paragraphs — Qwen-14B protocol-uniform results appear twice). Removing ~1.5 pages of (b)/(c) content both reduces attack surface and addresses the page-limit risk.

## 8) ICLR Formal Scores

- **Soundness (1–4): 3** — Core causal designs are correct and statistics are careful, but mixed raw/corrected reporting across tables and the degraded 7B-stripped baseline leave headline numbers requiring appendix archaeology to trust.
- **Presentation (1–4): 2** — Sections out of order (protocol before evidence 3–4; Exp-1 results nested inside Exp-2), near-duplicate paragraphs, leftover pipeline macros, heterogeneous protocols demanding constant footnote-chasing. Readable paragraph-by-paragraph but disordered as a paper.
- **Contribution (1–4): 3** — A clearly identified, previously undocumented-in-quantitative-form confound plus an actionable protocol; novelty is measurement-level and the base phenomenon is partially expected.
- **Significance (1–4): 3** — Directly relevant to the faithfulness/process-supervision community; the protocol is adoptable and citable; impact is bounded by scale attenuation (32B immune) and by scope (explicit-answer-line formats).
- **Overall (1–10): 5** — Poster-tier: a solid, well-controlled measurement paper whose clean core result and practical protocol meet the bar, held back by structural disorder, inconsistent reporting, and an under-evidenced fourth contribution. Genuinely borderline, leaning accept on the strength of the ablation and factorial.
- **Confidence (1–5): 4** — Confident in assessment of the experimental logic and reporting issues; residual uncertainty on page-count compliance and on how the community will price the novelty of the confound.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5).**

The core finding — that positional sensitivity in corruption studies is format-determined, demonstrated by a clean within-dataset ablation, a decisive 2×2 factorial, and strong placement controls — is sound, useful, and supported better than the median accepted poster. The paper does not reach clear-accept because its presentation is genuinely disordered, key numbers are inconsistently reported across extraction policies, and one advertised contribution (generation-time causality) is asserted rather than shown. With a consolidation pass and extraction-reporting fix, this is a comfortable poster; without it, expect a split 4/5/6 panel where the outcome hinges on whether reviewers price the confound as a real community deliverable or as an expected result dressed in good statistics.