# Review: *The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies*

## ⚠ DESK-REJECT RISK

- **Anonymity violation:** The Reproducibility section contains a non-anonymized GitHub URL: `https://github.com/Gpgabriel25/CoTRationalizattion`. The username is likely author-identifying and violates ICLR 2027 anonymity requirements. This must be replaced with an anonymized link or removed before submission.
- **AI use statement:** Present.
- **Page limit:** I cannot reliably count pages from the LaTeX source; authors should verify the main text is ≤9 pages at submission.
- **Style files:** The manuscript uses `iclr2027_conference`; no obvious style-file violation.

---

## 1) Core Thesis & Significance

The paper argues that corruption studies of chain-of-thought (CoT) faithfulness are systematically confounded when chains end in an explicit terminal answer statement: positional sensitivity tracks **where the answer text appears** rather than where reasoning computation occurs. The main evidence is a within-dataset format ablation removing only the final answer line, plus conflicting-answer and answer-relocation experiments. The authors also propose a three-prerequisite protocol for future corruption studies.

The problem is practically relevant: corruption-based probes are widely used to interpret CoT faithfulness, and the claimed confound would affect many existing evaluations. The contribution is primarily **methodological and integration-level**: several individual phenomena—recency, instruction-following, sensitivity to final answer strings—are already known, but the paper combines them into a focused critique of corruption protocols and provides experimental controls.

The contribution is easy to summarize unambiguously, which helps the paper’s reception.

---

## 2) Technical Soundness

The main format-ablation result for Qwen 2.5-3B is clean and directly supports the central claim: removing only the terminal answer statement reduces suffix corruption sensitivity from approximately \( -0.76 \) to \( -0.04 \), a roughly \( 19\times \) collapse. The answer-relocation control is also well designed and strengthens the causal interpretation: the same wrong answer in a prefix header produces much lower follow-wrong than the same wrong answer in the final suffix position.

However, several issues temper the strength of the technical claims.

**(a) Fatal flaws:**  
I do not see a clean fatal flaw in the central 3B format-ablation result.

**(b) Significant concerns:**

1. **The 7B format-ablation evidence is confounded by a large baseline drop.**  
   For Qwen 2.5-7B, GSM8K-v1 baseline accuracy is \(0.606\), but GSM8K-neutral-stripped baseline is \(0.273\). That is a 33-point accuracy drop caused by the format manipulation itself. The full-sample inversion from suffix sensitivity \(-0.643\) to \(+0.117\) is therefore hard to interpret causally: the neutral placeholder appears to suppress accuracy, and corrupting that placeholder can improve accuracy. The authors acknowledge this with a “baseline-drop caveat,” but the stronger within-stable \(N=76\) comparison is small and secondary. This weakens the cross-scale robustness claim.

2. **The abstract overstates the conflicting-answer result.**  
   The abstract claims that “at 7B, CC accuracy drops to \(\leq 0.02\) across five architecture families.” The provided tables do not clearly support “five architecture families at 7B.” At 7B, I see Qwen 2.5-7B, Mistral-7B, and DeepSeek-R1-7B with CC accuracy \(0.00\)–\(0.02\). Qwen3-8B has CC accuracy \(0.270\), not \(\leq 0.02\). Either the claim needs to be reworded to refer to a smaller set, or the family count is incorrect.

3. **Generation-time ECR claim is under-supported in the main text.**  
   The paper states that generation-time probes show answers are not early-determined, with ECR \(<5\%\), but the main text provides no table or detailed method for this result. Since the authors use it to bound their interpretation (“generation is step-causal”), it should be visible in the main paper rather than only in an appendix.

**(c) Typical limitations:**

- Behavioral experiments alone cannot fully separate instruction-following, recency, and template-completion mechanisms. The authors acknowledge this.
- The sign-negation artifact in Qwen 2.5-7B and Mistral-7B complicates strict-accuracy comparisons, although the primary CC-accuracy zero result is extraction-invariant.
- No sampling-temperature robustness; the authors acknowledge this.
- Question-only accuracy is not reported uniformly for all rows, despite the proposed protocol requiring it.

Overall, the core methodological point is technically plausible and supported by the cleanest experiments, but some abstract-level claims are stronger than the presented evidence.

---

## 3) Empirical Rigor

The empirical breadth is substantially above average. The paper includes:

- Format ablation on GSM8K and MATH.
- A \(2\times2\) reasoning \(\times\) answer-line factorial.
- Conflicting-answer experiments across several model families and scales.
- Answer-relocation controls.
- Self-generated-chain controls.
- Commonsense reasoning replication.
- Filler robustness analysis.
- A re-analysis of a published-style corruption protocol.

The baselines are mostly appropriate: standard-chain, conflicting-chain, and question-only conditions provide useful comparisons. The use of paired statistical tests and bootstrap intervals is reasonable.

The main trade-off quantified is scale dependence: answer-text override is strong at 3B–7B, attenuates at 14B, and nearly disappears at 32B. This is valuable and more nuanced than a blanket claim.

