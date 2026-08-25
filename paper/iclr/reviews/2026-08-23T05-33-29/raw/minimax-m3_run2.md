# Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## 1) Core Thesis & Significance

The paper identifies a systematic format confound in CoT corruption studies: for chains with explicit terminal answer statements (the dominant benchmark format), positional corruption sensitivity tracks *where the answer text appears* rather than where computation occurs. The central empirical claim is that removing the terminal answer statement from GSM8K chains collapses suffix sensitivity ~19× at 3B (N=300), and a 2×2 factorial design crossing reasoning correctness with answer-line content reveals answer-text dominance over reasoning quality. The contribution is methodological and replicable: a concrete three-prerequisite protocol for future corruption studies.

The problem is practically relevant to a specific but non-trivial sub-area (CoT faithfulness evaluation, process supervision). The novelty is partly component-level (the format ablation design is elegant) but largely integration-level (synthesizing existing observations into a coherent confound narrative). A reviewer can summarize the contribution unambiguously: "explicit-answer-line format confounds positional corruption results; here's a protocol to control for it."

## 2) Technical Soundness

The methodological core (within-dataset format ablation, conflicting-answer override, all-position sweep) is sound and well-controlled. Issues:

- **(b) Significant concern**: The 14B replication is inconsistent. Phi-4 14B shows FW=0.30 (p<10⁻⁸), while Qwen-2.5-14B shows FW=0.06 (p=0.384) under "protocol-uniform" conditions. The paper acknowledges this but does not fully reconcile the discrepancy. It notes that protocol differences (v1 vs v2) confounded earlier runs, but the within-protocol comparison still shows family-specific heterogeneity that weakens the cross-scale generalization.

- **(b) Significant concern**: The sign-negation artifact affecting 7B models requires magnitude correction for SC and CT metrics (raw 0.655 → corrected 0.99 for Qwen-7B SC). While CC accuracy is invariant to extraction (0.00 under both), the magnitude correction inflates other metrics in ways that complicate cross-scale comparison. The paper handles this transparently but it remains a non-trivial confound.

- **(c) Typical limitation**: Sample sizes are modest (N=60–300 for many experiments). Bootstrap CIs at N=100 are ~±0.10, and several key claims rely on "directional" rather than confirmatory interpretations (e.g., 7B N=300 suffix inversion is "directional under baseline-drop caveat"). This is honest but indicates that not all claimed effects are statistically robust.

- **(c) Typical limitation**: The mechanism distinction (instruction-following vs. template completion vs. recency-weighted readout) is acknowledged as unresolved. The "open interpretive questions" framing is appropriate, but this limits the depth of the mechanistic claim.

- **(c) Typical limitation**: Reliance on greedy decoding (temperature=0) limits generalizability. Sensitivity to non-zero temperature is acknowledged but unexplored.

## 3) Empirical Rigor

**Strengths**: The within-subject format ablation (same examples, same models, only the answer statement removed) is a strong causal design. The 2×2 factorial is methodologically clean. The conflicting-answer experiments are extraction-invariant by construction. Cross-family replication (Qwen, Phi, Mistral, DeepSeek-R1) is commendable. The commonsense replication rules out arithmetic-specific mechanisms. The QO-conditioning check at 32B is a thoughtful robustness analysis.

**Weaknesses**:
- The Qwen-14B vs Phi-4 14B divergence undermines the "scale gradient" narrative.
- Many results depend on carefully pre-specified protocols, but the breadth of experimental variants (v1, v2, strong-suffix, neutral-stripped, GSM8K-stripped) creates a selection concern: which protocol is "the right one" for the central claim?
- The Commonsense Format Ablation table (Table in appendix) shows "neutral-stripped" achieving 0.32 vs. 0.82 full-chain — this is the opposite direction from the GSM8K ablation (where stripping *preserves* accuracy), and the paper does not reconcile this discrepancy.
- The MATH cross-format result (DeepSeek-R1-7B) is presented as replication, but the numbers (.690 → .060 for suffix in original, .540 → .510 for stripped) show a less dramatic collapse than GSM8K, with the "FW" metric shifting dramatically (.087 → .944). This is mentioned but not deeply analyzed.

**Overclaiming check**: The abstract's claim of "19× collapse" is supported for the specific Qwen-3B GSM8K-stripped comparison, but the paper is appropriately hedged about generalizing to all model scales and tasks.

## 4) Competitive Realism Check

This is a methodology paper with extensive empirical support, multiple model families, and clear practical implications. At ICLR 2027, this would be a solid poster-tier contribution. The within-dataset format ablation is the strongest single piece of evidence and would likely convince two reasonable reviewers to score ≥5. The 2×2 factorial is a clean orthogonal confirmation. The conflicting-answer experiments with extraction-invariance provide compelling mechanism evidence at 3B–8B scale.

The weaknesses (14B heterogeneity, small samples for some claims, protocol proliferation) are real but addressable. This is not a dominant SOTA paper, nor is it claiming to be — it's a methodological contribution with strong supporting evidence.

