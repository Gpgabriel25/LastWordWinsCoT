# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## ⚠ DESK-REJECT RISK ITEMS (Compliance — separate from scientific score)

1. **Anonymity violation (critical):** The Reproducibility section contains a non-anonymous repository link: `https://github.com/Gpgabriel25/CoTRationalizattion`. A personal GitHub username is author-identifying information. ICLR 2027 strictly enforces anonymity on this point; as submitted, this is a desk-reject trigger. The fix is trivial (anonymous link service or "code in supplementary"), but the violation is unambiguous and must be corrected.
2. **Page limit:** I cannot verify the compiled page count from the LaTeX source. The main text carries three tables (one full-width, footnote-dense) and three figures; the authors should confirm ≤9 pages at submission.
3. **AI use statement:** Present. ✓
4. **Style files:** `iclr2027_conference` style used. ✓
5. Minor: `\author{Anonymous authors\ Paper under double-blind review}` uses a `\ ` rather than `\\`, which will render the author block on one line. Cosmetic.

---

## 1) Core Thesis & Significance

The paper argues that corruption-based CoT faithfulness studies (à la Lanham et al., 2023) contain a systematic confound: when gold chains end with an explicit terminal answer statement ("The answer is X"), measured positional sensitivity tracks **where the answer text sits in the chain**, not where computation happens. The authors support this with a within-dataset format ablation (suffix sensitivity collapses ~19× when the answer statement is removed), a 2×2 factorial (answer-line content dominates reasoning correctness), conflicting-answer override experiments across many model families and scales, and placement-relocation controls — culminating in a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is practically relevant: corruption probes underpin a large fraction of CoT-faithfulness and process-supervision evaluation, and GSM8K/MATH-style chains with explicit answer lines are indeed the dominant format. The contribution is integration-level rather than component-level — answer-copying/in-context deference is known (sycophancy literature is cited), but isolating *answer placement* as the driver of *positional corruption conclusions*, with a controlled format intervention, is a genuine and citable methodological finding. A reviewer can summarize the contribution unambiguously, which is a strength.

## 2) Technical Soundness

The experimental logic is sound and unusually well-controlled for this genre. Particular strengths: the within-dataset ablation (same examples, only the answer statement removed), the 2×2 factorial cleanly separating answer-line content from reasoning quality, the relocation/counterbalancing controls with a **neutral-filler recency control** (FW = 0.00 when the suffix contains a content-free sentence — this is the single most convincing control in the paper, disentangling answer *content* from end-of-chain *recency*), and transparent disclosure of the sign-negation extraction artifact with both extraction policies reported.

Issues, classified:

**(a) Fatal flaws:** None in the science. (The anonymity violation is a compliance fatal flaw, addressed above.)

**(b) Significant concerns:**
- **Headline claim (iv) is unsupported in the provided manuscript.** The abstract and contributions assert "generation is step-causal (ECR < 5%)," but §5.2 is two sentences with no table, figure, or definition of ECR. The macros (`\GENPBECR`, `\ESPACC*`) are defined but never used in the text. As presented, one of four advertised contributions has no visible evidence. Either the data must move into the main text or the claim must be dropped.
- **Abstract/intro factual imprecision:** "CC accuracy drops to ≤ 0.02 across five architecture families at 7B (N=500)." Counting Table 3: CC ≤ 0.02 holds for Phi-3-mini (3.8B, N=200), Qwen-7B (N=200), Mistral-7B (N=500), and DeepSeek-R1-Distill-7B (N=100) — four families, only three at 7B, and N=500 applies to just two of them. This is a checkable inaccuracy in the paper's most visible real estate.
- **The 19× headline mixes conditions.** It compares the original-format Δ (N=100) to the stripped-format Δ (N=300), and the teaser figure caption says "N=300" while its panels say "N=100." The appendix numbers do support the ratio, and the 3B case is clean (baseline preserved at 0.96), but the presentation invites a "gotcha" objection. The 7B version of the ablation is genuinely messier (neutral-stripped baseline drops 0.606→0.273, floor effects; suffix Δ is *positive* +0.117), which the authors handle honestly via the within-stable N=76 comparison (9.3×) — but readers must dig to learn the flagship 19× is the clean case and 7B is qualified.

**(c) Typical limitations:** 100% corruption of all steps in a region is aggressive and differs from partial-tampering protocols; the "published-style protocol" replication uses the authors' own data/models rather than Lanham et al.'s (disclosed); greedy decoding only; single benchmark family dominates (GSM8K), with MATH (N=100, one model) and commonsense (N=150) as thinner replications.

## 3) Empirical Rigor

Experiments are extensive and mostly sufficient. The convergent evidence stack (ablation + factorial + override + relocation + filler + counterbalancing + self-generated chains + base-model comparison + extraction robustness) is well above the norm for accepted ICLR empirical papers. Statistics are handled with above-average care: pre-specified endpoint hierarchy, exact paired tests, bootstrap CIs, explicit "directional vs. confirmatory" labeling, QO-conditioning analysis for the 32B case, and honest treatment of the baseline-drop caveat.

Weak spots:
- **Protocol-variant sprawl.** GSM8K-v1, v2, "strong-suffix," "stripped-v1," and "neutral-stripped-v1" coexist, with different N per cell, and the main-text tables mix them (Table 2 alone spans five formats). The "protocol-uniform primary evidence set" apparatus in the appendix is a valiant and largely successful attempt to manage this, but it also reveals that the experimental grid grew incrementally rather than being the pre-registered grid the "pre-specified" framing implies.
- **Interpretive gap on the normative question:** when a model consumes a chain that states "The answer is 520" and repeats 520, calling this "override" presupposes that consumption *should* re-derive rather than read. The paper is careful to frame this as a confound for corruption-study interpretation (correct), but a paragraph on why answer-following is a *problem* for the faithfulness inference — rather than correct task behavior — would preempt an obvious objection.
- **Stripped-format anomalies underdiscussed:** Phi-3-mini stripped suffix *improves* accuracy (+0.12, p=0.012), consistent with placeholder suppression; this supports the content story but deserves main-text discussion.
- No comparison against any closed/frontier model; given the finding vanishes at 32B, the practical bite for frontier-scale faithfulness studies is an open question the authors scope around honestly.

