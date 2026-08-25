# Review: “The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies”

## Overall Assessment

This manuscript identifies a potentially important methodological issue: corruption-based faithfulness evaluations of chain-of-thought (CoT) may be measuring sensitivity to the location of an explicit final answer statement rather than sensitivity to the computational content of intermediate reasoning steps. The core idea is clear, practically relevant, and likely to be useful to the community. The authors support the claim with a large battery of experiments: format ablations, a reasoning-by-answer-line factorial design, conflicting-answer override tests, answer-relocation controls, self-generated-chain tests, commonsense replications, and cross-scale model comparisons.

However, in its current form the paper is significantly overlong, structurally disorganized, and often overclaims relative to the evidence. There are multiple inconsistencies between the abstract, main text, tables, and appendix; several protocols are mixed together without clear separation between primary and supporting evidence; statistical reporting is uneven; and the proposed “three-prerequisite protocol” does not fully match the paper’s own central insight. The most serious practical concern is that the reproducibility statement includes a non-anonymous GitHub link, which could be a double-blind violation depending on the venue’s policy.

The underlying contribution is promising, but the manuscript needs a major restructuring, sharper claim boundaries, cleaner statistical reporting, and more careful interpretation before it is ready for a top venue.

**Current recommendation:** Major revision / borderline reject in current form.  
If the authors substantially reorganize, narrow the claims, fix the inconsistencies, and present a clean primary-evidence table, this could become a much stronger paper.

---

## 1. Summary of the Paper

The paper argues that CoT corruption studies—where intermediate reasoning steps are replaced with incorrect steps and the resulting accuracy drop is measured—are confounded when the chain contains an explicit terminal answer statement such as “The answer is 42.” In such cases, the paper claims that positional sensitivity, especially suffix sensitivity, may largely reflect the model’s reliance on the explicit answer text rather than the causal importance of the reasoning located in that position.

The authors provide several lines of evidence:

1. **Format ablation:** Removing or replacing the final answer statement in GSM8K chains reduces suffix sensitivity substantially, especially for Qwen 2.5-3B.
2. **2×2 factorial design:** Crossing reasoning correctness with answer-line correctness suggests that the answer line dominates final accuracy at 3B and 8B scales.
3. **Conflicting-answer experiments:** Presenting correct reasoning but a wrong terminal answer causes many small/mid-scale models to output the wrong answer, especially around 7B.
4. **Answer-relocation and placement controls:** Moving the answer to a prefix/context header reduces the override effect, suggesting that the suffix/readout position matters.
5. **Generation-time probes:** The authors claim low early-commitment rates, suggesting answers are not usually determined at the first generated step.
6. **Protocol proposal:** The paper proposes a three-prerequisite protocol for corruption studies: question-only control, format characterization, and all-position sweep.

---

## 2. Strengths

### 2.1 Important and practically relevant question

The paper targets a real issue. Many CoT faithfulness and process-supervision evaluations rely on corruption or truncation-style interventions. If apparent positional importance is driven primarily by the location of the explicit answer statement, then prior interpretations may be misleading. This is a useful observation for the community.

### 2.2 Multiple complementary experimental angles

The paper does not rely on a single probe. It combines:

- within-dataset format ablation,
- conflicting-answer override,
- reasoning × answer-line factorial design,
- answer relocation,
- counterbalanced placement,
- self-generated chains,
- commonsense examples,
- cross-model and cross-scale comparisons.

This breadth is a major strength. The core phenomenon is not presented as a one-off artifact.

### 2.3 Some particularly compelling controls

The answer-relocation and counterbalanced-placement controls are among the most informative parts of the paper. Showing that a wrong answer has a much stronger effect when placed in the final suffix than when placed in a prefix/context header is useful evidence that position/readout location matters, not merely the presence of wrong-answer text.

The neutral-filler suffix control is also valuable: if a content-free suffix does not produce the same follow-wrong behavior, that supports the claim that answer content, not mere suffix position, is important.

### 2.4 Attention to extraction artifacts

The appendix discussion of sign-negation artifacts and strict versus magnitude-corrected extraction is useful. The authors are aware that extraction choices can affect metrics, and they attempt to show that some conclusions are extraction-invariant.

### 2.5 Useful methodological deliverable

The proposed protocol, especially if expanded to include explicit answer-line ablation/relocation controls, could be practically useful for future faithfulness work.

---

## 3. Major Concerns

