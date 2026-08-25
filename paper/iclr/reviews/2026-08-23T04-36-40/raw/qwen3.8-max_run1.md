# Review: *The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies*

## 1) Summary

This manuscript argues that a common class of chain-of-thought (CoT) faithfulness evaluations—corruption studies, where intermediate steps are replaced with errors and accuracy drops are measured—can be systematically confounded by the presence and placement of an explicit terminal answer statement. The paper’s central claim is that, in datasets/formats where chains end with a final answer line such as “The answer is X,” suffix-corruption effects may primarily measure sensitivity to the answer text rather than to the underlying computation. The authors support this claim with several experimental families: (i) a within-dataset format ablation removing or neutralizing the final answer statement; (ii) a \(2 \times 2\) factorial design crossing reasoning correctness and answer-line correctness; (iii) conflicting-answer experiments where the reasoning is correct but the terminal answer is wrong; and (iv) answer-placement/relocation controls. Based on these results, the paper proposes a three-prerequisite protocol for corruption-based CoT evaluation: question-only control, format characterization, and all-position corruption sweeps.

The topic is important. Corruption-based probes are widely used in CoT faithfulness and process-supervision work, and a format confound of this kind could materially affect interpretation of prior results. The paper is ambitious, with many models, scales, datasets, and ablations. However, in its current form the manuscript suffers from inconsistent reporting, overbroad claims, under-specified methodology, organizational issues, and several presentation/anonymity problems. The core idea is promising, but the paper needs substantial tightening before it is publication-ready.

---

## 2) Overall Assessment

**Recommendation:** Reject in current form / major revision.  
The central research question is valuable and the empirical direction is interesting. With a cleaner writeup, reconciled numbers, more cautious claims, and fuller methodological detail, this could become a strong analysis paper for a venue like ICLR. However, the current manuscript contains too many inconsistencies, under-specified analyses, and overgeneralized conclusions to accept as is.

The most important issue is not the core idea—rather, it is that the evidence is presented in a way that is difficult to verify and sometimes overclaims relative to what the experiments support. The paper would benefit from narrowing its claims to the settings where the evidence is strongest, clearly separating exploratory results from primary evidence, and providing enough methodological detail for readers to evaluate the causal claims.

---

## 3) Strengths

### S1. Important and timely problem

Corruption studies are a central tool for evaluating whether CoT reasoning is “used” by the model. If positional sensitivity is driven largely by the location of an explicit answer statement, then many prior interpretations about which reasoning steps are causally important may need to be revisited. This is a useful and potentially high-impact observation.

### S2. Strong motivating intuition

The paper’s core intuition is clear and compelling: if a chain ends with “The answer is 42,” then corrupting that final line may not reveal where computation happened; it may simply reveal that the model copies or relies on the final answer statement. This is a simple but important distinction.

### S3. Multiple complementary experimental angles

The paper does not rely on a single probe. It includes:

- format ablation removing the final answer statement;
- a factorial design separating reasoning quality from answer-line content;
- conflicting-answer override tests;
- answer-relocation controls;
- neutral-filler controls;
- question-only baselines;
- several model families and scales;
- arithmetic and commonsense tasks;
- self-generated chain tests;
- extraction robustness checks.

This breadth is a major strength in principle.

### S4. Actionable methodological contribution

The proposed three-prerequisite protocol is useful. Even if one disagrees with some of the paper’s stronger mechanistic claims, the recommendation to include question-only controls, characterize answer placement, and sweep over all positions is sensible and easy to adopt.

### S5. Some results are striking

Several findings are potentially compelling if properly supported:

- The 3B GSM8K format ablation, where suffix sensitivity sharply attenuates after removing the final answer statement.
- The factorial result showing that a correct final answer line can rescue accuracy even when intermediate reasoning is corrupted.
- The conflicting-answer result showing that small/mid-size models may follow a wrong explicit answer despite correct preceding reasoning.
- The relocation result showing that a wrong answer in a prefix header is much less influential than a wrong answer in the suffix.

---

## 4) Major Concerns

## M1. Numerical inconsistencies between abstract, figures, tables, and text

This is the most serious presentation/soundness issue. The manuscript repeatedly reports slightly different values for what appear to be the same experiments.

### Example 1: The “19× collapse” result

The abstract states:

> A within-dataset format ablation removes only the answer statement from GSM8K chains, collapsing suffix sensitivity \(\approx 19\times\) at 3B \((N=300)\).

The teaser figure/table says:

- GSM8K-v1: Qwen 2.5-3B, \(N=100\), baseline `.970`, suffix `.210`, delta `- .760`.
- GSM8K-stripped: Qwen 2.5-3B, \(N=100\), baseline `1.000`, suffix `.950`, delta `- .050`.

But Table 2 reports for Qwen 2.5-3B stripped:

- baseline `0.960`
- suffix `0.920`
- delta `-0.040`

These are not the same values. The caption of the teaser figure says \(N=300\), while the panels say \(N=100\). The abstract says \(N=300\). The table footnote also says \(N=300\) for the 3B stripped condition. This must be reconciled.

The claimed 19× collapse depends on comparing \(-0.760\) with \(-0.040\). If the stripped suffix delta is instead \(-0.050\) or \(-0.070\), the ratio changes. More importantly, the reader cannot currently verify which numbers are canonical.

### Example 2: Figure/table mismatch for stripped GSM8K

The teaser figure shows stripped suffix accuracy `.950`; Table 2 shows `.920`. The teaser figure shows stripped middle `.930`; Table 2 shows `.897`. The teaser figure shows baseline `1.000`; Table 2 shows `0.960`. These discrepancies are too large to be rounding.

### Example 3: Abstract claim about “five architecture families”

The abstract says:

> at 7B, CC accuracy drops to \(\leq 0.02\) across five architecture families

Table 3 does not clearly support this. The 7B-ish conflicting-chain results include:

- Qwen 2.5-7B: CC = 0.00
- Mistral-7B: CC = 0.02
- DeepSeek-R1-Distill-7B: CC = 0.02

But Phi-3-mini is not 7B; Qwen3-8B is not 7B; Phi-4 is 14B; Qwen3-14B is 14B. Moreover, Qwen 2.5 and Qwen3 may be considered related families depending on definition. The “five architecture families” claim needs to be either precisely defined and supported, or removed.

### Example 4: 14B attenuation claim

The abstract says there is “attenuation at 14B.” Some 14B results support this, e.g. Qwen 2.5-14B FW = 0.060. But other 14B results do not:

- Phi-4 14B: CC accuracy = 0.390, FW = 0.300.
- Qwen3-14B: CC accuracy = 0.520, FW = 0.480.

Thus, the paper should not state a general 14B attenuation without qualifying it by model family and protocol. The evidence is heterogeneous.

### Example 5: 7B neutral-stripped baseline collapse

Table 2 shows Qwen 2.5-7B original GSM8K baseline = 0.606, but neutral-stripped baseline = 0.273. That is a large baseline drop. The paper mentions a “baseline-drop caveat,” but this is not a minor issue: if the stripped format dramatically lowers baseline accuracy, then positional sensitivity under the stripped format is not directly comparable to the original format.

The paper needs to be much clearer about which comparisons are clean within-subject comparisons and which are confounded by baseline shifts.

### Recommended fix

The authors should produce a single canonical table for each primary experiment, including:

- model;
- dataset/version;
- exact \(N\);
- baseline accuracy;
- condition accuracy;
- accuracy delta;
- confidence interval;
- test used;
- whether the comparison is within-subject;
- extraction policy;
- any baseline caveats.

All abstract/figure/table/text numbers must be generated from that table.

---

## M2. The paper sometimes overclaims relative to the evidence

The central claim is plausible in explicit-answer-line formats, but the manuscript often states the conclusion too broadly.

### Overclaim 1: “detect where the answer text appears rather than where computation occurs”

This is too strong as a universal statement. Corrupting the final answer line can legitimately detect that the final answer line is causally important for producing the final answer. The issue is not that the corruption study “detects nothing real”; rather, it may detect reliance on the explicit answer statement rather than reliance on intermediate computation.

A more precise claim would be:

> In explicit-answer-line formats, corruption sensitivity can conflate reliance on intermediate computation with reliance on the terminal answer statement. Without format controls, suffix effects may primarily measure answer-statement dependence rather than computational locality.

This is a more defensible and still impactful claim.

### Overclaim 2: “generation is step-causal”

