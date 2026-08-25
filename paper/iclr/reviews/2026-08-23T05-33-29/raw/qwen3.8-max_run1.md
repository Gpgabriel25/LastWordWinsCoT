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