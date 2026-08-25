# Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ Desk-Reject Compliance Check

- **Anonymity**: Properly anonymized. Author block reads "Anonymous authors, Paper under double-blind review." No author-identifying info detected in main text or supplementary. ✓
- **Page limit**: Main text appears to fit within the 9-page limit; the appendix is appropriately separated. ✓
- **AI use statement**: Present (does not count toward page limit). ✓
- **Style files**: Uses `iclr2027_conference`. ✓

No desk-reject risk identified.

---

## 1) Core Thesis & Significance

The paper identifies a format confound in CoT corruption studies: for the dominant benchmark format where chains end with explicit terminal answer statements ("The answer is X"), positional corruption effects track *where the answer text appears*, not *where computation occurs*. The authors propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a minimal standard.

The problem is highly relevant — CoT corruption studies (Lanham 2023, Turpin 2023, Pfau 2024) are the primary empirical tool for evaluating reasoning faithfulness and underpin process reward models (Lightman 2023). The contribution is integration-level: the individual components (format manipulation, conflicting-answer tests, factorial designs) are not new, but their synthesis to isolate this specific confound is novel. A reviewer could unambiguously summarize the core finding.

---

## 2) Technical Soundness

The experimental designs are sound and the statistical analyses are appropriate:

- **Within-dataset format ablation** is causally clean — same examples, same model, only the answer statement removed.
- **2×2 factorial** orthogonalizes reasoning correctness from answer-line content, a strong design choice.
- **Conflicting-answer test** is properly described as "extraction-invariant" — Appendix §extraction carefully addresses the 7B sign-negation artifact with strict vs. magnitude-corrected policies.
- **Paired sign tests + bootstrap CIs** are appropriate for the matched designs.

Issues:
- **(c) Typical limitation**: Many cells use N=100–300, which is standard for benchmark evaluations but constrains statistical power for subtle effects. The authors appropriately label weaker effects as "directional."
- **(c) Typical limitation**: The "directional under baseline-drop caveat" annotation on Qwen 2.5-7B neutral-stripped results ($N{=}300$ inverts from $-0.643$ to $+0.117$) is honest but indicates the finding is not as crisp as the 3B 19× collapse.
- **(b) Significant concern**: The 14B cross-family evidence (Phi-4 14B, FW=0.300) is the load-bearing 14B evidence, but uses different family than the within-family scale gradient (Qwen 2.5). The protocol-uniform Qwen 2.5-14B result is non-significant ($p{=}0.384$), which the authors acknowledge. This is honestly disclosed but weakens any "monotonic gradient" claim.

No fatal flaws.

---

## 3) Empirical Rigor

**Strengths:**
- Multi-family, multi-scale, multi-task design (GSM8K, MATH, commonsense; 3B–32B; 5+ model families including Qwen, Phi, Mistral, DeepSeek-R1).
- Question-only baseline consistently included; multiple-comparison awareness (Bonferroni notes).
- Within-example controls (same examples, same reasoning body, only answer position changes).
- Sign-negation artifact at 7B handled transparently with extraction-robustness table.
- Generation-time probes (ECR < 5%) bound the interpretation to consumption-vs-generation dissociation.

**Limitations:**
- Some primary claims rest on N=100 (e.g., 7B GSM8K-v1 main conflicting-answer run); the magnitude-corrected FW=1.00 result is striking enough that statistical power is not the binding constraint, but effect-size uncertainty is non-trivial at smaller N.
- The 8.5× ratio at 14B is reported with appropriate caveats but is the weakest of the cross-scale comparisons.
- The commonsense replication (N=150) is a good additional generalization check, but spans only one model scale (3B and 7B).

**Overclaiming check:** The abstract's "≤0.02 across five architecture families" is supported for 7B; the scale-attenuation claim is honest about the 32B behavior; the 19× collapse is the within-dataset 3B result. Claims are appropriately calibrated.

---

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers:
- ✓ Multi-model, multi-benchmark evaluation
- ✓ Pre-specified experimental hierarchy (H1/H2/H3) — though presented somewhat post-hoc in the writing
- ✓ Statistical rigor with confidence intervals and paired tests
- ✓ Concrete actionable deliverable (three-prerequisite protocol)
- ✓ Honest treatment of weaker findings ("directional," "exploratory")