The paper says generation-time probes show “generation is step-causal.” Low early commitment (ECR < 5%) does not by itself establish full step-causality. It only suggests that the final answer is not usually determined extremely early under the tested probing procedure. The paper should soften this claim and describe exactly what ECR measures.

### Overclaim 3: “the protocol remains advisable at every scale”

The paper finds near-zero override for Qwen 2.5-32B in one protocol. It then says the protocol remains advisable at every scale where explicit-answer-line formats are used. This may be true as a methodological precaution, but the evidence for strong format confounding at 32B is weaker. The paper should distinguish between:

- evidence of a large behavioral effect;
- evidence of a small residual effect;
- precautionary protocol recommendations.

### Overclaim 4: Replicating a “published-style” protocol

The section titled “Application to Prior Work: Protocol Re-Analysis” says the authors replicate the GSM8K corruption protocol of Lanham et al. However, the footnote says they use their own GSM8K dataset and open-weight models and do not have access to the original code or data. This is not a direct replication of prior work; it is an illustrative corruption protocol motivated by prior work. The wording should be changed to avoid implying that the original paper’s conclusions have been directly invalidated.

A better phrasing:

> We apply a corruption protocol similar in spirit to prior work to our own dataset and models, and show that format controls can change the resulting positional conclusions.

---

## M3. Construct validity: what exactly is being measured?

The paper discusses “faithfulness,” but the experiments primarily measure behavioral reliance or sensitivity. These are related but not identical.

There are at least three different questions:

1. **Chain reliance:** Does the model use the provided chain at all?  
   Measured by chain-enabled accuracy vs. question-only accuracy.

2. **Positional sensitivity:** Which parts of the chain most affect the final answer when corrupted?  
   Measured by prefix/middle/suffix corruption.

3. **Computational faithfulness:** Does the model’s final answer reflect the intermediate computations rather than superficial cues?  
   This is harder and requires carefully separating answer text, reasoning content, format, and position.

The paper sometimes collapses these three. For example, if a model copies the correct final answer line, that may be “faithful” to the provided chain but not informative about whether the intermediate steps were used. Conversely, if a model follows a wrong final answer line, that shows answer-line dependence but does not necessarily prove the intermediate steps were ignored.

The paper would be stronger if it explicitly defined the estimand for each experiment. For example:

- Format ablation estimates the effect of removing the explicit answer statement.
- Conflicting-answer tests estimate the tendency to follow terminal answer text over preceding reasoning.
- Factorial tests estimate the relative main effects of reasoning correctness and answer-line correctness.
- Relocation tests estimate position sensitivity of explicit answer text.

This would make the claims much clearer.

---

## M4. Statistical analysis needs more rigor and transparency

The paper uses paired sign tests, bootstrap CIs, binomial tests, and Fisher exact tests. The general approach is reasonable, but the analysis is currently too scattered.

### Issue 1: Multiple comparisons

The paper reports many models, datasets, positions, scales, and ablations. It mentions a pre-specified inferential hierarchy, but many results are still presented as confirmatory. The authors should clearly separate:

- primary pre-specified tests;
- secondary confirmatory tests;
- exploratory analyses.

For exploratory analyses, nominal p-values should be interpreted cautiously.

### Issue 2: Effect sizes and uncertainty

The paper often emphasizes p-values, but effect sizes with confidence intervals are more important. For example, the 32B conflicting-chain result FW = 0.010 with \(N=100\) may be small, but the uncertainty around that estimate matters. The paper should report Wilson or bootstrap intervals for all primary rates.

### Issue 3: Factorial analysis lacks formal interaction tests

The \(2 \times 2\) factorial design is one of the paper’s strongest experiments, but the current analysis is mostly descriptive. The paper should report:

- main effect of reasoning correctness;
- main effect of answer-line correctness;
- interaction effect;
- odds ratios or logistic regression coefficients;
- confidence intervals;
- ideally, mixed-effects logistic regression with item-level random effects.

Simply comparing accuracies across cells is not enough.

### Issue 4: Question-only conditioning

For some models, especially larger ones, question-only accuracy is nontrivial. For Qwen 2.5-32B, QO = 0.300. The paper does include a QO-conditioning check in the appendix, which is good, but this should be part of the main analysis whenever QO is high.

### Issue 5: Followed-wrong denominator