### 3.1 The central claim is too broad relative to the evidence

The paper frequently speaks as though the results apply to “corruption studies” generally. The evidence is strongest for a narrower setting:

- completed chains are consumed by the model,
- the model is asked to produce a final answer,
- the chain contains an explicit terminal answer statement,
- the answer statement is in the suffix,
- evaluation is based on final-answer extraction.

This is an important setting, but it is not identical to all CoT corruption or faithfulness research. Some corruption studies examine generation-time behavior, truncation, early stopping, verifier training, or human-interpretable rationale quality. The paper should more carefully distinguish:

1. **consumption-time final-answer behavior**,  
2. **generation-time reasoning dependence**, and  
3. **faithfulness of intermediate steps as explanations**.

The current framing risks implying that all positional corruption results are artifacts of answer placement. The evidence supports a more limited claim: *in explicit-answer-line consumption settings, positional sensitivity can be heavily driven by answer placement, and format controls are required before interpreting positional effects as computational importance.*

That narrower claim is still valuable. The authors should adopt it consistently.

---

### 3.2 The paper conflates several related but distinct phenomena

The manuscript mixes at least four phenomena:

1. **Suffix sensitivity in corruption studies**  
   Corrupting the suffix causes a large accuracy drop.

2. **Answer-text override**  
   A wrong explicit final answer causes the model to output the wrong answer.

3. **Recency/readout-position effects**  
   The final position has privileged influence.

4. **Instruction-following or assistant-style compliance**  
   Models may treat a final “The answer is…” statement as the answer to return.

These are related, but they are not identical. The paper should separate them more cleanly.

For example, a model that follows a final explicit answer may not necessarily be failing to “use” the preceding reasoning. It may be behaving as an instruction-following system that trusts the provided final answer. That is still a problem for interpreting corruption results as computational importance, but it is not the same as proving that the model did not compute or represent the correct answer internally.

The authors should be more precise about what the phenomenon implies. A good framing would be:

> In consumption settings, final explicit answer text can dominate the measured output, so corruption-induced accuracy drops near the answer line cannot be interpreted as evidence that the corrupted region contained the unique computational locus of the solution.

That is strong enough without overreaching.

---

### 3.3 The proposed “three-prerequisite protocol” does not fully address the paper’s own main finding

The proposed protocol is:

1. question-only control,  
2. format characterization,  
3. all-position sweep.

But the paper’s central result is that answer placement itself must be manipulated. Merely characterizing the format is not enough. If the paper shows that removing or relocating the answer line changes the conclusion, then the protocol should include an explicit answer-line control as a prerequisite.

The “Concrete application” paragraph does mention rerunning the sweep on a format-ablated version, but this is not listed as one of the three prerequisites. This is a structural mismatch.

I would recommend either:

- adding a fourth prerequisite: **answer-line ablation/relocation control**, or  
- replacing “format characterization” with **format intervention**: explicitly remove, relocate, or neutralize the answer statement and compare results.

Otherwise the protocol understates the paper’s own contribution.

---

### 3.4 Inconsistent protocols across experiments weaken the primary narrative

The manuscript uses many dataset/protocol variants:

- GSM8K-v1,
- GSM8K-v2,
- GSM8K-stripped-v1,
- GSM8K-neutral-stripped-v1,
- strong-suffix,
- Hard-v3,
- MATH-v1,
- MATH-stripped-v1,
- commonsense,
- Qwen3 thinking mode,
- different sample sizes: 60, 100, 150, 200, 300, 500, 1000.

This makes it difficult to identify the primary evidence. Some results are described as protocol-uniform, while others are labeled directional, exploratory, or affected by baseline-drop caveats. The paper needs a clear hierarchy:

1. **Primary claims**: matched examples, same protocol, same extraction, pre-specified endpoints.
2. **Supporting replications**: different scales/families but comparable protocol.
3. **Exploratory extensions**: commonsense, distillation, base models, thinking mode, etc.

At present, the abstract and introduction blend these levels together. For example, the abstract says “at 7B, CC accuracy drops to ≤0.02 across five architecture families,” but the main conflicting-answer table contains heterogeneous models, sample sizes, protocol versions, and extraction choices. The claim should be narrowed to the exact set of models and protocols for which it is literally true.

---

### 3.5 Statistical reporting is uneven and sometimes overconfident

The paper reports many very small p-values, but several important claims would benefit more from effect sizes, confidence intervals, and explicit interaction tests.

