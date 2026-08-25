⚠ DESK-REJECT RISK: The manuscript uses `\documentclass{article}` with `\usepackage{iclr2027_conference}` instead of the standard `\documentclass{iclr2027_conference}`. The official ICLR style requires the class file to be used as the document class. While the package approach may superficially apply the formatting, it is uncertain whether this satisfies the desk-reject criteria. The authors should ensure that the final submission strictly follows the ICLR style guidelines; I cannot fully verify compliance from the provided LaTeX source. This item is separate from the scientific score.

---

### 1) Core Thesis & Significance
The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: for chains that end with an explicit terminal answer statement (the dominant format in benchmarks like GSM8K and MATH), measured positional sensitivity tracks *where the answer text appears* rather than *where computation occurs*. The authors demonstrate this through a series of causal experiments—format ablation, a 2×2 factorial, conflicting-answer override, and answer-placement controls—and propose a three-prerequisite protocol (question-only control, format characterization, all-position sweep) to mitigate the confound. The problem is practically relevant because corruption studies are the primary tool for evaluating CoT faithfulness and process-supervision, and the confound could lead to misinterpretation of computational importance. The contribution is component‑level: a well‑isolated factor is identified, its causal role is established, and a concrete methodological fix is provided.

### 2) Technical Soundness
The paper is methodologically rigorous. The key experiments are carefully designed to provide causal evidence:
- The **format ablation** is a within‑dataset manipulation (GSM8K‑stripped vs. original) that directly isolates the answer statement; the large collapse in suffix sensitivity (≈×19 at 3B) and the shift to residual middle sensitivity are strong indicators.
- The **2×2 factorial** (reasoning correctness × answer‑line content) orthogonalizes the two factors and clearly shows that answer‑text dominates reasoning quality at 3B and 8B.
- **Conflicting‑answer** tests (changing only the terminal answer) yield near‑zero CC accuracy at 7B across multiple families, demonstrating override; the extraction‑invariance analyses (sign‑negation) confirm robustness.
- **Answer‑relocation** controls (moving the conflicting answer to a prefix header) reduce the following‑wrong rate by 0.570 compared to suffix placement, pinning the effect on answer‑text *position* as a readout cue.
- **Generation‑time probes** bound early‑commitment rates below 5%, showing that answers are not predetermined, which clarifies that the effect operates at consumption time.

Statistical testing is pre‑specified with a hierarchical endpoint structure (H1: CC accuracy collapse; H2: FW rate; H3: positional deltas) and employs appropriate paired sign tests and bootstrap confidence intervals. The paper transparently handles a sign‑negation artifact in the 7B experiments and demonstrates that the key conclusions are invariant to extraction policy. The experiments cover multiple model families (Qwen‑2.5, Phi‑3/Phi‑4, Mistral‑7B, DeepSeek‑R1‑7B) and scales (3B–32B). The incremental scale‑attenuation findings (override strong at 3‑7B, attenuated at 14B, near‑zero at 32B) are well‑documented.

**Classification of issues:**
- (a) Fatal flaw: none identified.
- (b) Significant concern: the scope is limited to explicit‑answer‑line formats, and the attenuation at larger scales might lead some readers to question the protocol’s relevance for frontier models. This is, however, explicitly acknowledged and discussed.
- (c) Typical limitations: reliance on open‑weight models, greedy decoding, and a fixed prompt template; these are common in behavioral evaluations and do not weaken the core claims.

Overall, soundness is excellent.

### 3) Empirical Rigor
The empirical support is thorough and well‑matched to the claims:
- **Baselines** are appropriate: standard‑chain, position‑wise corruption (prefix/middle/suffix), question‑only, and conflicting‑chain. The question‑only control is crucial for verifying that chains are behaviorally used.
- **Ablations** go beyond the format removal: filler‑robustness tests (three neutral fillers) confirm that the accuracy drop is due to answer removal, not incidental text changes; counterbalanced placement experiments dissociate answer‑text content from recency; and self‑generated chains show that the override persists when the model evaluates its own reasoning, ruling out chain‑provenance artifacts.
- **Trade‑offs** are quantified: the override and format‑determination effects are tracked across scales, showing that the override attenuates while format‑determination decays more slowly. The protocol‑uniform within‑family gradient (Qwen‑2.5 3B→7B→14B→32B) and the cross‑family Phi‑4‑14B replication are clear.
- **Overclaiming** is minimal. The paper states that the effect is strongest at small scales and that format‑determination vanishes at 32B, so the protocol remains advisable wherever explicit‑answer‑line formats are used. The claims are bounded and well‑supported.

