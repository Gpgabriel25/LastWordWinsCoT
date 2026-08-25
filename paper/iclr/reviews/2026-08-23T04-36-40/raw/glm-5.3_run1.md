# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## ⚠ DESK-REJECT RISK ITEMS (Compliance, separate from scientific score)

1. **Anonymity — VIOLATION LIKELY.** The Reproducibility statement contains a non-anonymous repository link: `https://github.com/Gpgabriel25/CoTRationalizattion`. This exposes a GitHub username and is exactly the class of link ICLR 2027 desk-rejects on. This must be replaced with an anonymized link (e.g., an anonymous repository service) before/at submission. **This is the single most urgent fix; it is trivially addressable but non-negotiable.**
2. **Page limit:** Cannot be verified from the LaTeX source alone. Main-text content volume appears plausible for ≤9 pages, but I cannot confirm the compiled length. Please verify.
3. **AI use statement:** Present. ✓
4. **Style files:** `iclr2027_conference` is loaded via `\usepackage` with the `article` class, consistent with official ICLR usage. ✓ (Minor: the `\author{Anonymous authors\ ...}` line contains a stray `\` that will render incorrectly.)

---

## 1) Core Thesis & Significance

The paper argues that corruption studies — the standard tool for probing whether CoT steps are computationally meaningful — are confounded when chains end with explicit answer statements ("The answer is X"): positional sensitivity then tracks *where the answer text sits*, not where computation occurs. The authors isolate this via a within-dataset format ablation (removing only the answer statement collapses suffix sensitivity ~19× at 3B), a 2×2 factorial crossing reasoning correctness with answer-line content, conflicting-answer override experiments across model families and scales, and answer-relocation/neutral-filler controls, then propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is practically relevant: faithfulness evaluation and process supervision are active areas, and if the confound is real, published positional conclusions are partially artifactual. Novelty is **component-level rather than discovery-level**: the underlying phenomenon (models defer to explicit answers in context; sycophancy) is known — the paper cites the relevant literature itself. The advance is the *systematic isolation* of this phenomenon as a methodological confound in corruption protocols, with an unusually thorough control battery. The contribution is unambiguously summarizable, which is a strength.

## 2) Technical Soundness

The core experimental logic is sound, and the within-subject matched-example designs are appropriate. I found no fatal flaw in the central claim. However, there are several decision-relevant issues:

**(b) Significant concerns (fixable):**

- **Factual misstatements in the abstract.** "At 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)": at 7B the paper tests Qwen2.5-7B, Mistral-7B, and DeepSeek-R1-Distill-7B (which is Qwen-architecture) — and N=500 applies only to Mistral. §7.2's own text says "three architecture families." The abstract's "attenuation at 14B (p<10^-8)" cites the p-value for Phi-4's FW being *above zero* (persistence), not for attenuation relative to 7B. These are claim-evidence misalignments, not hedging problems.
- **The ECR claim is unsupported in the main text.** Contribution (iv) and the abstract assert "generation is step-causal (ECR < 5%)," but §7.4 ("Generation-Time Evidence") is a three-sentence stub with no numbers, table, or figure. Per venue norms, core evidence must live in the main text. Either present the early-commitment data or remove the claim.
- **Inconsistent extraction policy across the paper's own tables.** Qwen-7B standard-chain accuracy on GSM8K-v1 appears as 0.606 (Table 2, N=1000, presumably strict extraction) and 0.990 (EXP-28A, magnitude-corrected). Given the disclosed sign-negation artifact (34% of SC outputs sign-flipped), which extraction policy each table uses must be stated per row; the current mixing invites invalid cross-row comparison.
- **Post-hoc conditioning for the 7B ablation.** The 7B "9.3× attenuation" rests on a "within-stable" N=76 subset; the full-sample neutral-stripped result is a suffix *improvement* (+0.117) under a baseline drop to 0.273. The authors are candid about this, but the 7B format-ablation leg is clearly the weakest of the scale replications; the 3B (N=300) and MATH replications carry the claim.
- **Selective factorial margins.** "Reasoning matters far less (Δacc ≈ 0.01–0.05)" reports only the A−C margin; the B−D margin is 0.38 (3B) and 0.31 (8B) — meaningful partial protection that the paper's own next paragraph acknowledges. The stated range understates the reasoning effect.

**(c) Typical limitations:** greedy decoding only; single prompt template; N=100 cells in the scale gradient; protocol heterogeneity across experimental branches (v1/v2/strong-suffix/neutral-stripped), which the authors handle with an honest "protocol-uniform primary evidence set" but which still permeates the main tables; the sign-negation artifact itself (disclosed, with extraction-invariance demonstrated for the key endpoint — this is good practice).

## 3) Empirical Rigor

**Strengths (above the typical accepted-paper standard):** The control battery is genuinely thorough: neutral-filler suffix control (0/100 follow-wrong, cleanly separating answer *content* from end-of-chain *recency*); answer relocation to a prefix header; counterbalanced placement across prefix/middle/suffix; extraction-robustness analysis showing the CC-collapse is invariant to extraction policy; base-model comparison ruling out instruction tuning as the driver; self-generated-chain experiment ruling out chain-provenance artifacts; commonsense replication with text answers ruling out digit-matching; MATH cross-format replication. The factorial design (reasoning × answer-line) is elegant and the result — Condition C (corrupted reasoning + correct answer line) at 0.95/0.987 vs. Condition B (correct reasoning + wrong answer line) at 0.40/0.353 — is a striking, memorable quantification.

**Gaps:**

- **Overclaiming check:** The section titled "Application to Prior Work: Protocol Re-Analysis" does not re-analyze any published result — it re-implements a "published-style" protocol on the authors' own data (the footnote admits no access to original code/data). The demonstration that format control reverses the positional conclusion is valuable, but the section title and implication that prior published conclusions are thereby invalidated exceed what is shown. Which specific published findings are affected (e.g., Lanham et al.'s truncation vs. corruption results, and their chain formats) deserves a careful, hedged treatment.
- Table 2 (format ablation) mixes four formats, per-row Ns of 100–1000, two stripped variants ("verify" vs. "neutral-stripped"), and eight footnote markers; it is nearly unparseable. Phi-3-mini's stripped-format rows show corruption *improving* accuracy (+0.12 suffix, p=0.012), footnoted as "corruption removes suppressive placeholder signal" with no further analysis — this sign-flip anomaly is glossed over and suggests the placeholder manipulation has its own side effects.
- Qwen3-8B and Qwen-32B appear in the stripped-format rows without a matched original-format positional sweep in the main text, so the cross-scale replication of the 19× collapse is incomplete as presented (the 14B 8.5× ratio is shown for both formats; good).
- The scale-attenuation narrative ("monotonically decreasing gradient... now established") is thinner than claimed: the within-family 14B step is non-significant, the 14B evidence is a cross-family Phi-4 comparison, and Qwen3-14B shows FW=0.48 — not obviously "attenuated" relative to Qwen3-8B's 0.73. The three-stage dissociation is a plausible and interesting story, but it should be presented as such.

## 4) Competitive Realism Check (Calibrated)

Relative to the accepted-poster population (mean 5.35): the experimental substance — clean causal isolation of a mechanism, large effects with tight CIs, extensive controls, multiple families/scales/tasks — is comfortably above the acceptance variance. The presentation is below the typical accepted-paper standard (see §7). The most likely reviewer objections are "isn't this just known sycophancy/answer-copying?" (partially answerable: the paper's contribution is the methodological consequence, which is genuinely new as far as I know) and the compliance/presentation issues. I would expect at least two reasonable reviewers to score ≥5, with the experimental thoroughness being the deciding factor in its favor.

## 5) Weakest Link Analysis

The weakest link is **claim–evidence alignment and presentation**, concentrated in: (i) the unsupported ECR claim, (ii) the abstract's factual misstatements about the scale/family evidence, and (iii) protocol- and extraction-heterogeneous main tables. None of these undermine the central 3B–8B result, which is fully supported in the main text. This is **addressable in revision** — none of it is fundamental. The anonymity link is a compliance issue that is trivially fixable but currently disqualifying as submitted. Absent these fixes, the decision is at genuine risk; with them, the core paper is decision-stable.

## 6) Convergence Test (Minimal-Change Threshold)

As submitted (with the non-anonymous link), the paper is at desk-reject risk regardless of merit. Ignoring the compliance issue and evaluating science alone: as-is, I estimate roughly a coin-flip (≈50%) at the poster tier, dragged down by presentation and overclaims rather than by weak evidence.

**Minimal changes to push it clearly over the threshold (all evidence-based, not editorial polish):**
1. Anonymize the repository link (mandatory).
2. Add the ECR/generation-time numbers and a small table or figure to the main text, or delete the claim from the abstract and contribution list.
3. Correct the abstract's "five families at 7B (N=500)" and the misattributed 14B p-value; temper "monotonically decreasing gradient... established" to match the evidence.
4. State the extraction policy per row in Tables 2–3, and either annotate protocol variants or restrict cross-model tables to protocol-uniform runs (the appendix already contains the material for the latter).
5. Reorder the experiment sections into a coherent sequence (see §7).

## 7) Structural Sharpness & Scope Control

The paper *is* centered on one dominant contribution — the format confound — which is a strength. But the execution is scattered:

- **(a) Strengthens the core:** format ablation (3B, N=300) + MATH replication; 2×2 factorial; conflicting-answer override with relocation and neutral-filler controls; the three-prerequisite protocol.
- **(b) Neutral:** commonsense replication; self-generated-chain experiment; extraction-robustness appendix.
- **(c) New attack surface:** the sprawling scale-attenuation narrative (v1/v2/EXP-28A/EXP-30/EXP-31/EXP-36/EXP-37 branching), the distillation analysis (self-labeled exploratory), the base-model comparison, and the within-stable subset analysis — each adds protocol heterogeneity the paper must then defend against, and the EXP-IDs leaking into prose make the paper read like a lab notebook.

**Recommended scope reduction:** present exactly four pillars in the main text (ablation, factorial, conflicting-answer, relocation/filler controls) in that order; compress the scale story into one figure restricted to protocol-uniform GSM8K-v1 runs with the mixed-protocol results explicitly demoted to supporting replications in the appendix; move distillation and base-model analyses fully to the appendix. Fix the section ordering — "Core Experiment 1" currently contains no results (they appear two sections later, after the factorial), and "Core Experiment 3" is nested inside the protocol section. These changes would raise acceptance probability substantially at no evidentiary cost.

## 8) ICLR Formal Scores

- **Soundness (3/4):** The core experiments are correctly designed and analyzed, with above-average statistical hygiene (pre-specified endpoint hierarchy, paired exact tests, extraction-invariance checks). Scored 3 rather than 4 due to abstract-level factual misstatements, the unsupported ECR claim, inconsistent extraction policies across tables, and the post-hoc within-stable subset for the 7B ablation.
- **Presentation (2/4):** The paper is disorganized: results sections out of order, a stub section carrying an abstract-level claim, footnote-overloaded heterogeneous tables, and internal inconsistencies (e.g., "three families" in text vs. "five families" in the abstract; a teaser figure whose sub-table labels N=100 while the caption says N=300). Reproduction detail is otherwise largely sufficient.
- **Contribution (3/4):** A genuinely useful methodological isolation: the format ablation is a clean causal intervention, the factorial quantifies answer-line dominance memorably, and the three-prerequisite protocol is actionable. Not a 4 because the underlying answer-copying/sycophancy phenomenon is known; the novelty is in the framing and isolation.
- **Significance (3/4):** Faithfulness and process-supervision evaluations are widely used; if the confound holds (and at 3B–8B the evidence is convincing), practitioners should change their protocols. The "last word wins" finding is memorable and citable. Not a 4 because the effect is established primarily at small/mid scales with attenuation at larger scales, limiting generality of the strong version of the claim.
- **Overall (6/10):** Clear accept territory on experimental substance — strong controlled ablations, large replicated effects, real tasks — held back from 7 by presentation quality and claim–evidence misalignment, both addressable. The compliance issue (anonymity) must be fixed but does not reflect on the science.
- **Confidence (4/5):** I read the manuscript closely and verified the internal consistency of most headline numbers; I cannot verify compiled page count, the referenced figures, or the supplementary checklist, and my knowledge of the very latest faithfulness-evaluation literature is not exhaustive.

## 9) Final Recommendation

**ICLR: Accept (6)** — realistically, poster tier contingent on the authors fixing the anonymity violation and the claim–evidence misalignments in rebuttal/camera-ready.

The paper identifies a real, actionable confound and isolates it with a control battery well above the typical accepted-paper standard; its weaknesses — disorganized presentation, protocol heterogeneity, and several abstract-level overclaims — are serious but revision-addressable and do not undermine the central result. If the authors restructure around the four core experiments, align the abstract with the presented evidence, and anonymize the repository, this is a solid contribution that the faithfulness-evaluation community would use.