The breadth of evidence (9+ model configurations, multiple tasks, generation-time probes, self-generated chains, base model comparison, commonsense replication) is substantial — perhaps slightly overextended, but the through-line (format confound → protocol) is clear.

Two reasonable reviewers would likely score this ≥5. The mechanism question remains open but is acknowledged.

---

## 5) Weakest Link Analysis

**Single most decision-relevant issue:** The exact mechanism — instruction-following, template completion, or recency-weighted readout — is explicitly left unresolved. The paper is honest about this, but a critical reviewer could argue that without a mechanistic account, the practical protocol recommendation (three-prerequisites) is the primary deliverable, and this contribution is more methodological than conceptual.

This is **addressable in revision** via additional mechanistic probes (e.g., logit-lens analysis of answer-position attention, instruction-tuned vs. base model mechanism decomposition — though the latter is partially addressed). It is unlikely to flip the decision.

---

## 6) Convergence Test

**If the authors made no further changes: ≥50% acceptance chance?** Yes — likely 60–70%. The paper has substantial empirical evidence, clear methodology, honest limitations, and an actionable deliverable.

**Minimal change to push higher:**
- Tighten the scale-gradient narrative: either elevate it as a central finding (with appropriate caveats about protocol-uniformity) or treat it as supplementary.
- Provide a single consolidated "main result" table instead of relying on macros scattered throughout.
- Reduce exploratory sections (distillation analysis as exploratory, base model comparison) to appendix or de-emphasize in main text.

---

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound → three-prerequisite protocol), which is good.

Content analysis:
- **(a) Strengthens**: Format ablation, conflicting-answer experiments, three-prerequisite protocol, application-to-prior-work re-analysis.
- **(b) Neutral**: Generation-time probes, commonsense replication.
- **(c) Introduces attack surface**: 
  - Slice development narrative (Appendix §dev) — too much process detail.
  - Distillation analysis — explicitly labeled exploratory, but invites "is this just a different training distribution?" critique.
  - Base model comparison — useful but adds new claim surface (RLHF confound test).
  - Multiple 14B/32B scale points — accumulates complexity.

**Scope reduction recommendation:** Move slice development narrative to supplementary; reduce the distillation and base-model sections to single paragraphs in the appendix. Consolidate scale-gradient discussion into a single, well-labeled table/figure.

---

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Methodology is sound; experiments use proper controls (QO baseline, matched within-subject designs, extraction-robustness). The 14B evidence being driven by cross-family Phi-4 replication is the main weakness.

- **Presentation (1-4): 3** — Generally clear; abstract is informative; structure follows logically. Tables are dense but informative. The macro-heavy preamble is unusual for camera-ready but acceptable for submission with tracked values. Some redundancy across main text and appendix.

- **Contribution (1-4): 3** — Identifies a previously undocumented confound with concrete actionable deliverable. The 19× collapse and three-prerequisite protocol are clear contributions. Not a top-2% contribution (would need broader mechanistic insight), but solid.

- **Significance (1-4): 3** — Methodological contribution to active area (CoT faithfulness, process supervision). Likely to be cited by practitioners doing corruption studies. Scale-gradient finding is novel and informative. "Holy shit" factor is moderate — the confound is somewhat expected in hindsight, but the empirical isolation is valuable.

- **Overall (1-10): 6** — Clear accept. Comfortably above poster mean (5.35). Strong empirical evidence, honest limitations, actionable deliverable. Not Oral-tier because: (i) mechanism remains unresolved, (ii) the contribution is methodological rather than conceptual, (iii) the paper is slightly overextended across many configurations.

- **Confidence (1-5): 4** — Confident in the assessment. The empirical claims are well-supported and the limitations are honestly disclosed.

---

## 9) Final Recommendation

**ICLR: Accept (6)**

This paper makes a clear empirical contribution to a high-relevance research area. The format confound is convincingly demonstrated across multiple model families, scales, and tasks using appropriate experimental designs. The three-prerequisite protocol is a concrete, actionable deliverable that the community can adopt. The scale-dependent attenuation (3B–7B strong, 14B partial, 32B near-zero) is an interesting secondary finding that adds nuance. The mechanism remains open, and the paper could be tightened in scope, but these are typical limitations of solid methodological work. Recommendation: clear accept.