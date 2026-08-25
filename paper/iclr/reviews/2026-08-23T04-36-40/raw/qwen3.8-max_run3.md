## Review: *The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies*

### Overall recommendation

**Major revision / borderline reject in current form.**  
The paper identifies a potentially important methodological confound: in chain-of-thought corruption studies, positional sensitivity—especially suffix sensitivity—may largely reflect the presence of an explicit terminal answer statement rather than the causal importance of intermediate reasoning steps. This is a useful observation, and the manuscript contains several strong experimental attempts to isolate it. However, the current version overclaims relative to the evidence, contains multiple numerical and structural inconsistencies, and presents some key results in a way that makes the strength of the claims hard to assess. With tighter claims, cleaner statistics, and better organization, this could become a solid methodological paper.

---

## 1. Summary of the manuscript

The paper argues that corruption-based faithfulness evaluations for chain-of-thought reasoning are systematically confounded by format. In many benchmarks, chains end with an explicit answer statement such as “The answer is X.” The authors claim that corrupting the suffix in such chains mostly corrupts the answer text, not the computational reasoning, and therefore suffix sensitivity may measure answer placement rather than computational depth.

The manuscript provides several lines of evidence:

1. **Format ablation**: removing the terminal answer statement from GSM8K chains reduces suffix sensitivity, especially for Qwen 2.5-3B.
2. **2×2 factorial design**: crossing reasoning correctness with answer-line correctness suggests that the explicit answer line strongly determines final accuracy.
3. **Conflicting-answer experiments**: presenting correct reasoning but a wrong final answer causes many small/mid-scale models to output the wrong answer.
4. **Answer-placement controls**: relocating the answer statement or using neutral fillers suggests the effect is tied to answer content at a readout position.
5. **Generation-time probes**: the authors claim low early-commitment, suggesting that generation is not trivially predetermined even though consumption may be dominated by the final answer line.

The paper then proposes a three-prerequisite protocol for future corruption studies: question-only control, format characterization, and all-position sweeps.

---

## 2. Strengths

### 2.1 The core methodological insight is important

The central observation is sensible and potentially valuable: if a chain ends with an explicit answer, then corrupting the final part of the chain may primarily disrupt answer extraction rather than reasoning. This is especially relevant for process supervision, faithfulness evaluation, and step-level credit assignment.

If the paper were scoped carefully, this could be a useful contribution to the CoT evaluation literature.

### 2.2 Multiple converging experimental designs

The paper does not rely on a single probe. The combination of:

- answer-statement removal,
- answer-line conflict,
- reasoning × answer-line factorial design,
- answer relocation,
- neutral filler controls,
- self-generated chain checks,

is a good instinct. The strongest parts of the paper are those where the same phenomenon is tested from multiple angles.

### 2.3 The factorial design is a strong contribution

The 2×2 factorial design is one of the most persuasive elements. Comparing:

- correct reasoning + correct answer,
- correct reasoning + wrong answer,
- wrong reasoning + correct answer,
- wrong reasoning + wrong answer,

is a clean way to show whether the model’s final output is governed more by the intermediate reasoning or by the final answer statement.

The reported pattern—high accuracy when the answer line is correct even if reasoning is corrupted—is directly relevant to the paper’s main claim.

### 2.4 The paper includes useful controls

The answer-relocation and neutral-filler controls are conceptually important. They help distinguish between:

- “the model follows whatever appears last,”
- “the model specifically follows explicit answer text,”
- “the model is sensitive to positional recency independent of answer content.”

These controls are currently underemphasized in the main text but should be central to the revised manuscript.

### 2.5 Broad model coverage

The authors evaluate a relatively wide set of open-weight models: Qwen 2.5, Qwen3, Phi-3, Phi-4, Mistral, and DeepSeek-R1 distillation variants. This is a strength, because the phenomenon could otherwise appear model-specific.

---

## 3. Major concerns

### 3.1 The abstract and introduction overclaim relative to the evidence

The paper makes several strong claims that are not fully supported by the presented evidence.

#### 3.1.1 “Across five architecture families”

The abstract states:

> at 7B, CC accuracy drops to ≤ 0.02 across five architecture families

This is not clearly supported by the main table. The conflicting-answer table includes multiple models, but the evidence for “five architecture families” at 7B with CC accuracy ≤ 0.02 is not obvious. For example:

- Qwen 2.5-7B: CC accuracy 0.00.
- Mistral-7B: CC accuracy 0.02.
- DeepSeek-R1-Distill-7B: CC accuracy 0.020, but this is a Qwen-based distillation model and may not count as an independent architecture family.
- Phi-3-mini is not 7B.
- Phi-4 is 14B and CC accuracy is 0.390.
- Qwen3-8B and Qwen3-14B are not 7B and do not show CC accuracy ≤ 0.02.

The claim should be rewritten to match the actual evidence. For example:

> Conflicting-answer experiments show strong answer-line override for several 3B–8B models, with near-zero conflicting-chain accuracy for some 7B models, but with substantial variation across model families and scales.

#### 3.1.2 “N=500” is overstated

The abstract says the 7B result has `N=500`, but the table caption indicates:

- Qwen 2.5-7B: N=200,
- Mistral-7B: N=500,
- DeepSeek-R1-Distill-7B: N=100.

Only one of the main 7B-style conflicting-answer rows appears to have N=500. The abstract should not imply that all key 7B evidence comes from a single N=500 experiment unless that is true.

#### 3.1.3 Scale attenuation is too strongly stated

The abstract claims:

> attenuation at 14B and near-zero override at 32B

The evidence is more complicated.

- Phi-4 14B has FW = 0.300, which is attenuated relative to Qwen-7B’s corrected FW = 1.00, but still nontrivial.
- Qwen3-14B has FW = 0.480, which is still quite high.
- Qwen 2.5-32B has FW = 0.010, which supports near-zero override for that model.
- But Qwen3-14B suggests the effect does not uniformly vanish by 14B.

The paper should describe this as **family- and model-dependent attenuation**, not a clean monotonic scale law.

#### 3.1.4 “Generation-time probes confirm answers are not early-determined”

The abstract and introduction mention ECR < 5%, but the main text provides very little detail about:

- what ECR precisely measures,
- how it is computed,
- which models and datasets were used,
- why it supports the claimed interpretation.

If this is a core pillar of the paper, it needs a full main-text subsection. If it is secondary, it should be demoted or removed from the abstract.

---

### 3.2 Numerical inconsistencies undermine confidence

There are several inconsistencies between the teaser figure, main tables, and text.

#### 3.2.1 Teaser figure versus main text

The teaser figure says:

- GSM8K-v1 suffix accuracy: 0.210, delta = -0.760.
- GSM8K-stripped suffix accuracy: 0.950, delta = -0.050.

But the main text says:

> suffix sensitivity collapses ≈19× (Δ = -0.760 → -0.040).

Table 1 also appears to imply:

- stripped baseline = 0.960,
- stripped suffix = 0.920,
- delta = -0.040.

So the teaser figure shows delta = -0.050, while the text says -0.040. These need to be reconciled.

Also, the teaser figure labels the small tables as `N=100`, but the caption says `N=300`. This is confusing and should be fixed.

#### 3.2.2 “Stripped” versus “neutral-stripped”

The manuscript uses both:

- `GSM8K-stripped-v1`
- `GSM8K-neutral-stripped-v1`

The difference is not always clear. Does “stripped” mean the answer statement is simply deleted? Does “neutral-stripped” mean it is replaced with a placeholder? If so, what is the placeholder? Does it contain answer-like syntax?

This distinction matters because a placeholder can itself introduce format effects.

#### 3.2.3 Baseline jumps across formats

Table 1 shows strange baseline changes:

- Phi-3-mini on GSM8K-v1: baseline 0.340.
- Phi-3-mini on GSM8K-stripped-v1: baseline 0.410.
- Phi-3-mini on GSM8K-neutral-stripped-v1: baseline 0.900.

This is a very large jump. It may be explainable, but the paper needs to say why. Without explanation, it looks like different subsets, prompts, or extraction settings are being compared.

Similarly, Qwen 2.5-7B has:

- GSM8K-v1 baseline 0.606,
- neutral-stripped baseline 0.273.

That is a large baseline drop. The caption mentions a “baseline-drop caveat,” but this is important enough to require a more explicit discussion in the main text.

If the format manipulation changes baseline accuracy dramatically, then the resulting positional sensitivity cannot be interpreted as a clean within-dataset control without further analysis.

