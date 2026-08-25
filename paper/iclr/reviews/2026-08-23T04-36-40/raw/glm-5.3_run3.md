# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK (Procedural, separate from scientific score)

1. **Anonymity violation (likely fatal if uncorrected):** The Reproducibility section links to `https://github.com/Gpgabriel25/CoTRationalizattion` — a **non-anonymous repository link containing a personal username**. ICLR 2027 strictly desk-rejects for this. The link must be removed or replaced with an anonymized repository before/upon submission.
2. **Page limit:** Cannot verify from LaTeX source alone. The main text carries two full-page tables plus many sections; authors should confirm ≤9 pages excluding references/appendix.
3. **AI use statement:** Present. ✔
4. **Style files:** `iclr2027_conference` style is used. ✔ (Cannot fully verify compilation compliance.)

---

## 1) Core Thesis & Significance

The paper argues that corruption studies of CoT faithfulness — where reasoning steps are replaced with errors and accuracy drops measured positionally — are confounded when chains end with explicit terminal answer statements ("The answer is X"): the measured "positional importance" tracks **where the answer text sits**, not where computation occurs. Evidence: a within-dataset format ablation (removing only the answer statement collapses suffix sensitivity ~19× at 3B), a 2×2 factorial (answer-line content dominates reasoning correctness), conflicting-answer override experiments across many models, and answer-relocation controls. The deliverable is a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is practically relevant: corruption-style analyses underpin faithfulness evaluation and process reward model credit assignment, and the confound is demonstrated convincingly at 3B–14B open-weight scales where most replication work happens. Novelty is **component-level**: the constituent observations (models copy asserted answers from context; sycophancy; post-hoc answer leakage) are known — the cited Sharma et al. and Perez et al. lines cover much of the behavioral territory — but the *measurement-artifact framing for positional corruption studies*, plus the relocation/neutral-filler causal battery, is a genuinely useful re-packaging. The contribution is summarizable in one sentence, which is a strength.

## 2) Technical Soundness

The core 3B experiments are sound and well-controlled. However, there are decision-relevant bookkeeping problems in headline claims:

**(a) Fatal flaws:** None in the core experimental logic — but the desk-reject anonymity item is procedurally fatal if not fixed.

**(b) Significant concerns (fixable, decision-relevant):**

- **The abstract's central quantitative claim is contradicted by the paper's own Table 2.** The abstract states: "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)." Table 2 shows CC ≤ 0.02 for only **three** models at 7B (Qwen-7B 0.00, Mistral-7B 0.02, DeepSeek-R1-Distill-7B 0.02 — and the last is a fine-tune of a Qwen model, so counting it as a separate "architecture family" is inaccurate). Meanwhile Qwen-3B CC=0.28, Phi-4-14B CC=0.39, Qwen3-8B CC=0.27, Qwen3-14B CC=0.52. "N=500" applies only to the Mistral row. §6.1 internally says "three architecture families," contradicting the abstract's five. This is not hedging imprecision; it is a factual misstatement of the paper's own evidence.
- **Exhibit-level numeric inconsistencies.** Figure 1's right panel (baseline 1.000, prefix .960, middle .930, suffix .950; panels labeled N=100) does not match Table 3's GSM8K-stripped 3B row (0.960/0.943/0.897/0.920), the appendix stats table (Δsuffix = −0.040), or the caption (N=300, Δ = −0.040). At least one exhibit is stale.
- **Protocol variants are never defined in the main text.** GSM8K-v1 vs. GSM8K-v2 vs. "strong-suffix" vs. "neutral-stripped" are load-bearing distinctions (the headline CC≤0.02 numbers come from the v2 strong-suffix branch), yet no construction details appear in the main text. Worse, Table 2 mixes branches silently: Qwen-7B shows CC=0.00 on v2-strong-suffix (N=200) but CC=0.41 on protocol-uniform v1 (N=100, Appendix). The appendix is honest about this heterogeneity, but the main-text table presents the strongest branch without disclosure.
- **Post-hoc adjudication between conflicting branches.** The Qwen-14B v2 result (FW=0.175, *below* its QO of 0.205) is dismissed as "a confounded reading due to format differences" in favor of the v1 run. The reasoning (protocol uniformity) is defensible, but selecting the favorable branch after seeing results is exactly the practice the paper's "pre-specified hierarchy" language is meant to preclude.
- **The "published-style protocol" re-analysis overstates equivalence to Lanham et al. (2023).** Lanham et al. corrupt/truncate the *model's own generated CoT during generation*; this paper's design presents *pre-written gold chains for consumption*. The footnote acknowledges differences in data/models but not this deeper setup mismatch. The demonstration that a 3B model's positional conclusions reverse under format control is valid; calling it a replication of the published protocol is not.