The experiments are sufficient to establish the confound and validate the proposed protocol. No major methodological gaps are apparent.

### 4) Competitive Realism Check
Compared with typical accepted ICLR papers (poster mean score 5.35), this submission is clearly above the threshold. The paper presents a crisp, well‑motivated behavioral finding, supported by a clean set of causal experiments and extensive replication. Even if the topic is not theoretically profound, the methodological contribution is significant and actionable. I would expect at least two reasonable reviewers to score this ≥5 (Accept/Poster), and likely 6‑7. The paper comfortably meets the acceptance bar.

### 5) Weakest Link Analysis
The single issue most likely to cause reviewer hesitation is the **limited generality beyond explicit‑answer‑line formats**. The authors themselves note that the confound is strongest when the answer statement is a separate final step, and the override attenuates with scale. A reviewer might argue that the finding is already implied by known recency or sycophancy biases, or that the protocol is merely a sensitivity check. However, the paper’s strength is in the detailed causal isolation and the demonstration that removing *only* the answer statement fundamentally changes the corruption‑study conclusions, which is not a trivial observation. This weakness is not fatal, and it is clearly discussed. The paper remains decision‑stable; the identified limitation does not undermine the core contribution.

### 6) Convergence Test
**Yes**, the paper has a ≥50% acceptance chance at ICLR in its current form. The core experiments are robust, the message is clear, and the methodological implications are well‑articulated. No further changes are required to reach the acceptance bar. Minor additions (e.g., more tasks or larger models) could strengthen the submission but are not necessary for acceptance.

### 7) Structural Sharpness & Scope Control
The paper is centered on a single dominant contribution: the format confound and its protocol remedy. All four core experiments directly support this thesis. The appendix provides extensive replications and controls that reinforce the main arguments without introducing new attack surfaces. The presentation is somewhat segmented (e.g., the format‑ablation results appear after the factorial and the protocol description), which creates minor redundancy, but the overall narrative remains coherent. No content needs to be removed; the scope is well‑controlled.

### 8) ICLR Formal Scores
- **Soundness (4)**: Excellent experimental design, rigorous statistical planning, and careful abstraction of the confound through multiple causal tests.
- **Presentation (3)**: Clearly written and well‑structured overall; some sections could be integrated more smoothly, but the paper is easy to follow and the figures effectively communicate the key findings.
- **Contribution (4)**: Novel identification of a systematic confound in a widely used evaluation paradigm, complemented by a concrete, actionable protocol. This changes how faithfulness studies should be conducted.
- **Significance (4)**: The work is likely to have high impact on the CoT faithfulness literature and will influence benchmarks and evaluation methodology. The “last word often wins” framing is memorable and will prompt re‑examination of prior studies.
- **Overall (7)**: A strong accept. The paper provides a clean, well‑supported methodological insight that is both technically sound and practically important. It is well above the poster‑accept mean and would be competitive for an oral presentation.
- **Confidence (4)**: I am confident in this assessment, though I have not explicitly verified whether the document‑class usage fully complies with the official style (see desk‑reject note).

### 9) Final Recommendation (Venue‑Calibrated)
**ICLR: Strong Accept (score 7).** This work identifies a pervasive format confound in CoT corruption studies, provides rigorous causal evidence, and proposes an immediate protocol for correction. The experiments are thorough, cross‑family, and cross‑scale, and the conclusions are clearly bounded. The paper will meaningfully influence future faithfulness evaluation and is likely to be widely cited. While the effect attenuates at very large scales, the protocol remains necessary for interpretable causal claims in today’s dominant explicit‑answer‑line benchmarks.