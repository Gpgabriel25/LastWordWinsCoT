# Review of "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠️ Desk-Reject Risk Items

**Anonymity violation (mandatory flag):** The Reproducibility section contains a non-anonymous GitHub URL: `\url{https://github.com/Gpgabriel25/CoTRationalizattion}`. The username `Gpgabriel25` directly identifies the author. Per ICLR 2027 anonymization policy, this is strictly enforced and must be removed or replaced with an anonymous link prior to review. Also note the section header `Slice Development Narrative` and versioned phase names (`phase0_position_control_v1` etc.) suggest an internal repository structure that may further compromise anonymity if the GitHub is public.

---

## 1) Core Thesis & Significance

The paper identifies a systematic format confound in chain-of-thought (CoT) corruption studies: when evaluation chains end with explicit terminal answer statements (the dominant format in GSM8K and similar benchmarks), positional corruption sensitivity tracks **where the answer text appears in the chain**, not where computation occurs. The authors propose a three-prerequisite protocol — question-only control, format characterization, all-position sweep — as a minimal standard for corruption-based faithfulness evaluation.

This is a **methodological contribution** to an active subfield (CoT faithfulness / process supervision). The problem is practically relevant because corruption studies are the primary empirical tool used by papers like Lanham et al. (2023), Turpin et al. (2023), and Pfau et al. (2024), and process reward models (Lightman et al. 2023) inherit these protocols. The novelty is primarily integration-level (synthesizing format ablation, factorial design, conflicting-answer override, and answer-relocation as a coherent confound story), not a new phenomenon. A reviewer can summarize the contribution unambiguously: suffix sensitivity in GSM8K is largely an answer-text artifact, removable by stripping the terminal answer statement.

---

## 2) Technical Soundness

The core empirical claims are well-supported by converging evidence:

- **Within-dataset format ablation** (Qwen 2.5-3B, GSM8K-v1 vs. GSM8K-stripped-v1, N=300): Suffix sensitivity collapses from Δ=−0.760 to Δ=−0.040 (≈19×). This is the strongest single piece of evidence and uses a clean within-subject design.
- **2×2 factorial** crossing reasoning correctness with answer-line content at 3B and 8B cleanly separates the two variables and shows answer-text dominance.
- **Conflicting-answer experiments** are extraction-invariant (CC accuracy ≈ 0 at 7B across five families) — a strength that sidesteps the sign-negation artifact in the FW metric.
- **Answer-relocation control** (prefix header vs. suffix): ΔFW = 0.570 reduction when wrong answer moves from suffix to prefix header. This is the cleanest mechanistic test.
- **Counterbalanced placement** with neutral-filler control (FW = 0/100) establishes that suffix override requires answer-text content, not end-of-chain position.

**Genuine methodological gaps** (none fatal):

- **(a) Significant concern:** The Qwen-7B and Mistral-7B SC/CT accuracy values reported in the appendix (raw 0.655/0.320 for Qwen-7B; 0.780 for Mistral) are far below the model class's expected GSM8K accuracy. This is attributed to a sign-negation artifact (the model produces −x instead of x) which the magnitude correction resolves (SBSCACC=0.99, SBCTACC=0.99). However, the artifact's origin (described as "instructional priming from the strong-suffix conflicting chain format") is asserted rather than diagnosed, and reviewers may wonder whether other artifacts contaminate these results. The extraction-invariance of CC accuracy partially addresses this concern.
- **(b) Significant concern:** The 32B "near-zero override" claim relies on a single model (Qwen-2.5-32B) and a single N=100 sample. The QO-conditioned analysis (FW ≈ 0.014 on QO=0 subset) is reassuring, but a single 32B run is thin evidence for a strong scale-gradient claim that is repeatedly invoked.
- **(c) Typical limitation:** The mechanism is not identified — instruction-following vs. template completion vs. recency-weighted readout remain open. The paper honestly acknowledges this.
- **(c) Typical limitation:** Many reported effects are "directional" rather than confirmatory (e.g., 7B within-stable, N=300 neutral-stripped suffix Δ=+0.117, p<10⁻⁵ but framed as directional under baseline-drop caveat). The hedging is appropriate but means the scale claim rests on the Phi-4 14B and Qwen3 14B replications.

---

## 3) Empirical Rigor

