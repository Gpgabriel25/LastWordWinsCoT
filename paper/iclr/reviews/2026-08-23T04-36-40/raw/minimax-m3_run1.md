# Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK (Mandatory Check)

**Anonymity violation.** The reproducibility section includes `https://github.com/Gpgabriel25/CoTRationalizattion`, which exposes the author's GitHub username (`Gpgabriel25`). ICLR 2027 strictly enforces double-blind review, and the reviewer instructions explicitly flag "non-anonymous code/repo links" as a desk-reject trigger. This must be fixed regardless of scientific merit. Anonymized link or removed entirely during submission.

**Page-limit risk.** The main text — counting the dense tables, footnote-laden macros, multiple sub-experiments, and long appendices — appears to be at or near the 9-page ceiling. Tables are so macro-heavy that they crowd the page count. Recommend aggressive scope reduction (see §7).

**AI use statement:** Present and acceptable.

**Style files:** ICLR 2027 style used.

---

## 1) Core Thesis & Significance

The central claim is that corruption studies of CoT faithfulness (Lanham 2023, Turpin 2023, Pfau 2024) are confounded by chain format: when a chain ends with an explicit terminal answer statement (e.g., "The answer is X"), positional sensitivity tracks *where the answer text appears*, not *where computation occurs*. The methodological deliverable is a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is genuinely relevant — corruption studies are the primary tool for evaluating CoT faithfulness and underpin process reward models. The novelty is component-level (a specific, identifiable format confound) rather than integration-level; integration-level would be a new evaluation paradigm. A reviewer could summarize the contribution, but the headline framing ("answer text dominates reasoning at 3B–7B") competes awkwardly with the honest report that the effect "approaches zero at 32B," weakening the rhetorical force.

## 2) Technical Soundness

The core experimental designs are reasonable:

- **Within-dataset format ablation** (Section 5): Holding task and examples constant while removing only the terminal answer line is a clean causal test.
- **2×2 factorial** (Section 6): Orthogonal manipulation of reasoning quality and answer-line content is methodologically sound.
- **Conflicting-answer tests** (Section 8): Extraction-invariant and gives a strong primary endpoint.

Issues, classified:

**(a) Fatal / desk-reject level:**
- The GitHub-username leak in the reproducibility URL.

**(b) Significant concerns (decision-relevant but fixable):**
- *Mechanism underdetermination*: The paper honestly concedes the mechanism is unclear (instruction-following? template completion? recency-weighted readout?). Without mechanism, the "confound" framing risks being unfalsifiable — any future model behavior could be reinterpreted as "format effects." A stronger mechanistic test (e.g., logit-lens or attention-patching on the answer-token readout) would substantially strengthen the claim.
- *Scale attenuation*: The same protocol produces FW ≈ 1.00 at 7B and FW ≈ 0.01 at 32B. This is the most honest and informative finding in the paper, but it complicates the headline claim. The paper tries to reconcile ("the protocol remains advisable at every scale") but this softens the contribution.
- *Sample sizes*: Many primary comparisons are at N=60 (Hard-v3), N=100 (GSM8K-v1), N=200 (Phi-3-mini). The strong-effect-size argument (large Δ, low p) holds, but the qualitative claims about "complete override" at 7B rest on a 200-trial CC accuracy of 0.00 — should be replicated at larger N before being stated as a robust finding.
- *Sign-negation artifact*: The 7B models exhibit systematic sign flips (e.g., $-260$ instead of $260$) on a large fraction of trials. The paper applies magnitude correction, but the artifact itself is concerning — it suggests the chains are inducing unexpected behavior. Under strict extraction, FW drops to 0.30; the paper reports magnitude-corrected FW as primary, which inflates the override claim. The fact that conclusions are invariant to extraction policy is a strength, but the artifact itself indicates an issue with the chain-construction protocol that should be flagged more transparently.

