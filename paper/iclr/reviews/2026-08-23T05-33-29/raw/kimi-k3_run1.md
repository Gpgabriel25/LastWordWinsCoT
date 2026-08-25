# Review: The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies

## Desk-Reject Compliance Check

- **Anonymity**: ✓ Anonymous author block; no identifying links or acknowledgments detected. Prior work (Lanham et al.) cited in third person.
- **AI Use Statement**: ✓ Present.
- **Style files**: ✓ `iclr2027_conference` loaded.
- **Page limit**: ⚠ Cannot verify rendered length from LaTeX source. The main text is dense with three large tables and two figures; it is plausibly at or near the 9-page boundary. Authors should verify compiled length. No desk-reject risk confirmed.

---

## 1) Core Thesis & Significance

**Thesis**: Corruption-based CoT faithfulness studies (corrupt steps, measure accuracy drops) are confounded when chains end with explicit terminal answer statements ("the answer is X"): positional sensitivity tracks *where the answer text appears*, not *where computation occurs*. Evidence: (i) a within-dataset ablation removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial (reasoning × answer-line) shows answer text dominates reasoning quality; (iii) conflicting-answer tests show near-total override at ≤8B attenuating to near-zero at 32B; (iv) relocation controls show the effect is tied to answer content at the readout position. Deliverable: a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

**Relevance**: Genuinely practically relevant. Corruption protocols underpin faithfulness evaluations and process-supervision work; a cheap, systematic confound in these tools matters to an active community.

**Novelty type**: Integration-level with a component-level causal identification. The individual ingredients (models copy explicit answers; position effects exist) are known-adjacent; the contribution is the *controlled isolation* (within-dataset ablation, factorial, relocation) and the methodological protocol.

**Summarizability**: Yes — the contribution is unambiguous: "corruption studies measure answer placement, not computation, unless you control format; here's the protocol."

## 2) Technical Soundness

The causal logic of the core experiments is sound. The factorial design is the strongest element: Condition C (corrupted reasoning + correct answer line → 0.95/0.99 accuracy) versus Condition B (correct reasoning + wrong answer → 0.40/0.35) is a clean, well-powered dissociation. The neutral-filler control (FW 0.32 → 0.00) properly separates answer *content* from end-of-chain *recency*. The prefix-relocation control (FW 0.59 → 0.02) is a strong same-example manipulation.

Issues, classified:

**(a) Fatal flaws**: None identified for the core claim.

**(b) Significant concerns**:

1. **The link to actual published work is asserted, not demonstrated.** The "application to prior work" (§7.2) replicates a "published-*style*" protocol on the authors' own data and models, with an explicit footnote that they lack the original code/data. Critically, the paper never establishes that Lanham et al. (or Turpin et al., Pfau et al.) actually corrupted answer-bearing suffix steps and drew positional conclusions from it — Lanham et al.'s headline findings concern error propagation from *early* perturbations and early-answering under truncation, which is arguably a *different* positional pattern. The paper demonstrates that a protocol *of this family* is confounded, but contribution (iii) ("demonstrate the confound on a published-style protocol, qualitatively changing conclusions") is weaker than framed. This is decision-relevant because it caps the impact claim.

2. **Protocol heterogeneity in the scale gradient.** The 7B→14B→32B attenuation story mixes GSM8K-v1 vs. v2, N=100/200/500, strong-suffix vs. standard formats, and magnitude-corrected vs. strict extraction. The headline "FW≈1.00 at 7B" comes from v2 strong-suffix (N=200), while the protocol-uniform v1 7B number is FW=0.59 — a 40pp discrepancy that the main text glosses over. The authors do define a protocol-uniform subset for decision-level claims (good), but Figure (fig:fw_scale) and the abstract pool across protocols.