---

### 3.3 The extraction correction issue is not transparent enough

The 7B conflicting-answer experiments appear to be affected by a sign-negation artifact. The appendix explains that strict extraction gives much lower accuracy than magnitude-corrected extraction.

For Qwen-7B:

- strict SC accuracy = 0.655,
- magnitude-corrected SC accuracy = 0.990,
- strict FW = 0.300,
- magnitude-corrected FW = 1.000.

This is a major difference.

The paper argues that CC accuracy is invariant under extraction choice, which is important. But the followed-wrong rate, which is a primary effect-size endpoint, changes dramatically depending on extraction.

The main table should therefore clearly indicate which extraction policy is used for each number. Better yet, the main text should show both:

- strict extraction,
- magnitude-corrected extraction,

for all affected 7B results.

As written, the main table can give the impression that the effect is more uniform than it is under strict extraction.

---

### 3.4 The statistical evidence for cross-scale claims is insufficient

The paper frequently compares across scales:

- 7B versus 14B,
- 14B versus 32B,
- Qwen 2.5 versus Qwen3,
- instruct versus base,
- distilled versus non-distilled.

However, most reported p-values appear to test within-model null hypotheses, such as:

- FW > 0 for a given model,
- accuracy drop from baseline for a given model,
- suffix versus prefix for a given model.

To claim **attenuation** or **scale dependence**, the paper needs direct statistical comparisons between models or conditions. For example:

- Fisher exact test comparing FW rates between Qwen-7B and Phi-4-14B.
- Logistic regression predicting followed-wrong from model scale, family, and condition.
- Interaction tests for factorial comparisons.
- Bootstrap confidence intervals for differences in FW across models.

Without these, statements such as “attenuation at 14B” are descriptive rather than statistically established.

---

### 3.5 The paper does not sufficiently distinguish consumption from generation

A central issue in CoT faithfulness is whether the model’s **own generated reasoning** is faithful to its answer. Much of this paper instead studies **consumption**: the model is given a completed chain and asked to produce an answer.

This is a legitimate setting, but it is not identical to the usual faithfulness question. If a model is given a completed chain ending in an explicit answer, following that answer may be reasonable instruction-following behavior rather than evidence that its internal computation is unfaithful.

The appendix contains a self-generated chain experiment, which is very relevant. However, it is buried and limited to one model and a selected subset of correctly solved examples.

The main paper should explicitly state:

> Our primary results concern consumption of completed chains with explicit answer statements. This is related to, but not identical with, faithfulness of internally generated CoT.

Then the self-generated result should be moved into the main text as a boundary test.

---

### 3.6 The proposed protocol is useful but incomplete

The three prerequisites are:

1. question-only control,
2. format characterization,
3. all-position sweep.

These are reasonable, but they do not fully solve the problem. If the answer statement always appears in the suffix, then an all-position sweep will still show suffix sensitivity. Format characterization only documents the problem; it does not remove it.

The protocol should include a fourth prerequisite:

> **Answer-line intervention.** If the final answer appears in a fixed position, repeat the corruption sweep after removing, relocating, or masking the answer statement.

This is actually one of the paper’s strongest contributions, so it should be elevated from “concrete application” to a formal prerequisite.

---

### 3.7 The paper needs a stronger discussion of alternative mechanisms

The paper often interprets the effect as “answer-text tracking” or “readout prioritization.” But several mechanisms could produce similar behavior:

1. **Recency bias**: the model relies on the last tokens.
2. **Instruction following**: the model assumes the final answer line is authoritative.
3. **Template completion**: the model has learned that final answer lines should be copied.
4. **Sycophancy / compliance**: the model follows provided answers even when they conflict with prior context.
5. **Extraction bias**: the answer extractor preferentially parses the final numeric expression.
6. **Task misunderstanding**: the model treats the prompt as “repeat the answer” rather than “solve the problem.”

The paper briefly mentions these possibilities but does not integrate them well. A stronger related work section should discuss:

- recency effects,
- answer extraction biases,
- sycophancy,
- CoT unfaithfulness,
- process reward modeling,
- positional biases in transformers.

Some relevant bibliography appears to be included but not cited in the main text.

---

### 3.8 The “published-style protocol re-analysis” claim should be weakened

