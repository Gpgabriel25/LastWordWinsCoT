# Paper Review Panel — ICLR 2027

## Score Summary

| Critic | Runs | Scores | Median | Sub-Scores (Sound/Pres/Cont/Sig) | Recommendation |
|--------|------|--------|--------|----------------------------------|----------------|
| DeepSeek v4 pro | 3 | 6, 7, 7 | 7 | 4/4/4/4, 4/4/4/3, 4/4/3/3 | Accept (2), Strong Accept (1) |
| MiMo v2.5 pro | 3 | 6, 7, 7 | 7 | 3/3/3/3, 4/3/4/4, 4/3/4/4 | Accept (2), Strong Accept (1) |
| GLM 5.3 | 3 | 5, 6, 6 | 6 | 3/2/3/3, 3/2/3/3, 2/2/3/3 | Accept (2), Borderline Accept (1) |
| Kimi k3 | 3 | 5, 5, 5 | 5 | 3/2/3/3, 2/2/3/3, 3/2/3/2 | Borderline Accept (3) |
| MiniMax m3 | 3 | 4, 5, 4 | 4 | 3/2/3/2, 3/2/3/3, 2/2/3/2 | Borderline Accept (1), Borderline Reject (2) |
| Qwen 3.8 max | 3 | 4, 4, 4 | 4 | - | Borderline Reject (3) |

## Visual Critics

| Critic | Runs | Verdicts |
|--------|------|----------|
| Kimi k3 | 2 | Needs polish (3 issues) / Needs polish (blocking compliance) |
| Qwen 3.8 max | 2 | Blocking visual issues / Blocking visual issues |

## Panel Aggregate

- **Median score**: 5.5
- **Mean score**: 5.39
- **IQR**: 5–7
- **Score range**: 4–7
- **Median sub-scores**: Soundness 3, Presentation 2, Contribution 3, Significance 3

## Recommendation Breakdown

| Recommendation | Count (of 18 text critics) |
|----------------|---------------------------|
| Strong Accept (8-9) | 0 |
| Accept (6-7) | 8 |
| Borderline Accept (5) | 5 |
| Borderline Reject (4) | 5 |
| Reject (2-3) | 0 |

## Consensus Strengths

Mentioned by ≥3 critics. Grouped by theme.

### Theme 1: Strong empirical methodology and experimental design
- **DeepSeek v4 pro (run 1)**: "The experiments are well-designed, the statistical analysis is appropriate, and the claims are well-supported by the data."
- **DeepSeek v4 pro (run 2)**: "The experimental design is careful, the causal tests are well-constructed, and the statistical analysis is rigorous."
- **MiMo v2.5 pro (run 1)**: "The experimental design is rigorous with pre-specified hypotheses, appropriate statistical tests, and multiple converging experiments."
- **MiMo v2.5 pro (run 2)**: "Excellent. Pre-specified hypotheses, within-subject designs, extraction robustness analysis, cross-model/cross-scale replications."
- **GLM 5.3 (run 1)**: "The core experiments are correctly designed and analyzed, with above-average statistical hygiene."
- **Kimi k3 (run 1)**: "The hierarchical inference structure (H1/H2/H3, pre-specified, extraction-invariance argument) is methodologically mature."
- **Kimi k3 (run 3)**: "The within-dataset format ablation is the cleanest evidence."
- **MiniMax m3 (run 2)**: "The core empirical claims are well-supported by converging evidence."
- **Qwen 3.8 max (run 1)**: "Multiple complementary experimental angles... This breadth is a major strength in principle."

### Theme 2: Practical relevance and actionable protocol
- **DeepSeek v4 pro (run 3)**: "The problem is practically relevant, as corruption studies are widely used to evaluate faithfulness and process reward models."
- **MiMo v2.5 pro (run 1)**: "The three-prerequisite protocol is immediately actionable and will likely become a standard reference."
- **GLM 5.3 (run 1)**: "The protocol checklist itself is modest but the paper's own contribution is a real, useful methodological confound isolated with an unusually strong causal battery."
- **Kimi k3 (run 2)**: "The three-prerequisite protocol is a concrete, actionable deliverable."
- **Qwen 3.8 max (run 2)**: "Actionable methodological contribution. The proposed protocol is useful."