## 5) Weakest Link Analysis

**Weakest link**: The 14B reconciliation. Phi-4 14B (p<10⁻⁸) and Qwen-14B (p=0.384) give qualitatively different answers about whether answer-text override persists at 14B. The paper argues this is due to protocol differences and uses Phi-4 as the "load-bearing" 14B evidence while treating Qwen-14B as "directional." A skeptical reviewer could argue this is post-hoc rationalization for an inconsistent result. The scale gradient narrative (3B → 7B → 14B → 32B) depends on this being a genuine monotonic attenuation rather than protocol- and family-specific noise.

**Addressability**: This is partially addressable. The authors could run Qwen-14B on the exact Phi-4 14B protocol with matched N, or could acknowledge that the scale gradient is less clean than presented. The current framing underplays the heterogeneity.

## 6) Convergence Test (Minimal-Change Threshold)

- **≥50% acceptance chance without changes?** Borderline yes. The core format ablation and 2×2 factorial are strong; the conflicting-answer evidence at 3B–7B is compelling. The 14B inconsistency and small samples for some claims reduce but do not eliminate acceptance probability.
- **Minimal change to push over threshold**: (1) Add a single experiment resolving the 14B discrepancy (matched protocol on Qwen-14B vs Phi-4 14B with N≥200); (2) Increase sample sizes for the "directional" claims to N≥500; (3) Add a brief mechanistic discussion distinguishing instruction-following from template-completion hypotheses using existing evidence.

## 7) Structural Sharpness & Scope Control

The paper attempts to cover too much ground for a methodology contribution. Content classification:

- **(a) Strengthens core**: Within-dataset format ablation, 2×2 factorial, conflicting-answer at 3B–8B, three-prerequisite protocol.
- **(b) Neutral**: Commonsense replication, generation-time probes, self-generated chain experiment, MATH replication.
- **(c) Introduces new attack surface**: Extensive 14B–32B scale gradient section (creates the 14B reconciliation problem), distillation analysis (exploratory), base model comparison, multi-filler ablation.

**Scope reduction recommendation**: The 32B section could be condensed to one paragraph noting that direct override attenuates at larger scale. The distillation and base model analyses (both preliminary/exploratory) could be moved to appendix or cut. The commonsense and self-generated experiments are valuable but could be shortened. The core narrative (format ablation + 2×2 factorial + 7B conflicting-answer + protocol) would be stronger at ~6 pages main text.

## 8) ICLR Formal Scores

- **Soundness (3)**: Core methodology is sound (within-dataset ablation, 2×2 factorial, extraction-invariant conflicting-answer). The 14B inconsistency and sign-negation artifact are significant but handled transparently. Some "directional" claims indicate the authors themselves view some evidence as weak.

- **Presentation (3)**: Well-organized with clear structure. Tables are detailed and informative. Could benefit from tighter scope and clearer separation of primary vs. supporting evidence. The proliferation of protocol variants (v1, v2, strong-suffix, neutral-stripped) makes it hard to track which is the "right" comparison.

- **Contribution (3)**: Clear methodological contribution with actionable protocol. The format confound is genuinely underappreciated in the literature. The 2×2 factorial is a nice orthogonal design. The three-prerequisite protocol is concrete and adoptable.

- **Significance (3)**: Important for practitioners doing CoT faithfulness evaluation. The scale gradient finding is substantive. The protocol could be widely adopted. But primarily affects a specific sub-area; unlikely to be field-shaping.

- **Overall (5)**: Solid methodology paper that meets the ICLR bar. Strong core experiments (format ablation, 2×2 factorial, conflicting-answer at 3B–8B) but held back by 14B heterogeneity, modest sample sizes for some claims, and scope sprawl. This is poster-tier work that could be 6 with tighter scope and 14B reconciliation.

- **Confidence (4)**: Confident in the assessment; the core findings are well-supported and the weaknesses are clearly identifiable.

## 9) Final Recommendation

**Borderline Accept (5) → Likely Accept (6)** if revised to address 14B heterogeneity and tighten scope.

The paper makes a genuine methodological contribution: identifying that positional corruption sensitivity in explicit-answer-line CoT formats tracks answer-text placement rather than computational depth. The within-dataset format ablation is an elegant control, the 2×2 factorial provides orthogonal evidence, and the conflicting-answer experiments at 3B–8B are compelling. The three-prerequisite protocol is actionable.

However, the paper is weakened by (1) inconsistency between Qwen-14B and Phi-4 14B results that the authors acknowledge but don't fully reconcile, (2) heavy reliance on "directional" interpretations for several key claims, (3) scope sprawl that introduces more attack surface than necessary, and (4) some protocol proliferation that complicates interpretation. A revised version with tighter scope, matched-protocol 14B reconciliation, and larger samples for the weaker claims would be a clear accept.

**Recommendation: Accept (poster-tier)** — this is solid methodological work that identifies a real confound and proposes a useful protocol, but the 14B heterogeneity and scope issues prevent a strong accept rating.