# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK ITEMS

1. **Anonymity violation.** The reproducibility section includes a GitHub URL containing the username `Gpgabriel25` (`https://github.com/Gpgabriel25/CoTRationalizattion`). This is a non-anonymous code/repo link and reveals author identity. ICLR 2027 strictly enforces double-blind review on this.

2. **Page limit uncertain.** The main text appears to substantially exceed 9 pages at submission. A focused read of the visible structure (extensive multi-page appendix, large tables, and dense prose) suggests the main paper is at or beyond the limit. If this is verified by the AC, it is a separate desk-reject trigger.

3. **AI use statement:** Present. ✓

4. **Style files:** `iclr2027_conference` appears loaded. ✓ (verify on full source)

---

## 1) Core Thesis & Significance

The paper claims that CoT corruption studies suffer from a systematic format confound: when chains end with an explicit terminal answer statement, positional sensitivity tracks *where the answer text appears* rather than where computation occurs. The strongest evidence is a within-dataset format ablation that, on Qwen-2.5-3B, collapses suffix sensitivity ~19× when only the explicit answer line is removed. A 2×2 factorial and conflicting-answer experiments provide orthogonal support, and the paper proposes a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a methodological standard.

- **Relevance:** High — corruption studies are the dominant empirical tool for CoT faithfulness and process-reward modeling. A methodological confound in this area has broad reach.
- **Novelty:** Integration-level rather than component-level. The individual pieces (question-only baselines, format sensitivity, positional corruption) have precedents (Lanham 2023, Turpin 2023); the contribution is their joint assembly into a coherent diagnostic protocol.
- **Summarizability:** Yes, but the paper actively undermines its own claim by qualifying the effect as scale-dependent (3B–7B strong, 14B attenuated, 32B near-zero) while the abstract states the protocol "remains advisable at every scale." The thesis is harder to summarize because of this tension.

## 2) Technical Soundness

**(a) Fatal flaw — none, but significant concerns dominate.**

**(b) Significant concerns:**

1. **The headline effect is largely a small-model phenomenon.** The 19× suffix-sensitivity collapse is at 3B. At 14B, the override attenuates (Phi-4 FW drops to 0.300; Qwen-14B becomes non-significant). At 32B, FW approaches zero (0.010) and CC accuracy recovers to 0.94. The paper's title and abstract suggest a broad confound; the data restricts it to ≤7B. This is partially acknowledged but under-emphasized.

2. **Scale-conditioned interpretation is post-hoc.** The paper presents a "monotonically decreasing gradient" but the Qwen-14B within-family comparison is non-significant (`p = 0.384`), forcing reliance on the cross-family Phi-4 14B for the "attenuation" claim. The scale story would be stronger with matched protocol-uniform evidence at every point; the paper admits protocol branches are not pooled but the headline gradient depends on cross-protocol comparison in places.

3. **Generation-time ECR < 5% bound is underspecified.** The paper bounds interpretation via ECR but does not fully separate generation-time causal structure from consumption-time answer-text dominance. The "step-causal generation / readout-priority consumption" framing is asserted more than demonstrated.

4. **The "consumption objection" is partially addressed but a stronger test would be a within-generation-vs-given chain matched comparison controlling for chain *content*.** The SG vs. pre-written comparison shows indistinguishable FW rates (`p = 0.240`), but content differences between self-generated and benchmark chains could equally explain why both look the same. A cleaner test would force the model to evaluate its own reasoning steps at a corrupted state vs. an unconflicted state.

**(c) Typical limitations:**

- Sample sizes are moderate (N=100–500); several cross-scale claims depend on N=100 cells.
- Many "supporting" experiments are mentioned but not statistically integrated.
- The "appendix-as-paper" structure means reviewers are not required to read substantial evidence.

## 3) Empirical Rigor

- **Format ablation (3B):** Convincing. Within-dataset, same examples, isolated manipulation. Effect is large (~19×) and well-powered. This is the strongest single piece of evidence.
- **2×2 factorial (3B, 8B):** Replicates direction across scales. The C-cell rescue (corrupted reasoning + correct answer ≈ 0.95 at 3B, 0.987 at 8B) is a striking result consistent with answer-text dominance. However, this conflates "the answer line carries the signal" with "the model reads the last token" — the paper does not fully separate these.
- **Conflicting-answer (7B, three families):** Strong at 7B (FW ≈ 0.98–1.00). The extraction-robustness analysis for sign-negation is well-handled — the CC-accuracy-to-zero invariant is a clean primary endpoint.
- **Answer relocation (prefix-context vs. suffix):** Solid direct test; ΔFW = 0.570 between prefix and suffix for the same wrong answer is a strong positional effect.
- **Counterbalanced placement:** The neutral-filler control (FW = 0.00) is a clever test distinguishing content from position. N=100 is small for a 0/100 result, but the directional contrast is informative.
- **Self-generated chains:** A useful counter to the consumption objection, though the comparison is somewhat underpowered.
- **Commonsense (text-answer):** Important extension beyond arithmetic. The result (FW = 0.76 on text answers) is a genuine generalization.

**Overclaiming check:**
- The title "The Last Word Often Wins" oversells — the effect is strong at small/mid scales, attenuated at large scales.
- "Establishes that generation is step-causal (ECR < 5%)" overstates. The generation-time probe bounds *early commitment*, not the full generation-vs-consumption dissociation.
- The "we demonstrate that a published-style corruption protocol produces qualitatively different positional conclusions under format control" claim is approximately supported but the Lanham 2023 "replication" admits lack of access to original code — this is a methodology re-implementation, not a true replication.

## 4) Competitive Realism Check

This is a substantive methodological contribution with a real empirical finding. Compared to typical accepted ICLR papers:

- The format-ablation core is a clean, publishable result.
- The protocol proposal has practical value but largely codifies existing best practice (question-only controls are widely recommended).
- The scale-conditioning analysis is a meaningful addition that prevents the paper from overgeneralizing its own finding.

The weaknesses (overextension, scale narrative, presentation) are within acceptance variance but on the heavier side. A reviewer would likely score this 4–5. Two reasonable reviewers scoring ≥5 (accept/poster) is plausible; reaching ≥6 (clear accept) would require the paper to make the scale-conditioning story the headline rather than burying it.

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is **the scale-dependent attenuation**. The headline 19× collapse is real but at 3B; the broader pattern (effect dies at 32B) suggests the confound is real but narrow. The paper tries to position itself as a general methodological concern but its own data show the protocol matters most where the effect is strong (≤14B).

**Addressable in revision:** Yes. Restructure to lead with the scale-conditioned claim: "we identify a format confound that is strong at ≤14B and attenuates at 32B; we recommend the three-prerequisite protocol regardless." This would make the paper more honest and arguably stronger.

## 6) Convergence Test

**If the authors made no further changes:** I estimate ~30–40% acceptance probability. The desk-reject risk on the GitHub URL alone could remove it from the pool. Beyond that, the core finding is publishable but the presentation and scope issues push toward borderline reject.

**Minimal change to push past 50%:**
1. Fix the GitHub URL (anonymize to anonymous.4open.science or similar).
2. Lead the paper with the scale-conditioned story rather than burying it.
3. Cut roughly half the appendix experiments to sharpen focus.
4. Add one cleaner mechanistic test (e.g., matched-content generation-vs-consumption) to strengthen the generation/causation argument.

## 7) Structural Sharpness & Scope Control

The paper is **severely overextended**. It contains at least 30 distinct experimental conditions across 12+ model configurations. Many are mentioned only briefly and not synthesized into the main argument.

**Strengthens the core argument:**
- Format ablation (3B, N=300)
- 2×2 factorial (3B, 8B)
- Conflicting-answer (7B across families)
- Answer-relocation (prefix vs. suffix)
- Generation-time ECR bound
- Commonsense replication (text answers)
- Neutral-filler control (position vs. content)

**Neutral:**
- Multi-filler ablation (mentioned in appendix)
- Counterbalanced placement (large but appendix-only)
- Self-generated chains
- Base-model vs. instruct comparison

**Introduces new attack surface / dilutes focus:**
- The scale-conditioning gradient at 14B/32B (counter-evidence to the universal claim)
- The distillation analysis (preliminary, conflates variables)
- The Qwen3 within-generation 8B→14B gradient (interesting but tangential)
- The MATH cross-format position control (only briefly mentioned)
- The "protocol-uniform within-family scale gradient" re-analysis (methodologically correct but adds complexity)

**Recommended scope reduction:**
- Lead with format ablation + 2×2 factorial + conflicting-answer at 7B as the central evidence.
- Move scale-conditioning to a dedicated "scope and limits" section with the explicit message that the confound is strongest at small scales.
- Cut the distillation analysis, MATH replication detail, and several appendix experiments.
- Consolidate the three appendix "base/distillation" sub-sections into a single 2-paragraph note.

## 8) ICLR Formal Scores

- **Soundness (1-4):** 2 — Empirical work is competent and the central ablation is rigorous, but the headline claim overgeneralizes relative to the scale-conditioning evidence, and several "supporting" experiments are post-hoc additions. The methodological re-implementation of Lanham 2023 lacks the original code.

- **Presentation (1-4):** 2 — The paper is technically written but cluttered; the 28-row result table, dozens of macros, and extensive appendix distract from the central message. The split between main paper and appendix means core evidence sometimes lives only in appendices (e.g., the multi-filler analysis, the counterbalanced placement neutral-filler control).

- **Contribution (1-4):** 3 — The format-ablation finding (19× collapse) and the scale-conditioned protocol are meaningful, publishable contributions. The 2×2 factorial and generation-time ECR bound add value. The protocol proposal is mostly standard but concretely stated.

- **Significance (1-4):** 2 — The confound is real and worth knowing about, but the strong attenuation at ≥14B limits the broader impact claim. Practitioners working on process supervision at frontier scale may find the protocol less urgent than the abstract suggests.

- **Overall (1-10):** 4 — Borderline reject. The core finding is interesting but presentation and scope issues are significant. The paper would likely score 5–6 with the GitHub fix, scope cuts, and a scale-conditioned framing.

- **Confidence (1-5):** 3 — Fairly confident. I have not verified every numerical result against the macros (which are defined but unevaluated in the source), and the page-limit judgment is approximate.

## 9) Final Recommendation

**Recommendation: Borderline Reject (4).**

The format-ablation core is a genuine, publishable finding — within-dataset evidence that answer-line placement drives positional sensitivity in corruption studies is methodologically important and would strengthen process-supervision work. However, the paper is overextended (30+ experimental conditions), the abstract overclaims relative to the scale-conditioning evidence (the effect nearly vanishes at 32B), presentation is cluttered by a sprawling result table and dozens of macro-defined numbers, and there is a clear anonymity violation in the GitHub URL that will likely trigger desk rejection independently. With the desk-reject risk fixed and a scope-cut revision that leads with the scale-conditioned framing, this paper has a clear path to acceptance; in its current form, the attack surface from scope creep and overclaiming outweighs the strength of the central result.

*Reflecting real venue dynamics:* ICLR accepts methodologically focused work with clean empirical cores, but reviewers are reluctant to accept papers where the most interesting finding (the scale attenuation) is partly buried under 30 secondary experiments, and where the universality claim is stronger than the data supports.