Specific issues:

#### 3.5.1 The “19× collapse” claim needs more careful statistics

The paper emphasizes that suffix sensitivity collapses approximately 19× at 3B: from −0.760 to −0.040. This is a large and important difference, but the ratio of two estimated deltas is not itself a cleanly estimated quantity. The paper should report:

- confidence intervals for each delta,
- confidence interval or permutation test for the interaction between format and suffix corruption,
- number of discordant pairs in the paired test,
- whether the −0.040 suffix effect remains significant after multiple-comparison correction.

Also, the stripped condition still shows a small but significant suffix effect and a larger middle effect. “Collapses” is too strong. “Sharply attenuates” or “reduces by roughly an order of magnitude” would be safer.

#### 3.5.2 Followed-wrong rate depends strongly on extraction policy

For Qwen 2.5-7B, strict extraction gives FW = 0.30, while magnitude-corrected extraction gives FW = 1.00. That is a huge difference. The paper argues that the magnitude correction is justified because of a sign-negation artifact. This may be reasonable, but the main text should not present only the corrected number without prominently explaining the sensitivity.

Because the paper’s strong claim about near-total override at 7B depends partly on this correction, the main table should either:

- show both strict and corrected FW side by side, or  
- clearly mark the primary metric and provide the strict result in the same table row.

The current presentation risks giving the impression that the result is more robust to extraction choices than it actually is.

#### 3.5.3 Multiple comparisons are not consistently handled

The paper evaluates many models, positions, formats, and conditions. It mentions Bonferroni-aware interpretation in one place, but most tables do not clearly indicate which comparisons are primary and which are secondary.

For example, the format-ablation table contains many rows, some with N=100, some with N=300, some with N=1000, and some with missing question-only baselines. If many position/format/model comparisons are tested, some nominally significant results are expected. The paper should pre-specify and highlight the primary contrasts.

#### 3.5.4 Paired sign tests may not always be the best choice

For binary per-example outcomes, McNemar’s test or exact discordant-pair analysis may be more informative than a generic paired sign test, especially when many examples are unchanged. The paper should report:

- number of examples correct in both conditions,
- number correct only in baseline,
- number correct only in corrupted condition,
- number incorrect in both.

This would make the effects easier to interpret.

#### 3.5.5 The factorial design would benefit from a formal interaction analysis

The 2×2 factorial design is one of the paper’s strongest elements. Rather than only comparing accuracies, the authors should fit a logistic regression or exact interaction test with factors:

- reasoning correctness,
- answer-line correctness,
- model/scale,
- their interaction.

The main claim is that the answer-line effect dominates the reasoning effect. A formal interaction/effect-size comparison would make this much more convincing.

---

### 3.6 Several tables and figures are inconsistent with the text

There are multiple inconsistencies that need to be fixed.

#### Figure 1 / teaser table

The caption says:

> Within-dataset format ablation (Qwen 2.5-3B, N=300)

but the small table inside the figure says:

> Qwen 2.5-3B, N=100

Also, the stripped-format numbers in the teaser do not exactly match Table 3. For example, the teaser shows stripped baseline 1.000 and suffix 0.950, while Table 3 shows Qwen 2.5-3B stripped baseline 0.960 and suffix 0.920. These need to be reconciled.

#### Table 3: Format ablation

This table is dense and difficult to interpret because it mixes:

- different models,
- different N,
- different formats,
- missing QO entries,
- footnotes about directional results,
- baseline-drop caveats,
- suffix corruption improving accuracy in some rows.

The table should be split into:

1. a clean primary table for the matched within-dataset ablation, and  
2. a secondary table for exploratory replications.

The primary table should have identical N, identical examples, and clearly indicated extraction policy for every row.

#### Phi-3-mini baseline changes

For Phi-3-mini, GSM8K-v1 baseline is 0.340, but neutral-stripped baseline is 0.900. That is a dramatic change. If removing the answer statement improves baseline accuracy so strongly, then the manipulation is not merely removing a superficial answer line; it may be changing the task, prompt interpretation, or extraction behavior. This needs explanation.

#### Qwen 2.5-7B neutral-stripped suffix effect

For Qwen 2.5-7B neutral-stripped, suffix corruption appears to improve accuracy from 0.273 to 0.390. The footnote says corruption removes a suppressive placeholder signal. This is intriguing but also indicates that the neutral placeholder itself may be affecting behavior. The paper should discuss this more carefully and avoid treating this row as a simple “format control.”