The definition of followed-wrong rate should be explicit. Is FW computed over:

- all conflicting-chain examples?
- only examples where the model produced a parseable answer?
- only examples where QO was incorrect?
- only examples where the standard chain was correct?
- only examples where the reasoning body was otherwise stable?

The paper should define this precisely and report any exclusions.

---

## M5. Missing methodological detail

Several crucial details are missing or under-specified.

### 1. Prompt templates

The paper’s claims are highly format-sensitive, but the exact prompts are not shown. The authors should provide templates for:

- standard chain;
- suffix-corrupted chain;
- stripped chain;
- neutral-stripped chain;
- conflicting-answer chain;
- question-only prompt;
- relocated prefix-context prompt;
- commonsense prompts;
- MATH prompts.

Without templates, it is difficult to assess whether the observed effects are driven by answer placement, instruction format, or template artifacts.

### 2. Definition of prefix/middle/suffix

How are prefix, middle, and suffix defined? Are they based on:

- number of reasoning steps?
- token counts?
- sentence boundaries?
- fixed regions?
- relative position in the chain?

This should be specified precisely.

### 3. Corruption details

The paper says semantic corruption swaps operators, increments numbers, and changes phrases. But more detail is needed:

- Are all eligible steps corrupted?
- How are eligible steps identified?
- Does corruption always change the implied final answer?
- Are corrupted chains manually verified?
- Are corrupted steps syntactically and semantically plausible?
- Could some corruptions be ignored because they do not affect the final answer?

Examples would help greatly.

### 4. Wrong-answer construction

In conflicting-chain experiments, how is the wrong answer chosen? Is it:

- a random number?
- an off-by-one value?
- a sign-flipped value?
- a plausible but incorrect answer?
- generated by corrupting the reasoning?

The plausibility of the wrong answer may strongly affect the follow-wrong rate.

### 5. Neutral placeholder

What is the neutral placeholder used in “neutral-stripped” chains? Does it say something like “The answer is:” with no number? Does it include a generic sentence? The placeholder could itself influence behavior.

### 6. Answer extraction

The paper mentions a structured extraction step that prefers clean leading integer lines and evaluates simple arithmetic expressions. This should be described in detail. For commonsense text answers, extraction may be much harder; the paper should explain how synonyms, casing, and partial matches are handled.

### 7. Early-commitment/ECR probe

The ECR probe is mentioned in the abstract and conclusion, but the method is not sufficiently explained in the main text. The paper should define:

- what is truncated;
- what is prompted after truncation;
- how early commitment is scored;
- why ECR < 5% supports the claimed interpretation.

---

## M6. The paper is too broad and should narrow its core claims

The manuscript tries to do too much: format ablation, factorial design, conflicting-answer override, relocation controls, scale gradients, model-family comparisons, commonsense generalization, MATH generalization, self-generated chains, base-model comparisons, distillation analysis, extraction artifacts, and early-stop probes.

This breadth makes the paper harder to evaluate. Many of these analyses are interesting, but they dilute the central contribution.

A stronger version would focus on three core claims:

1. **Format ablation claim:** Removing the explicit terminal answer statement sharply reduces suffix sensitivity in explicit-answer-line GSM8K chains, especially at 3B.

2. **Answer-text dominance claim:** In a factorial conflicting-answer design, the content of the final answer line can dominate intermediate reasoning quality at small/mid scales.

3. **Protocol claim:** Corruption studies should include question-only controls, format characterization, and all-position sweeps, and ideally answer-line ablation/relocation controls.

Other results—scale gradients, commonsense, base models, distillation, self-generated chains—can be moved to the appendix or presented as exploratory.

---

## M7. Organization and readability

The paper’s structure is currently confusing.

### Problem 1: Core experiments are not cleanly organized

Section 5 is “Core Experiment 1: Format Ablation.” Section 6 is “Core Experiment 2: Reasoning × Answer-Line Factorial.” But then a subsection “Format Ablation: Results and Mechanism” appears inside/near the factorial section. Core Experiment 3 and Core Experiment 4 appear as subsections under the “Three-Prerequisite Protocol” section. This is hard to follow.

A better structure would be:

1. Introduction  
2. Related Work  
3. Problem Setup and Estimands  
4. Experimental Protocol  
5. Experiment 1: Format Ablation  
6. Experiment 2: Factorial Design  
7. Experiment 3: Conflicting-Answer Override  
8. Experiment 4: Placement/Relocation Controls  
9. Proposed Protocol for Corruption Studies  
10. Limitations  
11. Conclusion  

Appendix can contain extended scale/family results.

### Problem 2: Too many macros and numeric clutter

The source uses many macros for numbers. This is not inherently bad, but the current manuscript is dense with p-values and numeric snippets. The main text should summarize the most important effects in tables and figures, not scatter numbers throughout the prose.

### Problem 3: Terminology is inconsistent

The paper uses several related terms without always distinguishing them:

- stripped;
- neutral-stripped;
- strong-suffix;
- standard-chain;
- conflicting-chain;
- computation-terminal;
- FW;
- QO;
- CT;
- CC;
- SC;
- answer-line content;
- answer placement;
- suffix sensitivity;
- format determination.

A glossary or notation table would help.

---

## M8. Anonymity and reproducibility issue

The reproducibility section contains:

```latex
\url{https://github.com/Gpgabriel25/CoTRationalizattion}
```

For a double-blind submission, this is problematic because the GitHub username may identify the authors. The repository name also appears to contain a typo (“Rationalizattion”). The authors should either remove the link for review or use an anonymized repository. If the link is required for reproducibility, it should be anonymized during submission.

This is not a scientific flaw in the idea, but it is an important compliance issue for blind review.

---

## M9. LaTeX / formatting issues

Several LaTeX issues should be fixed.

### 1. Possible missing `natbib`

The source comments mention loading `natbib` explicitly, but the preamble does not actually load `natbib`. The text uses `\citep` and `\citet`. If `iclr2027_conference.sty` does not load `natbib`, this will fail to compile or produce incorrect citations.

### 2. Duplicate `\appendix`

The source appears to call `\appendix` more than once. This may cause numbering or formatting issues. Use one `\appendix` declaration and then multiple `\section` commands.

### 3. Referenced figures are not included in the source

The manuscript references:

- `figures/fig_protocol_schematic.pdf`
- `figures/fig_scale_conditioning_summary.pdf`
- `figures/fig_fw_scale.pdf`

These are not provided in the excerpt. The authors should ensure all figures are present, legible, and consistent with the tables.

### 4. Bibliography contains unused entries

Several bibliography entries do not appear to be cited in the main text, e.g. `wang2022`, `ye2022`, `cobbe2021`, `kojima2022`, `madaan2022`, `merrill2023`, `saparov2023`, `goyal2024`, `perez2023sycophancy`, `sharma2023sycophancy`, etc. Unused references should be removed or cited where relevant.

### 5. Manual bibliography formatting

The paper uses `thebibliography` with author-year style entries. If the venue template expects BibTeX/natbib, it may be better to use a `.bib` file. This is minor but could avoid citation-style problems.

---

## 5) Specific Issues and Suggestions

### Abstract

The abstract is too dense and contains too many numbers. It should clearly state:

- the problem;
- the main finding;
- the strongest evidence;
- the practical recommendation.

I would remove most p-values and many scale-specific details. The current abstract tries to summarize every experiment and becomes hard to parse.

Suggested structure:

> Corruption studies are widely used to evaluate CoT faithfulness. We show that in formats with explicit terminal answer statements, corruption sensitivity can primarily reflect answer placement rather than intermediate computation. Across controlled experiments on GSM8K and other tasks, removing the terminal answer statement sharply reduces suffix sensitivity, and conflicting-answer tests show that small/mid-size models often follow explicit answer text. We propose a simple protocol for future corruption-based evaluations.

### Introduction

The introduction should define “corruption study” more carefully and state the precise causal question. It should also avoid saying that prior work is wholly invalid. The better framing is: prior positional conclusions may require format-aware reinterpretation.

### Related Work

The related work should more clearly distinguish this paper from:

- CoT faithfulness work;
- process reward models;
- positional/recency biases in language models;
- sycophancy and instruction-following;
- answer extraction in math reasoning.

If the paper intends to cite sycophancy work, it should discuss it. Otherwise, remove unused references.

### Problem Formulation

This section is brief but useful. It should explicitly define:

- \(q\): question;
- \(c\): chain;
- \(s_i\): step