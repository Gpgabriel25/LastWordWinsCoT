# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## Desk-Reject Compliance Check

- **Style files**: Uses `iclr2027_conference` — consistent with ICLR 2027 style as claimed; I cannot verify the file is the official distribution from source alone.
- **Anonymity**: ✅ No author-identifying information in rendered content. LaTeX comments contain internal experiment IDs and dates but are not rendered and not identifying.
- **AI Use Statement**: ✅ Present.
- **Page limit**: ⚠ **Cannot verify / at risk.** The source contains substantial main text (10+ sections) plus three full-width figures, one `table*`, and three additional tables. Depending on compilation, main text may exceed the 9-page submission limit. The authors should verify; core evidence (Tables 1–2, the teaser, and the conflicting-answer table) does live in the main text, which is good.

No clear desk-reject violation, but page count needs author verification.

---

## 1) Core Thesis & Significance

**Thesis**: Corruption-based CoT faithfulness studies (replace steps with errors, measure accuracy drops) are confounded in the dominant benchmark format: when chains end with an explicit terminal answer statement ("The answer is X"), measured positional sensitivity tracks *where the answer text appears*, not where computation occurs. The paper demonstrates this via a within-dataset format ablation (suffix sensitivity collapses ~19× at 3B), a reasoning×answer-line factorial, conflicting-answer override tests across families and scales, and placement controls; it then proposes a three-prerequisite protocol for future corruption studies.

The problem is **practically relevant**: corruption probes underpin faithfulness evaluation and process-reward-model credit assignment, and the explicit-answer-line format is ubiquitous (GSM8K, MATH, instruct-tuned outputs). Novelty is at the level of **isolating and quantifying a confound** rather than new methodology per se — component-level novelty in the ablation/factorial design, integration-level in the protocol. The contribution is unambiguous and a reviewer can summarize it in one sentence. That is a strength.

## 2) Technical Soundness

The inferential design is unusually disciplined for this genre: pre-specified hypothesis hierarchy (H1 extraction-invariant CC accuracy, H2 follow-wrong, H3 positional deltas), paired exact tests, bootstrap CIs, question-only conditioning, and explicit directional-vs-confirmatory labeling of weaker cells (e.g., 7B neutral-stripped "directional under baseline-drop caveat"). The converging-evidence structure (ablation → factorial → conflicting-answer → relocation → content-vs-position filler control → self-generated chains → commonsense replication) is genuinely strong and covers the obvious counter-hypotheses (digit-matching, chain provenance, recency-only, RLHF origin).

Issues:

- **(b) Significant concern — 7B stripped-format baseline collapse.** On GSM8K-neutral-stripped, Qwen-2.5-7B baseline falls to 0.273 (from 0.606), and suffix corruption *improves* accuracy (+0.117). The headline "9.3× attenuation" rests on an N=76 within-stable subset, with the N=300 inversion labeled directional. The placeholder format itself appears suppressive, which partially re-confounds the 7B ablation. The 3B result (clean baseline 0.960, −0.760 → −0.040) carries the claim; 7B ablation is corroborative at best.
- **(b) Significant concern — unsupported in-text ECR claim.** §Generation-Time Evidence asserts ECR < 5% with no table, no numbers, and no appendix section presenting the probe (the appendix covers cross-model, filler, placement, self-generation, commonsense, distillation, base-model — but not the early-stop/prefix-branch probes). This is a secondary, interpretation-bounding claim, but as presented it is an assertion.
- **(c) Typical limitation — extraction-policy heterogeneity.** Some 7B rows are magnitude-corrected (SC 0.99), others raw (SC 0.606/0.655); the paper discloses this and shows CC-accuracy invariance to extraction, which is the right defense. Fine, but the low Phi-3-mini baselines (0.34 consuming gold chains) are unexplained and weaken that row's credibility.
- **(c) Typical limitation — "published-style" replication.** The Lanham et al. re-analysis uses own data/models with no access to original code, and Lanham et al.'s actual protocol (truncation-based faithfulness, mistake + regenerate) differs from position-swept corruption of gold chains. The hedged phrasing ("published-style") keeps this honest, but the implication that a specific published positional conclusion is an artifact exceeds what was directly replicated.
- **Minor inaccuracy**: Abstract claims "at 7B, CC accuracy drops to ≤ 0.02 across five architecture families (N=500)". At 7B there are three families (Qwen, Mistral, DeepSeek-distill); five families are covered only across scales. Precision fix needed.

No fatal flaws: the core within-dataset ablation and the factorial are sound and large-effect.

## 3) Empirical Rigor

Experiments are sufficient for the core claim. The factorial is the most decisive piece: Condition C (corrupted reasoning + correct answer line) rescues accuracy to 0.95–0.99 while Condition B (correct reasoning + wrong answer line) collapses to 0.02–0.40 — a clean dissociation of answer-text vs. reasoning contributions, replicated at 3B and 8B. The relocation control (FW 0.59 suffix → 0.02 prefix-header, same body) and the neutral-filler suffix control (FW 0.32 → 0.00, matched subsample) cleanly separate *content* from *position/recency*. The scale gradient (3B→7B→14B→32B, protocol-uniform within Qwen-2.5, plus Phi-4 cross-family and Qwen3 8B→14B) is well-conditioned, with an explicit FW−QO analysis addressing the 32B question-only-competence confound.

