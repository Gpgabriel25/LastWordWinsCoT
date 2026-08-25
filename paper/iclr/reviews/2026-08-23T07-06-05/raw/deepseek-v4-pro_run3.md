## Review: “The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies”

**⚠ DESK-REJECT RISK:** None detected. The manuscript appears fully anonymized; code and data are referred to as anonymized supplementary material; an AI use statement is present; page limits and style files appear compliant.

---

### 1) Core Thesis & Significance
The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: when chains end with an explicit “The answer is X” statement, the apparent importance of suffix positions is largely an artifact of answer‑text placement, not computational depth. Through a within‑dataset format ablation, a \(2\times2\) reasoning‑by‑answer‑line factorial, conflicting‑answer tests, and placement controls across several model families and scales, the authors demonstrate that answer‑text tracking dominates positional sensitivity at ≤7B and attenuates but persists at 14B. They propose a three‑prerequisite protocol (question‑only control, format characterization, all‑position sweep) as a minimal standard for faithfulness evaluations.

The problem is practically relevant for the many papers that use corruption probes to assess CoT faithfulness. The novelty is not a new algorithm but a careful, experimentally grounded isolation of a previously undocumented confound—a contribution that clarifies why existing protocols can give misleading results. A reviewer can unambiguously summarize the contribution: *positional sensitivity in standard corruption studies primarily reflects where the answer text is, not where the computation happens, and format controls are essential to interpret results correctly.*

### 2) Technical Soundness
The methodology is sound: within‑dataset ablation removes only the terminal answer statement while keeping all intermediate reasoning intact; the factorial design crosses reasoning quality with answer‑line content; conflicting‑answer tests present correct reasoning with a wrong final answer to measure override directly. All core comparisons use matched examples, paired exact tests, and bootstrap confidence intervals. Hypotheses are pre‑specified (H1–H3), and the authors handle a sign‑negation extraction artifact transparently by showing that the key conclusions are invariant under both strict and magnitude‑corrected scoring.

Potential concerns:
- Sample sizes for some scale points (14B and 32B conflicting‑answer at \(N=100\)) are modest, though the observed effects are large and statistically significant where needed. The 32B question‑only accuracy (0.30) raises a conditioning issue, but the authors demonstrate that conditioning on QO=0 leaves the near‑zero override unchanged.
- All experiments use greedy decoding; sensitivity to temperature is left as future work. This is a typical limitation that does not undermine the core behavioral findings.
- The protocol’s claim to be a “minimal standard” is reasonable, but its applicability is explicitly limited to explicit‑answer‑line formats, which the paper qualifies throughout.

Overall, the evidence robustly supports the central claims, and the issues are of type (c) — typical limitations common in accepted work.

### 3) Empirical Rigor
The experimental design is thorough:
- **Format ablation** on GSM8K, MATH, and across 3B–32B models shows that removing the answer statement collapses suffix sensitivity by up to \(19\times\).
- **\(2\times2\) factorial** directly demonstrates answer‑text dominance over reasoning quality at 3B and 8B.
- **Conflicting‑answer experiments** across five architecture families (Qwen, Phi, Mistral, DeepSeek‑R1‑Dilstill, Qwen3) at 7B confirm CC accuracy ≤ 0.02; the scale gradient from 7B → 14B → 32B shows attenuation.
- **Placement controls** (answer relocation to prefix header, counterbalanced placements, neutral‑filler tests) isolate the effect to answer‑text *content at the readout position*, not mere recency or formatting style.
- **Generation‑time probes** rule out early commitment (ECR < 5%), bounding the interpretation to a generation/consumption dissociation.
- **Commonsense and self‑generated chain replications** show the effect generalises beyond arithmetic and to the model’s own chains.

Baselines (standard chain, question‑only, corrupted regions) are appropriate and fairly implemented. Trade‑offs (follow‑wrong rate, attenuation with scale) are quantified. Overclaiming is minimal; the paper carefully scopes its conclusions to explicit‑answer‑line formats and notes open mechanistic questions.