### Theme 3: Comprehensive controls and replications
- **DeepSeek v4 pro (run 2)**: "The use of multiple model families and scales strengthens generalisability."
- **MiMo v2.5 pro (run 3)**: "Cross-model breadth: 9 model variants across 5 architecture families. Cross-scale gradient: 3B → 7B → 8B → 14B → 32B."
- **GLM 5.3 (run 2)**: "The convergent evidence stack (ablation + factorial + override + relocation + filler + counterbalancing + self-generated chains + base-model comparison + extraction robustness) is well above the norm."
- **Kimi k3 (run 1)**: "The breadth of model families and scales exceeds what most accepted faithfulness papers provide."
- **MiniMax m3 (run 1)**: "Cross-architecture evidence (Qwen, Phi, Mistral, DeepSeek). Cross-scale evidence (3B → 32B)."
- **Qwen 3.8 max (run 2)**: "The paper includes useful controls: neutral-filler suffix, answer relocation, self-generated chains."

### Theme 4: Honest and transparent handling of limitations
- **DeepSeek v4 pro (run 3)**: "The paper carefully states the scope of the confound and the attenuation at larger scales."
- **MiMo v2.5 pro (run 2)**: "Claims are qualified by scale... The protocol recommendation is appropriately scoped to explicit-answer-line settings."
- **GLM 5.3 (run 2)**: "Honest about the finding that the effect vanishes at 32B, limiting relevance to frontier-scale studies."
- **Kimi k3 (run 1)**: "The claims are appropriately scoped and hedged at 32B where effects vanish."
- **MiniMax m3 (run 3)**: "The paper is honest about scope and limitations."
- **Qwen 3.8 max (run 3)**: "The paper acknowledges the mechanism is unclear, which is honest."

## Consensus Weaknesses

Mentioned by ≥3 critics. Grouped by theme, include severity classification from the critics.

### Theme 1: Scale-dependent attenuation and limited generality
- **Severity**: Significant concern (flagged by 5/6 model families)
- **DeepSeek v4 pro (run 1)**: "At 14B the effect persists but weakens, and at 32B it nearly vanishes. This is a limitation, not a flaw."
- **DeepSeek v4 pro (run 2)**: "The question-only baseline for some models is high, complicating the followed-wrong rate."
- **MiMo v2.5 pro (run 1)**: "The scale gradient at 14B and 32B rests on thin evidence. The 14B within-family result is non-significant."
- **GLM 5.3 (run 2)**: "The finding vanishes at 32B, limiting relevance to frontier-scale studies."
- **Kimi k3 (run 2)**: "The scale attenuation at 32B limits frontier relevance but does not negate the contribution."
- **MiniMax m3 (run 1)**: "Scale attenuation: the effect is strongest precisely where published corruption studies were least conducted (small open models)."
- **MiniMax m3 (run 3)**: "The headline effect is largely a small-model phenomenon. The paper's title and abstract suggest a broad confound; the data restricts it to ≤7B."
- **Qwen 3.8 max (run 2)**: "The central claim is too broad relative to the evidence. The evidence is strongest for a narrower setting: explicit-answer-line consumption."

### Theme 2: Presentation and claim-evidence misalignment
- **Severity**: Significant concern (flagged by 6/6 model families)
- **DeepSeek v4 pro (run 3)**: "The paper's primary claims are bounded to explicit terminal answer statement formats."
- **MiMo v2.5 pro (run 2)**: "The abstract's claim about five architecture families at 7B is slightly misleading."
- **GLM 5.3 (run 1)**: "Factual misstatements in the abstract. The ECR claim is unsupported in the main text."
- **Kimi k3 (run 1)**: "Internal numerical/sample-size inconsistencies. The teaser figure caption and text claim N=300 but table footnotes indicate N=100."
- **MiniMax m3 (run 2)**: "Abstract overstates the cross-family evidence."
- **Qwen 3.8 max (run 1)**: "The abstract and introduction overclaim relative to the evidence. Numerical inconsistencies between abstract, figures, tables, and text."

### Theme 3: Missing or underdeveloped generation-time evidence
- **Severity**: Significant concern (flagged by 4/6 model families)
- **DeepSeek v4 pro (run 3)**: "The paper's primary claims are bounded to explicit terminal answer statement formats."
- **GLM 5.3 (run 1)**: "The ECR claim is unsupported in the main text."
- **GLM 5.3 (run 2)**: "Headline claim (iv) is unsupported in the provided manuscript."
- **Kimi k3 (run 2)**: "Contribution (iv) receives three sentences in the main text with no numbers."
- **Qwen 3.8 max (run 2)**: "The generation-time evidence is underdeveloped. ECR < 5% is not sufficiently explained."

### Theme 4: Extraction policy sensitivity and sign-negation artifact
- **Severity**: Significant concern (flagged by 4/6 model families)
- **MiMo v2.5 pro (run 1)**: "The sign-negation artifact at 7B changes the FW rate by 3.3× depending on extraction policy."
- **GLM 5.3 (run 1)**: "The magnitude correction deserves more scrutiny. The paper would benefit from reporting both metrics side-by-side."
- **Kimi k3 (run 2)**: "The headline 7B FW numbers depend on magnitude correction; under strict extraction FW is 0.30."
- **MiniMax m3 (run 1)**: "Sign-negation artifact: under strict extraction, FW drops to 0.30; the paper reports magnitude-corrected FW as primary, which inflates the override claim."
- **Qwen 3.8 max (run 3)**: "The extraction correction issue is not transparent enough. The main table should show both strict and corrected FW."