The strongest overclaim is the abstract’s “five architecture families at 7B” statement, which does not match the visible tables. There is also some rhetorical pressure toward the conclusion that the protocol is necessary at all scales, while the 32B evidence suggests the direct format-determination effect may vanish. The authors are appropriately cautious in some places, but the abstract should be tightened.

---

## 4) Competitive Realism Check

Compared with typical accepted ICLR papers, this manuscript has a clear, relevant methodological finding and unusually broad empirical coverage. The core format ablation is well controlled and directly tests the proposed mechanism. Even though the finding is not deeply surprising—models often follow explicit final answers—the systematic demonstration and concrete protocol make it useful to the faithfulness-evaluation community.

The weaknesses are within acceptance variance, but they are not negligible. The 7B baseline-drop caveat and the abstract overcount are likely to draw reviewer criticism. Still, I believe at least two reasonable reviewers would likely assign \(\geq 5\) if the anonymity issue were fixed and the overclaims were corrected.

---

## 5) Weakest Link Analysis

The single scientific issue most likely to flip accept/reject is the **7B format-ablation interpretability**. The clean 3B result supports the core claim, but the 7B neutral-stripped format causes a large baseline drop, making the full-sample inversion difficult to interpret. A skeptical reviewer could argue that the 7B result is not a clean demonstration of answer-placement sensitivity but rather an artifact of a broken neutral placeholder format.

This is **addressable in revision**: the authors could use a less destructive placeholder, restrict the 7B claim to the within-stable subset with full transparency, or add a matched experiment that preserves baseline accuracy. It is unlikely to overturn the main 3B finding, but it affects the strength of the cross-scale generalization.

The **anonymity violation** is a separate and more immediate issue: if not fixed, the paper may be desk-rejected before scientific review.

---

## 6) Convergence Test

If the authors made **no further changes**, the paper likely has **less than 50% acceptance probability at ICLR**, mainly because the non-anonymized GitHub link could trigger desk rejection. Scientifically, the paper might be near the poster acceptance threshold, but the abstract overclaim and 7B baseline-drop issue create real reviewer friction.

**Minimal changes to push scientific acceptance probability over 50%:**

1. Fix the anonymity violation: remove or anonymize the GitHub URL.
2. Replace “five architecture families at 7B” with a claim exactly supported by the tables.
3. Add a clear main-text description of the generation-time ECR experiment, including \(N\) and method.
4. Clarify the 7B format-ablation interpretation: either show a matched baseline-stable variant or explicitly downgrade the 7B full-sample inversion to corroborative only.

These are primarily evidence- and presentation-adjacent changes rather than new experiments.

---

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution: format confounding in corruption studies. That is a strength.

Content that **strengthens** the core argument:

- The 3B GSM8K format ablation.
- The \(2\times2\) factorial.
- Conflicting-answer extraction-invariance analysis.
- Answer-relocation control.

Content that is **neutral**:

- Many extended replications in the appendix.
- Some scale-gradient discussions that are interesting but not central.

Content that introduces **new attack surface**:

- The 7B neutral-stripped baseline-drop comparison.
- The unsupported “five architecture families” wording.
- The generation-time ECR claim without main-text details.
- Some scale-gradient interpretations at 32B where the effect disappears.

**Recommendation:** Reduce the prominence of the 7B neutral-stripped full-sample inversion unless a cleaner matched comparison is available. Keep the 3B ablation and the conflicting-answer design as the primary evidence. Move the generation-time ECR details into the main text or remove that claim from the abstract/introduction.

---

## 8) ICLR Formal Scores

- **Soundness (1–4):** 3. The central 3B evidence is sound, and the conflict/relocation controls are well designed. However, the 7B format ablation has a major baseline-drop confound, and the abstract overstates the conflicting-answer family count.
- **Presentation (1–4):** 2. The paper is dense and sometimes internally inconsistent. Critical caveats are buried in table footnotes or appendices. The abstract claim does not match the visible tables.
- **Contribution (1–4):** 3. The paper provides a useful methodological reframing and a concrete protocol. It is not deeply novel in mechanism, but the experimental isolation is valuable.
- **Significance (1–4):** 3. Faithfulness and process-supervision researchers would likely benefit from the proposed controls. The finding is memorable and actionable, though not field-shaping.
- **Overall (1–10):** 5. This is a solid poster-tier methodological contribution with clear evidence for its main claim, but it has presentation/overclaim issues and one key cross-scale comparison is confounded. With desk-reject compliance fixed and claims tightened, it could become a clear accept.
- **Confidence (1–5):** 3. I am fairly confident in the scientific assessment, but I have not fully verified all appendix-level claims or page counts.

---

## 9) Final Recommendation

**Borderline Accept (5)**, conditioned on fixing the anonymity violation and tightening the abstract claims. The core finding is real, practically relevant, and supported by strong controlled experiments at 3B; however, the paper is currently at risk both from a desk-reject compliance issue and from overclaimed or confounded cross-scale evidence. Under ICLR dynamics, this is best treated as a poster-quality paper that needs a careful revision pass rather than a strong accept in its present form.