**(c) Typical limitations (common in accepted work):** greedy decoding only; single prompt template; behavioral-only mechanistic evidence; ECR<5% is a weak basis for "generation is step-causal"; N=100 at some scale points. The sign-negation artifact at 7B is handled credibly — the CC=0.00 invariance to extraction policy is a genuinely good argument.

## 3) Empirical Rigor

**Strengths (well above median for this venue):**
- The within-dataset format ablation (same examples, same model, only the answer statement removed) is a clean design, and the ~19× suffix-sensitivity collapse at 3B is striking.
- The 2×2 factorial (A≈C ≫ B>D at both 3B and 8B) directly separates answer-line content from reasoning quality.
- The relocation + neutral-filler control is excellent: conflicting suffix FW=0.32 vs. neutral-filler suffix FW=0.00 on matched examples isolates answer *content at the readout position* from recency — this is the single most convincing experiment in the paper.
- Base-vs-instruct comparison (FW 0.90 vs. 0.59) rules out RLHF as the cause; self-generated-chain experiment rules out chain provenance; commonsense replication with text answers rules out digit copying. This is a serious controls battery.

**Weaknesses:**
- **The scale story partially undercuts the headline framing.** At 32B both override (FW=0.01) and format-determination (max |Δ|=0.02) essentially vanish. The confound is therefore strongest precisely where published corruption studies were *least* conducted (small open models), and weakest where they were most conducted (frontier-scale models). The paper is honest about this ("remains advisable at every scale"), but "a systematic confound in corruption studies" as a title-level claim should be more prominently scoped.
- The 7B format ablation is much weaker than the 3B one: the neutral-stripped baseline collapses to 0.273 (vs. 0.606 original), a floor effect the paper itself flags as "directional."
- Trade-offs and effect attenuation are quantified carefully (Wilson CIs, QO-conditioned analysis at 32B) — this is good practice and I credit it.

**Overclaiming check:** The abstract's "five families ≤0.02" claim (see §2) clearly exceeds the presented evidence and is the one flagrant instance. Other claims (19× collapse, ECR<5%, reversal of positional conclusions at 3B) are supported.

## 4) Competitive Realism Check

Compared to typical accepted ICLR posters: the experimental breadth (9 models, 3 task families, 6+ distinct control designs) is **above** the accepted-poster median, and the causal identification at 3B is genuinely strong. The weaknesses — claims/evidence mismatches in headline exhibits, undefined protocol variants, fragmented writing — are **worse than average** for accepted work but are all fixable in revision. I would expect reviewer scores to split in the 4–6 range, with at least two reasonable reviewers at ≥5 based on the strength of the relocation/factorial/neutral-filler experiments. The paper does not need SOTA dominance; it needs internal consistency.

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is the **combination of abstract-level overclaiming and exhibit-level numeric inconsistency** (abstract "five families ≤0.02" vs. Table 2; Figure 1 vs. Table 3). A reviewer who catches either will lose trust in the rest of the numbers, and this paper lives on its numbers.

- **Addressable in revision:** Yes, entirely — these are reporting errors, not experimental ones.
- **Fundamental:** No. The underlying experiments appear sound.
- **Likely to change outcome:** Yes, if unfixed (drives reject); no, if fixed.

## 6) Convergence Test

