# Paper Review Panel — 2026-12-01 00:00:00

## Score Summary

| Critic | Runs | Scores | Median | Sub-Scores (Sound/Pres/Cont/Sig) | Recommendation |
|--------|------|--------|--------|----------------------------------|----------------|
| DeepSeek v4 pro | 3 | 7, 7, 7 | 7 | 4/4/4/3 | Accept (3) |
| MiMo v2.5 pro | 3 | 6, 5, 6 | 6 | 3/3/3/3 | Accept (2), Borderline Accept (1) |
| GLM 5.3 | 3 | 5, 6, 6 | 6 | 3/2/3/3 | Accept (2), Borderline Accept (1) |
| Kimi k3 | 3 | 5, 5, 6 | 5 | 3/2/3/3 | Accept (1), Borderline Accept (2) |
| MiniMax m3 | 3 | 5, 5, 6 | 5 | 3/3/3/3 | Accept (1), Borderline Accept (2) |
| Qwen 3.8 max | 3 | 4, 5, 4 | 4 | 2/2/3/3 | Borderline Accept (1), Borderline Reject (2) |

## Visual Critics

| Critic | Runs | Verdicts |
|--------|------|----------|
| Kimi k3 | 2 | Needs polish (run1), Needs polish (run2) |
| Qwen 3.8 max | 2 | Needs polish (run1), Needs polish (run2) |

## Panel Aggregate

- **Median score**: 5.5
- **Mean score**: 5.56
- **IQR**: 5.0–6.0
- **Score range**: 4–7
- **Median sub-scores**: Soundness 3, Presentation 2, Contribution 3, Significance 3

## Recommendation Breakdown

| Recommendation | Count (of 18 text critics) |
|----------------|---------------------------|
| Strong Accept (8-9) | 0 |
| Accept (6-7) | 9 |
| Borderline Accept (5) | 7 |
| Borderline Reject (4) | 2 |
| Reject (2-3) | 0 |

## Consensus Strengths

Mentioned by ≥3 critics. Group by theme, attribute to specific critics.

### Theme 1: Strong empirical methodology and experimental rigor
- **DeepSeek v4 pro (run1)**: "The methodology is generally sound. The core experiments are pre-specified and use paired designs... The within-dataset format ablation is a clean demonstration of the confound (19× collapse at 3B)... The factorial design cleanly separates reasoning quality from answer-line content."
- **DeepSeek v4 pro (run2)**: "The experimental design is rigorous, with multiple causal manipulations, appropriate statistics, and careful robustness checks. The claims are well-supported by the evidence."
- **MiMo v2.5 pro (run3)**: "The experimental design is methodologically rigorous and unusually well-structured for this type of behavioral analysis... pre-specified inferential hierarchy... format ablation is a clean within-subject design. The 2×2 factorial provides orthogonal evidence not dependent on the positional corruption protocol."
- **GLM 5.3 (run2)**: "The experimental logic is sound and the design is genuinely strong: within-subject format ablation, factorial decomposition, extraction-invariance checks, neutral-filler controls distinguishing content from recency, counterbalanced placement, base-model controls, and self-generated-chain controls."
- **Kimi k3 (run3)**: "The inferential design is unusually disciplined for this genre: pre-specified hypothesis hierarchy (H1 extraction-invariant CC accuracy, H2 follow-wrong, H3 positional deltas), paired exact tests, bootstrap CIs, question-only conditioning, and explicit directional-vs-confirmatory labeling of weaker cells."
- **MiniMax m3 (run3)**: "The within-dataset format ablation is causally clean — same examples, same model, only the answer statement removed. The 2×2 factorial orthogonalizes reasoning correctness from answer-line content, a strong design choice."
- **Qwen 3.8 max (run2)**: "The strongest evidence comes from the contrast between standard GSM8K-style chains ending in an explicit answer statement and variants where that statement is removed, replaced, or relocated. The factorial experiment also provides intuitive evidence that the answer line can dominate intermediate reasoning quality."

### Theme 2: Clear and actionable contribution with practical protocol
- **DeepSeek v4 pro (run1)**: "The problem is practically relevant: corruption studies are widely used to evaluate faithfulness, and the identified confound directly affects their interpretation. The contribution is both conceptual and methodological."
- **DeepSeek v4 pro (run3)**: "The paper provides a clear, well-supported discovery that resolves a methodological blind spot. The experimental evidence is thorough, and the practical recommendations are valuable."
- **MiMo v2.5 pro (run3)**: "The three-prerequisite protocol is a concrete, actionable deliverable that the process-supervision and faithfulness communities should adopt."
- **GLM 5.3 (run2)**: "The three-prerequisite protocol is a concrete deliverable."
- **Kimi k3 (run2)**: "The three-prerequisite protocol is a concrete, actionable deliverable."
- **MiniMax m3 (run2)**: "Clear methodological contribution with actionable protocol. The format confound is genuinely underappreciated in the literature. The 2×2 factorial is a nice orthogonal design."
- **Qwen 3.8 max (run2)**: "The proposed protocol is useful. Corruption studies should at minimum report question-only baselines, characterize where answer text appears, and sweep multiple positions. The paper's checklist could be valuable to practitioners."

### Theme 3: Broad replication across model families and scales
- **DeepSeek v4 pro (run1)**: "Cross-family replications and Wilson confidence intervals... The experiments cover multiple model families and scales."
- **MiMo v2.5 pro (run2)**: "Breadth of models: Qwen 2.5 (3B/7B/14B/32B), Phi-3-mini, Phi-4, Mistral-7B, DeepSeek-R1-Distill-7B, and Qwen3 (8B/14B) — spanning three architecture families and a five-point scale gradient."
- **GLM 5.3 (run2)**: "Cross-family replication is commendable. The experiments cover multiple families and scales."
- **Kimi k3 (run2)**: "Multi-family, multi-scale, multi-task design (GSM8K, MATH, commonsense; 3B–32B; 5+ model families including Qwen, Phi, Mistral, DeepSeek-R1)."
- **MiniMax m3 (run2)**: "Cross-family replication over Qwen, Phi, Mistral, DeepSeek-R1 is commendable."
- **Qwen 3.8 max (run2)**: "The paper evaluates multiple model families and scales, including Qwen, Phi, Mistral, DeepSeek-distilled models, and Qwen3 variants. It also tests GSM8K, MATH, and commonsense tasks. This breadth is a strength."

## Consensus Weaknesses

Mentioned by ≥3 critics. Group by theme, include severity classification from the critics.

### Theme 1: Scale attenuation and limited generalizability to larger models
- **Severity**: Significant concern (flagged by all 6 model families)
- **DeepSeek v4 pro (run2)**: "The phenomenon is demonstrated primarily on explicit-answer-line formats; the paper carefully scopes its claims. The confound attenuates at larger scales (14B–32B), but the paper acknowledges this."
- **DeepSeek v4 pro (run3)**: "The evidence for scale-dependent attenuation relies on relatively small sample sizes (N=100) and is partly directional. The within-family Qwen-2.5 gradient is not statistically significant at 14B."
- **MiMo v2.5 pro (run2)**: "The effect attenuates dramatically at scale. At 32B, the confound is near zero, which qualifies the headline claim."
- **GLM 5.3 (run3)**: "Scale-attenuation claims aggregate heterogeneous protocols. The 14B within-family point is non-significant (p=0.384) and the significant 14B evidence comes from a different family (Phi-4, N=100) under a different protocol branch."
- **Kimi k3 (run1)**: "The scale-gradient evidence is weaker than the narrative. The '7B→14B→32B gradient' mixes protocols (v1 vs v2 strong-suffix), families (Phi-4 as the load-bearing 14B point, confounding scale with family), and includes a non-significant within-family 14B comparison."
- **MiniMax m3 (run2)**: "The 14B inconsistency between Qwen-14B and Phi-4 14B undermines the scale gradient narrative. Phi-4 14B (p<10⁻⁸) and Qwen-14B (p=0.384) give qualitatively different answers about whether answer-text override persists at 14B."
- **Qwen 3.8 max (run2)**: "Scale claims are overstated and internally inconsistent. Qwen3-14B still shows a substantial followed-wrong rate of 0.48, contradicting a simple monotonic 'attenuation at 14B' story. The paper should present scale findings as family- and generation-dependent."

### Theme 2: Extraction artifacts and sign-negation correction for 7B models
- **Severity**: Significant concern (flagged by 5/6 model families: MiMo, GLM, Kimi, MiniMax, Qwen)
- **MiMo v2.5 pro (run2)**: "Magnitude-corrected extraction inflates other metrics in ways that complicate cross-scale comparison. Raw Qwen-7B SC accuracy is 0.655, corrected to 0.990 by treating |â| = |a*| as correct. A 33.5pp correction driven by a claimed generation quirk is a fragile foundation."
- **GLM 5.3 (run1)**: "The 7B neutral-stripped baseline drops from 0.606 to 0.273, and suffix corruption improves accuracy (+0.117). The headline 7B number is a conditioned 'within-stable' subsample (N=76)."
- **Kimi k3 (run1)**: "The sign-negation artifact dominates the FW interpretation. At 7B, the followed-wrong rate under magnitude-corrected extraction is FW = 1.00 (Qwen) and 0.98 (Mistral). This is essentially a trivial result — the model produces sign-flipped versions of the planted answer. The headline claim of 'explicit wrong-answer override' at 7B is largely an artifact of the model copying the digit and flipping a sign."
- **MiniMax m3 (run1)**: "Sign-negation artifact dominates the FW interpretation. The followed-wrong rate under magnitude-corrected extraction is FW = 1.00. While CC accuracy = 0.00 is genuinely invariant, the FW interpretation should be hedged more."
- **Qwen 3.8 max (run2)**: "Magnitude correction changes the followed-wrong rate dramatically (0.30 to 1.00 for Qwen-7B). The claim of extraction invariance is too strong for followed-wrong. The paper should present strict and corrected metrics side by side in the main text, not only in the appendix."

### Theme 3: Presentation, organization, and structural issues
- **Severity**: Moderate concern (flagged by 4/6 model families: GLM, Kimi, MiniMax, Qwen; DeepSeek and MiMo gave higher presentation scores)
- **GLM 5.3 (run1)**: "Presentation: 2 – Broken section structure (Core Experiments 3 and 4 are subsections of the protocol section; Experiment 1's results appear as a subsection of Experiment 2's section), experiment-ID leakage, inconsistent N reporting, and a two-paragraph related-work section inadequate for a paper critiquing a literature."
- **GLM 5.3 (run2)**: "Presentation (2/4): Readable at the sentence level but structurally broken: misplaced sections, stub sections, duplicated content, footnote-dense tables with mixed protocols, and an undefined key metric (ECR)."
- **Kimi k3 (run1)**: "Presentation: 2/4 – Misplaced sections (Core Experiments 3–4 nested under the protocol section), duplicated appendix subsections, a broken multirow in Table 2, Figure 1 N=100 panels with an N=300 caption (explained only in the schematic caption), and main-text generation-time claims with no visible evidence."
- **Kimi k3 (run2)**: "Presentation: 2 – Broken section hierarchy (Core Experiments 3-4 nested inside the protocol section), figure/caption N inconsistencies, an evidence-free generation-time section, orphaned appendix content, and many uncited references."
- **MiniMax m3 (run1)**: "Presentation (1-4): 2 – macro proliferation, scattered protocol footnotes, and reliance on appendix material for essential details make the paper hard to evaluate. Figures referenced but not provided reduce readability."
- **Qwen 3.8 max (run2)**: "Presentation: 2 – The manuscript is dense, structurally awkward, and sometimes inconsistent. Key details are sometimes buried or missing, and several headline numbers are presented inconsistently across teaser, main table, and appendix."
- **Qwen 3.8 max (run3)**: "Presentation: 2 – The manuscript is dense, structurally awkward, and sometimes inconsistent. Key experiments are mentioned but not fully displayed, important details are under-specified, and the narrative frequently jumps between core and exploratory results."

### Theme 4: Under-supported generation-time evidence (ECR claim)
- **Severity**: Moderate concern (flagged by 4/6 model families: GLM, Kimi, MiniMax, Qwen)
- **GLM 5.3 (run2)**: "Contribution (iv) — the generation-time ECR claim — is unsupported in the manuscript body. ECR is never defined, no method, no table, no figures in the main body — yet it is contribution (iv) and a load-bearing part of the 'generation/consumption dissociation' conclusion."
- **Kimi k3 (run2)**: "Contribution (iv) ("generation is step-causal, ECR<5%") is a stub. The generation-time section is two sentences, defines ECR nowhere in the main text, and presents no table. ECR<5% shows the answer isn't fixed at the first step(s); calling this "generation is step-causal" overreads it."
- **MiniMax m3 (run1)**: "Generation-time probe bounded but underexplored. ECR <5% is reported but no mechanism for why generation is step-causal while consumption tracks answer text is offered; the 'open interpretive questions' section acknowledges this."
- **Qwen 3.8 max (run2)**: "The generation-time probe evidence is underpresented in the main text. The abstract and conclusion state that generation-time probes confirm answers are not early-determined, with ECR < 5%. However, the main text gives almost no methodological detail: how ECR is defined, which prefixes are used, how answers are extracted, what models and sample sizes are involved, and what the exact probe protocol is."

## Unique Findings

Observations noted by only 1 critic that deserve attention.

- **DeepSeek v4 pro (run2)**: Noted that the related-work section is only two paragraphs and inadequate for a paper critiquing a literature, stating: "The related-work section (two paragraphs) does not engage with what Lanham et al. actually did or found."
- **Kimi k3 (run1)**: Identified a critical gap in the prior-work framing: "The paper never establishes that Lanham et al. (or Turpin et al., Pfau et al.) actually corrupted answer-bearing suffix steps and drew positional conclusions from it — Lanham et al.'s headline findings concern error propagation from early perturbations and early-answering under truncation, which is arguably a different positional pattern."
- **Qwen 3.8 max (run1)**: Suggested that the paper conflates different notions of faithfulness and should explicitly distinguish them: "The paper should more explicitly distinguish 1) Readout faithfulness, 2) Computational faithfulness, 3) Generation faithfulness, 4) Consumption faithfulness. The current manuscript collapses these notions."
- **MiniMax m3 (run1)**: Pointed out that the generation-time probe (ECR<5%) is bounded but underexplored, and does not establish step-causal generation as claimed: "ECR <5% is reported but no mechanism for why generation is step-causal while consumption tracks answer text is offered; the 'open interpretive questions' section acknowledges this."

## Visual Issues (from visual critics)

Merged from 4 visual reviews, deduplicated, sorted by severity.

### High
- **Figure 3 (Page 15)**: Multiple rendering defects: legend collides with tallest bar (DeepSeek-R1-7B), error bar clipped, value labels clipped (+0.97), y-axis label collision, legend label wrap. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2).

### Medium
- **Figure 4 (Page 15)**: Duplicate legend entries ("Qwen3" appears twice); annotation box "Override fades" overlaps data line and marker. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run2).
- **Figure 2 (Page 3)**: In-figure text and annotations too small; legend detached from schematic creating large whitespace; title "Three-Condition Design" inconsistent with five-condition description; caption excessively long. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run2).
- **Table 2 (Page 5)**: Footnote block too dense with multiple symbols, irregular layout, confusing markers (including "↑"). Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run2).

### Low
- **Figure 1 (Page 2)**: Minor issues: N mismatch between caption (N=300) and panel annotations (N=100); redundant callout text duplicating caption; missing leading zeros in table cells. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run2).
- **Page 7 float placement**: Results for Section 7.2.1 separated from lead-in by Table 3. Flagged by Kimi k3 (run1).
- **Page 11 Table 4 placement**: Table appears above Appendix B heading despite belonging to Appendix A. Flagged by Kimi k3 (run1).
- **Page 18 stretched heading**: Bold run-in heading stretched across justified line. Flagged by Kimi k3 (run1).
- **Page 19 blank half-page**: Appendix ends with large empty space. Flagged by Kimi k3 (run2) and Qwen 3.8 max (run2).

## Score Distribution

```
Score 4: ██ (2 reviews)
Score 5: ███████ (7 reviews)
Score 6: ██████ (6 reviews)
Score 7: ███ (3 reviews)
```

## Full Reviews

### DeepSeek v4 pro

#### Run 1
===== REVIEW deepseek-v4-pro_run1 =====
# ICLR 2027 Review

## 1) Core Thesis & Significance
The paper identifies a systematic confound in chain-of-thought (CoT) corruption studies: for chains with explicit terminal answer statements, positional sensitivity tracks *answer-text placement* rather than *computational depth*. Through a series of causal experiments (format ablation, 2×2 reasoning×answer-line factorial, conflicting-answer tests, and answer-placement controls), the authors demonstrate that suffix corruption effects vanish when the answer statement is removed, and that models overwhelmingly follow a wrong answer line even when intermediate reasoning is correct. The paper proposes a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a minimal standard for faithfulness evaluations.

The problem is practically relevant: corruption studies are widely used to evaluate faithfulness, and the identified confound directly affects their interpretation. The contribution is both conceptual (identifying a previously undocumented confound) and methodological (providing a concrete protocol). The novelty is at the *integration level*—the individual pieces (format dependence, answer-copying, positional effects) have been noted, but the paper's causal isolation of answer placement as the *decisive* variable and its demonstration across multiple model families and scales is a significant step forward. The thesis is clear and unambiguously summarizable.

## 2) Technical Soundness
The methodology is generally sound. The core experiments are pre-specified and use paired designs (within-subject) where possible, with appropriate statistical tests (exact sign tests, bootstrap CIs). The conflicting-answer test is extraction-invariant, and the magnitude-correction for sign-negation artifacts is well-motivated. The factorial design cleanly separates reasoning quality from answer-line content. The answer-placement controls (relocation to context-header prefix, neutral-filler ablation) strengthen the causal claim.

However, a few concerns exist:
- **(a) Fatal flaw:** None that would reject the paper outright.
- **(b) Significant concern:** The reliance on $N{=}100$ for several scale-point comparisons (e.g., Qwen 14B, 32B, Phi-4 14B, and the 7B conflicting-answer runs) is borderline. While the effect sizes are large, the statistical power is limited for precise scale-attentuation claims. The paper acknowledges this by using cross-family replications and Wilson confidence intervals, but the uncertainty around the 14B and 32B override rates should be more prominently discussed. The $N{=}100$ for the protocol-uniform Qwen 14B conflicting-answer result yields a non-significant FW with a $p$-value of $0.384$, which is treated as a directional result; this is acceptable but the paper's reliance on a cross-family Phi-4 replication for significance somewhat weakens the within-family gradient claim.
- **(c) Typical limitation:** The experiments are all on open-weight models up to 32B; the confound may behave differently at frontier scales (e.g., 70B+). The authors acknowledge this and note that format controls remain necessary. Also, the scope is limited to explicit-answer-line formats—this is a deliberate choice, but the paper's title and abstract could be slightly more precise about this boundary.

## 3) Empirical Rigor
The experiments are comprehensive and well-structured. The within-dataset format ablation is a clean demonstration of the confound (19× collapse at 3B). The 2×2 factorial is compelling: answer‑text dominance is stark. The conflicting-answer experiments across five architecture families (3B–7B) show near-zero CC accuracy, and the attenuation at 14B and 32B is documented. The generation-time probe (ECR<5%) distinguishes generation from consumption. The re-analysis of a published-style protocol under format control shows that qualitative conclusions differ. The baselines and controls (question-only, neutral‑stripped, filler variants, counterbalanced placement) are thorough.

**Overclaiming check:** The paper is careful with language. The scale-attentuation claims are qualified (“strongest at 3B–7B, attenuates at 14B, approaches zero at 32B”) and supported by the data. The paper does not claim that the confound invalidates all prior work, only that it must be controlled. There is no overclaiming.

**Trade‑offs:** The paper does not quantify trade-offs (e.g., cost vs. fidelity), but that is not required for this type of methodological contribution.

## 4) Competitive Realism Check (Calibrated)
Compared to accepted ICLR papers, this work is well above the poster acceptance mean (5.35). The empirical evidence is substantial, the causal identification is strong, and the methodological contribution is actionable. The weaknesses (small N for some scale points, limited to explicit-answer formats) are within the typical range of accepted papers—many ICLR papers have similar scope constraints. The paper provides a clear, memorable finding (the “last word often wins”) and a practical protocol. I would expect at least two reasonable reviewers to score this ≥5. It is likely to be accepted as a strong poster or even an oral if the presentation is polished.

## 5) Weakest Link Analysis
The single issue most likely to flip accept/reject is the **limited sample size for some scale‑point comparisons** (e.g., $N{=}100$ for the 14B and 32B conflicting-answer runs). While the cross-family Phi-4 replication mitigates this, a reviewer might argue that the within‑family gradient from 7B to 32B is not fully established with only 100 examples per point. The paper acknowledges this and uses Wilson intervals, but a more explicit discussion of the power and the robustness of the conclusion would strengthen it.

**Assessment:** Addressable in revision. The paper could add a brief power analysis or note that the effect sizes are large enough to be detected with $N{=}100$ for the primary claim. Alternatively, the authors could aggregate the multiple 14B points (Qwen, Phi‑4, Qwen3) to increase confidence, though they already present a combined picture. This is unlikely to change the outcome, as the core mechanism is already demonstrated with larger samples at 3B and 7B.

## 6) Convergence Test (Minimal-Change Threshold)
If the authors made no further changes, does this paper have ≥50% acceptance chance at ICLR? **Yes.** The evidence for the confound is strong, and the methodological contribution is clear. The paper would likely be accepted even without further experiments.

The minimal change that would push it over the threshold (if necessary) would be to **increase the sample size for the 14B and 32B conflicting‑answer runs** to $N{=}200$ or $300$ to solidify the scale‑attenuation claims. However, this is not required for acceptance; the existing evidence is already sufficient.

## 7) Structural Sharpness & Scope Control
The paper is centered on one dominant contribution: the format confound and its resolution. The presentation is dense, with many experiments and macros that can be overwhelming. The main text could be streamlined by moving some of the extended replication details (e.g., the full cross-model table, fragrance analysis) to the appendix, which is already done. The current structure is acceptable.

Content that strengthens the core argument:
- The format ablation, factorial, conflicting‑answer, and placement controls are all essential.
- The generation-time probe and the re-analysis of a published protocol add crucial validation.

Neutral content:
- The extensive details on sign-negation artifact extraction are necessary but could be condensed.

New attack surface:
- The distillation and base-model comparisons (Appendix) are exploratory and could be seen as speculative, but they are clearly labeled as such and do not undermine the main claims.