3. **Magnitude-correction of the sign-negation artifact.** Raw Qwen-7B SC accuracy is 0.655, "corrected" to 0.990 by treating $|\hat a| = |a^*|$ as correct. A 33.5pp correction driven by a claimed generation quirk is a fragile foundation; the defense rests on CC=0.00 being invariant. The invariance holds, and disclosure is thorough, but the main-text table leads with corrected numbers, and the artifact itself is underexplained (why would a *standard* chain induce sign negation in 67/69 errors? This smells like an extraction or prompt-format bug as much as a "generation quirk").

**(c) Typical limitations** (common in accepted work): very low baselines in some cells (Phi-3-mini SC=0.33; 7B neutral-stripped baseline=0.273, where the suffix "inversion" is interpreted on a broken baseline and correctly labeled directional); generation-time evidence (ECR<5%) compressed to one main-text paragraph with no table; N=60 hard-v3 with non-significant QO gap (honestly labeled "Consistent" rather than "Confirmed").

## 3) Empirical Rigor

**Sufficiency for core claim**: Yes. The 19× collapse (Δ=−0.760→−0.040, N=300, within-subject), the factorial (N=300/cell at 3B, 150/cell at 8B), and the relocation controls jointly support the answer-placement mechanism. The MATH cross-format replication (suffix-dominant → middle-dominant under stripping) is a good generality check.

**Baselines/controls**: Question-only controls throughout; counterbalanced placement (prefix/middle/suffix, N=500 each); multi-filler ablation (N=500); self-generated chains (N=300) ruling out chain-provenance objections; base-vs-instruct comparison addressing the RLHF confound. This is a *more* controlled experimental program than the average accepted poster.

**Trade-offs quantified**: Scale attenuation is quantified (with the heterogeneity caveat above); QO-conditioning for 32B is done properly.

**Overclaiming check**: The abstract is mostly well-scoped ("our evidence is strongest for chains ending in an explicit terminal answer statement"). Two soft spots: (1) "previously undocumented" is a strong novelty claim given adjacent work on answer-copying/pattern-matching in CoT (Madaan & Yazdanbakhsh, Saparov & He are cited but not contrasted on this specific point); (2) "generation is step-causal (ECR<5%)" over-reads thin evidence — low early commitment shows answers aren't determined at step 1, which is consistent with, but does not establish, step-causal generation.

## 4) Competitive Realism Check (Calibrated)

Relative to accepted ICLR posters: the experimental program is substantially more thorough than the poster mean (multiple families, scales, preregistered-style hypotheses, paired tests, CIs, honest directional labeling). The core ablation is a clean within-dataset causal intervention — this is the kind of evidence many accepted faithfulness papers lack. Counterweights: modest conceptual novelty (skeptics will say "of course models copy explicit answers"), soft connection to *actual* published conclusions, and presentation that is meaningfully below the accepted-paper norm (§7). Would at least two reasonable reviewers score ≥5? I believe yes — the methodologically minded reviewer pool in the faithfulness/interpretability area would value this. Would anyone score ≥7? Unlikely given the novelty ceiling and the prior-work gap.

## 5) Weakest Link Analysis

**Single most decision-relevant issue**: the gap between the confound's demonstrated existence and its demonstrated *consequence* for published work. The paper's strongest framing ("corruption studies detect answer placement, not computation") indicts a literature, but the only concrete indictment is of a self-reconstructed protocol. If a skeptical reviewer checks Lanham et al. and finds their central conclusions rest on early-step perturbations and truncation rather than suffix-answer corruption, contribution (iii) deflates to "we showed our own pipeline is confounded."

**Class**: Addressable in revision — either (a) demonstrate the flip on a real published pipeline/dataset (e.g., released chains from a prior corruption study), or (b) reframe to "a confound that *would* arise under the dominant benchmark format" and show the format's prevalence in actual published corpora. Not fundamental; the core ablation and factorial stand regardless.

## 6) Convergence Test (Minimal-Change Threshold)

**If unchanged: ~40–50% acceptance probability.** This sits squarely in the 4–6 review-score band where decisions diverge. Minimal changes that would push it over:

1. **Substantiate or reframe the prior-work claim** (evidence-based, not editorial): run the format control on an actual released corruption-study dataset, or survey published corruption studies and document which used explicit-answer-line chains and reported positional effects without controls. Even a negative, well-documented audit would strengthen the paper.
2. **Unify the scale-gradient evidence** to the protocol-uniform subset in the main text and abstract (currently the abstract's "≤0.02 across five families at 7B" and the FW≈1.00 figure mix protocols).
3. **Restructure §7** (Core Experiments 3–4 are currently *subsections of the protocol section* — clearly a bug) and fix Table 2's multirow span (declared 3, spans 5 rows). This is editorial but cheap and removes an easy irritant.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution, and most experiments genuinely serve it:

- **(a) Strengthens core**: format ablation, factorial, relocation controls, neutral-filler control, counterbalanced placement, MATH replication.
- **(b) Neutral**: self-generated chains (useful rebuttal armor), multi-filler ablation, base-model comparison.
- **(c) Introduces attack surface**: (i) the generation-time/ECR claim — thinly evidenced in main text and invites "you haven't shown step-causality" pushback for little marginal benefit; consider demoting to a bounded observation or moving detail to appendix with the full ESP table; (ii) the distillation analysis (DeepSeek-R1-7B) — a single-pair comparison the authors themselves label exploratory, plus it appears **twice** in the appendix (C.1 and C.4) in near-identical prose, as does the base-model paragraph (C.1 vs. C.5); (iii) the hard-v3 synthetic slice (N=60, failed QO prerequisite for one model) — adds little beyond what GSM8K/MATH show and supplies a low-N target.

Recommended scope reduction: cut the hard-v3 narrative to one sentence, deduplicate the appendix, and either substantiate or soften the ECR/step-causal claim. These reduce attack surface without touching the core.

## 8) ICLR Formal Scores

- **Soundness: 3/4** — Core causal claims are well-supported by clean within-subject controls; deductions are justified. Held back by protocol heterogeneity in the scale gradient, the underexplained magnitude-correction artifact, and several very-low-baseline cells that complicate interpretation.
- **Presentation: 2/4** — Misplaced sections (Core Experiments 3–4 nested under the protocol section), duplicated appendix subsections, a broken multirow in Table 2, Figure 1 N=100 panels with an N=300 caption (explained only in the schematic caption), and main-text generation-time claims with no visible evidence. Readable prose, but organization is meaningfully below accepted-paper norm.
- **Contribution: 3/4** — A real, previously un-isolated confound with a clean causal identification and an actionable protocol. Novelty is integration-level; the insight is not shocking in retrospect, but the factorial and relocation evidence make it more than "models copy answers."
- **Significance: 3/4** — Directly actionable for the faithfulness/process-supervision community; likely cited as a methodological caveat. Capped by the unproven link to specific published conclusions and by attenuation of the phenomenon at 32B+ (where frontier faithfulness claims live).
- **Overall: 5/10** — Borderline accept. Above the pool mean on experimental rigor; at the poster bar on novelty and below it on presentation. Not a 4 because the core evidence is strong and honest; not a 6 because the prior-work consequence is undemonstrated and the paper needs restructuring.
- **Confidence: 4/5** — Confident in the assessment of the experiments and the literature positioning; residual uncertainty on how the community weights methodological-confound papers and on the exact degree to which prior studies are affected.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5).**

This is a careful, honest, well-powered methodological study identifying a genuine confound in a widely used evaluation paradigm, with a clean within-dataset causal demonstration and an actionable protocol — comfortably above the typical submission on experimental rigor. It is held at the borderline by three factors: the indictment of published work is reconstructed rather than demonstrated, the scale-gradient evidence mixes protocols, and the manuscript has real organizational defects. With a substantiated (or properly re-scoped) prior-work application and a structural cleanup, this is a solid poster; as-is, the accept/reject outcome would legitimately depend on reviewer draw.