**Strengths:**
- Cross-architecture: Qwen (2.5/3), Phi (3-mini, 4), Mistral, DeepSeek-R1-Distill.
- Cross-scale: 3B → 7B → 14B → 32B with documented gradient.
- Cross-task: GSM8K (arithmetic), MATH, commonsense (5 domains).
- Cross-setting: consumption of pre-written chains + self-generated chains (SG-CC statistically indistinguishable from pre-written, ruling out provenance objection).
- Generation-time probes (ECR < 5%) bound interpretation.
- Pre-specified hypothesis hierarchy (H1/H2/H3) with stated inferential discipline.
- Statistical tests: paired sign tests for primary endpoints; bootstrap CIs; Bonferroni-aware reporting.

**Weaknesses:**
- Sample sizes vary (60 to 1000). The 60-example Hard-v3 is the smallest, and the QO prerequisite is borderline (p=0.180) on that slice.
- Many experiments use N=100; while the effect sizes are large enough to compensate, a single confirmatory run at N≥500 across all primary endpoints would strengthen claims.
- Some experiments are reported as "preliminary" or "exploratory" (distillation analysis, base model comparison) — these are appropriately caveated but indicate that the strongest claims come from a subset of the experiments.
- The 2×2 factorial cells at 3B use N=300/cell (good); the 8B replication uses N=150/cell (acceptable).

**Overclaiming check:**
- The title's "The Last Word Often Wins" is confident but appropriate given the evidence.
- "The effect is strongest at 3B-7B, attenuates at 14B, and approaches zero at 32B" — this scale-gradient claim is well-supported by the data presented.
- The protocol is recommended "for every scale where explicit-answer-line formats are used" — appropriately bounded.
- No claims clearly exceed the evidence base; some claims are appropriately hedged as directional.

---

## 4) Competitive Realism Check

Compared to typical accepted ICLR papers:
- The empirical breadth (cross-architecture, cross-scale, cross-task) is above-average for a methodology paper.
- The pre-specified design with stated hypothesis hierarchy is a strength.
- The protocol proposal is concrete and actionable.
- The findings are not "landmark" — the confound may be unsurprising in hindsight (suffix sensitivity collapses when the answer is removed), but the systematic isolation of the confound and the protocol standardization are useful.
- The presentation is dense and verbose in places; this is below the median for accepted ICLR papers in clarity.

Two reasonable reviewers would likely score this ≥5 (Accept/Poster). The contribution is real but bounded; the scope limitations are explicit. This is in the poster tier, not oral tier.

---

## 5) Weakest Link Analysis

**The single issue most likely to flip accept/reject:**

The **scope limitation** — primary claims target explicit-answer-line CoT formats, and the mechanism is not identified. The paper is honest about this, but a reviewer may argue that the finding reduces to "if you remove the explicit answer statement, the model can't read the answer from the chain suffix" — which is a reasonable framing but perhaps less surprising than the paper's framing suggests. The counterargument is the 19× magnitude and the cross-architecture replication, which establish the confound as systematic rather than incidental.

**Is the weakest link addressable in revision?** Mostly yes:
- The GitHub link must be fixed (desk-reject risk).
- The sign-negation artifact in 7B experiments needs cleaner diagnosis.
- The 32B single-run evidence should ideally be replicated (one additional 32B model, e.g., Llama-3-70B or Qwen-72B, would strengthen the scale claim).
- The presentation can be tightened (currently the appendix is ~50% longer than the main text in information density).

**Is the weakest link fundamental?** No — the core finding (format confound in corruption studies) is robust regardless of mechanism.

**Unlikely to change the outcome:** The scope limitation is inherent to the question; further mechanism identification would strengthen but not change the accept decision.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If the authors made no further changes, does this have ≥50% acceptance chance at ICLR?**

Borderline yes (≈50-55%). The core contribution is solid and the evidence is converging, but the GitHub anonymity violation will likely trigger a desk-reject on its own, regardless of scientific merit.

**Minimal change to push over the threshold:**
1. **Mandatory:** Remove the identifying GitHub URL from the Reproducibility section.
2. **Strongly recommended:** Replicate the 32B scale gradient on at least one additional model family (e.g., Llama-3-70B or Mistral-Large).
3. **Recommended:** Tighten the main text — the current draft repeats many experimental results between main text and appendix. The main text should be ~30% shorter with cleaner narrative flow.
4. **Recommended:** Add a brief mechanistic discussion (even speculative) that frames the three candidate mechanisms (instruction-following, template completion, recency-weighted readout) against the evidence, since the "mechanism remains open" framing is unsatisfying after extensive experiments.