#### MATH replication

The MATH original/stripped comparison shows large changes in baseline and unusual positional patterns. With only one model and N=100, this should be labeled exploratory rather than used as a central replication.

---

### 3.7 The “published-style protocol re-analysis” is too strong

The paper claims to replicate the GSM8K corruption protocol of Lanham et al. but acknowledges that it does not use the original authors’ code or data. It then says:

> The original conclusion—that suffix steps are the computational locus—is an artifact of answer-text placement, not a property of the reasoning structure.

This is too strong. The paper shows that a similar protocol on a different model and dataset can yield different conclusions after format control. That is valuable, but it does not prove that the original published conclusion was an artifact in the original setting.

A safer formulation would be:

> A published-style corruption protocol can produce qualitatively different positional conclusions when answer placement is not controlled. Therefore, conclusions about positional computational importance in prior work should be re-examined with format controls.

This preserves the contribution without overstating the evidence.

---

### 3.8 The generation-time evidence is underdeveloped

The abstract and introduction make a strong claim:

> Generation is step-causal while consumption systematically tracks answer text.

But the main text gives only a brief mention of generation-time probes and ECR < 5%. The paper does not clearly define ECR in the main text, nor does it show the experimental design, controls, or examples. If this is a core contribution, it needs a proper section with:

- definition of early-commitment rate,
- how it is measured,
- what counts as early,
- how answer correctness is determined,
- how generation-time causality is inferred,
- limitations.

If the generation-time evidence is preliminary, it should be demoted to a supporting observation and removed from the abstract.

---

### 3.9 The commonsense experiment needs more methodological detail

The commonsense extension is interesting, but the paper does not provide enough detail about the construction of the 150 examples. Important questions include:

- Where did the examples come from?
- Were they hand-written or sampled from existing benchmarks?
- How many domains, and how many examples per domain?
- How were wrong answers generated?
- Were answers single-token or multi-token?
- How was exact matching performed for text answers?
- Were multiple valid answers allowed?

Without this, it is hard to know whether the commonsense results generalize or are an artifact of the custom slice.

---

### 3.10 The base-model comparison is suggestive but not conclusive

The paper claims that Qwen-7B-Base shows a higher followed-wrong rate than the instruction-tuned model, implying that instruction tuning partially mitigates the override effect. This is an interesting observation, but with a single base/instruct pair it is not enough to rule out RLHF or instruction tuning as drivers.

Base models may behave differently for many reasons:

- different prompt interpretation,
- different completion behavior,
- less tendency to produce final answers in the expected format,
- different sensitivity to formatting,
- different handling of negative signs.

The result should be presented as exploratory evidence, not as a definitive test of the instruction-tuning hypothesis.

---

### 3.11 The paper needs exact prompt templates and examples

Because the entire phenomenon is format-sensitive, the paper must include exact prompts. The reader needs to see:

- the standard chain prompt,
- the stripped chain prompt,
- the neutral placeholder,
- the conflicting-answer prompt,
- the relocation/context-header prompt,
- the question-only prompt,
- the answer-extraction prompt or parser,
- examples of corrupted prefix/middle/suffix chains.

Without these, the claims are difficult to evaluate and reproduce.

---

## 4. Conceptual Interpretation Concerns

### 4.1 Following the final answer may be rational in the given task

If the model is shown a completed chain ending with “The answer is X” and is asked to produce the answer, copying X may be a reasonable assistant behavior. This does not necessarily mean the model failed to reason or that the chain was not used. It may mean the model treats the explicit answer as the final authoritative statement.

The paper should discuss this distinction. The issue is not necessarily that the model is “irrational,” but that corruption studies may be measuring answer-readout behavior rather than step-level computation.

### 4.2 Faithfulness is not identical to output dependence

A chain can be unfaithful in multiple ways:

- the model may produce the correct answer for reasons unrelated to the chain,
- the model may follow the chain only superficially,
- the model may generate a plausible rationale after deciding the answer,
- the model may rely on a final answer statement instead of recomputing.

The paper primarily addresses the last case. It should avoid implying that its protocol fully resolves CoT faithfulness.

### 4.3 The “generation/consumption dissociation” is interesting but needs stronger evidence

The idea that generation is step-causal while consumption is answer-text-driven is compelling. However, the current evidence for generation-time step-causality is thin. The paper should either strengthen this with detailed experiments or present it as a hypothesis.