### 4) Competitive Realism Check (Calibrated)
Relative to typical accepted ICLR papers, this work is above average in empirical depth and clarity. It provides a controlled, multi‑model, multi‑task demonstration of a confound that directly impacts how a large body of prior work should be interpreted. The limitations (small N at some scale points, no temperature analysis, behavioural only) are well within the acceptance variance seen in many strong ICLR empirical papers. At least two reasonable reviewers would likely score this ≥5 (accept/poster), and it would comfortably be accepted. The paper’s focus on a concrete methodological problem and its diligent use of ablation and factorial designs are a strength.

### 5) Weakest Link Analysis
The weakest link is the limited sample size for the 14B and 32B conflicting‑answer runs (\(N=100\)), which makes the high‑scale attenuation less definitive than the 7B results. The 32B QO conditioning and the reliance on Phi‑4‑14B for a significant 14B replication partly mitigate this, but a larger‑scale replication would strengthen the gradient. This issue is **addressable in revision** (e.g., scaling up \(N\)) and is **unlikely to change the outcome** of acceptance, because the core finding (confound at ≤7B) is already overwhelmingly supported.

### 6) Convergence Test (Minimal-Change Threshold)
- **If no further changes were made**, this paper has **≥50% acceptance chance** at ICLR. It already surpasses the threshold.
- If one wanted to push it even higher, the minimal change would be to add a larger‑scale conflicting‑answer experiment at 14B (e.g., \(N=500\)) and perhaps replicate at 32B with \(N=300\) to solidify the scale gradient. However, the decision is stable without this.

### 7) Structural Sharpness & Scope Control
The paper is tightly centred on one dominant contribution: *answer‑text placement drives positional sensitivity in explicit‑answer‑line CoT corruption studies*. Every experiment directly tests or controls for this claim. The appendix contains extensive replications (commonsense, self‑generation, filler robustness, distillation comparison) that strengthen the core argument without diluting the main text. I see no content that introduces unnecessary attack surface; everything either reinforces the central finding or provides helpful context. The scope is well‑controlled.

### 8) ICLR Formal Scores

- **Soundness (4/4)**: Technical correctness is excellent. Claims are well‑supported by a chain of experiments with careful controls, pre‑registered hypotheses, and proper statistical testing. Extraction artifacts are handled transparently.
- **Presentation (4/4)**: The paper is clearly written, well‑organized, and uses effective figures and tables. The main text is self‑contained, and sufficient detail is given for reproduction.
- **Contribution (4/4)**: The identification and rigorous isolation of a previously undocumented confound in a widely used evaluation paradigm is a novel and valuable contribution. It offers new insights and a concrete protocol that can improve future work.
- **Significance (4/4)**: The finding has high potential impact on the faithfulness and process‑supervision literature. It will likely prompt re‑evaluation of prior corruption studies and become a standard methodological check. The “holy shit” factor is moderate—it’s not a paradigm shift in AI, but it is a timely and important correction that the community will notice and cite.
- **Overall (7/10)**: Strong accept. Well above the poster mean (5.35). The work is thorough, the evidence is compelling, and the methodological contribution is valuable and actionable. It does not reach the landmark‑level of an oral/oral‑equivalent (8–9) because the insight, while important, is more of a critical clarification than a fundamentally new capability or theory. It is, however, an excellent example of rigorous empirical ML research.
- **Confidence (4/5)**: I am confident in this assessment; I have reviewed many empirical ML papers at top venues and the evaluation aligns with the criteria.

### 9) Final Recommendation (Venue‑Calibrated)

**ICLR: Strong Accept (7)**  
This paper identifies a systematic confound that affects a large class of CoT faithfulness evaluations and provides robust experimental evidence across multiple models, tasks, and scales. It offers a practical, easy‑to‑adopt three‑prerequisite protocol that can immediately improve evaluation standards. The work is well‑executed, clearly presented, and addresses a real methodological gap. While not a groundbreaking paradigm shift, it is a strong and important contribution that deserves to be widely read and cited. I expect it to be accepted and to influence future research in this area.