These are editorial/experimental changes that should not require re-doing the core work.

---

## 7) Structural Sharpness & Scope Control

The paper has **one dominant contribution** (the format confound) and a **secondary methodological deliverable** (the three-prerequisite protocol). It is reasonably focused but overextended in places.

**Content that strengthens the core argument:**
- Format ablation (Sec. 4, Table ablation)
- 2×2 factorial (Sec. 5)
- Conflicting-answer direct override (Sec. 7)
- Answer-relocation to prefix header (Sec. 8)
- Generation-time probes (Sec. 8)

**Content that is neutral:**
- Commonsense replication (Sec. 11) — useful but adds evidence for an already-established effect
- Self-generated chain experiment — useful for ruling out the consumption objection
- Counterbalanced placement — strong mechanistic test

**Content that introduces new attack surface:**
- Distillation analysis ("preliminary," conflates scale with training distribution) — could be cut without weakening the paper
- Base model comparison — could be cut
- MATH replication — useful but adds bulk

**Specific scope reductions that increase acceptance probability:**
1. Remove the GitHub URL (mandatory).
2. Cut the "Slice Development Narrative" appendix entirely (reveals process, doesn't strengthen claims).
3. Compress the multiple 14B/32B scale-gradient paragraphs into a single coherent section.
4. Move all "preliminary/exploratory" results (distillation, base model) to appendix or cut.
5. Consolidate the three 7B sign-negation discussions into one appendix subsection.

---

## 8) ICLR Formal Scores

**Soundness (3/4):** Main claims are well-supported by converging cross-architecture, cross-scale, and cross-task evidence; the within-subject format ablation is a clean causal test. Some concerns with the 7B sign-negation artifact diagnosis and the 32B single-run evidence.

**Presentation (2/4):** The paper is dense and verbose; main text and appendix overlap substantially in reporting experimental results. The macros at the top suggest an iteratively-built draft with some redundancy. Tables and figures are informative. The structure follows standard ICLR format.

**Contribution (3/4):** Novel integration-level methodological contribution: identifies a confound, isolates it via multiple orthogonal designs, and proposes an actionable protocol. The finding is bounded by explicit-answer-line formats but is well-supported within that scope.

**Significance (3/4):** Relevant to an active subfield (CoT faithfulness / process supervision). The three-prerequisite protocol is concrete and could be adopted as a community standard. However, scope is bounded and the finding may be unsurprising in hindsight.

**Overall (5/10):** Solid, well-evidenced methodological contribution at the poster tier. Meets the ICLR acceptance bar but does not rise to oral tier due to bounded scope, somewhat verbose presentation, and the desk-reject anonymity violation.

**Confidence (4/5):** Confident in the assessment; ICLR scoring conventions are well-calibrated for this type of work.

---

## 9) Final Recommendation

**Recommendation: Borderline Accept (5)**

This paper provides a well-evidenced methodological contribution to CoT faithfulness research: the format confound is real, the evidence is converging across architectures and scales, and the proposed protocol is concrete and actionable. The main limitations are bounded scope (explicit-answer-line formats), incomplete mechanism identification, and verbose presentation.

**However, the GitHub anonymity violation in the Reproducibility section must be addressed before the paper can be fairly evaluated at the program committee level — this is a desk-reject risk regardless of scientific merit.** Assuming this is fixed, the paper sits comfortably at the poster tier with a real methodological contribution, well-executed controlled experiments, and honest scope limitation. A clearer mechanistic framing and tighter presentation would push this into the 6-7 range; the current draft sits at 5.

---

## Summary

**Pros:** Converging cross-architecture/cross-scale evidence; clean within-subject format ablation; extraction-invariant conflicting-answer design; answer-relocation and counterbalanced placement controls establish mechanism; self-generated chain experiment rules out provenance objection; honest about scope and limitations.

**Cons:** Anonymity violation (GitHub link); verbose presentation with main text/appendix overlap; 7B sign-negation artifact diagnosis is asserted rather than tested; 32B single-run evidence for the scale-gradient claim; mechanism remains open; some "directional" hedging on key results.

**Decision:** Borderline Accept (5) — recommend revision to address anonymity, tighten presentation, and ideally replicate 32B scale finding on a second model family.