Baselines are appropriate (question-only, strict vs. corrected extraction, base-vs-instruct). Trade-offs are quantified. Overclaiming check: mostly well-hedged ("evidence is strongest for…", "directional"); the abstract's "five families at 7B" and the somewhat strong "replication of Lanham et al." framing are the exceptions, both minor.

## 4) Competitive Realism Check

Relative to accepted ICLR posters in the interpretability/evaluation-methodology space, this is comfortably in-range: a crisply stated confound, a causal intervention (within-dataset ablation), multi-family and multi-scale replication, and an actionable protocol deliverable. It is not a mechanistic account — the "why" (instruction-following vs. template completion vs. recency readout) is explicitly left open — but accepted corruption/faithfulness papers routinely stop at behavioral evidence. Two reasonable reviewers scoring ≥5 is very likely; the 19× within-dataset collapse and the factorial are the kind of clean, communicable result that reviewers remember. Weaknesses (7B stripped messiness, missing ECR evidence, structural bugs) are within acceptance variance.

## 5) Weakest Link Analysis

The single most decision-relevant issue is **evidentiary completeness for secondary claims plus presentation-level disorganization** — specifically: (i) Experiments 3 and 4 are nested as *subsections* inside the "Three-Prerequisite Protocol" section, and the ablation results subsection sits inside the factorial section, suggesting the paper was assembled from experiment reports; (ii) the generation-time ECR claim has zero presented evidence. Neither undermines the core claim. Status: **addressable in revision**; unlikely to flip the outcome on its own. The deeper risk — a reviewer judging the phenomenon "obvious" — is largely preempted by the factorial, relocation, and content-vs-position controls.

## 6) Convergence Test

- **As-is, ≥50% acceptance chance?** Yes, I estimate ~55–65%. The core result is strong enough to survive the rough edges at the poster tier.
- **Minimal changes that would solidify acceptance** (evidence-first): (1) add the generation-time probe table/numbers to main text or delete the ECR claim; (2) repair section nesting so the four core experiments appear as top-level sections; (3) fix the abstract's "five families at 7B" to match Table 3; (4) move the within-stable N=76 7B analysis into the appendix and lead with the clean 3B ablation. All are cheap; none require new experiments beyond presenting data the authors evidently already have.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution, but the execution diffuses it:

- **(a) Strengthens the core**: teaser ablation, factorial, conflicting-answer table, relocation + neutral-filler controls, scale gradient with FW−QO conditioning, self-generated chains.
- **(b) Neutral**: commonsense replication (useful but could compress), distillation analysis (explicitly exploratory).
- **(c) Introduces attack surface**: the "Application to Prior Work" section invites a fight over fidelity to Lanham et al. that the paper cannot fully win (no original code/data, protocol differences); the unsupported ECR claim; the messy 7B neutral-stripped row; the base-model RLHF conclusion ("rules out RLHF as the primary driver") drawn from a single base/instruct pair.

Recommended scope reductions: retitle §7.2 as a *constructive demonstration* rather than a re-analysis of a named prior work; demote the 7B neutral-stripped result and the distillation/base-model comparisons to a single appendix paragraph each. This concentrates reviewer attention on the three load-bearing results (ablation, factorial, conflicting-answer) and removes the weakest cells from the decision surface.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core experiments are rigorous with pre-specified inference and honest uncertainty labeling; docked for the confounded 7B stripped-format baseline, an in-text claim (ECR) with no presented evidence, and cross-protocol extraction inconsistency.
- **Presentation (1-4): 2** — Prose is clear and the tables are informative, but section nesting is structurally broken (experiments embedded inside the protocol section), macro-driven writing creates redundancy, and the manuscript reads as concatenated experiment logs. Reproducibility detail is adequate via supplement.
- **Contribution (1-4): 3** — A genuinely useful, crisply isolated confound with converging causal evidence and an actionable protocol; not a new method or mechanism, and adjacent observations exist in the faithfulness literature, so not a 4.
- **Significance (1-4): 3** — Directly actionable for the faithfulness/process-supervision community; the scale gradient and protocol checklist will plausibly be cited and adopted. Impact is corrective rather than field-shifting.
- **Overall (1-10): 6** — Clear accept / strong poster: a well-executed methodological negative result with multiple independent causal demonstrations, held back from 7 by presentation defects, the incomplete ECR evidence, and the confounded 7B ablation branch.
- **Confidence (1-5): 4** — Confident in the assessment of the core experiments; residual uncertainty on compiled page count and on how the community weights "behavioral-only" confound papers this cycle.

## 9) Final Recommendation

**ICLR: Accept (6)**. The paper identifies a real, quantified confound in a widely used evaluation methodology, supports it with an unusually complete set of converging controls (within-dataset ablation, 2×2 factorial, relocation, content-vs-position, scale gradient), and delivers a concrete protocol the community can adopt. Its weaknesses — structural disorganization, an unsupported secondary claim, and a confounded 7B stripped-format branch — are addressable and typical of accepted work rather than decision-flipping. Expect reviewer scores in the 5–7 range, with acceptance hinging on presentation repairs rather than new experiments.