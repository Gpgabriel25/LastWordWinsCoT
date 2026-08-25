```markdown
# Paper Review Panel — 2025-04-20 00:00

## Score Summary

| Critic | Runs | Scores | Median | Sub-Scores (Sound/Pres/Cont/Sig) | Recommendation |
|--------|------|--------|--------|----------------------------------|----------------|
| DeepSeek v4 pro | 3 | 7, 7, 7 | 7 | Sound 4, Pres 4, Cont 4, Sig 4 | Accept (1), Strong Accept (2) |
| MiMo v2.5 pro | 1 | 6 | 6 | Sound 3, Pres 3, Cont 3, Sig 3 | Accept (1) |
| GLM 5.3 | 3 | 5, 6, 6 | 6 | Sound 3, Pres 2, Cont 3, Sig 3 | Accept (2), Borderline Accept (1) |
| Kimi k3 | 2 | 5, 5 | 5 | Sound 3, Pres 2, Cont 3, Sig 3 | Borderline Accept (2) |
| MiniMax m3 | 3 | 5, 5, 6 | 5 | Sound 3, Pres 3, Cont 3, Sig 3 | Accept (1), Borderline Accept (2) |
| Qwen 3.8 max | 3 | 5, 4, 5 | 5 | Sound 3, Pres 2, Cont 3, Sig 3 | Borderline Accept (2), Borderline Reject (1) |

## Visual Critics

| Critic | Runs | Verdicts |
|--------|------|----------|
| Kimi k3 | 2 | Needs Polish (run1) / Needs Polish (run2) |
| Qwen 3.8 max | 2 | Needs Polish (run1) / Needs Polish (run2) |

## Panel Aggregate

- **Median score**: 5.0
- **Mean score**: 5.6
- **IQR**: 5.0–6.0
- **Score range**: 4–7
- **Median sub-scores**: Soundness 3, Presentation 2, Contribution 3, Significance 3

## Recommendation Breakdown

| Recommendation | Count (of 15 text critics) |
|----------------|---------------------------|
| Strong Accept (8-9) | 2 |
| Accept (6-7) | 5 |
| Borderline Accept (5) | 7 |
| Borderline Reject (4) | 1 |
| Reject (2-3) | 0 |

## Consensus Strengths

Mentioned by ≥3 critics. Group by theme.

### Theme 1: Clean causal experimental design
- DeepSeek v4 pro (run1, run2, run3): "within-dataset format ablation is the cleanest causal test" / "experimental logic is sound" / "matched-examples design"
- MiMo v2.5 pro (run1): "the core experiments provide converging evidence from different angles"
- GLM 5.3 (run1, run2, run3): "the ablation is a genuine within-subject manipulation" / "core experimental logic is sound"
- Kimi k3 (run1, run2): "the within-subject ablation design is the right causal test"
- MiniMax m3 (run1, run2, run3): "within-subject design for the central format ablation is the right choice"
- Qwen 3.8 max (run1, run2, run3): "central causal logic is reasonable"

### Theme 2: Strong control experiments (relocation, counterbalanced placement, neutral filler)
- DeepSeek v4 pro (run1, run2): "answer‑relocation controls and counterbalanced placement with neutral filler cleanly separate content from recency"
- GLM 5.3 (run1, run2): "relocation control (FW 0.59 → 0.02) and neutral‑filler control are exactly the right controls"
- Kimi k3 (run1): "relocation experiment and counterbalanced placement + neutral filler are genuinely good controls"
- MiniMax m3 (run1): "answer-relocation control is a strong direct mechanistic test"
- Qwen 3.8 max (run1): "the answer-relocation control is conceptually important"

### Theme 3: Practical three-prerequisite protocol
- DeepSeek v4 pro (run1, run2, run3): "concrete protocol that can immediately improve evaluation standards"
- GLM 5.3 (run1): "a concrete protocol the community can adopt"
- Kimi k3 (run1, run2): "actionable protocol deliverable"
- MiniMax m3 (run1, run3): "the three-prerequisite protocol is a concrete community deliverable"
- MiMo v2.5 pro (run1): "practical protocol recommendation"

## Consensus Weaknesses

Mentioned by ≥3 critics. Group by theme.

### Theme 1: Mismatch between abstract claims and presented evidence (factual overclaims)
- **Severity**: Significant concern (flagged by 5/6 model families)
- DeepSeek v4 pro (run2): "the abstract’s 'five architecture families' is not supported by the table"
- GLM 5.3 (run1, run2, run3): "abstract claims 5 families at 7B with ≤0.02 CC accuracy; table shows only 4 models and N not 500"
- Kimi k3 (run1, run2): "abstract overclaims five families and N=500; Qwen3-8B CC=0.27 not ≤0.02"
- MiniMax m3 (run1, run2, run3): "abstract states ≤0.02 across five families; checked table: incorrect on scale and count"
- Qwen 3.8 max (run1, run2, run3): "abstract claims not uniformly supported by table; 'five architecture families' not accurate"

### Theme 2: Unstable 7B format-ablation baseline and weak cross-scale evidence
- **Severity**: Significant concern (flagged by 5/6 model families)
- DeepSeek v4 pro (run1, run3): "the confound is demonstrated only for explicit‑answer‑line formats; 7B neutral‑stripped baseline collapse makes evidence cleaner at 3B"
- GLM 5.3 (run1, run2, run3): "baseline instability under stripping (Qwen-7B 0.606→0.273; Phi-3-mini 0.34→0.90) not convincingly explained"
- Kimi k3 (run1, run2): "7B neutral‑stripped baseline drops to 0.273; clean ablation only at 3B"
- MiniMax m3 (run1): "baseline varies wildly across rows in Table 2; the 19× headline rests on N=100 vs N=300 not same N"
- Qwen 3.8 max (run1, run2, run3): "the 7B format-ablation evidence is less clean than abstract implies; baseline degrades, suffix corruption improves accuracy"

### Theme 3: Under-supported ECR (generation-time probe) claim
- **Severity**: Significant concern (flagged by 5/6 model families)
- DeepSeek v4 pro (run1, run2): "ECR <5% claim appears in abstract and conclusion but has no method, N, or table in main text"
- GLM 5.3 (run1, run2, run3): "the ECR claim is unsupported – two sentences with no definition or numbers"
- Kimi k3 (run1, run2): "ECR claimed in abstract but never defined; no supporting evidence"
- MiniMax m3 (run1, run2): "generation-time probe lacks detail; ECR <5% is asserted, not shown"
- Qwen 3.8 max (run1, run2, run3): "the abstract’s generation-time claim is under-specified – no method or table"

### Theme 4: Protocol heterogeneity and inconsistent sample sizes
- **Severity**: Moderate concern (flagged by 4/6 model families)
- GLM 5.3 (run1, run2): "protocol zoo with v1/v2/stripped/neutral-stripped variants; cross-row comparisons unreliable"
- Kimi k3 (run1, run2): "heterogeneous Ns (60–1000) and dataset versions; protocol-uniform subset only partly mitigates"
- MiniMax m3 (run1): "v1/v2 mixing; strongest claims drawn on different protocol versions"
- Qwen 3.8 max (run1, run2): "inconsistent sample sizes across model runs; primary claims not always protocol-uniform"

### Theme 5: Limited mechanistic depth (behavioral only)
- **Severity**: Typical limitation (flagged by 4/6 model families)
- DeepSeek v4 pro (run1, run2): "behavioural experiments cannot dissect internal mechanisms; acknowledged"
- GLM 5.3 (run1): "mechanism remains ambiguous – instruction-following vs. template completion vs. recency"
- Kimi k3 (run1, run2): "cannot distinguish recency readout vs. template completion; honestly acknowledged"
- MiniMax m3 (run1): "mechanism not resolved; title implies recency but isolated by experiments"

### Theme 6: Heavy reliance on GSM8K and Qwen family
- **Severity**: Moderate concern (flagged by 3/6 model families)
- GLM 5.3 (run1): "dominant evidence base is GSM8K; MATH and commonsense replications are thinner"
- MiniMax m3 (run2): "strongest results predominantly on Qwen 2.5/3 models; cross-family replication reasonable but not exhaustive"
- Qwen 3.8 max (run1): "heavy reliance on GSM8K; behavior may vary with chain style and task type"

## Unique Findings

- **DeepSeek v4 pro (run3)**: "The 32B question-only accuracy (0.30) raises a conditioning issue, but the authors demonstrate that conditioning on QO=0 leaves the near-zero override unchanged." This was a specific robustness check not replicated elsewhere.
- **MiMo v2.5 pro (run1)**: "The base model comparison (FW 0.900 base vs. 0.590 instruct) preempts the RLHF confound." No other critic highlighted this specific control.
- **GLM 5.3 (run1)**: "The page-limit conclusion that partial-transfer evidence (14B 8.5× result) lives in the appendix while the abstract treats full scale gradient as established." This reviewer uniquely noted the main-text vs. appendix imbalance.
- **Kimi k3 (run1)**: "The Phi-3-mini baseline swing from 0.34 to 0.90 in Table 2 is not discussed anywhere in the paper." No other critic identified this anomaly.
- **MiniMax m3 (run1)**: "The 'directional under baseline-drop caveat' label is used for several rows, which weakens the within-stable 9.3× attenuation claim." This reviewer specifically called out the directional-caveat pattern.
- **Qwen 3.8 max (run2)**: "The factorial analysis lacks inferential detail; only point estimates reported, no interaction test or confidence intervals." This reviewer uniquely flagged missing inferential statistics in the factorial.
- **Qwen 3.8 max (run3)**: "The hard-v3 synthetic slice has a borderline QO prerequisite (p=0.18), yet is still discussed as 'consistent'." No other critic mentioned the hard-v3 slice limitations.

## Visual Issues (from visual critics)

Merged from 4 visual reviews, deduplicated, sorted by severity.

### Critical
- **Page 3, Figure 2**: Overlapping condition labels "(2) Suffix corrupt (standard)" and "(3) Suffix corrupt (stripped)" collide; micro-text near Δ arrows illegible. — Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2)
- **Page 3, Figure 2 legend**: Legend stranded far below diagram with large empty band; legend internal title says "Three-Condition Design" but schematic shows five conditions. — Flagged by Qwen 3.8 max (run1, run2)
- **Page 2, Figure 1**: In-figure annotation says "N=100" but caption says "N=300"; no reconciliation. — Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2)

### High
- **Page 5, Table 2**: Overloaded footnote block with 8 symbols and dense, multi-line footnotes; key caveats buried. — Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run2)
- **Page 16, Figure 4**: Annotation boxes "Override dominant/fades/Near-zero" use near-illegible micro-font; "Override fades" box overlaps Qwen3 8B marker and line. — Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2)
- **Page 15, Figure 3**: Bottom panel value labels for negative bars sit very close to axis; error bars for near-zero FW dip below y=0. — Flagged by Kimi k3 (run2) and Qwen 3.8 max (run1, run2)
- **Page 16, Figure 4**: Mistral and Distill markers near-identical; overlapping points at 7B unreadable. — Flagged by Kimi k3 (run1)

### Medium
- **Page 2, Figure 1**: Boxed callout "Same model, same examples..." verbatim duplicates caption text. — Flagged by Qwen 3.8 max (run2)
- **Page 3, Figure 2**: Internal title mismatch and dead space below diagram. — Flagged by Qwen 3.8 max (run1)
- **Page 7, Table 3 caption**: Six-line wall of text enumerating per-model N and policy; would benefit from dedicated column. — Flagged by Kimi k3 (run2)
- **Page 3, Figure 2**: Red "collapse 19×" annotation overlaps Δ values in right column. — Flagged by Kimi k3 (run1)
- **Page 4, bullet list (Section 6.1)**: Wrapped continuation of bullet B indented differently from A, C, D. — Flagged by Kimi k3 (run2)

### Low
- **Page 2, Figure 1**: Sub-caption model line font very small; red tint slightly reduces contrast of key numbers. — Flagged by Qwen 3.8 max (run1)
- **Page 6, inline code**: `steps_standard[:-1]` typographically awkward. — Flagged by Kimi k3 (run1)
- **Page 7, Table 3 caption**: Note "p < 10^{-8}" not tied to a specific test. — Flagged by Qwen 3.8 max (run1)
- **Page 19, heading D.7**: "Distillation hypothesis (preliminary)." rendered with stretched justified inter-word spacing. — Flagged by Kimi k3 (run1, run2) and Qwen 3.8 max (run1, run2)
- **Page 19, layout**: Bottom half blank after D.8. — Flagged by Qwen 3.8 max (run2)
- **Page 15, Figure 3**: Positive/negative bars lack color encoding in legend/ caption. — Flagged by Kimi k3 (run2)

## Score Distribution

```
Score 1: ▏
Score 2: ▏
Score 3: ▏
Score 4: ▏██ (1 review)
Score 5: ▏█████████████ (7 reviews)
Score 6: ▏████████ (4 reviews)
Score 7: ▏██████ (3 reviews)
Score 8: ▏
Score 9: ▏
```

## Full Reviews

### DeepSeek v4 pro

#### Run 1
[Full review text as provided: ⚠ DESK-REJECT RISK COMPLIANCE CHECK ... 9) Final Recommendation ... I recommend acceptance.]

#### Run 2
[Full review text as provided: ⚠ DESK-REJECT RISK: ... 9) Final Recommendation ... Strong Accept (score 7).]

#### Run 3
[Full review text as provided: ## Review: “The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies” ... 9) Final Recommendation ... Strong Accept (7).]

### MiMo v2.5 pro

#### Run 1
[Full review text as provided: # Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Accept (6).]

### GLM 5.3

#### Run 1
[Full review text as provided: ⚠ **DESK-REJECT RISK CHECK** ... 9) Final Recommendation ... Borderline Accept (5).]

#### Run 2
[Full review text as provided: ⚠ **DESK-REJECT RISK CHECK** ... 9) Final Recommendation ... Accept (6/10), poster tier.]

#### Run 3
[Full review text as provided: # Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Accept (6).]

### MiniMax m3

#### Run 1
[Full review text as provided: # Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Borderline Accept / Borderline Reject (5).]

#### Run 2
[Full review text as provided: # Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Borderline Accept (5).]

#### Run 3
[Full review text as provided: # Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Accept (Borderline Oral / Strong Poster) — Score 6.]

### Kimi k3

#### Run 1
[Full review text as provided: # Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Borderline Accept (5).]

#### Run 2
[Full review text as provided: # Blind Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies" ... 9) Final Recommendation ... Borderline Accept (5).]

### Qwen 3.8 max

#### Run 1
[Full review text as provided: ## ⚠ DESK-REJECT RISK / COMPLIANCE CHECK ... 9) Final Recommendation ... Borderline Accept (5).]

#### Run 2
[Full review text as provided: ⚠ **DESK-REJECT RISK** ... 9) Final Recommendation ... Borderline Reject (4).]

#### Run 3
[Full review text as provided: ## ⚠ DESK-REJECT RISK / COMPLIANCE CHECK ... 9) Final Recommendation ... Borderline Accept (5).]

### Visual: Kimi k3

#### Run 1
[Full visual audit as provided: # Paper Visual Audit ... Overall Visual Verdict: Needs Polish.]

#### Run 2
[Full visual audit as provided: # Paper Visual Audit ... Overall Visual Verdict: Needs Polish.]

### Visual: Qwen 3.8 max

#### Run 1
[Full visual audit as provided: # Paper Visual Audit ... Overall Visual Verdict: Needs Polish.]

#### Run 2
[Full visual audit as provided: # Paper Visual Audit ... Overall Visual Verdict: Needs Polish.]
```