The paper says it replicates the GSM8K corruption protocol of Lanham et al., but then notes:

> We use our own GSM8K dataset and open-weight models; we do not have access to the original authors' code or data.

This is not a true replication. It is a reimplementation of a protocol style on different models and data. That can still be useful, but the language should be changed.

Instead of:

> We demonstrate that a published-style corruption protocol produces qualitatively different positional conclusions under format control.

Use:

> We show that a corruption protocol similar in style to prior work produces different positional conclusions when applied to our models and data with and without answer-line controls.

This avoids overstating the implication for prior published results.

---

## 4. Concerns about experimental design

### 4.1 Corruption severity

The paper corrupts 100% of eligible steps within a region. This maximizes signal but may create unrealistic chains. If an entire prefix or suffix is corrupted, the model may detect that the chain is broken and change behavior accordingly.

This is not fatal, but the paper should discuss whether partial corruption produces similar effects.

### 4.2 Corruption plausibility

The corruption method swaps operators, increments numbers, and changes phrases. It is not clear whether these corrupted steps are:

- semantically plausible,
- easily detectable,
- equally damaging across positions,
- matched for surface disruption.

The paper would be stronger if it included human or model-based checks showing that corrupted chains are comparably plausible across positions.

### 4.3 Question-only baselines vary widely

Question-only accuracy varies substantially across models:

- Qwen 2.5-3B: 0.060.
- Qwen 2.5-32B: 0.300.
- Phi-4: 0.000.
- DeepSeek-R1-Distill-7B: 0.010.

This makes cross-model comparisons difficult. If a model can answer many questions without the chain, then low followed-wrong rates may partly reflect question-only competence rather than reasoning faithfulness.

The appendix includes a QO-conditioned analysis for Qwen 2.5-32B, which is good. This kind of conditioning should be standard for all scale comparisons.

### 4.4 The factorial design needs more careful interpretation

The paper says:

> whether reasoning is corrupted matters far less (Δacc ≈ 0.01–0.05) than whether the answer line is correct

But for the wrong-answer-line conditions, the difference between B and D is not tiny:

- 3B: B accuracy = 0.40, D accuracy = 0.02, difference = 0.38.
- 8B: B accuracy = 0.353, D accuracy = 0.047, difference = 0.306.

Thus, reasoning quality still has a substantial effect when the answer line is wrong. The correct conclusion is more nuanced:

> The answer line has a large dominant effect, but reasoning quality still affects behavior, especially when the answer line is wrong.

This nuance is important because it prevents the paper from claiming that reasoning does not matter at all.

---

## 5. Presentation and organization issues

The manuscript is currently dense and somewhat disorganized.

### 5.1 Section ordering is confusing

The paper has:

- Core Experiment 1: Format Ablation,
- Core Experiment 2: Factorial,
- then “Format Ablation: Results and Mechanism” appears as a subsection under Core Experiment 2.

This is confusing. The results for Core Experiment 1 should appear directly under Core Experiment 1.

A cleaner structure would be:

1. Introduction.
2. Related work.
3. Problem setup.
4. Core Experiment 1: format ablation.
5. Core Experiment 2: factorial design.
6. Core Experiment 3: conflicting-answer override.
7. Core Experiment 4: placement controls.
8. Protocol implications.
9. Limitations.
10. Conclusion.

### 5.2 Too many macro-like numerical placeholders

The LaTeX source contains many macros for results. This is not necessarily bad for reproducibility, but the manuscript should ensure that every macro is used and that numbers are human-readable in the compiled text. Some macros appear unused or only indirectly relevant.

### 5.3 Figures are not assessable

The manuscript references several PDF figures:

- `figures/fig_protocol_schematic.pdf`
- `figures/fig_scale_conditioning_summary.pdf`
- `figures/fig_fw_scale.pdf`

These are not available here, but the captions should be sufficient to understand the claims without relying heavily on missing visual details.

### 5.4 Duplicate appendix commands

The source appears to call `\appendix` more than once. This may produce unexpected numbering. It should be cleaned.

### 5.5 Anonymity issue

The reproducibility section contains a GitHub link:

> https://github.com/Gpgabriel25/CoTRationalizattion