## 4) Competitive Realism Check (Calibrated)

Relative to accepted ICLR posters: the experimental control breadth here is in the top decile — relocation controls, neutral-filler recency controls, extraction-robustness side-by-sides, and base-model confound tests are things many accepted papers simply omit. The writing organization is below average (see §7). The core finding is clean, memorable, and immediately actionable by anyone running corruption studies. Two reasonable reviewers scoring ≥5: yes, I would expect most reviewers to land at 5–7 on the science. The weaknesses (presentation sprawl, unsupported ECR claim, abstract imprecision) are worse than average but all fixable, and none undermine the central result.

## 5) Weakest Link Analysis

The scientific weakest link is the **unsupported ECR claim** (contribution iv): an abstract-level assertion with zero supporting evidence visible in the manuscript. It is *addressable in revision* (the data evidently exists; the macros are defined) — either present it or cut it. The compliance weakest link (anonymous-link violation) is fatal-as-submitted but trivially fixable. Neither is fundamental to the core finding, which rests on the ablation/factorial/override triad that is fully presented. Barring the compliance issue, the decision is **decision-stable** on the science.

## 6) Convergence Test

- With no further changes: **the anonymity violation alone likely causes desk-rejection** under ICLR 2027 rules, irrespective of scientific merit. Setting compliance aside, the science as-is has roughly a 55–65% acceptance chance (borderline-to-clear accept; the unsupported ECR claim and presentation sprawl would cost it with at least one reviewer per panel).
- Minimal changes to clear the bar comfortably: (1) anonymize the repository link; (2) either move the ECR/generation-time probe data into the main text with a defined metric or remove claim (iv) from the abstract; (3) fix the "five families at 7B, N=500" sentence; (4) reconcile the teaser figure's N=100/N=300 labeling. All are evidence/presentation fixes, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound) and it is well centered — but the manuscript is **overloaded**. Content audit:
- **(a) Strengthens:** format ablation; 2×2 factorial; conflicting-answer override; relocation + counterbalanced + neutral-filler controls; extraction robustness; base-model comparison; prior-protocol re-analysis; three-prerequisite protocol.
- **(b) Neutral:** self-generated chains; commonsense replication; MATH replication; scale gradient (arguably strengthens, but consumes enormous space relative to its role — the 32B vanishing point actually *bounds* significance).
- **(c) New attack surface:** the distillation analysis (explicitly labeled exploratory, conflating scale with training distribution) and the sprawling multi-protocol appendix narrative. The paper repeatedly signals its own epistemic bookkeeping ("directional under baseline-drop caveat," "treated as exploratory") in ways that are honest but expose revision-history scaffolding.
- **Structural defect:** Core Experiments 3 and 4 are *nested inside* the protocol section (§7.2–7.3), and the format ablation's results appear in §6.3 under the factorial's heading. Reorganize as: Intro → Setup → Exp 1 (ablation) → Exp 2 (factorial) → Exp 3 (override) → Exp 4 (placement) → protocol → re-analysis. The protocol variant zoo (v1/v2/strong-suffix/two stripped variants) should be consolidated into one definitional table.

## 8) ICLR Formal Scores

- **Soundness: 3/4.** Core experiments are correct, well-controlled, and statistically careful; artifacts disclosed and robustness-checked. Held back from 4 by the unsupported ECR claim in the abstract and factual imprecision in the abstract/intro family-count claim.
- **Presentation: 2/4.** The central message is clear, but the organization is genuinely confusing (nested experiments, split ablation, five format variants, ten footnote markers on one table, N mismatches between figure panels and captions), and a headline contribution lacks main-text evidence.
- **Contribution: 3/4.** A real, previously under-isolated methodological confound with a clean causal demonstration and an actionable protocol; components (answer-copying, positional effects) are individually known, so this is integration-level novelty done well.
- **Significance: 3/4.** Directly decision-relevant for anyone running corruption-based faithfulness evaluations on open-weight models ≤14B; the memorable "suffix sensitivity is answer placement" finding will be cited. Dampened by the honest finding that the effect vanishes at 32B, limiting relevance to frontier-scale studies.
- **Overall: 6/10.** Clear accept on scientific merit — comfortably above the poster mean (5.35) on experimental substance and practical utility, below the strong-accept tier due to presentation quality and the unsupported sub-claim. The desk-reject compliance violation must be fixed for this score to be actionable.
- **Confidence: 4/5.** Confident in the assessment of the experimental logic and compliance issues; I may be under-weighting novelty disputes with reviewers more deeply familiar with the Lanham et al. original analyses.

## 9) Final Recommendation (Venue-Calibrated)

**Accept (6), conditional on fixing the anonymity violation, which as-submitted is a desk-reject trigger.**

This is the rare empirical-methodology paper whose experimental controls exceed the venue norm: within-dataset format ablation, a factorial separation of answer text from reasoning, relocation and neutral-filler recency controls, and extraction-robustness checks collectively make the confound claim hard to dispute. The manuscript's liabilities — a missing piece of evidence for one abstract claim, factual looseness in the abstract, and organizational sprawl accumulated across many protocol variants — are all addressable in revision and do not touch the central result, which the community running corruption-based faithfulness evaluations will immediately need to react to.