---

## 5. Presentation and Organization Issues

### 5.1 The structure is confusing

The paper introduces “Core Experiment 1: Format Ablation,” but the main format-ablation results appear later, after the factorial experiment. The factorial section also contains a subsection titled “Format Ablation: Results and Mechanism.” This makes the narrative hard to follow.

A cleaner structure would be:

1. Introduction and claim.
2. Problem formulation.
3. Core Experiment 1: within-dataset format ablation.
4. Core Experiment 2: reasoning × answer-line factorial.
5. Core Experiment 3: conflicting-answer override.
6. Core Experiment 4: relocation/placement controls.
7. Generation-time probe, if central.
8. Protocol recommendation.
9. Limitations.

The current order jumps between protocol proposal, experiments, and analysis.

### 5.2 Too many macros and internal experiment identifiers

The LaTeX preamble contains a large number of macros and comments referring to internal experiment IDs such as EXP-27D, EXP-28A, EXP-29, EXP-36, EXP-37. These should be cleaned before submission. They make the source feel like a working draft rather than a polished manuscript.

### 5.3 The abstract is too number-dense

The abstract contains many numerical claims: 19×, 3B, N=300, 2×2, 3B/8B, 7B, ≤0.02, five families, N=500, 14B, 32B, ECR < 5%, etc. This makes it hard to see the main message.

A stronger abstract would state:

- the problem,
- the confound,
- the key causal evidence,
- the practical recommendation.

The detailed numbers can be moved to the main text.

### 5.4 The related work is too brief

The related work should more carefully situate the paper relative to:

- CoT faithfulness,
- corruption and truncation probes,
- process reward models,
- sycophancy,
- recency/lost-in-the-middle effects,
- instruction following,
- answer extraction biases.

The bibliography includes sycophancy references, but they are not clearly used in the text.

---

## 6. Specific Technical and LaTeX Issues

### 6.1 Anonymity / double-blind risk

The reproducibility section includes:

```latex
\url{https://github.com/Gpgabriel25/CoTRationalizattion}
```

This link contains a username and may reveal author identity. If the venue is double-blind, this should be removed or replaced with an anonymous archive link. As written, this is a serious concern.

### 6.2 Natbib / citation commands

The preamble comments mention loading `natbib` explicitly, but I do not see an explicit:

```latex
\usepackage[numbers]{natbib}
```

or similar. The manuscript uses `\citep` and `\citet`. If the class does not load `natbib` internally, these commands may fail or produce incorrect citations.

### 6.3 Style-file comment mismatch

The comment says:

```latex
% Load neurips style without natbib ...
```

but the package is:

```latex
\usepackage{iclr2027_conference}
```

This should be cleaned up to avoid confusion.

### 6.4 Duplicate `\appendix`

The manuscript calls `\appendix` more than once. This is not necessarily fatal, but it should be cleaned.

### 6.5 Figures may not compile as-is

The manuscript includes:

- `figures/fig_protocol_schematic.pdf`
- `figures/fig_scale_conditioning_summary.pdf`
- `figures/fig_fw_scale.pdf`

The review cannot verify whether these files exist or are correctly referenced. The authors should ensure all figure paths are correct and all figures are cited in the text.

### 6.6 Bibliography inconsistencies

Some bibliography entries have inconsistent years or venues. For example, the `wang2022` entry lists the year as 2022 but says ICLR 2023. The authors should check all bibliography entries for consistency.

### 6.7 Unused or excessive macros

There are many macros for results. This can be useful for updating numbers, but the current preamble is extremely long and includes many experiments that are not clearly central. For submission, the authors should simplify the source and avoid exposing internal development comments.

---

## 7. Detailed Section-by-Section Comments

### Abstract

- Too dense. Reduce the number of numerical claims.
- Clarify that the strongest evidence applies to explicit terminal answer statements in consumption settings.
- Avoid implying that all corruption studies are invalid.
- The sentence beginning “A within-dataset format ablation removes only the answer statement...” is long and hard to parse.

### Introduction

- The central claim is clear, but the phrase “detect where the answer text appears, not where computation occurs” is too absolute. A better version would be “can primarily detect…” or “may conflate…”
- The contributions list is useful, but contribution (iv) about generation/consumption dissociation is not sufficiently supported in the main text.
- Figure 1 is a good idea, but the numbers need to match the main table.

### Related Work