- **As submitted (no changes):** I estimate acceptance probability slightly below 50% — the anonymity link alone risks desk-reject, and the claims inconsistencies would push at least one reviewer below the bar.
- **Minimal changes to clear the threshold:** (i) remove/anonymize the GitHub link; (ii) rewrite the abstract's multi-family claim to match Table 2 (three models at 7B, four families total showing CC≤0.02, with attenuation at 14B+); (iii) reconcile Figure 1 with Table 3/appendix numbers; (iv) add a main-text definition of all format variants (v1/v2/strong-suffix/neutral-stripped) and flag protocol branch per row in Table 2; (v) soften "replication of Lanham et al." to "Lanham-style protocol on a consumption setting." None of these require new experiments.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound + protocol) but is **overextended in scale-replication content**. Classification:

- **(a) Strengthens the core argument:** format ablation, 2×2 factorial, conflicting-answer override at 3B–8B, relocation + neutral-filler control, base-vs-instruct, self-generated chains.
- **(b) Neutral:** commonsense replication, Mistral/DeepSeek replications, filler robustness.
- **(c) New attack surface:** the sprawling scale-gradient material (14B within-family vs. Phi-4 cross-family adjudication, the "load-bearing 14B evidence" argument, the dismissed v2 14B result, distillation exploratory analysis, the 32B QO-conditioning defense). Every protocol-branch adjudication invites a "why is this branch the real one?" question. **Recommendation:** cut the distillation analysis and the within-family 14B branch discussion from the main paper; keep one clean scale figure (FW vs. scale, protocol-uniform) with Phi-4 as the 14B anchor, and move the rest to the appendix.

Structural defects: the three-prerequisite protocol section interrupts the experimental flow; "Format Ablation: Results" appears as a subsection *after* Core Experiment 2; "Implications" and "Open Interpretive Questions" are two-sentence stubs; ECR and CT are used without definition.

## 8) ICLR Formal Scores

- **Soundness (2/4):** The core 3B experiments are methodologically sound and well-controlled, but the abstract's flagship multi-family claim is factually contradicted by Table 2, Figure 1 conflicts with Table 3 and the appendix on the paper's single most-cited number, and protocol branches are adjudicated post hoc. These are reporting failures, not design failures — but they sit in the headline claims.
- **Presentation (2/4):** Fragmented section ordering, undefined protocol variants (v1/v2/strong-suffix) that are essential to interpreting the main table, inconsistent N labels (caption N=300 vs. panels N=100), undefined acronyms, stub sections. Reproduction from the main text alone is not possible.
- **Contribution (3/4):** A real, useful methodological confound isolated with an unusually strong causal battery (within-dataset ablation + factorial + relocation + neutral-filler). Incremental relative to the sycophancy/context-copying literature it cites; the protocol checklist itself is modest (the question-only control was already standard in Lanham et al.).
- **Significance (3/4):** Directly actionable for the large community running faithfulness and process-supervision evaluations on 3B–14B open-weight models; the scale-attenuation gradient (strong at 3B–7B, partial at 14B, ~zero at 32B) is informative and honestly characterized. Frontier-scale relevance is limited by the paper's own 32B data.
- **Overall (5/10):** Genuinely borderline. The experimental substance is at or above the accepted-poster bar; the claims hygiene, exhibit consistency, and presentation are below it. With the reporting errors fixed this is a clear poster; as submitted, it invites rejection on trust grounds, plus it carries a desk-reject anonymity violation.
- **Confidence (4/5):** Confident in the assessment of the internal inconsistencies (they are checkable against the provided tables); somewhat less certain about how much the protocol-branch heterogeneity undermines the multi-scale claims without seeing the full appendix data.

## 9) Final Recommendation

**ICLR: Borderline Accept (5)** — contingent on fixing the anonymity violation and claims consistency.

The paper identifies a real measurement confound and supports it with a causal-experimental battery (format ablation, factorial, answer relocation, neutral-filler control) that is stronger than what typical accepted posters deliver. It is currently held back by factual mismatches between its abstract and its own tables, stale numbers in the headline figure, undefined protocol variants that silently mix experimental branches in the main results table, and a desk-reject-level anonymity violation — all fixable without new experiments. Realistic ICLR outcome if revised: solid poster; if submitted as-is: substantial desk-reject and reviewer-trust risk.