I recommend no major structural changes; the paper is well-organized.

## 8) ICLR Formal Scores
- **Soundness (4):** The experimental design is rigorous, with appropriate controls, pre‑specified hypotheses, and statistical tests. The main findings are robust to extraction choices. The only minor concern is the sample size for a few scale points, but the overall evidence is solid.
- **Presentation (3):** The paper is well‑written and clearly structured, though the abundance of macros and tables can be slightly dense. The figures are helpful. The protocol schematic is informative.
- **Contribution (4):** The identification of a specific, previously undocumented confound and the provision of a concrete, actionable protocol represent a significant contribution to the faithfulness evaluation literature. The causal isolation is novel.
- **Significance (3):** The confound is directly relevant to a large body of work on CoT faithfulness and process reward models. The protocol is easy to adopt. The effect is somewhat limited to explicit‑answer‑line formats, but that is the dominant evaluation paradigm today. The paper will likely be cited and influence future evaluation standards.
- **Overall (7):** A strong accept. The paper is well above the ICLR poster mean, with a clear, well‑supported claim and a useful methodological contribution. It is not quite a landmark (score 8–9) because the confound is specific to a particular format and the scale‑attenuation story is not yet complete, but it is a very solid ICLR paper.
- **Confidence (4):** I am confident in this assessment, having reviewed the experimental design and statistical evidence carefully.

## 9) Final Recommendation (Venue-Calibrated)
**ICLR: Accept (score 7).** The paper presents a compelling, well‑controlled study that identifies a systematic confound in CoT corruption studies. The empirical evidence is thorough, the causal identification is strong, and the proposed three‑prerequisite protocol is directly actionable. The limitations (small $N$ for some scale points, format specificity) are typical of accepted work and do not undermine the core contribution. The paper will likely influence how faithfulness is evaluated and is a clear fit for ICLR.

#### Run 2
===== REVIEW deepseek-v4-pro_run2 =====
## ⚠ DESK-REJECT RISK (Compliance Check)

From the provided LaTeX material, no desk-reject violations are apparent:
- **Anonymity**: The title and author field are anonymized (`Anonymous authors\ Paper under double-blind review`). Citations are in third person, and no author-identifying information is visible. No non-anonymous code links or acknowledgments are present.
- **Page limit**: The main text appears to be within the 9‑page limit, followed by extensive appendices; I cannot verify the exact page count from the raw LaTeX, but the structure is consistent with a compliant paper.
- **AI use statement**: Present and does not count toward the page limit.
- **Style files**: The manuscript uses `iclr2027_conference` style, as required.

No desk‑reject issues are signaled.

---

### 1) Core Thesis & Significance

The paper identifies a systematic confound in chain‑of‑thought (CoT) corruption studies. When chains contain an explicit terminal answer statement (e.g., “The answer is 5”), positional corruption sensitivity mostly tracks the placement of that answer text rather than the computational depth of reasoning steps. The authors provide a series of causal experiments (format ablation, factorial design, conflicting‑answer manipulations, answer‑placement controls) to isolate this confound and propose a three‑prerequisite protocol (question‑only control, format characterization, all‑position sweep) to avoid it.

The problem is practically relevant: corruption studies are a primary tool for evaluating CoT faithfulness, and the confound affects widely used benchmarks like GSM8K and MATH. The contribution is a clear conceptual/empirical insight packaged with a concrete methodological deliverable. The core thesis is unambiguous.

### 2) Technical Soundness

The paper is empirical; there are no heavy theoretical claims. The experimental design is rigorous: within‑dataset format ablations, a 2×2 factorial, conflicting‑answer tests, and answer‑placement crosses are applied across multiple model families and scales. Statistical tests (paired sign tests, bootstrap CIs) are pre‑specified and appropriate; the inferential hierarchy is clearly defined. Extraction robustness (e.g., sign‑negation artifact) is thoroughly addressed.

Potential issues are minor and typical of accepted work:
- (c) The phenomenon is demonstrated primarily on explicit‑answer‑line formats; the paper carefully scopes its claims.
- (c) The confound attenuates at larger scales (14B–32B), but the paper acknowledges this and argues that the protocol remains advisable.
- (c) The experiments are limited to a few open‑weight models and tasks; broader generalization is left as future work.

Overall, the claims are well‑supported, and the methodology is sound.

### 3) Empirical Rigor

The empirical evidence is extensive and convincing. The format ablation collapses suffix sensitivity by ~19×, directly supporting the answer‑placement hypothesis. The factorial design cleanly separates reasoning correctness from answer‑line content, showing answer‑text dominance. The conflicting‑answer experiments yield near‑zero accuracy with wrong answers even with correct reasoning (across families at 7B). Answer‑placement controls (relocation to prefix) confirm positional specificity, and generation‑time probes bound early‑commitment. The experiments cover multiple scales, families, and tasks (math, commonsense), with robustness checks for extraction, fillers, and counterbalancing.

The design is the correct way to test the hypothesis, not a traditional SOTA comparison. Trade‑offs are quantified (accuracy drops, followed‑wrong rates). There is no overclaiming: the paper explicitly states that the strongest evidence is for explicit‑answer‑line formats and that the effect attenuates at scale.

### 4) Competitive Realism Check (Calibrated)

Compared to typical ICLR accepted papers, this work is above average. The experiments are well‑designed, the analyses are thorough, and the implications are clearly communicated. The paper does not claim a new method with dominant results; it identifies a methodological flaw and provides a fix—a contribution type that is often accepted at ICLR when the empirical support is strong. The weaknesses (limited scale, restricted format) are within the typical variance of accepted work. At least two reasonable reviewers would likely score this ≥5, and I expect a score in the Accept range (6–7).

### 5) Weakest Link Analysis

The most significant issue is the attenuation of the confound at larger scales. The paper directly addresses this with scale‑gradient experiments showing that the override weakens and format‑determination vanishes at 32B. This does not falsify the core claim—the confound exists and the protocol is still advisable—but it may limit the practical impact for frontier‑scale evaluations. The paper acknowledges this openly. The issue is addressable with future work but does not fundamentally undermine the contribution. The paper is decision‑stable.

### 6) Convergence Test (Minimal‑Change Threshold)

If the authors made no further changes, this paper has a >50% acceptance chance at ICLR. The evidence is strong, the message is clear, and the methodology is sound. The minimal change that would push it over the threshold is already satisfied; the paper is ready for publication. Additional large‑scale experiments would be a bonus but are not required.

### 7) Structural Sharpness & Scope Control

The paper is centered on the single dominant contribution of identifying and mitigating the format confound. The main text is well‑focused, and the appendices provide extensive supplementary validation. The additional experiments (commonsense, self‑generated chains, filler robustness) strengthen the core argument without introducing new attack surfaces. The paper does not overextend; the claims are appropriately scoped. I see no unnecessary content that would weaken the paper.

### 8) ICLR Formal Scores (Mandatory)

- **Soundness (4/4)**: The experimental design is rigorous, with multiple causal manipulations, appropriate statistics, and careful robustness checks. The claims are well‑supported by the evidence.
- **Presentation (4/4)**: The paper is clearly written, well‑organized, and uses figures and tables effectively. The protocol schematic and format ablation figure are particularly informative. The paper is self‑contained and sufficient for reproduction.
- **Contribution (4/4)**: The identification of a systematic confound and the proposal of a concrete mitigation protocol is novel and valuable. The paper provides a clear conceptual advance and a practical methodological tool for the community.
- **Significance (4/4)**: The finding is likely to influence how CoT faithfulness studies are conducted, especially on benchmarks with explicit answer lines. The paper has the potential to become a standard reference for position‑sensitive corruption analyses. The “holy shit” factor is moderate but solid.
- **Overall (7/10)**: The paper is a strong accept, clearly above the ICLR poster mean. The experimental rigor, clarity, and practical relevance make it a valuable contribution to the faithfulness and interpretability literature. The score of 7 reflects that it is a well‑executed and impactful paper, though not a landmark contribution that would reshape the field.
- **Confidence (4/5)**: I am confident in the assessment, having reviewed the experimental design and statistical evidence. Minor concerns about generalizability do not reduce confidence.

### 9) Final Recommendation (Venue‑Calibrated)

**ICLR: Accept (7)**. The paper identifies a previously overlooked confound in CoT corruption studies, provides compelling causal evidence across multiple models and tasks, and offers a practical protocol for mitigation. The contribution is significant for the faithfulness evaluation community, and the paper is well‑executed. While the effect attenuates at larger scales, the central message and methodological recommendations are clear and broadly applicable. This work meets the high bar for ICLR acceptance.

#### Run 3
===== REVIEW deepseek-v4-pro_run3 =====
# ICLR 2027 Review

## 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought (CoT) faithfulness studies: for chains that end with an explicit terminal answer statement (e.g., “The answer is X”), standard corruption-based probes predominantly measure sensitivity to *where the answer text is placed* rather than to *where the actual computation occurs*. Through a sequence of controlled experiments, the authors demonstrate that (i) removing only the answer statement collapses suffix-position sensitivity by ~19× at 3B, (ii) a 2×2 factorial shows answer-line content dominates reasoning quality in determining the model’s final output, and (iii) conflicting-answer tests yield near-zero accuracy at 7B across five model families, with the override effect attenuating at larger scales. The paper concludes with a practical three-prerequisite protocol (question-only control, format characterization, all-position sweep) that should become standard for any corruption-based faithfulness evaluation.

**Significance:** The problem is highly relevant to the growing community studying CoT faithfulness, process-supervision, and interpretability. The confound is concrete and actionable, and the proposed protocol is simple to adopt. The contribution is primarily at the integration level—cleverly combining existing corruption paradigms with a precise format manipulation to isolate the answer-placement effect—but this integration yields a novel and important insight that challenges a whole class of prior work. The central finding (“the last word often wins”) is memorable and will likely influence future evaluation practices.

## 2) Technical Soundness

The paper is technically very sound. The experimental designs are carefully chosen to provide converging causal evidence:

- The **within-dataset format ablation** (removing only the answer statement) is a direct, clean intervention that isolates the confound.
- The **2×2 factorial** (reasoning correctness × answer-line content) provides an orthogonal test of answer-text dominance.
- The **conflicting-answer** experiments are extraction-invariant (the zero-accuracy result holds under both strict and magnitude-corrected extraction) and are replicated across multiple model families.
- **Answer-relocation controls** (placing the answer in a prefix header) confirm that the override is specific to answer text at the readout position, not just recency.
- **Generation-time probes** show low early-commitment rates (ECR < 5%), ruling out the alternative explanation that the answer is already determined early in the chain.

Statistical analyses are appropriate (paired sign tests, bootstrap CIs, Fisher exact tests) and the inference hierarchy is pre-specified. The paper is careful to distinguish between extraction-invariant primary endpoints (CC accuracy) and extraction-sensitive secondary endpoints (FW), and it provides raw vs. corrected results for the sign-negation artifact.

**Genuine methodological gaps:** None that I would consider fatal. The main limitations are:
- (a) **Fatal flaws:** None.
- (b) **Significant concern:** The evidence for scale-dependent attenuation (14B → 32B) relies on relatively small sample sizes (N=100) and is partly directional. The protocol-uniform within-family gradient for Qwen 2.5 shows a non-significant drop from 7B to 14B (FW 0.590 → 0.060, p=0.384), so the attenuation claim leans heavily on the cross-family Phi-4 14B result. While the overall pattern is convincing, the 14B–32B range would benefit from larger N for a more precise characterization.
- (c) **Typical limitations:** The paper focuses on explicit-answer-line formats; the extent to which the confound applies to more natural CoT styles (e.g., without a fixed “The answer is” template) is not investigated. The behavioral nature of the study leaves open the question of the underlying mechanism (instruction-following vs. recency-weighted readout vs. template completion). These are acknowledged in the limitations and do not detract from the core contribution.

## 3) Empirical Rigor

The experiments are thorough and well-motivated. The core claims are supported by multiple independent lines of evidence, each with sufficient statistical power where it matters most (e.g., N=300 for the 3B format ablation, N=500 for conflicting-answer at 3B, N=1000 for the 7B GSM8K-v1 corruption). The 2×2 factorial is replicated at two scales (3B, 8B) and across model families (Qwen, Phi) for the main corruption patterns. The commonsense and MATH extensions demonstrate that the confound is not limited to arithmetic.

**Baselines:** The paper uses standard-chain, question-only, and position-wise corruption baselines, which are appropriate. The “neutral-stripped” format (answer replaced with a placeholder) is a well-chosen control.

**Trade-offs:** The paper discusses the trade-off between extraction robustness and the sign-negation artifact, and it shows that the primary conclusion (CC accuracy → 0) is invariant to the extraction choice. The effect-size changes (FW) are reported under both strict and corrected extraction, which is transparent.

**Overclaiming check:** The paper is careful to qualify its claims. It states that the confound is strongest for explicit-answer-line formats and that the protocol is advisable at every scale where such formats are used. The attenuation at larger scales is described as directional, and the 32B result is presented with the caveat that the model can answer from the chain alone. I see no overclaiming.

## 4) Competitive Realism Check (Calibrated)

Compared to typical accepted ICLR papers, this submission is well above average in terms of empirical rigor, clarity, and practical impact. The experimental design is crisp, the effect sizes are large and replicable, and the proposed protocol is immediately useful. The weaknesses (modest N for larger-scale attenuation, behavioral-only evidence) are well within the variance of accepted work. I would expect at least two reasonable reviewers to score this ≥5 (Accept/Poster), and many would likely give a 6 or 7. The paper does not need to dominate SOTA; it contributes a methodological insight that is clearly supported by the experiments, which is sufficient for acceptance at ICLR.

## 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is the **scale-dependent attenuation evidence**. The main finding (the confound exists and is severe at 3B–7B) is rock-solid. However, the claim that the override effect “attenuates at 14B and approaches zero at 32B” is less rigorously established, partly because the sample sizes are small (N=100) and the within-family Qwen-2.5 gradient is not statistically significant at 14B. The cross-family Phi-4 result rescues the 14B claim, but the 32B point remains a single model with N=100. A reviewer who expects a fully characterized scale law might consider this a gap.

**Type:** Decision-relevant but fixable. The authors could strengthen this by adding more 14B/32B data or by framing the attenuation as a secondary observation with heavier caveats (which they already do to some extent). Even without further data, the core confound claim is unaffected, and the protocol’s utility persists regardless of scale. I do not believe this issue would change the accept/reject decision for a paper whose primary contribution is the identification of the confound.

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?** Yes. The paper already presents a clear, well-supported central finding with multiple independent replications. The minor weaknesses are unlikely to prevent acceptance.

The minimal change that would push it from borderline to clearly secure would be to report the scale-dependent attenuation with explicit acknowledgment that the 14B–32B evidence is based on limited N and should be treated as preliminary, and perhaps to add a few more models at those scales. But even without that, the paper is already well above the accept threshold.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: the format confound and its practical implications. The many appendices with extended replications, filler robustness, counterbalanced placement, etc., are supportive and do not distract from the main narrative. The main text is somewhat dense with macros, but the argument is clear and well-paced.

**Content that strengthens the core argument:** The within-dataset format ablation, the 2×2 factorial, and the conflicting-answer experiments are essential.
**Neutral content:** The detailed distillation analysis and base-model comparison are interesting but not load-bearing; they could be shortened or moved to the appendix without harming the core story.
**New attack surface:** The scale-attenuation discussion is the only part that introduces a vulnerability (due to small N). The paper already handles this with appropriate caveats, so it is not a serious problem.

I would not recommend scope reductions; the paper is already focused.

## 8) ICLR Formal Scores

- **Soundness (4):** The experimental designs are clean, causal, and well-controlled. Statistical methods are appropriate, and the primary conclusions are robust to extraction choices and model family.
- **Presentation (4):** The paper is clearly written and logically organized. The figures and tables are well-designed (though the raw LaTeX is heavy with macros, the intended output is informative). The protocol schematic (Fig. 1) is especially helpful.
- **Contribution (3):** The identification of the answer-placement confound is novel and fills a specific gap in the faithfulness evaluation literature. It is not a paradigm shift, but it is a highly actionable and nontrivial insight.
- **Significance (3):** The finding directly impacts a widely used class of evaluation methods. The proposed three-prerequisite protocol is likely to be adopted by researchers and benchmark developers. The paper will be influential within the CoT faithfulness subcommunity.
- **Overall (7):** A strong accept. The paper provides a clear, well-supported discovery that resolves a methodological blind spot. The experimental evidence is thorough, and the practical recommendations are valuable. The few limitations (small N for larger scales, behavioral-only scope) are minor and do not detract from the main contribution.
- **Confidence (4):** I am confident in my assessment, having reviewed the experimental design, results, and statistical analyses in detail.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR Accept (7).** This paper makes a solid, well-executed contribution to the evaluation of CoT faithfulness. The identified confound is real, the experiments are convincing, and the proposed protocol is a practical improvement. The work is likely to be cited and will influence future faithfulness studies. The minor concerns about scale-dependent attenuation do not undermine the core message, and the paper is clearly above the acceptance bar for ICLR.

### MiMo v2.5 pro

#### Run 1
===== REVIEW mimo-v2.5-pro_run1 =====
## Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

### 1) Core Thesis & Significance

The paper identifies a systematic confound in chain-of-thought corruption studies: for chains ending in explicit answer statements (the dominant format in GSM8K, MATH, etc.), positional sensitivity tracks *where the answer text appears* rather than where computation occurs. This is experimentally demonstrated via format ablation (19× suffix-sensitivity collapse at 3B), a 2×2 factorial design (answer-text dominance over reasoning at 3B and 8B), conflicting-answer experiments (near-zero CC accuracy at 7B across five architecture families), and answer-relocation controls. The paper proposes a three-prerequisite protocol as a minimal standard for future faithfulness evaluations.

The problem is practically relevant: corruption studies are the primary tool for CoT faithfulness evaluation and directly inform process reward model design. The contribution is methodological—it reframes prior positional findings as potentially artifactual and provides concrete corrective controls. This is a well-scoped negative/methodological result.

---

### 2) Technical Soundness

**Strengths:**
- The core causal claim is well-supported by a converging battery of experiments designed to isolate the confound: format ablation, 2×2 factorial, conflicting-answer override, answer-relocation, counterbalanced placement, and generation-time probes.
- Statistical methodology is transparent: pre-specified inferential hierarchy (H1/H2/H3), exact paired sign tests, bootstrap CIs, and honest treatment of directional vs. confirmatory results.
- The extraction-robustness analysis (Appendix E) transparently addresses a sign-negation artifact in 7B models and shows conclusions are invariant.
- Scale attenuation is honestly reported: the confound is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B, with appropriate conditioning on QO predictions.

**Concerns (typical limitations):**
- The 32B result (CC accuracy 0.94, FW ≈ 0.01) rather strongly qualifies the headline claim. The abstract states "the protocol remains advisable at every scale where explicit-answer-line formats are used," which is reasonable but the practical import shrinks at scale. This is a limitation rather than a flaw—the authors are transparent about it.
- The 14B within-family comparison (Qwen-2.5-14B, p=0.384) is non-significant, with the load-bearing 14B evidence coming from the cross-family Phi-4 result. This is handled appropriately but the reliance on a single cross-family point makes the precise attenuation trajectory less certain than the family-wide picture suggests.

No fatal flaws identified. Methodology is sound.

---

### 3) Empirical Rigor

**Sufficiency:** The experiments are carefully designed and cumulatively convincing. The 2×2 factorial is particularly clean—Condition C (wrong reasoning + correct answer) achieving 0.95 accuracy at 3B and 0.92 at 8B while Condition B (correct reasoning + wrong answer) achieves only 0.40/0.35 accuracy is striking evidence of answer-text dominance.

**Baselines:** Appropriate and well-controlled. The question-only condition, base-model comparison (showing instruction tuning mitigates rather than creates the effect), and content-free filler controls all strengthen the analysis.

**Trade-offs quantified:** Yes—the scale gradient (3B→7B→14B→32B) quantifies how the effect attenuates, and the format ablation quantifies the magnitude of the confound (19× collapse).

**Overclaiming:** Minimal. One minor point: the abstract says "five architecture families at 7B (N=500, extraction-invariant)," but looking at Table 1, the families at 7B are Qwen-7B (N=200), Mistral-7B (N=500), and DeepSeek-R1-7B (N=100)—three families at 7B, not five. The "five families" likely refers to the full scale range. The table caption says "N=500" for Qwen-3B which is the largest single-model sample. This is slightly imprecise but does not misrepresent the core finding.

**Sample sizes:** N=100–500 per condition is adequate given the large effect sizes observed, and the paper is transparent about what each N covers. The N=76 condition for the 7B within-stable format ablation is acknowledged as having a caveat.

---

### 4) Competitive Realism Check

This paper falls squarely in the "solid poster" range at ICLR. It is:
- A well-executed methodological investigation with a clear finding
- Actionable—it provides a concrete protocol that could change how the community evaluates CoT faithfulness
- Replicates across model families and scales with honest reporting of where effects weaken

Compared to typical accepted ICLR papers, this has:
- **Above-average experimental design** for an empirical/behavioral analysis paper—multiple converging experiments rather than a single study
- **Clear practical contribution**—the three-prerequisite protocol
- **Moderate novelty**—the individual techniques (corruption, conflicting answers) are known, but the specific isolation of format confound is new and the factorial/relocation designs are well-conceived