For double-blind review, this should be removed or anonymized. It also contains a possible username and a typo (“Rationalizattion”). If the venue requires anonymity, this link should not appear in the submitted PDF.

---

## 6. Specific suggested revisions

### 6.1 Rewrite the abstract

The abstract should be shortened and scoped. A possible version:

> Corruption studies are widely used to evaluate whether chain-of-thought steps causally affect model answers. We show that in chains ending with an explicit answer statement, positional corruption effects can be dominated by the answer line rather than by intermediate computation. Using format ablations, factorial controls, and conflicting-answer experiments on GSM8K, MATH, and commonsense tasks, we find that removing or relocating the terminal answer statement sharply changes suffix sensitivity. The effect is strong in several small and mid-scale models, attenuates in some larger models, and is not uniform across model families. We propose a simple protocol for corruption-based faithfulness evaluation that includes question-only controls, answer-format characterization, all-position sweeps, and answer-line intervention.

This is more defensible.

### 6.2 Create one central table for conflicting-answer results

The table should include:

- model,
- family,
- scale,
- dataset,
- N,
- extraction policy,
- SC accuracy,
- CC accuracy,
- strict FW,
- corrected FW,
- QO accuracy,
- FW minus QO,
- confidence intervals.

This would greatly improve clarity.

### 6.3 Move key controls into the main text

The following should not be appendix-only:

- neutral filler control,
- answer relocation control,
- counterbalanced placement,
- strict versus corrected extraction comparison,
- self-generated chain result.

These are essential for ruling out alternative explanations.

### 6.4 Add direct cross-model statistical tests

For every major scale claim, report:

- difference in FW,
- confidence interval for the difference,
- p-value for the difference,
- whether the comparison is paired or independent.

### 6.5 Clarify the protocol

The proposed protocol should become:

1. Question-only control.
2. Format characterization.
3. All-position sweep.
4. Answer-line intervention: remove, mask, or relocate the explicit answer statement.
5. Extraction robustness check.

This would make the contribution stronger and more actionable.

---

## 7. Questions for the authors

1. What exact prompt template is used for the consumption experiments? Does it instruct the model to use the chain, or merely to answer the question?

2. What is the precise difference between “stripped” and “neutral-stripped” chains?

3. What neutral placeholder is used when the answer statement is removed?

4. How were the GSM8K subsets selected? Were examples filtered by baseline correctness, chain format, or question-only solvability?

5. How was ECR defined and computed? Which models and datasets were used?

6. Were corrupted chains manually inspected for plausibility?

7. For the 7B sign-negation artifact, how often did the model output the magnitude of the conflicting wrong answer under strict extraction?

8. How sensitive are the results to temperature or sampling?

9. Why does Phi-3-mini baseline accuracy increase so dramatically under neutral-stripped format?

10. Did the authors test a condition where the correct answer appears in the middle of the chain but is not labeled as the final answer?

---

## 8. Minor issues

- The phrase “The Last Word Often Wins” is catchy, but the paper should be careful because the effect is not universal across all models and scales.
- Some bibliography entries appear unused or only loosely connected.
- The paper sometimes uses “confirmed” for results that are directional or based on small N.
- The term “FW” should be defined very clearly the first time it appears.
- The manuscript should consistently define SC, CC, QO, CT, and FW.
- Some p-values are written inconsistently, e.g. `p<10^{-8}`, `p=0.044`, `p<10^{-10}`. A consistent style would help.
- The phrase “extraction-invariant” should be used carefully, because CC accuracy may be invariant but FW is not always invariant to extraction policy.
- The paper should avoid saying that prior work is definitively wrong; the safer claim is that prior protocols may be vulnerable to this confound.

---

## 9. Final assessment

The manuscript has a valuable core idea: **explicit answer lines can dominate corruption-based measurements of CoT faithfulness**. The experimental direction is mostly right, and the factorial and placement controls are especially useful.

However, the current version is too broad, too confident, and too inconsistent. The main problems are:

1. overclaimed generality,
2. numerical inconsistencies,
3. insufficient statistical support for cross-scale claims,
4. unclear extraction policies,
5. weak separation between consumption and generation,
6. disorganized presentation.

If the authors substantially revise the paper to scope the claims, clean the statistics, and foreground the key controls, the work could become a useful methodological contribution. As it stands, I would not accept it without major revision.