**(c) Typical limitations (common in accepted work):**
- Greedy decoding only; temperature sensitivity unexamined.
- Prompt-template sensitivity not tested.
- Multiple-comparison concerns acknowledged but not fully addressed.

## 3) Empirical Rigor

**Strengths:**
- Cross-architecture evidence (Qwen, Phi, Mistral, DeepSeek).
- Cross-scale evidence (3B → 32B).
- Within-subject ablation eliminates per-example confounds.
- Extraction-invariant primary endpoint (CC accuracy).

**Weaknesses:**
- The headline 19× collapse (GSM8K ablation, N=300) is strong; the same ablation at 7B (N=300, full sample) gives "directional under baseline-drop caveat" — the paper labels this honestly but downplays the inconsistency. If the ablation inverts at 7B, the mechanism may be more nuanced than claimed.
- The 2×2 factorial is reported at 3B (N=300/cell) and 8B (N=150/cell). The 3B results are clean (A≈C ≫ B>D); the 8B results are also clean but with smaller gap between conditions.
- Commonsense replication is small (N=150, 3B/7B) and serves mainly as a "natural-language answers also show the effect" check.
- Self-generated chain experiment is at N=300 with 49% generation accuracy, leaving N=147 — power is reduced.

**Overclaiming check:**
- The 7B "CC accuracy = 0.00" claim is technically true but depends on extraction policy; magnitude-corrected results are presented as primary.
- The phrase "near-zero override at 32B" is a fair description; the paper's later statement that "the protocol remains advisable at every scale" partially contradicts the headline.

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers: the experimental substance is comparable to mid-tier accept work (5–6 range). The within-dataset ablation and conflicting-answer tests are methodologically clean. The cross-scale evidence is a genuine strength. However:
- The paper is overextended (too many secondary experiments, several labeled "exploratory" or "preliminary").
- The mechanism question is left open.
- The anonymity violation and scope issues would likely cause two reasonable reviewers to score this 4–5.

At least two reasonable reviewers would likely score this ≥5 (Accept/Poster) *after* fixing the anonymity violation and tightening the scope. As submitted, the paper is borderline.

## 5) Weakest Link Analysis

**Single most decision-flipping issue: the anonymity violation (GitHub URL with username).**

This is a hard desk-reject trigger per ICLR 2027 policy. If fixed, the next most likely decision-flipping issue is *scope*: the paper includes many secondary experiments (Commonsense format ablation, base-vs-instruct comparison, distillation probe, generation-time prefix-branch probes, multi-filler ablations) that dilute the core argument. A tighter paper focused on (i) the within-dataset format ablation, (ii) the 2×2 factorial, (iii) conflicting-answer cross-scale results, and (iv) the protocol would be substantially stronger.

This issue is **addressable in revision** (anonymize the repo; cut secondary experiments; move to appendix).

## 6) Convergence Test

- **As submitted, ≥50% acceptance probability at ICLR?** No. The anonymity violation likely triggers desk-reject. Even setting that aside, the overextended scope and unanswered mechanism question likely push it below the median accept bar.

- **Minimal change to push over the threshold:**
  1. Anonymize the GitHub URL (or remove it entirely from submission).
  2. Cut scope: move all exploratory/preliminary experiments (distillation, base-vs-instruct, multi-filler, generation-time prefix-branch, MATH cross-format, commonsense) to appendix. Keep only the four core experiments in main text.
  3. Add one mechanistic test (logit-lens on the answer-token readout at different positions, or attention-patching from the explicit answer to the final prediction) to address the mechanism question.
  4. Add a 32B-scale comparison on the *standard* format (not just neutral-stripped) to clarify whether the override attenuates purely from scale or because the 32B result was on a different chain format.

## 7) Structural Sharpness & Scope Control

**Content audit:**