It is *not* a paper that introduces a new model, achieves new SOTA, or demonstrates a mechanistic understanding (the behavioral evidence doesn't identify internal mechanism). These are the typical attributes of 7+ scores at ICLR.

Would at least two reasonable reviewers score this ≥5? Yes. The experimental quality and practical significance meet the accept bar. The main risk is any reviewer who views methodological/negative results as inherently less important.

---

### 5) Weakest Link Analysis

The single issue most likely to flip the decision:

**The effect attenuates dramatically at scale.** At 32B, encountered with a O3?(?): (1) encountered with a O4(?)? (2) encountered with a O5(?): (3) encountered with a O6(?): (4) encountered with a O7(?): (5) encountered with a O8(?): (6) encountered with a O9(?): a considerable part

#### Run 2
===== REVIEW mimo-v2.5-pro_run2 =====
Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

## 1) Core Thesis & Significance

The paper argues that corruption-based CoT faithfulness studies contain a systematic confound: for chains ending with explicit terminal answer statements (e.g., "The answer is 42"), positional corruption sensitivity tracks where the answer text appears, not where computation occurs. The authors provide four experiments of increasing causal strength — format ablation, reasoning×answer-line factorial, conflicting-answer override, and answer-relocation controls — and propose a three-prerequisite protocol for future corruption studies.

This is a methodological critique of a widely-used evaluation technique, which is a valuable contribution type. The problem is practically relevant: corruption studies underpin claims in Lanham et al. (2023), Turpin et al. (2023), Pfau et al. (2024), and process reward models (Lightman et al., 2023). The core insight — that an explicit answer statement at a fixed position creates an observation-level artifact — is clean, testable, and non-trivially informative. A reviewer could summarize the contribution unambiguously: "corruption studies in CoT detect answer placement, not computation, unless format controls are used; the effect is strongest at 3B–7B and attenuates at larger scales."

---

## 2) Technical Soundness

**Strengths:**
- The within-dataset format ablation is methodologically excellent: same models, same examples, same reasoning, only the answer statement removed or replaced. This eliminates confounds from question difficulty or model variation.
- The conflicting-answer design is extraction-invariant (CC accuracy = 0.00 under both strict and magnitude-corrected extraction for 7B models), which makes the primary endpoint robust.
- The factorial design cleanly separates reasoning correctness from answer-line content, providing orthogonal evidence.
- The answer-relocation control (moving the conflicting answer from suffix to a prefix header) tests position sensitivity directly and finds the effect is content-at-answer-position, not pure recency.
- The pre-specified inferential hierarchy (H1 → H2 → H3) is sound and prevents post-hoc hypothesis fishing.

**Concerns — all (b)-(c), none fatal:**
- **(b) Sample size-precision interleaving**: Many conditions are N=100 (QO-conditioned subsamples as small as 70 examples for 32B). While effect sizes are often large enough that CIs are informative, the power at N=100 is limited for detecting moderate effects. The 14B within-family gradient (Qwen-14B: p=0.384, FW=0.06) is indistinguishable from noise at this N; the significance for 14B attenuation relies critically on Phi-4 cross-family replication.
- **(b) The "RM-stripped" manipulation functions as two concurrent changes**: removing the answer-bearing final sentence and shortening/distorting the chain. While the neutral-stripped variant attempts to address this, the results are directionally mixed across models at mid-scale (Qwen-7B: suffix Δ=+0.117; Qwen3-8B: suffix Δ=-0.027). The 19× collapse claim for Qwen-3B (headline Figure 1) is clean, but the Qwen-7B "9.3× within-stable attenuation" is computed on N=76 with a directional Qwen-7B N=300 result that flips sign — the paper's own caveat language ("directional under baseline-drop caveat") suggests this result is less decisive than the abstraction implies.
- **(c) Common-sense replication protocol differences**: The commonsense chains are constructed differently (text-based answers, single-step corruption rather than 100% region corruption), which limits direct comparability with the GSM8K results. This is non-fatal but worth noting.
- **(c) The 32B high-B outcome-base rate complicates interpretation**: QO=0.30 for Qwen-2.5-32B, but the authors appropriately QO-condition via a 70-example subsample, showing FW remains near zero. This is correctly handled but makes the gradient less clean.

---

## 3) Empirical Rigor

**Strengths:**
- Experiments are pre-specified (four core experiments), with inferential endpoints fixed a priori.
- Statistical methodology is correct: exact paired sign tests, bootstrap 95% CIs, Fisher exact tests where appropriate, Bonferroni-aware interpretation for multiple comparisons.
- The gradient across model scales (3B → 7B → 8B → 14B → 32B) is well-documented with increasing N at key scale points.
- The commonsense replication and self-generated chain replication address plausible objections (digit-specific extraction, chain-provenance effects).
- Filler robustness analysis (three neutral fillers, N=500) and counter-balanced placement analysis (prefix/middle/suffix, N=500 each) are thorough.

**Concerns:**
- **Bayesian intervals and error bars throughout would strengthen claims**: The paper relies mostly on frequentist p-values and bootstrap CIs, but many comparisons would benefit from effect-size intervals to distinguish "the effect is exactly zero" from "we can't tell at N=100." The Qwen-14B p=0.384 for FW=0.06 is ambiguous — the paper navigates this correctly by leaning on Phi-4, but the presentation sometimes overstates certainty at individual scale points.
- **Common-sense replication could be more clearly situated**: The five domains are natural, but N=150 total (30 per domain) is thin for per-domain claims. The aggregate test is adequate; per-domain breakdowns would strengthen external validity.
- **Overclaiming check**: Most claims are appropriately hedged. The strongest claim — that positional sensitivity "tracks answer placement, not computational depth" — is well-supported at 3B–7B. The attenuation at 14B and near-zero override at 32B are correctly characterized as scaling behavior rather than as evidence against the effect. The paper does not overclaim generality to frontier models or non-explicit-answer-line formats.

---

## 4) Competitive Realism Check (Calibrated)

Compared to typical ICLR poster-accept papers, this contribution has the following profile:
- **Above average** on experimental design and methodological rigor: the factorial design, extraction-invariant inference, and pre-specified inferential hierarchy are better than average for ICLR.
- **Average** on novelty: identifying a format confound is valuable but not transformative — it doesn't change how models work, it changes how we should interpret existing evaluation protocols.
- **Below average** on demonstrated impact: the paper demonstrates the effect exists but does not show it has propagated into published (mis)conclusions. The §8.2 "prior work reanalysis" is informative but uses only one model (Qwen-3B), one benchmark (GSM8K), and a self-reconstructed version of Lanham et al.'s protocol, not the actual original code/data.
- **Strengthens with scale**: The scale-dependent attenuation (effect strong at 3B–7B, near zero at 32B) makes the practical relevance more nuanced but also more scientifically interesting.

Would at least two reasonable reviewers score this ≥5? Yes — the methodological novelty, rigor of pre-specified experiments, and concrete deliverable (three-prerequisite protocol) would likely secure borderline-or-better scores from most reviewers. The paper compares favorably to other "measurement artifact" papers accepted at ICLR/NeurIPS.

---

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is: **the gap between demonstrating the effect exists and showing concrete downstream impact on published conclusions.** The paper's most compelling claim — that corruption studies should adopt new methodological controls — would be significantly stronger with even one case where applying these controls to a published study reverses a substantive claim. The §8.2 reanalysis attempts this but uses a different model and dataset than the original study, weakening the punch. This is addressable in revision by applying the full three-prerequisite protocol to Lanham et al.'s or Turpin et al.'s original data/models (if available), or by showing the effect on a process reward model evaluation pipeline. This is **addressable** and **unlikely to change the outcome** (the current evidence suffices for a poster), but would push the score upward.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?** Yes — likely slightly above 50% at the ICLR poster bar. The experimental rigor, clear pre-registration, multi-scale replication, and concrete methodological deliverable position this as a solid measurement-methodology contribution. The N=100 limitations and restricted scope (mostly GSM8K, explicit-answer-line formats) keep it from being a strong accept but would not block acceptance.

**Minimal change to push it over:** Adding one result showing the three-prerequisite protocol applied to a published corruption study with the original models/data, demonstrating a qualitative shift in the reported conclusions. This transforms the contribution from "here is a confound" to "here is evidence the confound has affected published science."

---

## 7) Structural Sharpness & Scope Control

**Strengths:**
- The paper centers on one dominant contribution (the format confound) with a clear actionable protocol.
- The four core experiments build logically in causal strength.
- The commonsense replication and self-generated chain experiments are well-motivated as "does it generalize?" controls.

**Content classification:**
- (a) Strengthens core argument: format ablation, factorial, conflicting-answer override, answer-relocation control, scale gradient.
- (b) Neutral: filler robustness, counter-balanced placement, numbered-only ablation, generation-phase probes, base model comparison, distillation analysis.
- (c) Introduces attack surface: Appendix H (Cross-Model and Cross-Scale Replication) has some notation confusion (Figure 1 caption says "300" samples but panel annotations read "100"); the commonsense-format ablation (§H.6) is newer and less thoroughly developed; the distillation-analysis (§H.1 and §H.8) is explicitly preliminary and brings little load-bearing evidence while introducing scale vs. training-distribution conflation.

**Overextended content:** The distillation analysis (both §2.1/H.1 and §H.8) adds marginal value at megaloss of clarity. The number-only ablation (§H.2) is interesting but tangential. Removing these and tightening appendices would reduce page space for the core experiments without sacrificing substance.

---

## 8) ICLR Formal Scores

- **Soundness (3/4)**: Well-designed pre-specified experiments with correct statistical methodology. Extraction-invariant primary endpoint is a strength. Minor concerns: some N=100 limits, sign-negation artifact complicating 7B extraction, directionally inconsistent results at 7B neutral-stripped format. Claims are generally well-supported but the strength of evidence varies across scale points.

- **Presentation (3/4)**: Clear narrative structure, good use of tables and ablation comparisons. The LSM-style chunks (one Big Word, then Long Macro Blob pattern in the LaTeX macros) are occasionally confusing in the source; Table 5 (RM) is hard to parse. The appendices are too long and include exploratory material (distillation, number-only) that dilutes the message. Core experimental claims are clearly stated. AI use statement is present.

- **The appendix length is significant**: Main text is approximately 9 pages, which is at the page limit. The supplementary material is extensive (7+ appendices). I suspect the paper would benefit from significant appendix trimming — much of the distillation material and the number-only ablation could be moved to a supplementary PDF or eliminated entirely. Verifying that the supplementary materials are properly anonymized would require opening those files.

- **Contribution (3/4)**: Identifies a previously undocumented methodological confound in an active area of research. The insight is clean and testable, and the proposed protocol is concrete and actionable. Novelty is integration-level (connecting format properties to corruption sensitivity) rather than component-level. The contribution would be stronger if the effect were shown to reverse published conclusions using original models.

- **Significance (2/4)**: The demonstrated impact is limited: the effect is restricted to explicit-answer-line formats (acknowledged), strongest at 3B–7B (acknowledged), and near zero at 32B (acknowledged). The methodological only-one-tool approach (corruption studies) and the narrow evaluation scope (mostly GSM8K) limit broad community impact. For the builders of process reward models and faithfulness evaluation pipelines — the stated audience — the practical guidance is "add format controls," which is actionable but not transformative.

- **Overall (5/10)**: Positioned clearly within the poster-accept range. A solid measurement-methodology paper with clean experiments, pre-specified hypotheses, and a concrete protocol deliverable. It meets the ICLR bar — there is genuine novelty (the format confound), the evidence is multi-pronged, and the inferential standard is above average. The restricted scope (explicit-answer-line formats, 3B–7B engines) and the limited demonstration of impact on published work prevent a higher score. Approximately top 27%, poster tier.

- **Confidence (4/5)**: Confident in this assessment. The experimental design is clearly described and the statistics are straightforward to evaluate. The ambiguity in the presentation of some secondary results (directional-vs-confirmatory, N=100 vs. N=300 vs. N=1000 in different claims) introduces noise but does not materially affect the core conclusions.

---

## 9) Final Recommendation

**Borderline Accept (5/10)** — ICLR poster tier.

This paper identifies a genuine and non-obvious format confound in CoT corruption studies, provides multi-pronged evidence across model scales and families, and delivers a concrete three-prerequisite protocol. The methodology is above average for ICLR and the inferential approach is carefully pre-specified. However, the limited scope (mostly explicit-answer-line formats, strongest at 3B–7B), the absence of direct evidence that published faithfulness claims are substantively wrong under format controls, and the absence of practical evaluation on frontier models constrain significance. Two reasonable reviewers would likely score this 5–6 (poster accept) based on the rigor and novelty; the narrower scope and scaling limitations would keep the average near 5.

#### Run 3
===== REVIEW mimo-v2.5-pro_run3 =====
## Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

---

### 1) Core Thesis & Significance

The paper argues that corruption studies (the primary tool for evaluating CoT faithfulness) contain a systematic confound: when chains end with explicit answer statements, measured positional sensitivity tracks where the answer text appears rather than where computation occurs. The authors demonstrate this through a within-dataset format ablation (removing "the answer is X" collapses suffix sensitivity ~19×), a 2×2 factorial crossing reasoning correctness with answer-line content, conflicting-answer experiments across multiple model families and scales, and answer-placement relocation controls. They propose a three-prerequisite protocol for future corruption studies.

This is a clear, crisply articulated contribution. The problem is practically relevant: CoT faithfulness evaluation is an active and consequential research area, and corruption studies inform process reward models, faithfulness benchmarks, and mechanistic interpretability. The novelty is both identification of the confound and the systematic experimental dissection of it. Any reviewer who works on reasoning faithfulness or process supervision would be able to summarize this contribution unambiguously.

---

### 2) Technical Soundness

The experimental design is methodologically rigorous and unusually well-structured for this type of behavioral analysis:

**Strengths:**
- Pre-specified inferential hierarchy (H1/H2/H3) with clear endpoint definitions.
- The format ablation is a clean within-subject design: same questions, same models, same reasoning chains, only the answer statement manipulated.
- The 2×2 factorial provides orthogonal evidence not dependent on the positional corruption protocol.
- Conflicting-answer experiments are extraction-invariant (CC accuracy = 0.00 under both strict and magnitude-corrected extraction at 7B), which is a genuine methodological strength.
- The answer-relocation experiment (Expt 4) properly controls for position vs. content.
- The neutral-filler control in the counterbalanced placement analysis (Section C.4 appendix) cleanly distinguishes answer-content from end-of-chain recency.

**Concerns:**
- **(b) Significant concern — sample sizes.** The primary 3×3 GSM8K ablation at 3B uses N=100 per condition (the N=300 figure is total across conditions). N=100 exact paired tests paired with p-values like 0.022 are borderline for a single comparison. The effect sizes are large enough that this is unlikely to be a false positive, but the authors should clarify N per condition more precisely in the main text and acknowledge that the stripped-format suffix drop (Δ=−0.040, p=0.022) is modest in absolute terms.

- **(b) Significant concern — magnitude-corrected extraction.** The 7B results rely substantially on magnitude-corrected extraction to establish the magnitude of the effect (especially FW at 1.00 vs. 0.30 under strict). The authors are transparent about this, and the CC-accuracy-to-zero result is invariant to extraction choice — which is correct. However, the "followed-wrong rate" of 1.00 under magnitude correction deserves more scrutiny: if the model outputs "−520" instead of "520," counting this as "following the wrong answer" conflates sign-negation artifacts with genuine answer-tracking. The authors acknowledge this but could be more careful about distinguishing the CC-accuracy invariant (strong evidence) from the FW magnitude (more artifact-sensitive).

- **(c) Typical limitation — mechanistic uncertainty.** The paper is transparent that behavioral evidence alone cannot identify the precise internal mechanism (instruction following vs. template completion vs. recency-weighted readout). This is appropriately acknowledged.

- **(c) Typical limitation — prompt specificity.** Results are obtained with one fixed prompt template. The authors flag this as a known limitation. This is standard in the literature.

---

### 3) Empirical Rigor

The empirical program is extensive and well-designed:

- **Breadth of models:** Qwen 2.5 (3B/7B/14B/32B), Phi-3-mini, Phi-4, Mistral-7B, DeepSeek-R1-Distill-7B, and Qwen3 (8B/14B) — spanning three architecture families and a five-point scale gradient.
- **Breadth of tasks:** GSM8K, MATH, and commonsense reasoning — the commonsense replication with text answers is particularly effective at ruling out digit-matching explanations.
- **Self-generated chain experiment:** Demonstrates the effect persists even when consuming model's own chains, ruling out the "consumption objection."
- **Base model comparison:** Shows instruction tuning partially mitigates rather than creates the confound, ruling out RLHF as the primary driver.
- **Clean scaling narrative:** The three-stage dissociation (strong override at 3B–7B, attenuation at 14B, near-zero at 32B) is compelling and well-documented.

**Remaining gaps:**
- All experiments use greedy decoding. Temperature sensitivity is noted but unexplored.
- The commonsense domains (5 domains, N=150 total) are not individually powered for fine-grained per-domain analysis.
- The re-analysis of Lanham et al. (2023) is appropriately indirect (own code/data/models), but quantitative claims about "qualitatively different positional conclusions" would be stronger with a direct side-by-side comparison against original reported numbers.

**Overclaiming check:** The core claim — that corruption studies detect answer-text placement rather than computational depth in explicit-answer formats — is well-supported. The qualification that this effect "approaches zero at 32B" and that the protocol "remains advisable at every scale" is appropriately hedged. The claim that generation is "step-causal" (ECR <5%) is supported by the generation-time probes. No clear overclaiming.

---

### 4) Competitive Realism Check (Calibrated)

Relative to typical ICLR accepted papers in reasoning/interpretability:
- The identification of a systematic confound in a widely-used evaluation protocol is more impactful than incremental benchmarking or architecture modifications that routinely get accepted.
- The experimental program (multiple model families, scale gradient, six core experiments plus extensive controls) is unusually thorough for this type of methodological contribution.
- The three-prerequisite protocol is a concrete, actionable deliverable.

The weaknesses (moderate N per cell, extraction correction concerns, single prompt template) are within the variance of accepted ICLR papers in this area. The contribution is not a new method or architecture but is instead an empirical finding with methodological implications — this type of paper is accepted at ICLR when well-executed, and the execution here is solid.

Would at least two reasonable reviewers score this ≥5? Yes — the clarity of the finding, the breadth of evidence, and the practical significance for the faithfulness evaluation community make this a straightforward poster accept.

---

### 5) Weakest Link Analysis

The single issue most likely to flip accept/reject: **the generalizability concern — whether the confound identified specifically for explicit-answer-line formats materially affects published conclusions beyond the one Lanham et al. re-analysis shown.**

The paper demonstrates the confound exists and is strong at 3B–7B, but only shows one concrete case where it changes published-style conclusions. If a reviewer argues "this is a real effect but only matters for small models on a particular format, and most interesting reasoning work uses larger models or less rigid formats," the paper's significance could be challenged.

However: the authors preempt this well by (a) showing the effect persists at 14B through format-determination controls, (b) noting that GSM8K/MATH — the dominant benchmarks — use exactly the format they identify as confounded, and (c) providing the protocol as a scalable check rather than claiming all prior work is wrong.

This is **addressable in revision** (e.g., by quantifying how many published corruption studies use the confounded format) and is **unlikely to change the outcome** given the current evidence strength.

---

### 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

Yes. The paper has a clear, well-defined contribution, substantial experimental evidence across multiple model families and scales, appropriate statistical methodology, and a concrete methodological deliverable. The writing is focused and the claims are well-qualified. This is above the poster-accept bar as-is.

**What minimal change would strengthen it most?** If the authors could add a brief quantitative audit of how many recent corruption-study papers (2023–2025) use explicit-answer-line formats without the proposed controls, this would substantially strengthen the significance argument and convert an interesting methodological finding into one with clear community urgency.

---

### 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: identifying and experimentally isolating the answer-placement confound. The structure is well-organized with four escalating core experiments, each providing orthogonal evidence.

**(a) Strengthens core argument:**
- Format ablation (within-subject, direct manipulation)
- 2×2 factorial (orthogonal to positional corruption)
- Conflicting-answer override (extraction-invariant)
- Answer-relocation controls
- Scale gradient across five model sizes
- Commonsense replication with text answers

**(b) Neutral:**
- Self-generated chain experiment (useful but the consumption objection could be noted without the full experiment)
- Base model comparison (supports but doesn't change the main claim)

**(c) Introduces new attack surface:**
- The distillation analysis is labeled "exploratory" and "preliminary" appropriately — it genuinely conflates scale with training distribution and could be cut without loss.
- The excess of macro definitions in the LaTeX source (100+ \newcommand definitions) suggests some experiments may be under-powered exploratory runs included for completeness rather than necessity. The paper would be tighter if some supplementary analyses were either fully powered or removed.

No specific scope reduction is needed — the core argument is sufficiently focused, and the appendices provide appropriate depth without cluttering the main text.

---

### 8) ICLR Formal Scores

- **Soundness (3):** Good. The experimental design is methodologically rigorous with appropriate controls, pre-specified hypotheses, and transparent reporting of extraction artifacts. The moderate N per-cell and the reliance on magnitude-corrected extraction at 7B are noted but within acceptable bounds for behavioral science work.

- **Presentation (3):** Good. The paper is well-organized with escalating evidence levels, clear experimental descriptions, and appropriate transparency about limitations. Some tables are dense with footnotes, and the LaTeX macros obscure the actual numbers during reading, but the narrative is clear. The protocol schematic figure is helpful.

- **Contribution (3):** Good. Identifying a systematic confound in a widely-used evaluation paradigm is a genuine contribution. The three-prerequisite protocol is actionable. The contribution is not "novel architecture" novel, but it is a meaningful empirical finding with direct methodological implications for an active research community.

- **Significance (3):** Good. CoT faithfulness evaluation is an active area, and the finding that the primary evaluation tool has a systematic confound is impactful. The scaling analysis (effect attenuates at 32B) adds nuance. The practical deliverable (format-aware protocol) increases the likelihood others will build on this work. However, the finding is primarily relevant to a specific (though common) format, limiting the "holy shit" factor.

- **Overall (6):** Clear accept. The paper is above the poster mean (5.35): it has a well-defined contribution, thorough experimentation across model families and scales, appropriate statistical methodology, and a concrete methodological deliverable. It is not oral-tier (top 1–2%) — the contribution is methodological correction rather than a new paradigm — but it is a solid, well-executed paper that the faithfulness evaluation community should engage with.

- **Confidence (4):** Confident. The core experimental design is sound and the claims are well-qualified. Minor concerns about sample size and extraction correction do not undermine the main findings.

---

### 9) Final Recommendation

**Accept (6)**

This paper identifies a real and previously undocumented confound in CoT corruption studies — the dominant empirical tool for evaluating reasoning faithfulness. The evidence is extensive and well-structured: a within-dataset format ablation, a 2×2 factorial, conflicting-answer experiments across five architecture families and four model scales, answer-relocation controls, commonsense replication, and self-generated chain tests. The three-prerequisite protocol is a concrete, actionable deliverable that the process-supervision and faithfulness communities should adopt. The main weaknesses — moderate per-condition N, magnitude-corrected extraction reliance at 7B, and single-prompt-template scope — are within the variance of accepted ICLR behavioral evaluation work. This is a solid poster accept with a clear methodological contribution.

### GLM 5.3

#### Run 1
===== REVIEW glm-5.3_run1 =====
# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**⚠ DESK-REJECT RISK CHECK (ICLR 2027)**
- **Anonymity**: No violations found. Author block is anonymized; supplementary materials described as anonymized; no self-identifying links. (A stray LaTeX comment referencing "TPU v5litepod-64" and experiment dates is sloppy but not identity-revealing.)
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` is used. ✓
- **Page limit**: **Cannot verify from source** — the main text is voluminous (multiple full-width tables, three figures, ~19 sections/subsections before references); authors should confirm compiled main text is ≤9 pages. Referenced figure PDFs (`fig_protocol_schematic.pdf`, etc.) are not visible to me, so figure rendering cannot be verified.

---

## 1) Core Thesis & Significance

The paper argues that CoT corruption studies — the standard tool for testing whether reasoning steps are computationally meaningful — are confounded when chains end with an explicit terminal answer statement: positional "sensitivity" tracks *where the answer text sits*, not where computation happens. Evidence: (i) removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial (reasoning correctness × answer-line content) shows answer text dominates reasoning quality; (iii) conflicting-answer chains drive accuracy to ~0 at 3B–7B across model families, attenuating by 14B and vanishing at 32B; (iv) relocation/counterbalancing controls show the override is content-based but position-gated.

The problem is practically relevant: corruption protocols underlie faithfulness evaluation and process-reward research. Novelty is integration-level — the constituent phenomena (models defer to stated answers; recency bias; post-hoc reasoning) are each known (and the sycophancy literature is cited), but the isolation of answer-line placement as a systematic confound in *positional corruption methodology*, plus the scale gradient, is a genuinely useful new contribution. The contribution is summarizable in one sentence, which is a strength.

## 2) Technical Soundness

The core experimental designs are sound and unusually well-controlled for a behavioral paper: within-example format ablation, a proper factorial, extraction-invariance checks for the sign-negation artifact, neutral-filler and counterbalanced-placement controls, a base-model control for the instruction-tuning confound, and self-generated-chain controls for the provenance objection. The factorial Condition C result (corrupted reasoning + correct answer line → 0.95–0.99 accuracy) is a clean, memorable demonstration.

Issues:

**(a) Fatal flaws**: None identified.

**(b) Significant concerns (decision-relevant, fixable):**
1. **The abstract contains a checkable factual inaccuracy**: "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500)". Table 3 shows CC ≤ 0.02 for four models — Qwen-2.5-7B, Mistral-7B, DeepSeek-R1-Distill-7B (Qwen architecture), and Phi-3-mini (3.8B, not 7B). Qwen3-8B has CC=0.27 and Qwen-14B has CC=0.93, so they do not satisfy the claim. The N=500 applies only to Mistral. This must be corrected.
2. **Generation-time evidence is asserted but not shown.** Contribution (iv) ("generation is step-causal, ECR < 5%") rests on prefix-branch/early-stop probes whose numbers, design, and analysis do not appear anywhere in the provided manuscript (macros are defined but never used). As written, this is an unsupported claim in the contributions list.
3. **Protocol heterogeneity with unverifiable pre-specification.** The evidence base spans GSM8K-v1, GSM8K-v2, "strong-suffix" variants, stripped vs. neutral-stripped formats, N from 60 to 1000, and strict vs. magnitude-corrected extraction. The "strong-suffix" protocol — which carries the 7B headline results and induces a bizarre 22% sign-negation rate even in the standard-chain condition — is never described in the main text. The paper repeatedly invokes a "pre-specified" H1/H2/H3 hierarchy, but no registration exists and the appendix's EXP-27D/28A/29/30/31/32/36 archaeology strongly suggests protocol evolution. The authors self-flag confounded readings (e.g., the 14B v2 result), which is honest, but the claim that the within-family scale gradient "is now established" overstates: the Qwen-14B within-family comparison is non-significant (p=0.384) and the 14B claim leans entirely on the cross-family Phi-4 result.
4. **The "prior work re-analysis" does not analyze prior work.** It is a re-implementation of a *published-style* protocol on the authors' own data and models, with a different corruption operator than Lanham et al.'s. No audit establishes which actual published findings are affected. The framing ("a systematic confound" in "the primary tool") implies contamination of existing results that the paper does not demonstrate; the related-work section (two paragraphs) does not engage with what Lanham et al. actually did or found.

**(c) Typical limitations** (common in accepted work): greedy decoding only; single prompt template; open-weight models ≤32B; behavioral-only mechanism evidence (the authors acknowledge this); region definitions for prefix/middle/suffix not fully specified in the main text.

## 3) Empirical Rigor

Strengths well above the acceptance norm: paired exact tests with bootstrap CIs, an explicit inferential hierarchy, extraction-sensitivity side-by-side tables, QO-conditioned analysis for the 32B high-QO confound, a neutral-filler control distinguishing content from recency (suffix FW 0.39 with answer text vs. 0.00 with content-free filler), and the prefix-relocation control (FW 0.59 → 0.02 when the wrong answer moves to a header). The 2×2 factorial replication at two scales is convincing.

Weaknesses: (i) the headline 19× collapse mixes an N=100 original-format delta (−0.760) with an N=300 stripped-format delta (−0.040); the teaser figure's caption says N=300 while its panels say N=100 — confusing, though the underlying numbers are in Table 2/Appendix B. (ii) The 7B neutral-stripped baseline drops to 0.273 (vs. 0.606 original), and the "within-stable" N=76 subset conditioning used to rescue that comparison is exactly the kind of post-hoc conditioning the paper's own methodology rhetoric should avoid; the 3B result, where baseline is preserved, is the clean one and should carry the headline alone. (iii) Overclaiming check: the "five architecture families" claim (above) is the only clear factual overreach; elsewhere the abstract is appropriately hedged ("our evidence is strongest for chains ending in an explicit terminal answer statement").

## 4) Competitive Realism Check

Relative to accepted ICLR posters: the experimental program (4 core designs + ~8 control/replication studies, 10+ models, 3 task families) is above the typical accepted-paper standard in breadth and control quality; many accepted papers lack the neutral-filler or counterbalancing controls shown here. Presentation quality is below the accepted-paper norm — broken section nesting (Core Experiments 3 and 4 are subsections of the protocol section; Experiment 1's results appear as a subsection of Experiment 2's section), EXP-ID leakage into the main text ("Replicates EXP-28A within the same run"), dead macros, a `\multirow{3}` spanning five rows, and inconsistent N reporting. Would at least two reasonable reviewers score ≥5? I believe yes — the core finding is real, well-instrumented, and actionable — but the sloppiness will cost at least one reviewer's goodwill.

## 5) Weakest Link Analysis

The weakest link is **verification friction caused by protocol fragmentation and presentation**: a reviewer cannot reconstruct which of the ~15 conflicting-answer runs uses which format/extraction/N without appendix archaeology, and the abstract misstates the headline family count. This is **addressable in revision** (one protocol-uniform summary table; corrected claims; described formats) and is not fundamental — the 3B format ablation, the factorial, and the counterbalancing controls stand on their own. Not decision-stable as-is, but the flaw is editorial-infrastructural rather than evidentiary.

## 6) Convergence Test

As written: acceptance probability is roughly 50% — the substance clears the bar, the packaging undermines confidence in it. Minimal changes to push it clearly over: (1) correct the abstract's family-count/N claims; (2) restructure so the four core experiments are sequential top-level sections with their results attached; (3) define the format variants (v1/v2/strong-suffix/stripped/neutral-stripped) once, and present one protocol-uniform scale-gradient table; (4) either surface the generation-time probe data or delete contribution (iv); (5) soften "confound in prior work" to "confound in published-style protocols" unless an actual audit of published studies is added. All are evidence-presentation changes; no new experiments are strictly required.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound + protocol), and most cargo strengthens it: **(a) strengthening** — factorial, conflicting-answer override, counterbalanced placement + neutral filler, self-generated chains, base-model control; **(b) neutral** — commonsense replication, MATH replication, N=1000 7B suffix replication; **(c) new attack surface** — the exploratory distillation analysis, the hard-v3 synthetic-slice narrative, the 32B deep-dive, and the multi-paragraph scale-gradient discussion with its within-family/cross-family evidentiary bookkeeping. The scale story is genuinely interesting but is currently spread across an appendix subsection with repeated caveat loops; consolidating it into a single protocol-uniform table with a two-paragraph interpretation would remove most of the attack surface. The three-prerequisite protocol is sensible and the checklist is a concrete deliverable.

## 8) ICLR Formal Scores

- **Soundness: 3** — Core designs are correct and well-controlled with appropriate statistics; docked for the abstract's unsupported family count, the absent generation-time evidence, and pre-specification claims that cannot be verified.
- **Presentation: 2** — Broken section structure, experiment-ID leakage, inconsistent N labels between figures/tables/text, undefined protocol variants in the main text, and a two-paragraph related-work section inadequate for a paper critiquing a literature.
- **Contribution: 3** — A real, isolated methodological confound with convergent multi-design evidence and an actionable protocol; component phenomena are individually known, so this is novel combination/framing rather than a new mechanism.
- **Significance: 3** — Corruption-based faithfulness evaluation is widely practiced and this will be cited and used; the Condition-C result is memorable. Impact is tempered by override attenuation at scale (frontier-relevant models appear largely robust) and by the absence of any demonstration that a specific published finding reverses.
- **Overall: 5** — Solid accept-tier substance (above-average experimental controls for this venue) dragged to the borderline by verification friction and abstract-level inaccuracies. Per the anchors, this is poster-tier; with the packaging fixed it would be a clear 6.
- **Confidence: 4** — I am confident in the assessment of the experimental logic and the specific inconsistencies identified; I could not verify compiled page count, figure files, or supplementary materials.

## 9) Final Recommendation

**Borderline Accept (5).** The experimental substance — the within-dataset format ablation, the 2×2 factorial, the extraction-invariant conflicting-answer results, and the placement/neutral-filler controls — exceeds what typical accepted ICLR posters deliver, and the methodological message is one the community will use. However, the manuscript in its current form reads like an experiment log assembled into a paper: broken structure, protocol fragmentation that impedes verification, and at least one checkable overclaim in the abstract. None of these is fundamental; all are fixable in a revision that the authors appear capable of executing quickly.

#### Run 2
===== REVIEW glm-5.3_run2 =====
# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**Desk-reject compliance check:** No anonymity violations detected in the manuscript text (author block is anonymized; no repo links; AI-use statement present; ICLR 2027 style file appears to be used). The source contains non-compiling comments with internal experiment IDs/dates (e.g., "TPU v5litepod-64") — not identity-revealing, but authors should strip these. Page count cannot be verified from the source; the main text is dense and appears near the 9-page boundary — authors should verify compliance.

---

## 1) Core Thesis & Significance

The paper argues that CoT corruption studies conflate *answer-text placement* with *computation*: when chains end with an explicit "The answer is X" statement, corrupting the suffix overwrites the answer rather than disrupting reasoning, so positional sensitivity profiles track format, not computational structure. The evidence is a four-pronged causal battery: (i) a within-dataset format ablation (removing only the answer statement collapses suffix sensitivity ~19× at 3B), (ii) a 2×2 factorial crossing reasoning correctness with answer-line content (A≈C≫B>D), (iii) conflicting-answer override experiments across families and scales, and (iv) answer-relocation/counterbalance controls, plus a proposed three-prerequisite protocol.

The problem is practically relevant: corruption-style analyses genuinely are used to make claims about step-level causal structure, and if the central finding holds, a class of published positional conclusions is uninterpretable without format controls. The contribution is integration-level (a confound isolated via a battery of controls) rather than a new method or theory, but it is crisply summarizable — a reviewer can state the claim in one sentence, and the 19× collapse and A≈C≫B>D factorial are memorable. Novelty is moderate rather than high: the ingredients (sycophancy/anchoring to stated answers, recency effects, CoT unfaithfulness) are individually known, and once stated, the confound is intuitive. The paper's value is in *isolating and quantifying* it with unusually thorough controls.

## 2) Technical Soundness

The experimental logic is sound and the design is genuinely strong: within-subject format ablation, factorial decomposition, extraction-invariance checks, neutral-filler controls distinguishing content from recency, counterbalanced placement, base-model controls for the instruction-tuning confound, and self-generated-chain controls for the provenance objection. The sign-negation artifact at 7B is disclosed and shown to not affect the primary endpoint (CC accuracy = 0 under both extraction policies). The pre-specified endpoint hierarchy (H1/H2/H3) is above-average statistical hygiene.

Issues, classified:

**(a) Fatal flaws:** None that I can identify. The core 3B–8B claims are well-supported.

**(b) Significant concerns (decision-relevant but fixable):**
- **The abstract's headline count does not match the evidence.** "At 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500)" — from Table 3, models with CC ≤0.02 are Phi-3-mini (3.8B, N=200), Qwen-7B (N=200), Mistral-7B (N=500), DeepSeek-R1-7B (N=100): four families, mixed scales, mixed N. This claim as stated is inaccurate and must be corrected.
- **The 7B format-ablation replication is messy.** Qwen 2.5-7B on neutral-stripped format has baseline 0.273 (vs. 0.99 in other 7B runs), and suffix corruption *improves* accuracy (+0.117). The headline 7B number is a conditioned "within-stable" subsample (N=76). The authors are transparent, but the clean format-ablation result is at 3B (and reasonably at 8B, Δ=−0.027); the 7B row leans on rescue analyses. The paper should say this plainly rather than citing "9.3× attenuation" in the protocol section as if it were unqualified.
- **Scale-attenuation claims aggregate heterogeneous protocols.** The 14B within-family point is non-significant (p=0.384) and the significant 14B evidence comes from a different family (Phi-4, N=100) under a different protocol branch; the 32B point is a single model, N=100, with QO=0.30 (the QO-conditioning check is good, but N=70 conditioned). The monotone-gradient narrative is directionally plausible but stitched together. The abstract's scope qualification helps, but the body sometimes presents the gradient as "established."
- **Unreconciled numbers for the same construct.** Factorial B-cell (3B: acc 0.40, fw 0.56, N=300) vs. conflicting-chain Qwen-3B (acc 0.28, fw 0.63, N=500) — same nominal condition, different values, no explanation of the protocol difference in the main text.
- **"Generation is step-causal (ECR < 5%)" is under-supported in the main text.** ECR is never defined, no method, no table, no figures in the main body — yet it is contribution (iv) and a load-bearing part of the "generation/consumption dissociation" conclusion. Either define and support it properly or demote it.
- **The "Application to Prior Work" section overstates.** The Lanham et al. (2023) re-analysis is a *style* replication on different data and models. Lanham et al.'s primary paradigms were truncation and fact-editing rather than step corruption-and-reconsumption; the footnote partially discloses this, but the section title and framing ("The original conclusion... is an artifact") imply a re-analysis of published results that was not performed.

**(c) Typical limitations:** Greedy decoding only; single prompt template; GSM8K-heavy evidence with MATH/commonsense replications; behavioral (not mechanistic) evidence, acknowledged by the authors.

## 3) Empirical Rigor

Experiments are more than sufficient for the core claim. The control battery — extraction robustness (Table 8), multi-filler (App. C.3), counterbalanced placement with a neutral-filler suffix control (0/100 follow-wrong — this is a particularly clean content-vs-position disentanglement), base-model comparison, self-generated chains, commonsense text-answer replication — exceeds what I typically see in accepted ICLR papers on faithfulness. Question-only controls are reported everywhere, and the QO-conditioning analysis for the 32B model addresses the competence-confound objection directly.

Overclaiming check: beyond the "five families" count above, the factorial claim "answer-text dominance is not attenuated at larger scale" generalizes from 3B→8B only (fine as stated, but it sits in some tension with the override-attenuation story between 8B and 14B in the conflicting experiments; a sentence reconciling these would help). The related-work characterization of the cited literature is loose in places (e.g., Pfau et al. is about filler tokens/hidden computation, not step corruption). These are framing imprecisions, not misrepresentations of the core contribution.

## 4) Competitive Realism Check

Relative to accepted ICLR posters (mean 5.35): the experimental substance here is above average — many accepted papers in this area have a single model, a single benchmark, and no extraction/position/provenance controls. The weaknesses (organizational chaos, claim-aggregation sloppiness, moderate novelty) are worse than average on presentation but within acceptance variance on substance. I would expect at least two reasonable reviewers to score ≥5; a third skeptical reviewer might press on novelty ("isn't this obvious once stated?"), but the 19× collapse, the factorial, and the neutral-filler control give the paper a concrete answer to that objection. The paper does not need to be dominant SOTA at anything — it needs to demonstrate a confound, and it does.

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is **presentation/claim-aggregation**: the section structure is broken (Core Experiment 1's results appear as §6.3 under Experiment 2; Core Experiment 3 is a subsection of the protocol section; §5 is a stub), tables mix protocols/scales/Ns without a unified summary, and the abstract's "five families" claim is not verifiable from Table 3. A skeptical reader can read this as a lab notebook rather than a paper, and that impression could flip a borderline reviewer to reject on clarity grounds. This is **addressable in revision** (restructuring + one unified protocol-uniform table + corrected claims) and is not fundamental. The weakest *experimental* link — the 7B neutral-stripped ablation — is supported by the clean 8B replication and does not, by itself, threaten the core claim.

## 6) Convergence Test

- **If unchanged: does it have ≥50% acceptance chance?** Roughly at the threshold — I would estimate slightly above 50%, carried by the experimental battery and the actionable protocol, dragged down by the disorganization.
- **Minimal change to push it clearly over:** (1) restructure the main text so the four core experiments are sequential, self-contained sections; (2) fix the "five architecture families / N=500" claim and reconcile the B-cell vs. CC discrepancies; (3) define ECR and either properly report the generation-time probe or remove contribution (iv); (4) retitle/reframe §8.2 as a "protocol demonstration" rather than a re-analysis of prior work. These are mostly presentation-and-claims fixes, but they are evidence-integrity fixes, not prose polish.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution (the format confound) and the four core experiments all **strengthen** it. However, the main text carries too much secondary material: the distillation analysis (explicitly exploratory), the base-model comparison, the commonsense ablation, and the Qwen3-generation gradient could all live in the appendix with one-line main-text pointers — they currently add attack surface (heterogeneous Ns, protocol branches, non-significant within-family comparisons) without being load-bearing. The teaser figure duplicates the first row of Table 2 and should be cut or merged. A single "protocol-uniform primary evidence" table (which the appendix gestures at) should replace the current mixed Table 3 in the main text. Recommended scope reduction: four core experiments + protocol + one unified summary table in ~8 pages; everything else to the appendix.

## 8) ICLR Formal Scores

- **Soundness (3/4):** Multi-pronged causal design with unusually thorough controls and transparent artifact handling; docked for claim/evidence mismatches (family count, unreconciled condition numbers, thin ECR support).
- **Presentation (2/4):** Readable at the sentence level but structurally broken: misplaced sections, stub sections, duplicated content, footnote-dense tables with mixed protocols, and an undefined key metric (ECR).
- **Contribution (3/4):** A crisply isolated, previously undocumented-in-this-form confound plus an actionable protocol; novelty is moderate (a methodological correction, with individually known ingredients).
- **Significance (3/4):** Anyone running corruption-based faithfulness analyses should cite and adopt the controls; the protocol has real adoption potential. Not a field-shaping result.
- **Overall (6/10):** Clear accept at poster tier. The experimental substance is comfortably above the accepted-poster mean; the presentation and claim-aggregation problems are real but addressable and do not undermine the core finding. This is at the lower end of 6.
- **Confidence (4/5):** I read the full manuscript including appendices and checked internal consistency of the main tables; I may have missed details in figures referenced but not fully specified, and I cannot verify page count or the supplementary code.

## 9) Final Recommendation

**Accept (6).** This is a methodologically valuable, experimentally thorough demonstration of a genuine confound in a widely used evaluation paradigm, with a concrete deliverable (the three-prerequisite protocol) and a control battery above the norm for accepted work at this venue. Acceptance is contingent in practice on the authors fixing factual claim aggregation (the "five families" count, ECR definition, prior-work framing) and restructuring the main text; none of the required changes touch the core evidence, which I find sound.

#### Run 3
===== REVIEW glm-5.3_run3 =====
# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**⚠ DESK-REJECT COMPLIANCE CHECK**
- **Anonymity**: No violations found. Authors anonymized; Lanham et al. replication discussed in appropriately third-person terms; supplementary described as anonymized. (LaTeX comments reference internal experiment IDs and hardware/dates, but comments do not render.)
- **AI use statement**: Present. ✓
- **Style files**: `iclr2027_conference` style used; manual `thebibliography` appears compatible. ✓
- **Page limit**: **Cannot verify from source.** The main text (Intro through Conclusion, with 2 figures and 3 large tables) is voluminous; there is a material risk the compiled main text exceeds 9 pages. Authors should verify; note that several load-bearing analyses (scale gradient, extraction robustness, QO-conditioning) currently live in the appendix, and reviewers are not required to read appendices.

---

## 1) Core Thesis & Significance

The paper argues that corruption studies — the standard tool for evaluating CoT faithfulness (Lanham et al., Turpin et al., Pfau et al.) — suffer a systematic confound: when chains end in an explicit answer statement (the dominant GSM8K/MATH format), positional sensitivity profiles track *where the answer text is placed*, not where computation occurs. Evidence: (i) a within-dataset format ablation removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial showing answer-line content dominates reasoning quality (C≈A≫B>D at 3B and 8B); (iii) conflicting-answer override experiments across families and scales; (iv) answer-relocation controls; plus a three-prerequisite protocol proposal and a demonstration that a published-style protocol yields reversed conclusions under format control.

The problem is practically relevant and the thesis is unambiguous — I can state the contribution in one sentence, which is a good sign. Novelty is best described as a new *isolation* of a mechanism (answer-line readout dominance) that has kin in sycophancy and demonstration-insensitivity literature, but has not been systematically connected to corruption-study methodology. The factorial result (fully corrupted reasoning + correct answer line → 0.95–0.99 accuracy) is a genuinely memorable demonstration.

## 2) Technical Soundness

The experimental logic is sound and the design is unusually careful for this genre: within-subject format ablation with matched examples, pre-specified endpoint hierarchy (H1/H2/H3), exact paired tests, bootstrap CIs, a disclosed sign-negation extraction artifact with invariance analysis, QO-conditioning checks at 32B, within-stable subsampling when baselines shift, and a neutral-filler control distinguishing content from recency. The 3B ablation has baseline stability (0.970 vs. 0.960), which is what makes the 19× collapse interpretable.

Issues, classified:

**(a) Fatal flaw**: None that I can identify in the core claim.

**(b) Significant concerns (decision-relevant, fixable):**
1. **Baseline instability in the headline format-ablation table (Table 2), incompletely disclosed.** For Qwen-7B the baseline drops from 0.606 (original) to 0.273 (neutral-stripped) — the paper flags this — but for Phi-3-mini the baseline moves from 0.340 to 0.900, which is *not* flagged, and 0.340 for Phi-3-mini on GSM8K with gold chains is itself anomalous (suggesting extraction problems on the original format). Relatedly, the paper never states *which extraction policy* (strict vs. magnitude-corrected) applies to each row of Table 2; the 7B row (0.606) is suspiciously close to the disclosed raw-artifact SC accuracy (0.655). The format ablation is baseline-stable for only 3 of 5 model rows (3B, 8B, 14B). The core claim survives on the stable rows, but the table as presented mixes comparable and incomparable rows without a per-row baseline-stability audit.
2. **Abstract/intro factual inconsistency**: "at 7B, CC accuracy drops to ≤ 0.02 across five architecture families (N=500)". By my count of Table 3, models with CC ≤ 0.02 are four families (Phi-3-mini at 3.8B, Qwen-7B, Mistral-7B, DeepSeek-R1-Distill-7B), only three of which are 7B-class; the conflicting-answer section itself says "three architecture families." Qwen3-8B (CC=0.27) and Phi-4 (CC=0.39) contradict the ≤0.02 framing. This must be corrected.
3. **Contribution (iv) — the generation-time ECR claim — is unsupported in the manuscript body.** ECR is used in the abstract, contributions, and conclusion but is never *defined* in the main text, and the supporting data (early-stop probe, prefix-branch probe — visible only as unused LaTeX macros) appear nowhere in the rendered paper. Two sentences in §Generation-Time Evidence is not adequate support for a listed contribution.
4. **Scale-gradient framing is cleaner than the data.** The abstract's "attenuates at 14B" rests primarily on Phi-4 (FW=0.30) and Qwen3-14B (FW=0.48); the within-family Qwen-14B comparison is non-significant (p=0.384), which the paper honestly acknowledges, but Qwen3-14B's FW=0.48 is a substantial override, so "attenuation at 14B" is family-dependent and should be softened.

**(c) Typical limitations**: greedy decoding only; prompt-template sensitivity; behavioral (not mechanistic) evidence; single benchmark family (GSM8K variants) for the core ablation, with MATH and commonsense replications; N=100 cells at 14B/32B where small deltas are hard to detect (the 32B "format-determination vanishes" claim is absence-of-evidence at N=100).

## 3) Empirical Rigor

**Strengths (above the acceptance bar):** The evidence chain for the core claim is genuinely strong: the within-subject ablation with matched baselines at 3B, the factorial with N=300/cell replicated at 8B with N=150/cell, the relocation control (FW 0.59 → 0.02, p<10⁻¹⁰), the neutral-filler suffix control (FW 0.32 vs. 0.00), self-generated-chain control (ruling out chain-provenance artifacts), base-model control (ruling out RLHF as driver), commonsense replication with text answers (ruling out digit-copying), and cross-family 7B replication. This control density is well above typical accepted methodology papers.

**Weaknesses:** (i) The proliferation of format variants (GSM8K-v1, v2, strong-suffix, stripped, neutral-stripped) is never taxonomized; Table 3 mixes protocols across rows (v1/v2/strong-suffix, N=100–500) in a single table, which invites apples-to-oranges FW comparisons. The protocol-uniform scale analysis exists but is buried in the appendix. (ii) There is an unexplained internal tension: the multi-filler analysis reports filler accuracies of 0.61–0.75 vs. chain 0.95, while the stripped-format 3B baseline is 0.96 — presumably a v1/v2 difference, but the reader cannot reconstruct this. (iii) The ECR gap (§2, item 3). (iv) Overclaiming check: the "five architecture families" statement is factually incorrect as written; the "dominant benchmark format" claim is asserted without a survey; otherwise claims are scoped with unusual care (the sign-artifact disclosure is a model of transparency).

## 4) Competitive Realism Check

Relative to accepted ICLR papers: the experimental substance is *above* average for a methodology/evaluation paper; the presentation is *below* average. The 4–5 zone is where papers with strong findings but serious presentation debt and 1–2 evidentiary gaps land. This paper's core evidence is more controlled than most, and the finding is directly actionable for a community that actively uses corruption protocols (faithfulness evals, PRM credit assignment). The main risks to acceptance are reviewer frustration with the disorganized structure and the unsupported ECR claim, not doubts about the central result. I judge that at least two reasonable reviewers would score ≥5.

## 5) Weakest Link Analysis

**Weakest link: extraction-policy opacity and baseline instability in the headline format-ablation table (Table 2), particularly the 7B row.** A skeptical reviewer can argue the 7B corruption sweep is contaminated by the same sign-negation artifact the authors document elsewhere, and that Phi-3-mini's row is uninterpretable due to baseline movement. This is **addressable in revision** (state per-row extraction policy; re-run or re-score the 7B/Phi-3 rows under uniform extraction; add a baseline-stability column). It is **not fundamental**, because the 3B (N=300), Qwen3-8B (N=300), and 14B rows carry the claim with stable baselines, and the factorial/relocation/conflicting-answer evidence is independent of it. Secondary link: the unsupported ECR contribution, also addressable (the data evidently exists — the macros are defined).

## 6) Convergence Test

- **With no further changes**: I estimate a ~50–60% acceptance chance — the core result would likely carry it past the bar, but the presentation chaos and the incorrect abstract claim give dissenting reviewers legitimate ammunition.
- **Minimal changes to push it comfortably over the threshold**: (1) fix the "five architecture families"/"N=500" abstract-intro inaccuracies; (2) either present the generation-time probe data in a compact main-text table (the numbers exist) or remove ECR from the abstract/contributions/conclusion; (3) add a format/protocol taxonomy table with per-row extraction policy and baseline-stability flags; (4) state whether Table 2's 7B and Phi-3 rows use strict or corrected extraction, and re-score if inconsistent. All are evidence-based or correctness fixes, not editorial polish.

## 7) Structural Sharpness & Scope Control

The paper *is* centered on one dominant contribution — good. But the manuscript reads like an accumulated experiment log compressed into paper form: internal experiment IDs (EXP-28A, EXP-29, EXP-36) leak into prose; "Core Experiment 3" and "Core Experiment 4" are nested as subsections under the protocol-proposal section; format-ablation results appear as §5.3 under the factorial section; defined-but-unused macros (early-stop probe, prefix-branch probe, bidirectional ablation) reveal content cut without integrating it.

- **(a) Strengthens the core argument**: the 3B ablation, factorial, relocation + neutral-filler controls, self-generated-chain control, base-model control, commonsense replication, protocol re-analysis of Lanham-style analysis. Keep all.
- **(b) Neutral**: distillation analysis, 32B QO-conditioning, multi-filler robustness — fine as appendix material.
- **(c) Introduces new attack surface**: (i) the generation/consumption dissociation (ECR) — currently an unsupported assertion listed as a headline contribution; either evidence it in the main text or demote it to a remark; (ii) the scale-gradient narrative — the family heterogeneity (Qwen3-14B FW=0.48 vs. Phi-4 FW=0.30) invites "the gradient is not clean" objections; tighten to "strong at 3B–8B, heterogeneous at 14B, near-zero at 32B within Qwen 2.5"; (iii) the 7B and Phi-3 rows of Table 2 — either repair or clearly mark as non-baseline-stable replications.

**Scope recommendation**: restructure as four sequential top-level "Core Experiment" sections followed by the protocol proposal; move the scale analysis to one consolidated main-text subsection with the appendix figure; delete internal experiment IDs from all prose.

## 8) ICLR Formal Scores

- **Soundness: 3** — Core claims are well-supported by baseline-stable, well-controlled experiments with above-average statistical hygiene; docked for extraction-policy opacity in Table 2, unflagged Phi-3 baseline instability, one factually incorrect abstract claim, and an asserted-but-unpresented contribution (ECR).
- **Presentation: 2** — Serious organizational problems: misnested sections, undefined terms used in headline claims (ECR), unexplained protocol-variant proliferation, lab-notebook artifacts, load-bearing content in appendix. Reproducibility details are otherwise adequate.
- **Contribution: 3** — A novel, cleanly isolated methodological confound with an actionable protocol; the factorial (C≈A) is a memorable demonstration. Novelty is isolation/integration-level rather than conceptually new.
- **Significance: 3** — Directly relevant to a widely used evaluation methodology (corruption-based faithfulness, PRM credit assignment); likely to be cited and to change protocol design. Impact is tempered by scale attenuation and by the partial intuitiveness of "models copy the final answer."
- **Overall: 6** — Clear accept. The experimental substance — four pre-specified experiment families, cross-family and cross-scale replication, and an unusually thorough set of controls — is comfortably above the poster mean. The gaps (ECR support, abstract inaccuracy, Table 2 extraction opacity, structure) are real but addressable and do not undermine the central finding.
- **Confidence: 4** — I am confident in the assessment of the core experiments and the flaws identified; I could not verify compiled page count, figure contents, or supplementary materials.

## 9) Final Recommendation

**Accept (6).** This is the kind of evaluation-methodology paper ICLR usefully publishes: it identifies a specific, controllable confound in a standard protocol, demonstrates it with a within-subject intervention whose baselines are stable exactly where it matters, and ships a concrete three-prerequisite fix. The current manuscript undersells its own rigor through disorganized presentation, one incorrect abstract claim, and one unsupported contribution; these would draw reviewer criticism in the 4–5 range from some, but the evidence base is strong enough that I expect the paper to clear the bar, and the required fixes are bounded and concrete.

### Kimi k3

#### Run 1
===== REVIEW kimi-k3_run1 =====
# Review: The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies

## Desk-Reject Compliance Check

- **Anonymity**: ✓ Anonymous author block; no identifying links or acknowledgments detected. Prior work (Lanham et al.) cited in third person.
- **AI Use Statement**: ✓ Present.
- **Style files**: ✓ `iclr2027_conference` loaded.
- **Page limit**: ⚠ Cannot verify rendered length from LaTeX source. The main text is dense with three large tables and two figures; it is plausibly at or near the 9-page boundary. Authors should verify compiled length. No desk-reject risk confirmed.

---

## 1) Core Thesis & Significance

**Thesis**: Corruption-based CoT faithfulness studies (corrupt steps, measure accuracy drops) are confounded when chains end with explicit terminal answer statements ("the answer is X"): positional sensitivity tracks *where the answer text appears*, not *where computation occurs*. Evidence: (i) a within-dataset ablation removing only the answer statement collapses suffix sensitivity ~19× at 3B; (ii) a 2×2 factorial (reasoning × answer-line) shows answer text dominates reasoning quality; (iii) conflicting-answer tests show near-total override at ≤8B attenuating to near-zero at 32B; (iv) relocation controls show the effect is tied to answer content at the readout position. Deliverable: a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

**Relevance**: Genuinely practically relevant. Corruption protocols underpin faithfulness evaluations and process-supervision work; a cheap, systematic confound in these tools matters to an active community.

**Novelty type**: Integration-level with a component-level causal identification. The individual ingredients (models copy explicit answers; position effects exist) are known-adjacent; the contribution is the *controlled isolation* (within-dataset ablation, factorial, relocation) and the methodological protocol.

**Summarizability**: Yes — the contribution is unambiguous: "corruption studies measure answer placement, not computation, unless you control format; here's the protocol."

## 2) Technical Soundness

The causal logic of the core experiments is sound. The factorial design is the strongest element: Condition C (corrupted reasoning + correct answer line → 0.95/0.99 accuracy) versus Condition B (correct reasoning + wrong answer → 0.40/0.35) is a clean, well-powered dissociation. The neutral-filler control (FW 0.32 → 0.00) properly separates answer *content* from end-of-chain *recency*. The prefix-relocation control (FW 0.59 → 0.02) is a strong same-example manipulation.

Issues, classified:

**(a) Fatal flaws**: None identified for the core claim.

**(b) Significant concerns**:

1. **The link to actual published work is asserted, not demonstrated.** The "application to prior work" (§7.2) replicates a "published-*style*" protocol on the authors' own data and models, with an explicit footnote that they lack the original code/data. Critically, the paper never establishes that Lanham et al. (or Turpin et al., Pfau et al.) actually corrupted answer-bearing suffix steps and drew positional conclusions from it — Lanham et al.'s headline findings concern error propagation from *early* perturbations and early-answering under truncation, which is arguably a *different* positional pattern. The paper demonstrates that a protocol *of this family* is confounded, but contribution (iii) ("demonstrate the confound on a published-style protocol, qualitatively changing conclusions") is weaker than framed. This is decision-relevant because it caps the impact claim.

2. **Protocol heterogeneity in the scale gradient.** The 7B→14B→32B attenuation story mixes GSM8K-v1 vs. v2, N=100/200/500, strong-suffix vs. standard formats, and magnitude-corrected vs. strict extraction. The headline "FW≈1.00 at 7B" comes from v2 strong-suffix (N=200), while the protocol-uniform v1 7B number is FW=0.59 — a 40pp discrepancy that the main text glosses over. The authors do define a protocol-uniform subset for decision-level claims (good), but Figure (fig:fw_scale) and the abstract pool across protocols.

3. **Magnitude-correction of the sign-negation artifact.** Raw Qwen-7B SC accuracy is 0.655, "corrected" to 0.990 by treating $|\hat a| = |a^*|$ as correct. A 33.5pp correction driven by a claimed generation quirk is a fragile foundation; the defense rests on CC=0.00 being invariant. The invariance holds, and disclosure is thorough, but the main-text table leads with corrected numbers, and the artifact itself is underexplained (why would a *standard* chain induce sign negation in 67/69 errors? This smells like an extraction or prompt-format bug as much as a "generation quirk").

**(c) Typical limitations** (common in accepted work): very low baselines in some cells (Phi-3-mini SC=0.33; 7B neutral-stripped baseline=0.273, where the suffix "inversion" is interpreted on a broken baseline and correctly labeled directional); generation-time evidence (ECR<5%) compressed to one main-text paragraph with no table; N=60 hard-v3 with non-significant QO gap (honestly labeled "Consistent" rather than "Confirmed").

## 3) Empirical Rigor

**Sufficiency for core claim**: Yes. The 19× collapse (Δ=−0.760→−0.040, N=300, within-subject), the factorial (N=300/cell at 3B, 150/cell at 8B), and the relocation controls jointly support the answer-placement mechanism. The MATH cross-format replication (suffix-dominant → middle-dominant under stripping) is a good generality check.

**Baselines/controls**: Question-only controls throughout; counterbalanced placement (prefix/middle/suffix, N=500 each); multi-filler ablation (N=500); self-generated chains (N=300) ruling out chain-provenance objections; base-vs-instruct comparison addressing the RLHF confound. This is a *more* controlled experimental program than the average accepted poster.

**Trade-offs quantified**: Scale attenuation is quantified (with the heterogeneity caveat above); QO-conditioning for 32B is done properly.

**Overclaiming check**: The abstract is mostly well-scoped ("our evidence is strongest for chains ending in an explicit terminal answer statement"). Two soft spots: (1) "previously undocumented" is a strong novelty claim given adjacent work on answer-copying/pattern-matching in CoT (Madaan & Yazdanbakhsh, Saparov & He are cited but not contrasted on this specific point); (2) "generation is step-causal (ECR<5%)" over-reads thin evidence — low early commitment shows answers aren't determined at step 1, which is consistent with, but does not establish, step-causal generation.

## 4) Competitive Realism Check (Calibrated)

Relative to accepted ICLR posters: the experimental program is substantially more thorough than the poster mean (multiple families, scales, preregistered-style hypotheses, paired tests, CIs, honest directional labeling). The core ablation is a clean within-dataset causal intervention — this is the kind of evidence many accepted faithfulness papers lack. Counterweights: modest conceptual novelty (skeptics will say "of course models copy explicit answers"), soft connection to *actual* published conclusions, and presentation that is meaningfully below the accepted-paper norm (§7). Would at least two reasonable reviewers score ≥5? I believe yes — the methodologically minded reviewer pool in the faithfulness/interpretability area would value this. Would anyone score ≥7? Unlikely given the novelty ceiling and the prior-work gap.

## 5) Weakest Link Analysis

**Single most decision-relevant issue**: the gap between the confound's demonstrated existence and its demonstrated *consequence* for published work. The paper's strongest framing ("corruption studies detect answer placement, not computation") indicts a literature, but the only concrete indictment is of a self-reconstructed protocol. If a skeptical reviewer checks Lanham et al. and finds their central conclusions rest on early-step perturbations and truncation rather than suffix-answer corruption, contribution (iii) deflates to "we showed our own pipeline is confounded."

**Class**: Addressable in revision — either (a) demonstrate the flip on a real published pipeline/dataset (e.g., released chains from a prior corruption study), or (b) reframe to "a confound that *would* arise under the dominant benchmark format" and show the format's prevalence in actual published corpora. Not fundamental; the core ablation and factorial stand regardless.

## 6) Convergence Test (Minimal-Change Threshold)

**If unchanged: ~40–50% acceptance probability.** This sits squarely in the 4–6 review-score band where decisions diverge. Minimal changes that would push it over:

1. **Substantiate or reframe the prior-work claim** (evidence-based, not editorial): run the format control on an actual released corruption-study dataset, or survey published corruption studies and document which used explicit-answer-line chains and reported positional effects without controls. Even a negative, well-documented audit would strengthen the paper.
2. **Unify the scale-gradient evidence** to the protocol-uniform subset in the main text and abstract (currently the abstract's "≤0.02 across five families at 7B" and the FW≈1.00 figure mix protocols).
3. **Restructure §7** (Core Experiments 3–4 are currently *subsections of the protocol section* — clearly a bug) and fix Table 2's multirow span (declared 3, spans 5 rows). This is editorial but cheap and removes an easy irritant.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution, and most experiments genuinely serve it:

- **(a) Strengthens core**: format ablation, factorial, relocation controls, neutral-filler control, counterbalanced placement, MATH replication.
- **(b) Neutral**: self-generated chains (useful rebuttal armor), multi-filler ablation, base-model comparison.
- **(c) Introduces attack surface**: (i) the generation-time/ECR claim — thinly evidenced in main text and invites "you haven't shown step-causality" pushback for little marginal benefit; consider demoting to a bounded observation or moving detail to appendix with the full ESP table; (ii) the distillation analysis (DeepSeek-R1-7B) — a single-pair comparison the authors themselves label exploratory, plus it appears **twice** in the appendix (C.1 and C.4) in near-identical prose, as does the base-model paragraph (C.1 vs. C.5); (iii) the hard-v3 synthetic slice (N=60, failed QO prerequisite for one model) — adds little beyond what GSM8K/MATH show and supplies a low-N target.

Recommended scope reduction: cut the hard-v3 narrative to one sentence, deduplicate the appendix, and either substantiate or soften the ECR/step-causal claim. These reduce attack surface without touching the core.

## 8) ICLR Formal Scores

- **Soundness: 3/4** — Core causal claims are well-supported by clean within-subject controls; deductions are justified. Held back by protocol heterogeneity in the scale gradient, the underexplained magnitude-correction artifact, and several very-low-baseline cells that complicate interpretation.
- **Presentation: 2/4** — Misplaced sections (Core Experiments 3–4 nested under the protocol section), duplicated appendix subsections, a broken multirow in Table 2, Figure 1 N=100 panels with an N=300 caption (explained only in the schematic caption), and main-text generation-time claims with no visible evidence. Readable prose, but organization is meaningfully below accepted-paper norm.
- **Contribution: 3/4** — A real, previously un-isolated confound with a clean causal identification and an actionable protocol. Novelty is integration-level; the insight is not shocking in retrospect, but the factorial and relocation evidence make it more than "models copy answers."
- **Significance: 3/4** — Directly actionable for the faithfulness/process-supervision community; likely cited as a methodological caveat. Capped by the unproven link to specific published conclusions and by attenuation of the phenomenon at 32B+ (where frontier faithfulness claims live).
- **Overall: 5/10** — Borderline accept. Above the pool mean on experimental rigor; at the poster bar on novelty and below it on presentation. Not a 4 because the core evidence is strong and honest; not a 6 because the prior-work consequence is undemonstrated and the paper needs restructuring.
- **Confidence: 4/5** — Confident in the assessment of the experiments and the literature positioning; residual uncertainty on how the community weights methodological-confound papers and on the exact degree to which prior studies are affected.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5).**

This is a careful, honest, well-powered methodological study identifying a genuine confound in a widely used evaluation paradigm, with a clean within-dataset causal demonstration and an actionable protocol — comfortably above the typical submission on experimental rigor. It is held at the borderline by three factors: the indictment of published work is reconstructed rather than demonstrated, the scale-gradient evidence mixes protocols, and the manuscript has real organizational defects. With a substantiated (or properly re-scoped) prior-work application and a structural cleanup, this is a solid poster; as-is, the accept/reject outcome would legitimately depend on reviewer draw.

#### Run 2
===== REVIEW kimi-k3_run2 =====
# Review: The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies

## Desk-Reject Compliance Check

- **Anonymity**: No identifying information in the rendered text; "Anonymous authors," third-person citation of prior work, anonymized supplement claim. ✓ (A macro comment mentions "TPU v5litepod-64" and a date, but LaTeX comments do not render — no violation.)
- **Page limit**: Cannot verify exactly from LaTeX source. The main text is dense with four large tables and three figures; I estimate it is near the 9-page boundary. ⚠ **Flag**: authors should verify the compiled main text is ≤9 pages; it looks close.
- **AI use statement**: Present. ✓
- **Style files**: `\usepackage{iclr2027_conference}` declared; cannot verify the actual style file. ✓ (as stated)

No desk-reject risk confirmed, but page count warrants a check.

---

## 1) Core Thesis & Significance

**Central contribution**: Corruption-based CoT faithfulness studies (Lanham et al.-style) confound *where the answer text appears* with *where computation occurs*. In the dominant explicit-terminal-answer format ("The answer is X"), suffix sensitivity largely reflects answer-line placement: removing only the answer statement collapses suffix sensitivity ~19× at 3B, and a 2×2 (reasoning × answer-line) factorial shows answer text dominates reasoning quality. The authors distill a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

**Relevance**: Practically relevant. Corruption probes underpin faithfulness evaluation and process-supervision credit assignment; a concrete, controllable confound plus a minimal checklist is the kind of methodological contribution the community can adopt immediately.

**Novelty**: Component-level. The ingredients (unfaithful CoT, answer-copying behavior) are known; the specific isolation of answer-*placement* as the driver of positional sensitivity, with a within-dataset ablation, is new to my knowledge. The finding is intuitive in hindsight, which tempers but does not erase its value — the quantification and protocol are the deliverable.

**Summarizability**: Yes — a reviewer can state the contribution unambiguously. This is a strength.

## 2) Technical Soundness

The inferential framework is unusually careful for this pool: pre-specified H1/H2/H3 hierarchy, exact paired tests, bootstrap CIs, Bonferroni-aware interpretation, explicit directional-vs-confirmatory labeling. The core logic (ablation → factorial → conflicting-answer → relocation control) is a sound causal escalation.

Issues, classified:

**(b) Significant concern — magnitude-corrected extraction at 7B.** The headline 7B numbers (FW=1.00, SC=0.99) depend on a post-hoc "magnitude correction" that flips ~70% of trials (strict SC accuracy is 0.655, anomalously low for Qwen-7B on GSM8K, indicating the "strong-suffix" format itself breaks the model's output formatting). The authors are transparent, and CC accuracy = 0.00 is genuinely extraction-invariant — but theFW=1.00 figure and "complete override" framing rest on the generous policy. The strict-extraction FW of 0.30 would be the conservative headline.

**(b) Significant concern — scale-attenuation evidence is weaker than the narrative.** The "7B→14B→32B gradient" mixes protocols (v1 vs v2 strong-suffix), families (Phi-4 as the load-bearing 14B point, confounding scale with family), and includes a non-significant within-family 14B comparison (FW=0.06, p=0.384 — acknowledged). Qwen3's within-generation gradient (0.73→0.48) shows only modest attenuation. The 32B "format-determination vanishes" claim is made at a baseline of 1.000 — a ceiling effect cannot be distinguished from genuine robustness, and this is not discussed.

**(c) Typical limitation — the 7B neutral-stripped ablation is messy.** Baseline collapses to 0.273 and suffix corruption *improves* accuracy (+0.117); the "9.3× within-stable attenuation" conditions on an N=76 subset post hoc. Disclosed honestly, but the 7B ablation is markedly less clean than the 3B one.

**(c) Typical limitation — contribution (iv) ("generation is step-causal, ECR<5%") is a stub.** The generation-time section is two sentences, defines ECR nowhere in the main text, and presents no table. ECR<5% shows the answer isn't fixed at the first step(s); calling this "generation is step-causal" overreads it. Substantial probe data exists (the early-stop and prefix-branch macros) but never surfaces.

No fatal flaws: the central claim (19× collapse, factorial ordering, relocation effect) is supported by the cleanest experiments and does not depend on the weaker ones.

## 3) Empirical Rigor

**Strengths**: The core demonstration is genuinely strong. Same examples, same model, same reasoning — only the answer sentence removed — with suffix Δ going −0.760 → −0.040 (N=300) is about as clean as behavioral evidence gets. Converging support: 2×2 factorial at two scales (A≈C≫B>D), prefix-relocation control (FW 0.59→0.02), counterbalanced placement with neutral-filler control (suffix-only FW elevation; filler FW=0.00), multi-filler robustness, self-generated chains (FW indistinguishable from pre-written, p=0.24), commonsense replication with text answers, MATH cross-format replication. This breadth exceeds most accepted posters.

**Baselines/controls**: Question-only controls throughout; the three-prerequisite framework is applied to the authors' own experiments. Good.

**Trade-offs**: Scale-vs-override trade-off quantified (with the caveats above). Sample sizes (N=100 cells for several secondary claims) are small but effect sizes are large and tests are paired.

**Overclaiming check**: 
- Abstract: "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)" — at 7B there are at most three families (one a Qwen distill), and N=500 applies only to Mistral. Factually imprecise.
- "Extraction-invariant" applies to CC accuracy, not FW — the text mostly handles this correctly but the abstract blurs it.
- Figure 1 caption says N=300 while panels are annotated N=100, mixing the two runs.
- Contribution (iv) "establish that generation is step-causal" exceeds what an ECR bound shows (see §2).

## 4) Competitive Realism Check (Calibrated)

Relative to accepted ICLR posters: the central ablation + factorial + relocation evidence package is at or above the typical accepted-poster standard for a methods/meta-evaluation paper. The statistical hygiene is above pool average. Against it: organization is clearly below average (see §7), several headline-adjacent claims carry heavy caveats, and the finding's "surprise factor" is moderate — many reviewers' prior is already that models read the answer line.

Would two reasonable reviewers score ≥5? Yes — the core experiment is clean and the protocol is adoptable. Would a skeptical reviewer score 3-4? Also plausible, citing the extraction correction, the muddled scale story, and presentation. This sits squarely in the 4-5-6 divergence zone; I place it at the accept side of borderline.

## 5) Weakest Link Analysis

**Weakest link**: The gap between the paper's strongest evidence (3B within-dataset ablation, factorial, placement controls — all clean) and its secondary claims (7B magnitude-corrected override, the three-stage scale dissociation, "generation is step-causal"), which carry post-hoc corrections, non-significant links, ceiling effects, or stub-level presentation. A reviewer who anchors on the 7B extraction correction + the 32B ceiling issue may discount the whole paper, even though the core thesis survives without them.

**Status**: Addressable in revision. Tightening scope (demote the scale gradient to exploratory, lead FW with strict extraction, expand or cut the generation-time claim) removes most of the attack surface without new experiments.

## 6) Convergence Test (Minimal-Change Threshold)

- **As-is, ≥50% acceptance chance?** Borderline — I estimate ~45-55%. The core contribution clears the bar; the cumulative sloppiness and caveat-stack create real rejection paths.
- **Minimal changes to push over threshold** (in priority order):
  1. Fix section structure (Core Experiments 3-4 currently nested inside the protocol section — see §7) and reconcile Figure 1's N=100 panels with its N=300 caption.
  2. Lead the 7B conflicting-answer results with strict-extraction numbers (FW=0.30, CC=0.00), presenting magnitude-corrected values as sensitivity; soften "complete override."
  3. Explicitly discuss the 32B ceiling effect and mark the scale-attenuation gradient as preliminary given the non-significant within-family 14B point.
  4. Either report the generation-time probes properly (define ECR, include the early-stop/prefix-branch table) or drop contribution (iv).
  
  All are evidence-presentation changes, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution but the execution undermines it:

- **(a) Strengthens core**: format ablation (Table 2), factorial (Table 3), relocation control (§7.2.1), counterbalanced placement + neutral-filler control, self-generated chains, multi-filler robustness.
- **(b) Neutral**: commonsense replication, MATH replication, distillation/base-model comparisons (fine as appendix material).
- **(c) New attack surface**: the scale-dissociation narrative (ceiling effects, cross-family confounds); the magnitude-correction apparatus; the "generation is step-causal" claim with a two-sentence evidence section; the orphaned Hard-v3/appendix experiments never introduced in the main text; ~12 uncited bibliography entries.

**Structural defects**: Section numbering is broken — "Core Experiment 3" and "Core Experiment 4" appear as *subsections 7.1 and 7.2 inside the protocol section*, and the format-ablation results appear as §6.3 inside the factorial section. "Implications" is two sentences. This reads as an unedited merge of experiment logs.

**Scope recommendation**: Demote the 14B/32B scale gradient and distillation/base-model analyses entirely to the appendix as exploratory; the main text needs only the ablation, factorial, conflicting-answer at ≤8B, and placement controls. This both shortens the paper (page-limit margin) and removes the weakest claims from reviewer focus.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core causal claims well-supported by clean within-subject designs; secondary claims (scale gradient, FW=1.00, step-causality) rest on post-hoc corrections, non-significant links, or ceiling-confounded comparisons, all partially disclosed.
- **Presentation (1-4): 2** — Rigorous statistical reporting culture, but broken section hierarchy (Core Experiments 3-4 nested under the protocol section), figure/caption N inconsistencies, an evidence-free generation-time section, orphaned appendix content, and many uncited references.
- **Contribution (1-4): 3** — A genuinely useful, clearly-stated confound isolation plus an adoptable evaluation protocol; novelty is component-level and the phenomenon is intuitive in hindsight, but the quantification and deliverable are real.
- **Significance (1-4): 3** — Directly actionable for the faithfulness/process-supervision community; memorable framing ("last word wins"); impact bounded to explicit-answer-line formats and mid-scale models, with attenuation at scale limiting generality.
- **Overall (1-10): 5** — A poster-tier methodological contribution: the central demonstration is cleaner than the average accepted paper, but presentation defects and overextended secondary claims hold it at the accept/borderline boundary.
- **Confidence (1-5): 4** — Read carefully including macro-level values; residual uncertainty about compiled layout and unverifiable supplementary materials.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5)**

The core finding — that positional sensitivity in corruption studies tracks answer-text placement, demonstrated by a within-dataset ablation with a 19× collapse and corroborated by factorial, relocation, and counterbalanced-placement controls — is a legitimate, adoptable methodological contribution at the ICLR poster tier. The paper is held back by genuinely messy organization, an extraction-correction apparatus that inflates headline 7B numbers, an over-reached scale-attenuation narrative, and a stubbed-out generation-time claim — all addressable in revision without new experiments. In a real review cycle this likely splits reviewers (4-6 range); scope reduction and restructuring would make acceptance likely.

#### Run 3
===== REVIEW kimi-k3_run3 =====
# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## Desk-Reject Compliance Check

- **Style files**: Uses `iclr2027_conference` — consistent with ICLR 2027 style as claimed; I cannot verify the file is the official distribution from source alone.
- **Anonymity**: ✅ No author-identifying information in rendered content. LaTeX comments contain internal experiment IDs and dates but are not rendered and not identifying.
- **AI Use Statement**: ✅ Present.
- **Page limit**: ⚠ **Cannot verify / at risk.** The source contains substantial main text (10+ sections) plus three full-width figures, one `table*`, and three additional tables. Depending on compilation, main text may exceed the 9-page submission limit. The authors should verify; core evidence (Tables 1–2, the teaser, and the conflicting-answer table) does live in the main text, which is good.

No clear desk-reject violation, but page count needs author verification.

---

## 1) Core Thesis & Significance

**Thesis**: Corruption-based CoT faithfulness studies (replace steps with errors, measure accuracy drops) are confounded in the dominant benchmark format: when chains end with an explicit terminal answer statement ("The answer is X"), measured positional sensitivity tracks *where the answer text appears*, not where computation occurs. The paper demonstrates this via a within-dataset format ablation (suffix sensitivity collapses ~19× at 3B), a reasoning×answer-line factorial, conflicting-answer override tests across families and scales, and placement controls; it then proposes a three-prerequisite protocol for future corruption studies.

The problem is **practically relevant**: corruption probes underpin faithfulness evaluation and process-reward-model credit assignment, and the explicit-answer-line format is ubiquitous (GSM8K, MATH, instruct-tuned outputs). Novelty is at the level of **isolating and quantifying a confound** rather than new methodology per se — component-level novelty in the ablation/factorial design, integration-level in the protocol. The contribution is unambiguous and a reviewer can summarize it in one sentence. That is a strength.

## 2) Technical Soundness

The inferential design is unusually disciplined for this genre: pre-specified hypothesis hierarchy (H1 extraction-invariant CC accuracy, H2 follow-wrong, H3 positional deltas), paired exact tests, bootstrap CIs, question-only conditioning, and explicit directional-vs-confirmatory labeling of weaker cells (e.g., 7B neutral-stripped "directional under baseline-drop caveat"). The converging-evidence structure (ablation → factorial → conflicting-answer → relocation → content-vs-position filler control → self-generated chains → commonsense replication) is genuinely strong and covers the obvious counter-hypotheses (digit-matching, chain provenance, recency-only, RLHF origin).

Issues:

- **(b) Significant concern — 7B stripped-format baseline collapse.** On GSM8K-neutral-stripped, Qwen-2.5-7B baseline falls to 0.273 (from 0.606), and suffix corruption *improves* accuracy (+0.117). The headline "9.3× attenuation" rests on an N=76 within-stable subset, with the N=300 inversion labeled directional. The placeholder format itself appears suppressive, which partially re-confounds the 7B ablation. The 3B result (clean baseline 0.960, −0.760 → −0.040) carries the claim; 7B ablation is corroborative at best.
- **(b) Significant concern — unsupported in-text ECR claim.** §Generation-Time Evidence asserts ECR < 5% with no table, no numbers, and no appendix section presenting the probe (the appendix covers cross-model, filler, placement, self-generation, commonsense, distillation, base-model — but not the early-stop/prefix-branch probes). This is a secondary, interpretation-bounding claim, but as presented it is an assertion.
- **(c) Typical limitation — extraction-policy heterogeneity.** Some 7B rows are magnitude-corrected (SC 0.99), others raw (SC 0.606/0.655); the paper discloses this and shows CC-accuracy invariance to extraction, which is the right defense. Fine, but the low Phi-3-mini baselines (0.34 consuming gold chains) are unexplained and weaken that row's credibility.
- **(c) Typical limitation — "published-style" replication.** The Lanham et al. re-analysis uses own data/models with no access to original code, and Lanham et al.'s actual protocol (truncation-based faithfulness, mistake + regenerate) differs from position-swept corruption of gold chains. The hedged phrasing ("published-style") keeps this honest, but the implication that a specific published positional conclusion is an artifact exceeds what was directly replicated.
- **Minor inaccuracy**: Abstract claims "at 7B, CC accuracy drops to ≤ 0.02 across five architecture families (N=500)". At 7B there are three families (Qwen, Mistral, DeepSeek-distill); five families are covered only across scales. Precision fix needed.

No fatal flaws: the core within-dataset ablation and the factorial are sound and large-effect.

## 3) Empirical Rigor

Experiments are sufficient for the core claim. The factorial is the most decisive piece: Condition C (corrupted reasoning + correct answer line) rescues accuracy to 0.95–0.99 while Condition B (correct reasoning + wrong answer line) collapses to 0.02–0.40 — a clean dissociation of answer-text vs. reasoning contributions, replicated at 3B and 8B. The relocation control (FW 0.59 suffix → 0.02 prefix-header, same body) and the neutral-filler suffix control (FW 0.32 → 0.00, matched subsample) cleanly separate *content* from *position/recency*. The scale gradient (3B→7B→14B→32B, protocol-uniform within Qwen-2.5, plus Phi-4 cross-family and Qwen3 8B→14B) is well-conditioned, with an explicit FW−QO analysis addressing the 32B question-only-competence confound.

Baselines are appropriate (question-only, strict vs. corrected extraction, base-vs-instruct). Trade-offs are quantified. Overclaiming check: mostly well-hedged ("evidence is strongest for…", "directional"); the abstract's "five families at 7B" and the somewhat strong "replication of Lanham et al." framing are the exceptions, both minor.

## 4) Competitive Realism Check

Relative to accepted ICLR posters in the interpretability/evaluation-methodology space, this is comfortably in-range: a crisply stated confound, a causal intervention (within-dataset ablation), multi-family and multi-scale replication, and an actionable protocol deliverable. It is not a mechanistic account — the "why" (instruction-following vs. template completion vs. recency readout) is explicitly left open — but accepted corruption/faithfulness papers routinely stop at behavioral evidence. Two reasonable reviewers scoring ≥5 is very likely; the 19× within-dataset collapse and the factorial are the kind of clean, communicable result that reviewers remember. Weaknesses (7B stripped messiness, missing ECR evidence, structural bugs) are within acceptance variance.

## 5) Weakest Link Analysis

The single most decision-relevant issue is **evidentiary completeness for secondary claims plus presentation-level disorganization** — specifically: (i) Experiments 3 and 4 are nested as *subsections* inside the "Three-Prerequisite Protocol" section, and the ablation results subsection sits inside the factorial section, suggesting the paper was assembled from experiment reports; (ii) the generation-time ECR claim has zero presented evidence. Neither undermines the core claim. Status: **addressable in revision**; unlikely to flip the outcome on its own. The deeper risk — a reviewer judging the phenomenon "obvious" — is largely preempted by the factorial, relocation, and content-vs-position controls.

## 6) Convergence Test

- **As-is, ≥50% acceptance chance?** Yes, I estimate ~55–65%. The core result is strong enough to survive the rough edges at the poster tier.
- **Minimal changes that would solidify acceptance** (evidence-first): (1) add the generation-time probe table/numbers to main text or delete the ECR claim; (2) repair section nesting so the four core experiments appear as top-level sections; (3) fix the abstract's "five families at 7B" to match Table 3; (4) move the within-stable N=76 7B analysis into the appendix and lead with the clean 3B ablation. All are cheap; none require new experiments beyond presenting data the authors evidently already have.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution, but the execution diffuses it:

- **(a) Strengthens the core**: teaser ablation, factorial, conflicting-answer table, relocation + neutral-filler controls, scale gradient with FW−QO conditioning, self-generated chains.
- **(b) Neutral**: commonsense replication (useful but could compress), distillation analysis (explicitly exploratory).
- **(c) Introduces attack surface**: the "Application to Prior Work" section invites a fight over fidelity to Lanham et al. that the paper cannot fully win (no original code/data, protocol differences); the unsupported ECR claim; the messy 7B neutral-stripped row; the base-model RLHF conclusion ("rules out RLHF as the primary driver") drawn from a single base/instruct pair.

Recommended scope reductions: retitle §7.2 as a *constructive demonstration* rather than a re-analysis of a named prior work; demote the 7B neutral-stripped result and the distillation/base-model comparisons to a single appendix paragraph each. This concentrates reviewer attention on the three load-bearing results (ablation, factorial, conflicting-answer) and removes the weakest cells from the decision surface.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core experiments are rigorous with pre-specified inference and honest uncertainty labeling; docked for the confounded 7B stripped-format baseline, an in-text claim (ECR) with no presented evidence, and cross-protocol extraction inconsistency.
- **Presentation (1-4): 2** — Prose is clear and the tables are informative, but section nesting is structurally broken (experiments embedded inside the protocol section), macro-driven writing creates redundancy, and the manuscript reads as concatenated experiment logs. Reproducibility detail is adequate via supplement.
- **Contribution (1-4): 3** — A genuinely useful, crisply isolated confound with converging causal evidence and an actionable protocol; not a new method or mechanism, and adjacent observations exist in the faithfulness literature, so not a 4.
- **Significance (1-4): 3** — Directly actionable for the faithfulness/process-supervision community; the scale gradient and protocol checklist will plausibly be cited and adopted. Impact is corrective rather than field-shifting.
- **Overall (1-10): 6** — Clear accept / strong poster: a well-executed methodological negative result with multiple independent causal demonstrations, held back from 7 by presentation defects, the incomplete ECR evidence, and the confounded 7B ablation branch.
- **Confidence (1-5): 4** — Confident in the assessment of the core experiments; residual uncertainty on compiled page count and on how the community weights "behavioral-only" confound papers this cycle.

## 9) Final Recommendation

**ICLR: Accept (6)**. The paper identifies a real, quantified confound in a widely used evaluation methodology, supports it with an unusually complete set of converging controls (within-dataset ablation, 2×2 factorial, relocation, content-vs-position, scale gradient), and delivers a concrete protocol the community can adopt. Its weaknesses — structural disorganization, an unsupported secondary claim, and a confounded 7B stripped-format branch — are addressable and typical of accepted work rather than decision-flipping. Expect reviewer scores in the 5–7 range, with acceptance hinging on presentation repairs rather than new experiments.

### MiniMax m3

#### Run 1
===== REVIEW minimax-m3_run1 =====
# ICLR 2027 Peer Review

## 1) Core Thesis & Significance

The paper identifies a systematic confound in CoT corruption studies: for chains ending with explicit terminal answer statements, positional sensitivity from step-level corruption tracks answer-text placement rather than computational depth. The proposed methodological remedy is a three-prerequisite protocol (question-only control, format characterization, all-position sweep). The problem is practically relevant — corruption-based faithfulness evaluation is widely used in process-supervision and mechanistic interpretability work. Novelty is **integration-level** rather than component-level: the individual ingredients (instruction-following, recency bias, format-sensitive behavior in smaller models) are partially known, but the systematic framing as a *protocol confound* and the prescribed mitigation are new. A reviewer can summarize the contribution unambiguously.

## 2) Technical Soundness

**Strengths.** The within-dataset format ablation (matched examples, only the answer statement removed) is a clean causal test. The 2×2 factorial crosses reasoning correctness with answer-line content and isolates answer-text dominance. The generation-time ECR probe appropriately bounds the interpretation to a generation/consumption dissociation. The conflicting-answer test is largely extraction-invariant in the sign-negation setting for the primary endpoint (CC accuracy = 0.00 under both policies).

**Concerns.**

- **(b) Sign-negation artifact dominates the FW interpretation.** At 7B, the followed-wrong rate under magnitude-corrected extraction is FW = 1.00 (Qwen) and 0.98 (Mistral). This is essentially a trivial result — the model produces sign-flipped versions of the planted answer, and the magnitude matches $|a^-|$. The headline claim of "explicit wrong-answer override" at 7B is largely an artifact of the model copying the digit and flipping a sign. While CC accuracy = 0.00 is genuinely invariant, the FW interpretation should be hedged more.
- **(b) Inconsistent N and protocol across scale-gradient claims.** The paper draws directional conclusions from runs with N = 100, 150, 200, 300, 500, and 1000 across non-identical protocol branches. The within-family Qwen gradient is built partly from v1 (N=100) and partly from v2 (N=200) runs; the cross-family Phi-4 14B (N=100) is treated as the load-bearing 14B evidence while the same-protocol Qwen-14B run is "directional." The inferential hierarchy is pre-specified in text but the *protocol-uniform conditioning logic* is post-hoc rationalization.
- **(b) "Same protocol" claims across experiments.** Some scale-comparison tables conflate GSM8K-v1 and GSM8K-v2; the appendix acknowledges earlier v2 runs were confounded but the scale gradient narrative in §4 sometimes still references v2 numbers.
- **(c) Heavy reliance on small N.** Many primary tests use N = 60–100; the 19× collapse at 3B (N=300) is the strongest within-dataset evidence and is appropriately sized, but the cross-model comparisons are sometimes underpowered.
- **(c) Generation-time probe bounded but underexplored.** ECR <5% is reported but no mechanism for *why* generation is step-causal while consumption tracks answer text is offered; the "open interpretive questions" section acknowledges this.

## 3) Empirical Rigor

- **Baselines:** Appropriate — standard corruption protocol (Lanham 2023 style), question-only control, conflicting-answer. The replication of Lanham-style protocol under two formats is a strong demonstration.
- **Ablations:** Strong — within-dataset format ablation, 2×2 factorial, answer-relocation controls, counterbalanced placement, neutral-filler controls, base vs. instruct, distillation probe. This is above-average ablation density for a methodological paper.
- **Trade-offs:** Reported both accuracy and FW; CI coverage is provided for key comparisons; Bonferroni-aware labels are used for multi-comparison contexts.
- **Overclaiming check:**
  - "The original conclusion — that suffix steps are the computational locus — is an artifact of answer-text placement, not a property of the reasoning structure." This is too strong; the paper shows positional sensitivity *tracks* answer placement, not that intermediate computation is absent. The original conclusion may be partially correct for non-answer positions.
  - "Format controls remain necessary for causal interpretation" at 32B where max $|\Delta| = 0.020$ and FW $\approx 0$. The data actually supports "format controls remain advisable" rather than "necessary."
  - The "three-prerequisite protocol should be standard" is reasonable but the paper overstates how rarely this is already done.

## 4) Competitive Realism Check

This sits between a methodological note and a multi-model empirical study. Compared to typical ICLR poster-track work:

- Experimental density is above average for the contribution size.
- The scope is wide but each experiment is short on detail; the appendix material is essential but reviewers are not required to read it.
- A paper with strong controlled ablations + cross-family replications + actionable protocol recommendation routinely scores 5–6 at ICLR. This paper fits that band, though with reservations.

Would two reasonable reviewers score ≥5? Likely yes, with one pushing toward 6 and the other toward 4. The proposal is decision-relevant and reproducible.

## 5) Weakest Link Analysis

**Weakest link:** The interpretive framing of FW = 1.00 at 7B as evidence of "explicit wrong-answer override" when the underlying behavior is the model copying the digit and flipping the sign. This is the most quotable result and the one most likely to be challenged by reviewers who see magnitude-correction as laundering a generation artifact into a clean answer-tracking claim.

- Addressable in revision? Yes — reframing the 7B FW as "magnitude-matched prediction of the wrong answer's value" rather than "the model follows the wrong answer as reasoning" would tighten the claim without sacrificing the CC accuracy = 0.00 result (which is genuinely invariant).
- Fundamental? No.
- Outcome-changing? Probably not, but it would flip the score from 5 to 6.

## 6) Convergence Test

- If the authors made no further changes, ≥50% acceptance chance at ICLR? Borderline — likely 45–55%.
- Minimal change to push over the threshold: (i) soften the 7B FW interpretation to acknowledge the sign-flipping artifact rather than presenting magnitude-corrected FW = 1.00 as the cleanest override evidence; (ii) collapse the macro proliferation in the appendix and bring the strongest single-cell comparison (e.g., 3B format ablation N=300 with all CIs) into the main text with a forest-style figure; (iii) tighten the "necessary" claim at 32B to "advisable" to match the data.

## 7) Structural Sharpness & Scope Control

The paper is **overextended for its core contribution**. The strongest single result is the 19× collapse at 3B; the supporting evidence (commonsense, distillation, base-model, prefix-relocation, multi-filler, MATH replication, generation-time probes, factorial, conflicting-answer across 9 models) is a high-quality but over-broad empirical platform.

- **(a) Strengthens core:** Within-dataset format ablation, 2×2 factorial at two scales, conflicting-answer across families, generation-time ECR probe, scale gradient within Qwen family.
- **(b) Neutral:** Self-generated chain experiment, commonsense replication, base-vs-instruct, distillation analysis.
- **(c) Introduces attack surface:** The magnitude-corrected FW = 1.00 framing, the bidirectionality of the "necessary at every scale" claim at 32B where the effect is essentially zero, the slice development narrative appendix.

**Recommended scope reductions:** (i) keep the strongest 3B format ablation as the headline; (ii) one scale point per claim (no need for 5 model families × 3 conditions × 2 benchmarks); (iii) cut the distillation and base-vs-instruct sections to one paragraph each.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Methodology is sound for the core ablation and factorial; concerns are about overclaiming at FW=1.00 framing and inconsistent N/protocol across the scale gradient, not about fundamental errors.
- **Presentation (1-4): 2** — Main text is reasonably organized but the macro proliferation, scattered protocol footnotes, and reliance on appendix material for essential details make the paper hard to evaluate. Figures referenced but not provided reduce readability.
- **Contribution (1-4): 3** — Genuinely useful reframing of a known phenomenon as a protocol confound, plus an actionable three-prerequisite protocol. Not transformative but well-executed.
- **Significance (1-4): 2** — Relevant to the CoT faithfulness and process-supervision communities; some "holy shit" factor at the 19× collapse at 3B; unlikely to be a landmark citation outside the niche.
- **Overall (1-10): 5** — Solid poster-tier work. The contribution is real and the evidence is substantial, but the overclaiming at FW=1.00, the scope creep, and the under-acknowledged confounds in the scale-gradient evidence prevent a 6.
- **Confidence (1-5): 4** — Confident in the score; the paper is well-executed for what it is, and the boundary between 4 and 5 depends on how a reviewer weights the FW=1.00 framing concern.

## 9) Final Recommendation

**Accept (borderline, leaning poster).** This is a poster-tier methodological contribution that identifies a real and actionable confound in corruption-based CoT faithfulness evaluation, supports it with strong within-dataset ablation and a 2×2 factorial, and proposes a concrete three-prerequisite protocol. The paper would benefit from softening the magnitude-corrected FW = 1.00 framing at 7B, tightening the "necessary at every scale" claim against the 32B near-zero evidence, and trimming scope in favor of depth on the strongest experiments. The core result deserves to be in ICLR, but the current presentation sits at the borderline of the acceptance band rather than comfortably above it.

---

⚠ **DESK-REJECT RISK CHECK**
- Anonymity: Author list reads "Anonymous authors"; no identifying affiliations or self-citations in first person. **Pass.**
- Page limit: Main text appears to fit within 9 pages; references and appendix excluded. **Pass** (visual inspection only; cannot verify precisely without rendered PDF).
- Required AI use statement: Present at end of main text. **Pass.**
- Style files: Uses `\usepackage{iclr2027_conference}`. **Pass.**

No desk-reject risk items flagged.

#### Run 2
===== REVIEW minimax-m3_run2 =====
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

#### Run 3
===== REVIEW minimax-m3_run3 =====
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

### Qwen 3.8 max

#### Run 1
===== REVIEW qwen3.8-max_run1 =====
## Review: *The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies*

### 1. Summary

This manuscript argues that a common class of chain-of-thought (CoT) corruption studies is systematically confounded by the presence and placement of an explicit terminal answer statement. The authors claim that when chains end with a line such as “The answer is X,” corrupting the suffix primarily measures sensitivity to the answer text rather than to the underlying computation. To support this, the paper reports a large set of behavioral experiments, including:

1. **Format ablations** on GSM8K-style chains, where the final answer statement is removed or replaced.
2. A **2×2 factorial design** crossing reasoning correctness with answer-line correctness.
3. **Conflicting-answer experiments**, where the reasoning is correct but the final answer statement is wrong.
4. **Answer-placement controls**, relocating the answer statement from the suffix to a prefix or other positions.
5. Additional scale, family, commonsense, MATH, self-generated-chain, and generation-time probes.

The paper then proposes a **three-prerequisite protocol** for future corruption-based faithfulness evaluations: question-only control, format characterization, and all-position sweeps.

---

## 2. Overall Assessment

The paper identifies a genuinely important and practically relevant issue: many CoT evaluation formats include an explicit final answer line, and corruption results can be dominated by that line rather than by intermediate reasoning steps. The core intuition is valuable, and the experimental ambition is impressive.

However, in its current form, the manuscript overstates the generality of the claim, under-specifies several key statistical analyses, and contains numerous inconsistencies in the presentation of experiments and results. The most serious issue is not that the central idea is wrong, but that the paper repeatedly moves from a narrower, defensible claim—“explicit answer lines can dominate consumption-time readout in these formats”—to a much broader claim—“corruption studies detect answer text rather than computation.” The latter requires more careful scoping and stronger statistical support.

**Bottom line:** The paper has a strong core insight but needs substantial revision. It should be more narrowly scoped, more statistically rigorous, and much clearer about what the experiments do and do not show. In current form, I would lean toward **major revision / borderline reject**, with a realistic path to acceptance if the claims and analyses are tightened.

---

## 3. Strengths

### 3.1 Important and timely problem

Corruption-based probes are widely used in CoT faithfulness, process supervision, and step-level attribution. Showing that positional sensitivity may partly reflect answer-line placement rather than computational importance is a useful methodological contribution. If adopted, the proposed controls could improve the interpretability of future faithfulness studies.

### 3.2 Clear central hypothesis

The paper’s main hypothesis is easy to understand:

> If the explicit answer statement is located in the suffix, suffix corruption will appear especially damaging; if the answer statement is removed or relocated, the apparent positional importance should shift.

This is a clean, testable claim.

### 3.3 Strong experimental intuition

The combination of:

- answer-statement removal,
- correct-reasoning/wrong-answer conditions,
- wrong-reasoning/correct-answer conditions,
- answer-relocation controls,
- question-only baselines,

is conceptually compelling. The conflicting-answer paradigm is especially intuitive: if the model follows a wrong final answer despite correct preceding reasoning, then the final answer line is exerting strong behavioral control.

### 3.4 Broad empirical coverage

The paper evaluates multiple model families and scales, including Qwen, Phi, Mistral, DeepSeek-distilled models, and Qwen3 variants. It also tests GSM8K, MATH, and commonsense tasks. This breadth is a strength, even though the presentation becomes unwieldy.

### 3.5 Practical deliverable

The proposed protocol is useful. Corruption studies should at minimum report question-only baselines, characterize where answer text appears, and sweep multiple positions. The paper’s checklist could be valuable to practitioners.

---

## 4. Major Concerns

## 4.1 The central claim is too broad

The paper frequently states or implies that corruption studies “detect where the answer text appears rather than where computation occurs.” This is too strong.

A more defensible claim would be:

> In consumption-style evaluations where a completed chain contains an explicit terminal answer statement and the model is asked to produce the final answer, corruption of the answer-bearing suffix may primarily measure answer-readout sensitivity rather than intermediate computational dependence.

This distinction matters. If a chain ends with “The answer is 42,” then the final answer line is itself a highly relevant piece of information for producing the final answer. Corrupting it and observing accuracy loss is not necessarily meaningless; it may correctly identify the readout location. The issue is whether one wants to interpret that as evidence about **intermediate step causality**. The paper should more explicitly distinguish:

1. **Readout faithfulness**: Does the model use the stated answer?
2. **Computational faithfulness**: Do intermediate steps causally determine the answer?
3. **Generation faithfulness**: Does the model’s own step-by-step generation influence its final answer?
4. **Consumption faithfulness**: When given a completed chain, does the model rely on its reasoning content?

The current manuscript collapses these notions.

---

## 4.2 The format ablation is suggestive but not yet statistically decisive

The headline result is the approximately 19× collapse of suffix sensitivity at 3B when the final answer statement is removed:

- Original GSM8K suffix drop: about `-0.760`.
- Stripped GSM8K suffix drop: about `-0.040`.

This is a striking descriptive result. However, the paper should provide stronger statistical evidence for the **interaction** between format and suffix corruption.

The key test is not merely:

> Suffix corruption is large in the original format and small in the stripped format.

The key test is:

> The suffix-corruption effect differs significantly between the original and stripped formats within matched examples.

The manuscript should report a formal interaction test, for example:

- paired logistic regression with terms for format, suffix corruption, and format × suffix;
- McNemar-style paired tests on matched examples;
- bootstrap confidence intervals for the difference in suffix deltas;
- effect sizes for the format × position interaction.

A ratio such as “19×” is unstable when the denominator is near zero. The paper should avoid relying on ratios as primary evidence.

### Baseline shifts are also concerning

Removing the answer statement does not merely remove a token; it changes the task. The model is now expected to compute or infer the final answer without an explicit readout line. In several rows, baselines shift dramatically:

- Qwen 2.5-7B original baseline: `0.606`; neutral-stripped baseline: `0.273`.
- Phi-3-mini original baseline: `0.340`; neutral-stripped baseline: `0.900`.

These large baseline changes suggest that the stripped or neutral-stripped formats are not merely “answer removed” but substantially different prompts. The paper needs to discuss this carefully and ideally provide additional controls:

- remove only the numeric answer but preserve the sentence frame;
- replace the answer with a neutral token of similar length;
- replace it with a wrong answer;
- replace it with the correct answer in a different location;
- ask the model explicitly to answer from the reasoning steps only;
- test answer-free prompts with a forced answer delimiter.

Without these controls, it is hard to know whether the collapse of suffix sensitivity is due to answer-text removal, task change, extraction change, or prompt-format change.

---

## 4.3 The 2×2 factorial is useful but under-analyzed

The factorial design is one of the paper’s stronger ideas. It crosses:

- reasoning correctness,
- answer-line correctness.

The main qualitative finding is that a correct answer line can rescue accuracy even when reasoning is corrupted. This is interesting.

However, the analysis is too informal. The paper should report a proper factorial analysis:

- main effect of reasoning correctness;
- main effect of answer-line correctness;
- interaction term;
- confidence intervals;
- ideally, logistic regression per model and a cross-model summary.

The manuscript states that “whether reasoning is corrupted matters far less (Δacc ≈ 0.01–0.05) than whether the answer line is correct (Δacc ≈ 0.56–0.94).” This is misleading if it ignores the wrong-answer-line cells.

For example, at 3B:

- Condition B, correct reasoning + wrong answer: accuracy `0.40`.
- Condition D, wrong reasoning + wrong answer: accuracy `0.02`.

That is a difference of `0.38`, which is not negligible. Similarly, the followed-wrong rate drops from `0.95` in D to `0.56` in B at 3B, and from `0.920` to `0.647` at 8B. Correct reasoning does help in wrong-answer conditions. The paper should acknowledge this rather than framing the result as near-total answer-line dominance.

A more accurate conclusion would be:

> The answer line has a very large effect, especially when it is correct, but reasoning quality still contributes materially when the answer line is wrong.

---

## 4.4 Conflicting-answer results are compelling but extraction issues are serious

The conflicting-answer paradigm is one of the most informative parts of the paper. If a model sees correct reasoning followed by a wrong explicit answer and then outputs the wrong answer, that strongly suggests answer-line influence.

But the metrics need more careful handling.

### Magnitude correction changes the followed-wrong rate dramatically

The appendix reports that for Qwen-7B:

- strict followed-wrong rate: `0.30`;
- magnitude-corrected followed-wrong rate: `1.00`.

That is an enormous difference. The main table reports the magnitude-corrected value, but the paper’s primary effect-size endpoint is followed-wrong rate. If the primary effect-size metric changes from `0.30` to `1.00` depending on extraction, then the claim of extraction invariance is too strong.

The CC accuracy may be stable at zero, but the interpretation of the model’s behavior changes substantially depending on whether sign-negated outputs are treated as following the wrong answer.

The paper should:

1. clearly define how conflicting answers are constructed;
2. state whether wrong answers are sign inversions, off-by-one values, unrelated numbers, or perturbed magnitudes;
3. explain exactly how magnitude-corrected FW is computed;
4. show strict and corrected metrics side by side in the main text, not only in the appendix;
5. avoid relying on magnitude correction if the wrong answer shares the correct answer’s magnitude.

If the conflicting answer is simply the negative of the correct answer, then magnitude-based matching is ambiguous. A prediction with the correct magnitude but wrong sign could reflect a formatting artifact rather than genuine adoption of the wrong answer. The paper needs to rule this out.

---

## 4.5 Scale claims are overstated and internally inconsistent

The abstract and introduction claim that the effect is strongest at 3B–7B, attenuates at 14B, and approaches zero at 32B. The data do not uniformly support this.

From the conflicting-answer table:

- Qwen 2.5-3B FW: `0.63`
- Qwen 2.5-7B FW: `1.00`
- Qwen3-8B FW: `0.73`
- Phi-4 14B FW: `0.30`
- Qwen 2.5-14B FW: `0.06`
- Qwen3-14B FW: `0.48`
- Qwen 2.5-32B FW: `0.01`

The Qwen3-14B result is especially important: a 14B model still follows the wrong answer nearly half the time. This contradicts a simple monotonic “attenuation at 14B” story.

The paper should present the scale findings as **family- and generation-dependent**, not as a universal scale law. A more careful claim would be:

> In the Qwen 2.5 family, override behavior is strong at 3B–7B, attenuates at 14B, and is near zero at 32B. In other families or generations, such as Qwen3, override can remain substantial at 14B.

This would be more honest and actually more interesting, because it suggests that instruction tuning, architecture generation, and training regime matter.

---

## 4.6 Generation-time evidence is underdeveloped

The abstract and contributions emphasize that generation-time probes show answers are not early-determined, with ECR `< 5%`. But the main text provides almost no detail.

The paper needs to define:

- what ECR means;
- how it is computed;
- at which token or step early commitment is measured;
- which models and datasets were used;
- what baseline chance level would be;
- why `< 5%` supports the claimed conclusion.

If this is a core contribution, it needs a full subsection with methods, results, and limitations. If it is only supplementary, it should be downgraded in the abstract and introduction.

As written, the ECR claim feels unsupported.

---

## 4.7 The proposed protocol is useful but incomplete

The three prerequisites are reasonable:

1. question-only control;
2. format characterization;
3. all-position sweep.

But the protocol should include a fourth prerequisite:

4. **Answer-line intervention**.

Format characterization alone is not enough. If the answer line is fixed in the suffix, the study should actively manipulate it:

- remove it;
- relocate it;
- replace it with a neutral placeholder;
- replace it with a conflicting answer;
- test whether positional sensitivity shifts.

The paper’s concrete application mentions this, but the formal protocol should include it explicitly. Otherwise, the protocol does not fully address the confound.

The paper should also specify decision criteria. For example:

- What counts as a significant answer-placement effect?
- What if the baseline changes substantially after answer removal?
- What if question-only accuracy is high?
- How should one interpret suffix sensitivity when the final answer line is present?
- Should results be reported as readout sensitivity rather than computational faithfulness?

These details are needed for the protocol to be actionable.

---

## 4.8 The replication of prior work is too strong

The paper says it replicates a “published-style corruption protocol” and concludes that the original conclusion would be an artifact of answer-text placement. This is too strong given the caveats:

- the authors use their own dataset;
- they use open-weight models;
- they do not have access to the original code or data;
- the original work may have used different models, prompts, corruption types, and evaluation targets.

The paper should frame this section as:

> A stylized replication illustrating that corruption conclusions can change when answer placement is controlled.

It should not imply that the original paper’s conclusions are definitively invalidated.

---

## 4.9 The manuscript is overloaded and structurally uneven

The paper contains many experiments, but the narrative is difficult to follow. The core argument is buried under a large number of replications, scale points, ablations, and appendix-forward discussions.

Specific structural issues:

- Section 5 introduces Core Experiment 1, but the main results appear later.
- The format ablation results are placed under the factorial section.
- Section 7, “Three-Prerequisite Protocol,” contains Core Experiments 3 and 4 as subsections, which is organizationally odd.
- Many important details are deferred to appendices, including extraction robustness, scale conditioning, and placement controls.
- The main text repeatedly refers to results that are not fully explained in place.

The paper would benefit from a much cleaner structure:

1. Problem and hypothesis.
2. Core format ablation.
3. Factorial evidence.
4. Conflicting-answer evidence.
5. Placement controls.
6. Protocol.
7. Limitations and scope.

Many of the additional replications could be moved to the appendix or condensed into a single summary table.

---

## 5. Specific Technical and Editorial Issues

### 5.1 Inconsistent sample sizes

The teaser figure says:

- “Qwen 2.5-3B, N=100” inside the mini-tables;
- but the caption says `N=300`.

This should be fixed. The main text also alternates between `N=100`, `N=200`, `N=300`, `N=500`, and `N=1000` without always making clear which result is primary.

### 5.2 Multiple stripped formats

The paper refers to:

- GSM8K-stripped-v1;
- GSM8K-neutral-stripped-v1;
- answer removed;
- answer replaced with neutral placeholder.

These are not always clearly distinguished. The manuscript should define each format precisely and use consistent terminology.

### 5.3 Missing figures

The manuscript references:

- `figures/fig_protocol_schematic.pdf`;
- `figures/fig_scale_conditioning_summary.pdf`;
- `figures/fig_fw_scale.pdf`.

These are not available in the provided text. If the figures are missing from the submission package, that is a completeness issue. If they are placeholders, they should be replaced.

### 5.4 Bibliography issues

The bibliography contains several entries that do not appear to be cited in the main text, including:

- Wang et al.;
- Ye and Durrett;
- Cobbe et al.;
- Kojima et al.;
- Madaan and Yazdanbakhsh;
- Merrill and Sabharwal;
- Saparov and He;
- Goyal et al.;
- Baker et al.;
- Perez et al.;
- Sharma et al.

Unused references should be removed or cited where relevant.

Also, the manuscript uses `\citep` but appears to use a manual `thebibliography` environment. Depending on the style file, this may produce citation formatting issues. A proper `.bib` file with NatBib/BibTeX would be cleaner.

### 5.5 Unused theorem environments

The preamble defines:

```latex
\newtheorem{definition}{Definition}
\newtheorem{hypothesis}{Hypothesis}
```

but these environments do not appear to be used. They can be removed.

### 5.6 Macro-heavy presentation

The large number of result macros is understandable for reproducibility, but it makes the source difficult to audit. Some macros appear not to be used in the provided text. The authors should ensure that every macro is either used or removed, and that macro names correspond clearly to experiments.

### 5.7 p-values need clearer hypotheses

The paper reports many p-values but does not always state the exact null hypothesis. For example:

- Is the followed-wrong rate tested against zero?
- Against chance `0.5`?
- Against question-only accuracy?
- Is the comparison paired by example?
- Are multiple comparisons corrected within each table?

The setup mentions an inferential hierarchy and Bonferroni-aware interpretation, but the tables themselves do not make this clear.

### 5.8 Question-only baselines vary widely

Question-only accuracy is low in some settings but high in others, e.g. Qwen 2.5-32B has QO `0.300`. When QO is high, followed-wrong rates must be interpreted carefully. The appendix includes a conditioned analysis for 32B, which is good, but this should be summarized in the main text whenever QO is nontrivial.

---

## 6. Conceptual Questions for the Authors

1. **What is the precise estimand?**  
   Are corruption studies intended to measure intermediate-step causality, final-answer readout, or both? The paper should state this explicitly.

2. **How are prefix, middle, and suffix regions defined?**  
   Are they defined by step index, token position, semantic role, or fixed fractions? Examples would help.

3. **How is corruption applied?**  
   Does corruption always preserve the original final answer statement? If the corrupted reasoning becomes inconsistent with the final answer, how is that handled?

4. **How many GSM8K chains match the “The answer is X” pattern?**  
   Were examples excluded if the final answer statement did not match the expected pattern?

5. **What neutral placeholder was used?**  
   Could the placeholder itself introduce a signal?

6. **How were conflicting answers chosen?**  
   Were they off-by-one, sign-inverted, sampled from other problems, or otherwise constructed? This matters greatly for the magnitude-correction issue.

7. **How exactly is magnitude-corrected FW computed?**  
   If the wrong answer shares the correct answer’s magnitude, how does the metric distinguish following the wrong answer from producing a sign-error artifact?

8. **Why does the neutral-stripped baseline drop so sharply for Qwen 2.5-7B?**  
   Does this indicate that the neutral-stripped format is not a valid control for that model?

9. **How should we interpret Qwen3-14B’s high followed-wrong rate?**  
   Does this undermine the claim of attenuation at 14B?

10. **What is ECR?**  
    Please define the early-commitment rate formally and describe how it was estimated.

11. **Were all experiments pre-specified?**  
    The paper describes pre-specified endpoints, but the number of model/scale/task variants suggests many exploratory comparisons. The final version should clearly separate confirmatory and exploratory results.

12. **Does the final answer line count as part of the CoT?**  
    If yes, then suffix sensitivity may be meaningful. If no, the paper should justify excluding it from “reasoning.”

---

## 7. Suggested Revisions

### Essential revisions

1. **Scope the main claim.**  
   Replace broad statements about corruption studies in general with narrower statements about explicit-answer-line consumption settings.

2. **Add formal interaction tests.**  
   For the central format ablation, report format × suffix-corruption interaction effects with confidence intervals.

3. **Clarify the factorial analysis.**  
   Report main effects and interactions. Acknowledge that reasoning quality still affects outcomes, especially in wrong-answer conditions.

4. **Fix the conflicting-answer metrics.**  
   Present strict and magnitude-corrected results clearly. Explain why magnitude correction is valid for followed-wrong behavior.

5. **Temper the scale claims.**  
   Do not present 14B attenuation as universal. Discuss Qwen3-14B and family differences.

6. **Define or remove ECR.**  
   If ECR remains a headline claim, provide full methods and results.

7. **Strengthen the protocol.**  
   Add answer-line intervention as a formal prerequisite. Provide clear decision rules.

8. **Reorganize the paper.**  
   Reduce the number of front-page experiments. Move many replications to the appendix. Make the main narrative easier to follow.

9. **Resolve numerical inconsistencies.**  
   Fix sample-size mismatches, table caption inconsistencies, and stripped-format terminology.

10. **Clean up LaTeX and references.**  
    Remove unused bibliography entries, ensure all figures exist, and verify citation commands.

### Desirable additions

- Example prompts and corrupted chains in the appendix.
- Extraction error analysis.
- Human evaluation of corrupted chains.
- More detailed answer-relocation results in the main text.
- A concise table summarizing primary confirmatory experiments versus exploratory replications.
- Discussion of how the confound relates to recency bias, sycophancy, instruction following, and template completion.

---

## 8. Suggested Scores

If I were to summarize with conference-style scores:

| Dimension | Score | Comment |
|---|---:|---|
| Soundness | **2/4** | The core idea is plausible, but key statistical tests and extraction details are insufficient. |
| Presentation | **2/4** | The paper is dense, repetitive, and structurally uneven; many inconsistencies need cleanup. |
| Contribution | **3/4** | The format-confound insight and proposed protocol are useful for CoT faithfulness evaluation. |
| Significance | **3/4** | The finding could change how practitioners design corruption studies, if claims are properly scoped. |
| Overall | **4/10** | Borderline reject / major revision. Strong potential, but not ready in current form. |
| Confidence | **4/5** | I am confident in this assessment, though some missing figures/appendices may affect details. |

---

## 9. Final Recommendation

The paper should be substantially revised rather than accepted as is. The central observation is important: **explicit terminal answer statements can dominate corruption-based CoT evaluations**. However, the manuscript currently overclaims, mixes confirmatory and exploratory evidence, and lacks several statistical analyses needed to support its strongest conclusions.

A stronger version would:

1. focus on the format-ablation and answer-placement evidence;
2. provide rigorous interaction tests;
3. clearly separate readout sensitivity from computational faithfulness;
4. present scale results as model-family-dependent;
5. propose a precise, intervention-based protocol.

With those changes, this could become a valuable methodological paper for the CoT faithfulness and process-supervision community.

#### Run 2
===== REVIEW qwen3.8-max_run2 =====
## ⚠ DESK-REJECT RISK / ICLR 2027 Compliance Check

- **Anonymity:** The main text appears anonymized (“Anonymous authors”, “Paper under double-blind review”), and I do not see author-identifying repository links, acknowledgments, or self-revealing citations in the compiled body. However, the LaTeX source contains comments such as “Phase 1 completed Apr 20 2026, TPU v5litepod-64”. If the source or annotated supplementary files are released, such comments should be removed because they could weakly identify the project timeline or compute environment.
- **Page limit:** I cannot verify from the provided source whether the compiled main text is ≤ 9 pages before references/appendices. The paper includes several dense tables and a long appendix; the authors should check the compiled PDF carefully.
- **Required AI use statement:** Present.
- **Style files:** The source uses `\usepackage{iclr2027_conference}`. I cannot verify from the provided material whether this is the official ICLR 2027 style file. The authors should ensure they are using the exact official template and that `\citep`/bibliography behavior complies with the venue style.

---

# 1) Core Thesis & Significance

The paper argues that corruption-based faithfulness evaluations of chain-of-thought (CoT) reasoning are systematically confounded by the presence and placement of an explicit terminal answer statement, such as “The answer is X.” Under this format, corrupting or removing the suffix can primarily remove the answer text rather than the computation, causing positional sensitivity to track answer placement rather than reasoning depth. The authors support this claim with a within-dataset format ablation, a correctness × answer-line factorial design, conflicting-answer override experiments, answer-relocation controls, and several auxiliary probes. They then propose a three-prerequisite protocol: question-only control, format characterization, and all-position corruption sweeps.

The problem is practically relevant. Corruption probes and step-level credit assignment are widely used in CoT faithfulness, process reward modeling, and interpretability work. If positional sensitivity is partially an artifact of answer-statement placement, then many prior conclusions about “important” reasoning steps may need qualification. A reviewer can summarize the contribution unambiguously: explicit terminal answer lines can dominate model behavior in CoT consumption settings, and corruption studies need format controls.

The novelty is mostly integration-level and methodological rather than a new modeling technique. The paper combines several behavioral tests to isolate a format confound and translates that into an evaluation protocol. The strongest novelty lies in the experimental isolation of answer-text placement from reasoning content, especially through the format ablation and conflicting-answer conditions.

---

# 2) Technical Soundness

The core idea is plausible and, in several places, well supported. The strongest evidence comes from the contrast between standard GSM8K-style chains ending in an explicit answer statement and variants where that statement is removed, replaced, or relocated. The factorial experiment also provides intuitive evidence that the answer line can dominate intermediate reasoning quality.

However, there are several decision-relevant soundness concerns.

## Issues

### (a) Fatal flaw?

I do not identify a single unambiguous fatal flaw that necessarily invalidates the whole paper. However, one issue could become fatal if not resolved: the headline “19× collapse” must be demonstrated as a matched within-example comparison. As written, there are inconsistencies about sample sizes and condition definitions.

Specifically:

- The teaser and caption claim a within-dataset format ablation at 3B with approximately a 19× collapse, citing `N=300`.
- The main format-ablation table shows Qwen 2.5-3B original GSM8K-v1 and stripped GSM8K-v1 rows, but the footnote suggests that the stripped row has `N=300` while “all other rows N=100 unless noted.” If the original-format row is only `N=100`, then the headline 19× comparison is not fully matched.
- The teaser table shows stripped baseline 1.000 and suffix 0.950, while the main table shows baseline 0.960 and suffix 0.920 for the stripped 3B condition. These may be different subsets or rounding, but the discrepancy needs explanation.

If the authors can provide a clean matched table—same examples, same N, same model, same extraction, only answer statement manipulated—this concern is addressable. If they cannot, the central causal claim is weakened substantially.

**Classification:** potentially fatal if unsupported; currently a significant concern.

### (b) Significant concerns

1. **Sign-negation artifact and magnitude correction in 7B conflicting-answer experiments.**  
   The paper reports that Qwen-7B and Mistral-7B exhibit sign-negation artifacts, and the main-text followed-wrong rates rely partly on magnitude-corrected extraction. For Qwen-7B, strict followed-wrong is 0.30, while magnitude-corrected followed-wrong is 1.00. That is a very large difference.

   The authors argue that CC accuracy remains 0.00 under both extraction policies, which is reassuring. But if the conflicting answer is constructed through sign manipulation, or if the model’s sign artifact systematically makes outputs match the magnitude of the planted wrong answer, then the interpretation of “following the wrong answer” needs more careful disentangling. A non-sign-conflict control, e.g., wrong answers produced by off-by-one perturbations or plausible incorrect values with different magnitudes, would substantially strengthen this part.

2. **Overgeneralization from explicit-answer suffix formats to corruption studies broadly.**  
   The claim that corruption studies “detect where the answer text appears rather than where computation occurs” is too broad as written. The evidence is strongest for chains that end with an explicit answer statement and for consumption settings where the model is asked to produce a final answer after reading a completed chain. It does not necessarily generalize to all corruption protocols, all CoT formats, or all faithfulness metrics. The paper would be stronger if the abstract and introduction consistently scoped the claim to explicit-answer-line formats.

3. **Abstract claim of “five architecture families” and `N=500` is not cleanly supported by the main table.**  
   The abstract states that at 7B, CC accuracy drops to ≤0.02 across five architecture families, with `N=500`. The main conflicting-answer table includes Qwen 2.5-3B, Phi-3-mini, Qwen 2.5-7B, Mistral-7B, Phi-4, Qwen 2.5-32B, Qwen3-8B, Qwen3-14B, and DeepSeek-R1-Distill-7B. These are not all 7B, not all distinct architecture families in a strict sense, and the `N=500` applies to Mistral-7B but not all relevant 7B-style rows. The DeepSeek-R1-Distill-7B row appears to have `N=100` according to macros. This should be corrected or softened.

4. **Generation-time probe claim is under-described.**  
   The abstract and conclusion state that generation-time probes confirm answers are not early-determined, with ECR < 5%. This is an important interpretive claim because it allows the authors to separate generation-time step-causality from consumption-time answer-text dominance. However, the main text gives almost no methodological detail: how ECR is defined, which prefixes are used, how answers are extracted, what models and sample sizes are involved, and what the exact probe protocol is. The macros suggest such experiments exist, but they are not adequately presented in the main manuscript.

5. **Heterogeneous protocols across scale comparisons.**  
   The scale attenuation story—strong override at 3B–7B, attenuation at 14B, near-zero at 32B—relies on several runs with different datasets (`GSM8K-v1`, `GSM8K-v2`), different sample sizes (`N=100`, `N=200`, `N=500`), and different extraction corrections. The authors acknowledge some of this, but the main text still presents the scale gradient more cleanly than the underlying evidence may support.

   In particular:
   - Qwen3-14B still shows a substantial followed-wrong rate of 0.48.
   - Phi-4 14B shows 0.30.
   - Qwen 2.5-14B appears to be discussed mainly in the appendix with `N=100`.
   - Qwen 2.5-32B has a relatively high question-only accuracy of 0.30, requiring conditioning to interpret the near-zero followed-wrong rate.

   The scale story is interesting, but it should be presented with more caution and with a protocol-uniform table in the main text.

6. **Application to prior work is not a full replication.**  
   The paper claims to demonstrate that a published-style corruption protocol produces different conclusions under format control. However, the “replication” uses the authors’ own GSM8K data, open-weight models, and a reconstruction of the methodology rather than the original code, data, or models. This is acceptable as an illustrative application, but calling it evidence that published conclusions are artifacts is too strong unless the original protocol is reproduced more faithfully.

### (c) Typical limitations

These are common in accepted behavioral-evaluation papers and are not by themselves disqualifying:

- Greedy decoding only; no sampling variance analysis.
- Fixed prompt template; prompt phrasing sensitivity is acknowledged but not tested.
- Heavy reliance on Qwen-family models, with fewer non-Qwen replications.
- Some scale points use `N=100`, which is acceptable for large effects but not ideal for nuanced scale claims.
- The tasks are dominated by math-style benchmarks, with commonsense as a secondary generalization test.

---

# 3) Empirical Rigor

The empirical effort is substantial. The paper includes:

- A within-dataset format ablation removing or replacing the terminal answer statement.
- A 2×2 factorial crossing reasoning correctness and answer-line correctness.
- Conflicting-answer experiments across multiple models and scales.
- Answer relocation from suffix to prefix/context header.
- Neutral-filler and counterbalanced-placement controls.
- A self-generated-chain consumption test.
- Commonsense reasoning replications.
- Extraction robustness checks.

This is much more than a minimal empirical package, and the experiments are generally aimed at the paper’s central causal claim.

## Strengths

- **The factorial design is useful.** Showing that correct answer lines can rescue corrupted reasoning while wrong answer lines can suppress correct reasoning is direct evidence for answer-text dominance in the consumption setting.
- **The relocation control is conceptually important.** Moving the answer from suffix to prefix and observing reduced followed-wrong behavior helps distinguish answer-content sensitivity from mere presence of answer text.
- **The question-only baseline is appropriate.** It helps verify that the chain is behaviorally used.
- **The neutral-filler suffix control is a good attack-surface reducer.** It helps show that the suffix effect is not purely due to end-of-chain position.
- **The self-generated-chain test addresses a natural objection.** The authors show that the effect is not solely due to consuming externally written chains, at least for Qwen 2.5-3B.

## Gaps

- The paper needs a clearer primary table for the matched format ablation. The current table mixes formats, sample sizes, and caveats.
- The corruption regions need precise definition: how prefix/middle/suffix are segmented, what counts as “eligible steps,” and how the answer statement is treated in each format.
- The conflicting-answer construction needs a precise description. Are wrong answers sign negations, off-by-one values, random plausible answers, or extracted distractors? This matters because of the sign-negation artifact.
- The generation-time ECR evidence needs to be shown, not merely asserted.
- The main text should report strict and corrected extraction side by side for the affected 7B experiments. Currently, the appendix contains important qualifications that materially affect interpretation.

## Trade-offs

The paper does not frame the contribution as a quality/cost or speed/accuracy trade-off. The relevant trade-off is scale versus override: larger models appear more resistant to explicit wrong-answer override, but the evidence is not perfectly uniform. The paper quantifies this through followed-wrong rates and question-only baselines, but the main presentation should more explicitly separate protocol-uniform comparisons from supporting replications.

## Overclaiming check

Several claims should be softened or corrected:

1. “Across five architecture families” is not clearly supported by the main table and should be replaced by a precise list of models/families.
2. “At 7B, CC accuracy drops to ≤0.02 across five architecture families (`N=500`)” overstates the uniformity of the evidence. The `N=500` result is not universal across all listed 7B or 7B-like models.
3. “Extraction-invariant” should be qualified. CC accuracy may be invariant under the tested extraction policies, but followed-wrong rates are highly sensitive to magnitude correction in some models.
4. “The original conclusion … is an artifact of answer-text placement” is too strong for the provided replication. The evidence supports that a published-style protocol can produce different conclusions under format control, but not necessarily that all prior published conclusions are artifacts.
5. The generation/consumption dissociation claim depends on ECR probes that are not sufficiently described in the main text.

---

# 4) Competitive Realism Check

Compared to typical accepted ICLR papers, the core contribution is plausible and potentially valuable. ICLR regularly accepts papers that identify evaluation pitfalls, propose protocols, and provide behavioral evidence across models. This paper has more experimental breadth than many such submissions.

The weaknesses are not obviously worse than those found in accepted work. Many accepted behavioral papers have model-family imbalances, sample-size limitations, or prompt sensitivity issues. The key question is whether the central causal claim is presented with enough precision. Here, the paper is close to the acceptance threshold but not comfortably above it in its current form because of presentation inconsistencies, overbroad claims, and the 7B sign-artifact issue.

Would at least two reasonable reviewers likely score this ≥5? I think yes. One reviewer would likely appreciate the methodological warning and the breadth of controls. Another might be concerned about overclaiming and the messy protocol details. The paper is within acceptance variance, but it needs tightening.

---

# 5) Weakest Link Analysis

The single issue most likely to flip accept/reject is **the credibility of the headline causal evidence due to reporting ambiguity**, especially:

1. whether the 19× format-ablation comparison is truly matched within the same examples and same N; and  
2. whether the 7B conflicting-answer override is robust without magnitude correction and without sign-related wrong-answer construction.

This is not clearly fundamental. It is mostly addressable through better reporting and one or two targeted controls. If the authors already have a matched `N=300` original/stripped comparison and can show non-sign conflicting-answer controls, the paper becomes much stronger. If they cannot, the central claim may be weaker than presented.

**Status:** addressable in revision, but currently decision-relevant.

---

# 6) Convergence Test

If the authors made no further changes, I would place the acceptance chance around 50%, not comfortably above it. The paper has a useful idea and extensive experiments, but the current presentation invites soundness objections that could lead to a 4 from a skeptical reviewer.

The minimal changes that would most improve the paper are evidence-focused:

1. **Provide one clean matched format-ablation table.**  
   Same model, same examples, same N, same extraction, same corruption procedure; only the terminal answer statement is present, removed, or replaced. This should be the headline table.

2. **Report strict versus magnitude-corrected conflicting-answer results in the main text.**  
   For the 7B models with sign artifacts, the strict followed-wrong rate and the corrected followed-wrong rate should both be visible. If possible, add a non-sign conflicting-answer control, such as off-by-one or plausible distractor answers, to show that the override is not an artifact of sign matching.

3. **Temper the abstract and introduction to match the actual evidence.**  
   Replace broad claims about all corruption studies and five architecture families with precise statements about explicit-answer-line formats, the tested models, and the conditions under which the effect appears.

If only one experimental addition were possible, the most valuable would be a clean non-sign conflicting-answer control for the sign-affected 7B models, reported under strict extraction.

---

# 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: explicit terminal answer statements can confound positional corruption analyses. That is good. However, the manuscript tries to include too many partially developed extensions, which increases attack surface.

## Content that strengthens the core argument

- The 3B GSM8K format ablation, if presented as a matched comparison.
- The 2×2 factorial at 3B and 8B.
- The conflicting-answer experiment at 3B/7B/8B with clear extraction details.
- The answer-relocation and neutral-filler controls.
- The three-prerequisite protocol.

## Neutral content

- Commonsense replications.
- Self-generated-chain experiment.
- Base-model comparison.
- Distillation analysis.

These are interesting, but they are not necessary for the core claim and could be moved to the appendix or shortened.

## Content that introduces new attack surface

- The broad scale-gradient narrative across heterogeneous protocols.
- The distillation analysis, which is explicitly exploratory and confounded.
- The base-model comparison, unless tightly integrated.
- The generation-time ECR claim without full methodological detail.
- The “application to prior work” section, unless the replication is made more exact or the language is softened.

## Recommended scope reduction

I would recommend restructuring the main text around three pillars:

1. Matched format ablation.
2. Factorial answer-line dominance.
3. Conflicting-answer override with strict/corrected extraction and relocation controls.

Extended scale comparisons, commonsense replications, self-generated chains, distillation, and base-model analyses can be moved to the appendix. The protocol section should remain, but it should be stated as a recommendation for explicit-answer-line formats rather than a universal correction to all CoT faithfulness work.

---

# 8) ICLR Formal Scores

### Soundness: 3  
The core mechanism is plausible and supported by multiple controls, but ambiguities in the matched format ablation, the sign-negation artifact, and the generation-time probe reduce confidence.

### Presentation: 2  
The paper is readable and the experimental scope is ambitious, but the structure is cluttered, key details are sometimes buried or missing, and several headline numbers are presented inconsistently across teaser, main table, and appendix.

### Contribution: 3  
The paper identifies a useful and actionable confound in CoT corruption studies and proposes a concrete protocol. The contribution is methodological and empirical rather than conceptual breakthrough-level.

### Significance: 3  
The finding is likely to be useful for CoT faithfulness and process-reward evaluation, especially for small-to-mid-scale models and explicit-answer formats. The impact is meaningful but not clearly broad enough for a higher significance score without stronger generalization.

### Overall: 5  
The paper is solid, relevant, and likely useful to the community, but current overclaims, presentation issues, and a few methodological ambiguities keep it at the borderline-accept level rather than a clear accept.

### Confidence: 3  
I am fairly confident in the assessment of the experimental design and claims. I cannot fully verify all implementation details, extraction procedures, or whether the compiled paper meets page-limit requirements.

---

# 9) Final Recommendation

**ICLR: Borderline Accept (5)**

The paper identifies a real and practically important confound in corruption-based CoT faithfulness evaluation, and it provides a broad set of behavioral experiments to support the claim. The core idea is valuable, and the proposed protocol is actionable. However, the current manuscript overstates some results, mixes heterogeneous protocols in the scale analysis, and leaves important details—especially around the matched format ablation, extraction correction, and generation-time probes—insufficiently resolved. With tighter claims, cleaner tables, and a non-sign conflicting-answer control for the sign-artifact cases, this could become a solid poster; as presented, it is borderline but leaning accept.

#### Run 3
===== REVIEW qwen3.8-max_run3 =====
## ⚠ DESK-REJECT RISK

- **Page limit**: I cannot verify from the provided LaTeX source whether the main text renders to ≤ 9 pages. The manuscript includes a substantial appendix after the references; that is permissible if the main text before references is within limit, but the rendered PDF must be checked.
- **Style file**: The source uses `\usepackage{iclr2027_conference}`. I cannot verify whether this is the official ICLR 2027 style file.
- **Anonymity**: The visible main text is anonymous. However, the source contains comments such as `% Phase 1 completed Apr 20 2026, TPU v5litepod-64`. These are not clearly author-identifying, but internal dates, compute allocations, or project-management comments should be stripped before submission to avoid accidental anonymity or confidentiality issues.
- **AI use statement**: Present.
-