- Expand discussion of prior corruption studies.
- Explain exactly how this paper differs from Lanham et al., Turpin et al., and Pfau et al.
- Discuss recency bias and answer-extraction bias.
- If sycophancy is relevant, cite it explicitly; otherwise remove the unused references.

### Problem Formulation

- Define “suffix,” “prefix,” and “middle” operationally. How are chain steps divided?
- Define `f(q,c)` precisely. Is the model asked to continue, answer, or verify?
- Define question-only accuracy and followed-wrong rate formally.
- State the exact hypothesis tests.

### Experimental Setup

- Provide the exact prompt templates.
- Define “strong-suffix.”
- Explain how corrupted steps are generated.
- Provide examples of corrupted chains.
- Explain how answer extraction works.
- Clarify whether extraction is regex-based, parser-based, or model-based.
- State whether the same extraction method is used for all tasks.
- Clarify what “thinking mode” means for Qwen3.

### Core Experiment 1: Format Ablation

- Move the main results directly after this section.
- Use a clean primary table with matched examples and identical N.
- Clarify the difference between “stripped” and “neutral-stripped.”
- Explain why removing the answer statement sometimes improves baseline accuracy.
- Report confidence intervals for the format × position interaction.

### Core Experiment 2: Factorial Design

- This is one of the strongest parts of the paper. Present it more prominently.
- Add formal interaction analysis.
- Include examples of Condition C: wrong reasoning + correct answer. Are the chains obviously inconsistent? If yes, discuss why the model still follows the answer line.
- Report confidence intervals for each cell.
- Clarify whether the same examples are used across all four cells.

### Three-Prerequisite Protocol

- Add answer-line ablation/relocation as a prerequisite.
- Distinguish prerequisites from recommended interventions.
- The protocol should explicitly say: if an answer line is present, test whether removing/relocating it changes the positional conclusion.

### Conflicting-Answer Experiment

- This is informative but should be clearly separated from corruption studies.
- Report strict and magnitude-corrected extraction side by side for affected models.
- Define how wrong answers are chosen. Are they sign flips, off-by-one, random, or plausible alternatives?
- Clarify whether the wrong answer is always numerically close to the correct one.
- Discuss whether the model may be performing template completion rather than reasoning failure.

### Answer-Placement Controls

- The relocation experiment is valuable. It should be promoted to a core experiment.
- Replicate across more than one model if possible.
- The prefix/context-header result is strong but currently appears somewhat buried.

### Generation-Time Evidence

- Either develop this into a full section or reduce its prominence.
- Define ECR.
- Explain how “early” is defined.
- Show examples.
- Discuss limitations.

### Analysis / Implications

- The analysis section is too brief. It should synthesize the evidence and clearly separate supported claims from speculation.
- Discuss alternative mechanisms: recency, attention to final tokens, instruction following, template completion, extraction bias.
- Discuss implications for process reward models more carefully.

### Limitations

- Expand this section. Current limitations include:
  - limited tasks,
  - explicit-answer formats,
  - greedy decoding only,
  - custom corruption operations,
  - extraction choices,
  - heterogeneous protocols,
  - limited mechanistic interpretation,
  - potential prompt sensitivity.

### Reproducibility

- Remove or anonymize the GitHub link if under double-blind review.
- Include exact prompts and data-construction scripts in supplementary material.
- Provide raw per-example predictions if possible.

---

## 8. Questions for the Authors

1. What exact prompt templates were used for standard-chain, question-only, conflicting-chain, stripped, and relocated conditions?

2. How were prefix/middle/suffix regions defined? Were chains split by sentences, steps, tokens, or newline-separated lines?

3. How many GSM8K chains contain the exact pattern “The answer is [number]”? What fraction of the evaluation set does the stripped-format manipulation apply to?

4. How were wrong answers in the conflicting-chain condition generated? Were they always close to the correct answer? Could they ever be equal after magnitude correction?

5. For Qwen 2.5-7B, why should magnitude-corrected FW be treated as the primary metric rather than strict exact-match FW?

6. How does the answer extractor handle negative signs, units, commas, fractions, and boxed answers?

7. What is the formal definition of ECR? How is “early” determined?

8. Were any prompt variants tested? If not, can the authors at least discuss prompt sensitivity as a limitation?

9. How were the commonsense examples constructed? Were they checked for unambiguous answers?