- **(a) Strengthens core argument:**
  - Format ablation (within-dataset removal of answer statement)
  - 2×2 factorial at 3B and 8B
  - Conflicting-answer tests at 3B, 7B (multiple families), 14B, 32B
  - Answer-relocation to prefix-context header (EXP-29)
  - Generation-time ECR probe
  - Three-prerequisite protocol
  - Re-analysis of Lanham 2023-style protocol under format control

- **(b) Neutral / could be cut:**
  - Commonsense replication (small N, supplementary evidence)
  - MATH cross-format position control (one model only)
  - Multi-filler ablation
  - Counterbalanced placement analysis (some redundancy with EXP-29)
  - Bidirectional format ablation (Hard-v3)

- **(c) Introduces attack surface / dilutes contribution:**
  - Distillation analysis ("exploratory," "preliminary," single-pair — confounds scale with training distribution)
  - Base-vs-instruct comparison (interesting but orthogonal to main claim)
  - Generation-time prefix-branch probes (interesting but mechanism-agnostic)
  - The recursive nested conditional statements about "if this, then that, except when..." in the 14B / 32B discussion make the paper hard to read

**Scope reduction recommendation:** Cut approximately 40–50% of the appendix material and all exploratory analyses from the main text. A focused 8-page paper with 4 core experiments and a clean protocol section would likely score 5–6.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core experimental designs (within-subject ablation, factorial, conflicting-answer) are sound. Concerns: small N on several primary claims, mechanism underdetermined, sign-negation artifact handling inflates the headline effect size, and 7B full-sample ablation inverts while within-stable subset is used.

- **Presentation (1-4): 2** — Overextended; macros obscure results; tables are dense; 14B analysis is repeated multiple times; "directional under baseline-drop caveat" and similar hedges are honest but distracting. Page limit at risk.

- **Contribution (1-4): 3** — Real methodological contribution (format-confound isolation + three-prerequisite protocol). Within-dataset ablation is a clean causal test. Cross-scale dissociation is novel. But scope dilution and mechanism underdetermination weaken the impact.

- **Significance (1-4): 2** — Important for the specific CoT-eval community; will be cited. But the scale attenuation (near-zero at 32B) limits universality, and the headline finding is somewhat obvious in retrospect ("models attend to explicit answer text"). Not a field-shaping result.

- **Overall (1-10): 4** — Borderline reject. Genuine empirical contribution, but the anonymity violation is a hard desk-reject trigger, the scope is overextended, and the mechanism question is left open. Decision-relevant issues are addressable in revision.

- **Confidence (1-5): 3** — Confident in the desk-reject trigger and scope concerns; less confident on whether the core mechanism finding will hold up under independent mechanistic replication (e.g., logit-lens).

## 9) Final Recommendation

**Borderline Reject (4).**

The paper identifies a genuine and underdiscussed confound in CoT corruption studies, and the within-dataset format ablation is a methodologically clean test. However, the GitHub-username anonymity violation is a clear desk-reject trigger under ICLR 2027 policy. Even setting that aside, the paper is overextended (too many exploratory experiments dilute the core contribution), the mechanism is left underdetermined, and the headline claim is complicated by honest reports of scale attenuation. With the anonymity fixed, scope tightened to 3–4 core experiments, and one mechanistic test added, this would likely move to a 5–6. As submitted, I cannot recommend acceptance.

---

**Summary for authors:**
1. Anonymize the GitHub URL or remove it from submission.
2. Tighten the main text to the 4 core experiments (format ablation, 2×2 factorial, conflicting-answer cross-scale, answer-relocation); move exploratory analyses to appendix.
3. Add a mechanistic test (logit-lens or attention-patching on the explicit answer token) to address the mechanism question.
4. Reframe the scale gradient as a primary contribution rather than an awkward afterthought — the within-family 3B→7B→14B→32B attenuation is genuinely informative and deserves to lead.
5. Run a 32B-scale comparison on the *standard* (non-stripped) GSM8K format to clarify whether override attenuation is scale-driven or format-driven.