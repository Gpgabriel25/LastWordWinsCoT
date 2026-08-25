⚠ **DESK-REJECT RISK CHECK**

- **Anonymity**: No violations found in the visible text (authors anonymous, no repo links, no self-revealing phrasing; LaTeX comments reference experiment dates/TPU hardware but nothing author-identifying). Supplementary materials were not provided, so I cannot verify their anonymity.
- **Page limit**: Cannot verify compiled page count from source alone. The main-text volume (10 sections, 6+ tables, 3 figures, many footnoted protocols) suggests it is at or near the 9-page limit; authors should verify.
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` loaded. ✓ (Cannot verify compiled output.)

---

## 1) Core Thesis & Significance

The paper argues that corruption-based CoT faithfulness studies contain a systematic format confound: when chains end with an explicit terminal answer statement (the dominant GSM8K/MATH format), measured positional sensitivity tracks *where the answer text sits*, not where computation occurs. The authors support this with a within-dataset format ablation (suffix sensitivity collapses ~19× when the answer statement is removed), a 2×2 factorial (correct answer text rescues corrupted reasoning; wrong answer text defeats correct reasoning), conflicting-answer overrides across many models, and answer-relocation controls, culminating in a three-prerequisite protocol proposal.

The problem is practically relevant: Lanham et al., Turpin et al., and PRM-style credit assignment all rest on corruption-adjacent logic. The contribution is integration-level novelty — "models copy explicit answers" is related to known sycophancy/unfaithfulness phenomena — but the specific demonstration that *positional conclusions* in corruption studies are format artifacts, plus the control methodology, is new and cleanly summarizable. This is a genuine methodological contribution to the faithfulness-evaluation community.

## 2) Technical Soundness

The core experimental logic is sound and unusually well-controlled (factorial, relocation, counterbalanced placement with neutral-filler control, base-model comparison, self-generated chains, extraction-robustness checks). Issues found:

**(a) Significant concern — abstract/table factual mismatch.** The abstract claims "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)." Table 3 shows only *four* models with CC ≤0.02 (Phi-3-mini at 3.8B, Qwen2.5-7B, Mistral-7B, DeepSeek-R1-Distill-7B), one of which is a 3B model and one of which is Qwen-architecture (the distill). Qwen3-8B has CC=0.27. No single 7B run uses N=500. The underlying result is strong; the abstract statement is not supported by the paper's own table and must be corrected.

**(b) Significant concern — unexplained baseline instability under the flagship manipulation.** In Table 2, Phi-3-mini's baseline is 0.34 (v1), 0.41 (stripped), and 0.90 (neutral-stripped); Qwen2.5-7B goes 0.606 → 0.273. If "only the answer statement is removed," baselines should be roughly stable. Swings of ±50 points in opposite directions suggest extraction or format-comprehension artifacts that the paper does not explain. The 3B flagship (0.97→0.96) is clean, and the 7B caveat is acknowledged, but Phi-3's 0.34 vs 0.90 across two stripping variants is unaddressed.

**(c) Significant concern — the ECR <5% claim is under-supported.** Contribution (iv) claims generation is "step-causal (ECR <5%)", yet the main text devotes three sentences to it with no method, no N, no definition of the early-commitment probe. Either expand or demote this from a listed contribution.

**(d) Typical limitation — protocol proliferation.** GSM8K-v1/v2/strong-suffix/stripped/neutral-stripped variants make cross-table comparison difficult; the same model's FW ranges from 0.59 to 1.00 depending on variant. The appendix's "protocol-uniform" framing helps, but the main tables mix variants with only footnote-level flags.

**(e) Typical limitation — paradigm match to prior work.** The Lanham-style replication uses gold chains in a consumption setting; if the original protocol corrupted model-generated chains mid-generation, the "published-style protocol" claim needs tighter justification. The self-generated-chain experiment (fw=0.69) partially addresses provenance but no positional sweep on self-generated chains is reported.

The headline results (19× collapse; C≈A in the factorial; CC→0 at 7B; suffix-content vs suffix-position dissociation via neutral filler) appear robust to these issues.

## 3) Empirical Rigor

**Strengths:** The control density is well above typical for this genre. The 2×2 factorial is decisive (answer-line Δ ≈ 0.56–0.94 vs reasoning Δ ≈ 0.01–0.05). The relocation control (FW 0.59 → 0.02 when the wrong answer moves to a prefix header) and the counterbalanced + neutral-filler analysis (suffix FW 0.39 vs 0.00 for content-free filler at the same position) cleanly separate answer-*content at the readout position* from recency. Extraction robustness under the sign-negation artifact is handled transparently, with the CC-collapse shown invariant. Statistics (exact paired tests, bootstrap CIs, pre-specified endpoint hierarchy, Bonferroni-aware interpretation) are above average.

**Weaknesses:** (i) The dominant evidence base is GSM8K; MATH (one model), commonsense (one model family, N=150), and the synthetic slice are thinner corroboration. (ii) Figure 1's stripped panel (baseline 1.000, suffix .950, labeled N=100) contradicts its own caption (N=300) and Table 2's N=300 values (0.960/0.920) — sloppy assembly that erodes trust. (iii) The characterization that suffix-dominance is "consistent with prior work" is asserted but not documented against any specific published finding; the paper would be much stronger auditing one or two actual published conclusions. (iv) Greedy decoding and a single prompt template only — acknowledged, acceptable.

Overclaiming is confined to the abstract's compressions (five families; N=500); the body text is appropriately hedged (directional vs. confirmatory labeling, baseline-drop caveats).

## 4) Competitive Realism Check

Relative to accepted ICLR posters: experimental thoroughness here is above the poster mean — most accepted methods-confound papers have half this control set. Presentation and internal consistency are below the mean. The finding is memorable (a 7B model scoring 0.00 when a correct chain ends with a wrong answer; 95% accuracy with corrupted reasoning but a correct answer line) and the protocol deliverable is actionable. I would expect at least two reasonable reviewers to score ≥5, with the main divergence being how much they weight the presentation chaos and the paradigm-match question. Within acceptance variance overall.

## 5) Weakest Link Analysis

**Weakest link:** whether the confound demonstrably afflicts *actual published conclusions* rather than a plausible reconstruction of a protocol. The re-analysis uses the authors' own data, gold chains, and open-weight models — not the original setup — and the claim that suffix-dominance matches prior findings is uncited. If a skeptical reviewer concludes the paper attacks a strawman version of published protocols, the significance drops a tier.

**Assessment:** Addressable in revision — add a positional sweep on self-generated chains and/or a precise accounting of which published results are and are not vulnerable to the confound. Not fundamental; unlikely to flip the decision alone given the strength of the direct experiments.

## 6) Convergence Test

As-is, I estimate ~50–60% acceptance probability (posters). Minimal changes to push it clearly over: (1) fix the abstract's "five families / N=500" claim; (2) reconcile Figure 1 / Table 2 numbers and explain Phi-3-mini's baseline swing; (3) either substantiate ECR or drop contribution (iv); (4) one paragraph precisely mapping the confound onto a specific published finding. All are evidence/presentation repairs, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution (the format confound + protocol), which is good. However:

- **(a) Strengthens core:** factorial, relocation control, counterbalance + neutral filler, extraction robustness, base-model comparison.
- **(b) Neutral:** scale gradient, commonsense replication, self-generated chains (would strengthen more if it included positional sweeps).
- **(c) New attack surface:** the ECR claim (under-specified), the distillation analysis (self-labeled exploratory, adds little), the many protocol variants that invite consistency attacks, and section nesting chaos (Core Experiments 3–4 are subsections of the protocol section; ablation results live inside the factorial section).

**Recommended scope reduction:** consolidate all runs into a single canonical table (model × dataset-variant × N × extraction policy), move the within-Qwen3 gradient and distillation material fully to appendix, and restructure so the four core experiments are siblings. This would measurably raise acceptance probability.

## 8) ICLR Formal Scores

- **Soundness (3/4):** Core claims are well-supported by decisive controlled experiments with transparent statistics; docked for the abstract/table contradiction, unexplained baseline instability in the flagship table, and the under-specified ECR claim.
- **Presentation (2/4):** Clear sentence-level writing, but chaotic organization (experiments nested under the wrong sections), duplicated results across figure/tables/appendix, and figure–table numeric inconsistencies indicate an unconsolidated manuscript.
- **Contribution (3/4):** Novel framing of a format confound in a widely used evaluation paradigm, backed by a concrete protocol; the underlying copy-the-answer phenomenon is partly known, so this is integration-level rather than discovery-level novelty.
- **Significance (3/4):** Practitioners of CoT faithfulness evaluation will cite and use the three-prerequisite protocol; the scale-attenuation result (override ≈0 at 32B) is practically important. Not field-shaping.
- **Overall (6/10):** Comfortably above the poster mean on experimental substance; the memorable factorial and override results plus the actionable protocol outweigh fixable presentation and consistency problems.
- **Confidence (3/5):** Fairly confident; I could not compile the paper, inspect figures/supplementary, or verify claims against the cited prior work's actual protocols.

## 9) Final Recommendation

**Accept (6/10), poster tier.** This is a genuinely useful methodological corrective with an unusually strong control set — the factorial, relocation, and neutral-filler experiments form a convincing causal case that positional sensitivity in explicit-answer-line corruption studies tracks answer placement. The manuscript reads like a strong experimental program assembled hastily: abstract inaccuracies, figure/table mismatches, and structural disorganization are all fixable in rebuttal and camera-ready, but they must be fixed for the paper to deliver its message reliably.