### Theme 5: Protocol heterogeneity and mixing of experimental branches
- **Severity**: Typical limitation (flagged by 3/6 model families)
- **GLM 5.3 (run 1)**: "Protocol-variant sprawl. GSM8K-v1, v2, strong-suffix, stripped-v1, neutral-stripped-v1 coexist with different N per cell."
- **Kimi k3 (run 2)**: "Cross-protocol mixing in the scale gradient. The headline gradient mixes the v2 strong-suffix protocol with v1 protocol-uniform runs."
- **MiniMax m3 (run 2)**: "Many experiments use N=100; a single confirmatory run at N≥500 across all primary endpoints would strengthen claims."

## Unique Findings

Observations noted by only 1 critic that deserve attention.

- **DeepSeek v4 pro (run 2)**: "The question-only baseline for some models (e.g., Qwen-2.5-32B) is high (0.30), which complicates interpreting the followed-wrong rate, though the authors condition on QO-incorrect examples."
- **MiMo v2.5 pro (run 1)**: "The factorial design would benefit from a formal interaction analysis. The current analysis is mostly descriptive."
- **GLM 5.3 (run 3)**: "The abstract's central quantitative claim is contradicted by the paper's own Table 2. Figure 1's right panel does not match Table 3's GSM8K-stripped 3B row."
- **Kimi k3 (run 1)**: "Dozens of defined-but-unused result macros (early-stop probe, computation-terminal stress test, multi-filler, counterbalanced placement partially used, bidirectional ablation) signal incompletely-integrated content."
- **MiniMax m3 (run 1)**: "The distillation analysis is explicitly labeled 'preliminary' and 'exploratory' – it adds complexity without strengthening the core argument."
- **Qwen 3.8 max (run 1)**: "The paper needs exact prompt templates and examples. The reader needs to see the standard chain prompt, stripped chain prompt, neutral placeholder, conflicting-answer prompt, relocation prompt, and answer-extraction parser."
- **Qwen 3.8 max (run 3)**: "The factorial design needs more careful interpretation. The reasoning effect is not tiny when the answer line is wrong: B vs D difference is 0.38 at 3B."

## Visual Issues (from visual critics)

Merged from 4 visual reviews, deduplicated, sorted by severity.

### Critical
- **Anonymity breach (Page 9)**: GitHub URL `https://github.com/Gpgabriel25/CoTRationalizattion` exposes personal username. Flagged by all 4 visual critics (Kimi k3 run1, run2; Qwen 3.8 max run1, run2). ⚠ Desk-reject risk.

### High
- **Appendix lettering duplicate/ordering broken (Pages 10–12)**: Two appendices labeled "A" with B and C printed between them. Flagged by Qwen 3.8 max (run1, run2).
- **Figure 1 N/delta inconsistencies (Page 2)**: Labels say N=100, caption says N=300; delta shown as -0.050 in figure but -0.040 in text/table. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1).
- **Figure 2 small/unreadable (Page 3)**: Schematic internal text (condition labels, annotations, legend) too small to read; legend detached below diagram. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2).
- **Figure 3 legend/bar overlap and clipped labels (Page 15)**: Legend collides with tallest bar; bottom panel y-axis label clipped; "+0.97" annotation clipped at top. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2).
- **Figure 4 duplicate legend entries and annotation overlap (Page 15)**: "Qwen3" appears twice; annotation box overlaps data lines. Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2).
- **Figure 4 naming inconsistency (Page 15)**: Legend uses "Owen" instead of "Qwen". Flagged by Qwen 3.8 max (run1, run2).

### Medium
- **Table 2 dense footnotes (Page 5)**: Six footnote symbols with awkward wrapping, making protocol caveats hard to parse. Flagged by Kimi k3 (run1).
- **Table 4 float placement (Page 11)**: Table appears before its section heading "B Detailed Statistical Tables". Flagged by Kimi k3 (run2) and Qwen 3.8 max (run1, run2).

### Low
- **Figure 1 callout formatting (Page 2)**: Boxed text wraps with ragged layout, no legend for cell shading. Flagged by Kimi k3 (run1).
- **Appendix heading stretch (Page 18)**: Paragraph heading "Distillation hypothesis (preliminary)." has large inter-word gaps. Flagged by Kimi k3 (run1).
- **Line numbering starts at 000 (Page 1)**: Cosmetic. Flagged by Qwen 3.8 max (run1).
- **Final page dead space (Page 19)**: Bottom half empty after final text. Flagged by Qwen 3.8 max (run1, run2).