10. For the factorial design, are the wrong-reasoning chains semantically inconsistent with the correct answer line? If so, does the model appear to detect the inconsistency?

11. Why does the neutral placeholder sometimes increase accuracy relative to the original format?

12. How should we interpret cases where suffix corruption improves accuracy? Does that indicate the suffix was actively harmful, or that the placeholder changes the model’s behavior?

13. What is the evidence that the effect is not simply due to answer extraction favoring the last numeric token?

14. How do the results change under sampling or non-zero temperature?

15. Can the authors provide a single primary table containing only protocol-uniform results with matched N and extraction policy?

---

## 9. Recommended Revisions

### Essential revisions

1. **Remove or anonymize the GitHub link.**  
   This is critical for double-blind compliance.

2. **Narrow the claims.**  
   Frame the contribution as applying to explicit-answer-line consumption settings, not all CoT corruption studies.

3. **Reorganize the paper around the four core experiments.**  
   Present each experiment with design, results, and limitations in one place.

4. **Create one primary evidence table.**  
   It should include matched models, matched examples, sample size, protocol version, extraction policy, baseline accuracy, QO accuracy, positional deltas, and confidence intervals.

5. **Add exact prompts and examples.**  
   This is necessary for reproducibility and for evaluating format sensitivity.

6. **Make answer-line ablation/relocation an explicit protocol prerequisite.**  
   The current three prerequisites do not fully capture the paper’s central insight.

7. **Show strict and corrected extraction side by side where relevant.**  
   Especially for Qwen 2.5-7B.

8. **Reduce the number of protocols in the main text.**  
   Move secondary variants to the appendix and label them clearly.

9. **Tone down claims about prior work.**  
   Say that prior conclusions may be confounded and should be re-evaluated, not that they are definitively artifacts.

10. **Expand the generation-time section or remove the claim from the abstract.**

### Suggested additional analyses

1. Logistic regression or mixed-effects model for the 2×2 factorial design.

2. Interaction test for format × suffix corruption in the format ablation.

3. Discordant-pair tables for key paired comparisons.

4. Prompt sensitivity check with at least one alternative phrasing.

5. Sampling check with non-zero temperature for the conflicting-answer condition.

6. Analysis of answer extraction bias: does the extractor preferentially select the final numeric token?

7. Ablation of answer-line wording: “The answer is X” vs. “Final answer: X” vs. “Therefore X” vs. neutral suffix.

8. More relocation controls: wrong answer in middle, prefix, suffix, and post-question context.

---

## 10. Minor Issues

- The abstract contains the phrase “our evidence is strongest for chains ending in an explicit terminal answer statement,” which is somewhat redundant.
- Several tables use bolding inconsistently.
- Some footnotes are overly dense and would be better integrated into the main text.
- The phrase “extraction-invariant” should be used carefully; CC accuracy may be invariant, but FW is not always invariant to extraction policy.
- The appendix title “Slice Development Narrative” reads like internal lab notes. It should be polished or shortened.
- The term “FW-QO” appears in a figure caption but should be defined clearly in the main text.
- Some claims use “often” or “systematically” without specifying the conditions under which they hold.
- The paper should avoid internal comments such as “update when experiment completes” in the final source.

---

## 11. Suggested Qualitative Scores

These are informal, but they reflect my current impression:

- **Novelty / contribution:** 3.5/5  
  The core idea is useful and likely valuable to the community.

- **Soundness:** 2.5/5  
  The experiments are extensive, but inconsistencies, extraction choices, and overclaims weaken confidence.

- **Clarity / presentation:** 2/5  
  The manuscript is currently disorganized and difficult to follow.

- **Significance:** 3/5  
  If cleaned up, the finding could influence how CoT faithfulness evaluations are designed.

- **Overall:** Borderline reject / major revision in current form.  
  With substantial revision, this could become a solid contribution.

---

## Final Recommendation

The paper has a strong core idea and a large amount of experimental work. The central observation—that explicit terminal answer statements can dominate corruption-based positional sensitivity—is important and should be communicated to the community.

However, the current manuscript is not ready for acceptance. It needs:

- a much cleaner structure,
- narrower and more precise claims,
- consistent primary evidence,
- better statistical reporting,
- exact prompts and examples,
- a revised protocol that explicitly includes answer-line controls,
- and removal of the non-anonymous repository link.

If the authors make these changes, the paper could become a meaningful methodological contribution. As it stands, I would recommend a major revision and would currently lean toward borderline reject.