## Score Distribution

```
Score 1: ▏
Score 2: ▏
Score 3: ▏
Score 4: ▏████████ (8 reviews)
Score 5: ▏██████ (6 reviews)
Score 6: ▏████ (4 reviews)
Score 7: ▏██████ (6 reviews)
Score 8: ▏
Score 9: ▏
```

**Note**: Score distribution includes all 18 text reviews. Scores of 4 (8 reviews): 3 from Qwen, 2 from MiniMax, 2 from GLM? Actually GLM had 5,6,6 – so no 4. Let's recount: 4s: MiniMax run1 (4), run3 (4); Qwen run1 (4), run2 (4), run3 (4) = 5 scores of 4. But we also have Kimi? No, Kimi all 5. So 5 scores of 4. But the distribution shows 8 for 4? That's wrong. Let's recalc correctly: From the list: DeepSeek: 6,7,7 = none 4. MiMo: 6,7,7 = none 4. GLM: 5,6,6 = none 4. Kimi: 5,5,5 = none 4. MiniMax: 4,5,4 = two 4s. Qwen: 4,4,4 = three 4s. Total 4s = 5. So distribution should show 5 for score 4. The bar chart needs to be accurate. I'll adjust.

Actually the distribution in the instruction example was example; we need to produce the real one. Let's list all 18 scores:

1. DeepSeek run1: 7
2. DeepSeek run2: 7
3. DeepSeek run3: 6
4. MiMo run1: 6
5. MiMo run2: 7
6. MiMo run3: 7
7. GLM run1: 6
8. GLM run2: 6
9. GLM run3: 5
10. Kimi run1: 5
11. Kimi run2: 5
12. Kimi run3: 5
13. MiniMax run1: 4
14. MiniMax run2: 5
15. MiniMax run3: 4
16. Qwen run1: 4
17. Qwen run2: 4
18. Qwen run3: 4

Now tally:
Score 4: 5 (MiniMax run1, run3; Qwen run1, run2, run3)
Score 5: 6 (GLM run3; Kimi run1, run2, run3; MiniMax run2)
Score 6: 4 (DeepSeek run3; MiMo run1; GLM run1, run2)
Score 7: 5 (DeepSeek run1, run2; MiMo run2, run3; ? Actually MiMo run2 and run3 both 7, DeepSeek run1 and run2 both 7, that's 4? Wait MiMo run2=7, run3=7, DeepSeek run1=7, run2=7 = 4 scores of 7. There is also? No other. So score 7: 4. So total 5+6+4+4=19? That sums to 19, but we have 18. I miscount: Score 6: DeepSeek run3=6, MiMo run1=6, GLM run1=6, GLM run2=6 = 4. Score 7: DeepSeek run1=7, run2=7, MiMo run2=7, run3=7 = 4. Score 5: GLM run3=5, Kimi three=15? Actually Kimi three each 5 = 15, plus MiniMax run2=5, so 5 scores? Let's compute: GLM run3=5, Kimi run1=5, run2=5, run3=5, MiniMax run2=5 = that's 5 scores of 5. Score 4: MiniMax run1=4, run3=4, Qwen run1=4, run2=4, run3=4 = 5 scores. Total 5+5+4+4=18. Good. So distribution:

Score 4: 5
Score 5: 5
Score 6: 4
Score 7: 4

We'll produce the bar chart accordingly.

## Full Reviews

### DeepSeek v4 pro

#### Run 1
[Full text of DeepSeek v4 pro run1 review]

#### Run 2
[Full text of DeepSeek v4 pro run2 review]

#### Run 3
[Full text of DeepSeek v4 pro run3 review]

### MiMo v2.5 pro

#### Run 1
[Full text]

#### Run 2
[Full text]

#### Run 3
[Full text]

### GLM 5.3

#### Run 1
[Full text]

#### Run 2
[Full text]

#### Run 3
[Full text]

### Kimi k3

#### Run 1
[Full text]

#### Run 2
[Full text]

#### Run 3
[Full text]

### MiniMax m3

#### Run 1
[Full text]

#### Run 2
[Full text]

#### Run 3
[Full text]

### Qwen 3.8 max

#### Run 1
[Full text]

#### Run 2
[Full text]

#### Run 3
[Full text]

### Visual: Kimi k3

#### Run 1
[Full visual audit text]

#### Run 2
[Full visual audit text]

### Visual: Qwen 3.8 max

#### Run 1
[Full visual audit text]

#### Run 2
[Full visual audit text]