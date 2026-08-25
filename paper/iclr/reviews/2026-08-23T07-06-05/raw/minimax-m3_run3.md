# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK ITEMS

- **Anonymity**: Pass. Authors listed as "Anonymous authors"; no self-identifying content in main text or references (third-person citation used).
- **AI use statement**: Present at end of main text. Pass.
- **Style file**: Uses `iclr2027_conference`. Cannot fully verify rendering without compilation, but the package declaration is correct.
- **Page limit**: Cannot verify exact page count from LaTeX source alone, but the main-text body appears consistent with the 9-page limit. Multiple appendix sections follow as expected.

No desk-reject risks identified.

---

## 1) Core Thesis & Significance

The paper claims that corruption-style evaluations of chain-of-thought (CoT) faithfulness contain a previously underappreciated confound: when chains end with explicit terminal answer statements (the dominant benchmark format), positional corruption sensitivity tracks *where the answer text is placed* rather than *where computation occurs*. The authors propose and validate a three-prerequisite protocol (question-only control, format characterization, all-position sweep) as a methodological standard.

**Is the problem relevant?** Yes. CoT corruption studies (Lanham 2023, Turpin 2023, Pfau 2024, and PRM work such as Lightman 2023) are a foundational empirical tool; a documented confound that affects positional conclusions is methodologically consequential.

**Is the contribution component-level or integration-level?** Integration-level. The individual ingredients (conflicting-answer experiments, prefix/middle/suffix sweeps, format ablations) exist in prior work, but the systematic isolation of *answer placement* as the driver — via orthogonal factorial design, within-dataset format ablation, and cross-scale gradient — is a non-trivial synthesis.

**Summarizability**: Yes — a reviewer could state the contribution in one sentence: format controls change the qualitative positional conclusions of CoT corruption studies.

---

## 2) Technical Soundness

### Strengths
- **Within-subject design** for the central format ablation: same examples, same model, only the answer statement removed. This is the right experimental choice.
- **Pre-registered inferential hierarchy** (H1/H2/H3) and explicit acknowledgment that H3 is diagnostic after H1/H2.
- **Sign-negation artifact handling**: The paper correctly notes that the Qwen-7B and Mistral-7B sign-flipping is a generation quirk and demonstrates that the CC=0.00 conclusion is invariant to extraction policy.
- **Counterbalanced placement experiment** with neutral-filler control correctly separates "answer-text content" from "end-of-chain recency" — a strong design.

### Issues

**(a) Significant concern (decision-relevant but fixable)**: The headline 19× collapse number refers to Qwen 2.5-3B only ($N{=}300$). Cross-scale generalization is uneven: the paper concedes that at 14B the override *attenuates* and at 32B both override and format-determination approach zero. The paper handles this honestly but it slightly weakens the universality of the protocol recommendation. The recommendation itself ("remains advisable at every scale where explicit-answer-line formats are used") is appropriately scoped.

**(b) Significant concern**: The abstract claim "CC accuracy drops to ≤0.02 across five architecture families ($N{=}500$, extraction-invariant)" is **inaccurate**. Inspection of Table~\ref{tab:conflicting} shows:
- Phi-3-mini (3.8B): CC = 0.00 ✓
- Qwen 2.5-7B: CC = 0.00 ✓
- Mistral-7B: CC = 0.02 ✓
- DeepSeek-R1-Distill-7B: CC = 0.02 ✓

That's four families, not five, and the DeepSeek-distill shares its base architecture with Qwen-2.5-7B (both Qwen). At Qwen3-8B, CC = 0.27 (not ≤0.02); at Phi-4 14B, CC = 0.39; at Qwen3-14B, CC = 0.52. The 7B-tier result is real and important, but the abstract overclaims generalization. This is a **clear factual misrepresentation** that should be corrected before camera-ready.

**(c) Typical limitation**: The paper acknowledges that mechanism remains undetermined (instruction-following vs. template completion vs. recency-weighted readout). For a methodological paper this is acceptable, but the analytical section (§5) could be sharper about which mechanism each experiment rules in/out.

**(d) Typical limitation**: The protocol-uniform vs. heterogeneous-protocol conditioning logic (§14B vs. Phi-4-14B) is somewhat convoluted. The paper eventually sorts this out (Phi-4-14B is the load-bearing 14B evidence), but the path to that conclusion involves several asides that dilute clarity.

---

## 3) Empirical Rigor

**Sample sizes**: Mixed but defensible. N=300 for the headline format ablation, N=500 for the primary conflicting-answer experiment, N=200-1000 for cross-scale replications. N=60 for hard-v3 is on the small side and acknowledged.

**Statistical methodology**: Appropriate — exact paired sign tests for primary comparisons, bootstrap 95% CIs (2000 resamples) for accuracy differences. The pre-registered hierarchy is a clear strength.

**Baselines**: Question-only controls are consistently reported and used as both a prerequisite check and a denominator for the FW–QO gap analysis. The 32B conditioning on QO=0 examples is a thoughtful robustness check.

**Trade-offs quantified**: The paper reports accuracy, FW rate, and signed deltas across positions. The cross-scale gradient (3B→7B→14B→32B) is a particularly valuable contribution.

**Overclaiming check**: 
- The headline 19× claim is correctly scoped to a specific cell (Qwen-3B, $N{=}300$).
- The abstract's "five architecture families at 7B" is **inaccurate** as noted above.
- The framing "we identify a previously undocumented format confound" is supportable but somewhat bold given that Lanham 2023 and others have noted related phenomena; the *systematic isolation* is novel.

---

## 4) Competitive Realism Check (Calibrated)

Relative to typical ICLR 2026 accepted work:
- **Methodological rigor**: At or above poster-tier norm. Multiple converging experiments, pre-registration, cross-architecture replication, honest limitations.
- **Novelty**: Solid but not paradigm-shifting. The format-confound framing is intuitive in retrospect; the value is in systematic demonstration.
- **Actionable deliverable**: The three-prerequisite protocol is concrete and could be cited by future CoT faithfulness work. This is a non-trivial community contribution.
- **Cross-scale evidence**: The dissociation between override (attenuates at 14B+) and format-determination (persists at 14B, attenuates by 32B) is a memorable mechanistic finding.

A reasonable reviewer would likely score this 5-7. The paper would survive a typical ICLR review process and could appear as a poster or low-end oral.

---

## 5) Weakest Link Analysis

**The single issue most likely to flip accept/reject**: The abstract's overclaim about "five architecture families" at 7B. While the underlying 7B result is strong, the precise claim is wrong by inspection of the paper's own table. If a reviewer focuses on this, they may downgrade for what looks like careless writing. However, this is **easily fixable** by tightening the abstract — change "five" to "four" or restrict to actual 7B families (Phi, Qwen, Mistral, DeepSeek-distill).

If the abstract is corrected, the paper is **decision-stable** — it should remain at clear-accept.

The second-weakest link is mechanism: the paper doesn't separate instruction-following from template-completion from recency-weighting. But this is honestly acknowledged and is **typical** for accepted ICLR papers that propose methodological frameworks.

---

## 6) Convergence Test (Minimal-Change Threshold)

**If no further changes**: This paper has a strong but not overwhelming case. With the abstract overclaim unresolved, a critical reviewer might score it 4-5. With the correction, it should comfortably clear the bar.

**Minimal change to push over threshold**:
1. Correct the abstract to accurately state the 7B family count (or scope the claim to "across the 7B-tier architectures tested").
2. Add a brief paragraph in §5 explicitly listing which mechanisms are ruled in/out by which experiments (e.g., the prefix-relocation experiment rules out pure recency; the commonsense replication rules out digit-matching).
3. (Optional) Reduce forward references in §4 to declutter presentation.

Editorial tightening will not change the score; the abstract correction is the most decision-relevant minimal change.

---

## 7) Structural Sharpness & Scope Control

**Is the paper centered on one dominant contribution?** Mostly yes — the format-confound story is the spine. However:

**Content that strengthens the core argument**:
- §4 (Format Ablation) — the within-subject design is the cleanest evidence.
- §5 (Factorial) — orthogonal evidence for answer-text dominance.
- §6 (Conflicting-Answer) — clean causal test.
- §7 (Placement Controls) — separates content from position.
- §9 (Prior reanalysis) — concrete demonstration that the confound affects published-style conclusions.

**Content that is neutral**:
- §8 (Generation probes) — bounds interpretation but isn't load-bearing.
- Self-generated chain experiment (§app) — addresses a reasonable objection; valuable but could be tightened.

**Content that introduces new attack surface**:
- The extensive 14B/32B scale discussion (§app) involves conditional logic and counterarguments that, while honest, open multiple lines of reviewer questioning that the main text doesn't fully settle.
- The Qwen3 within-generation scale gradient (8B→14B) adds another data point but introduces yet another protocol variant.

**Recommendation**: The paper would benefit from a tighter discussion of mechanism in §5 and a more careful scoping of the 14B/32B scale claims. The protocol recommendation is appropriate as stated; the experiments supporting it are sufficient.

---

## 8) ICLR Formal Scores

- **Soundness (1-4)**: **3**. Claims are generally well-supported; the pre-registered hierarchy and extraction-robustness analyses are strong. The abstract overclaim and uneven cross-scale generalization are the main concerns but not fatal.

- **Presentation (1-4)**: **3**. The paper is well-organized and reproducible. The abstract overclaim, the heavy footnote usage in tables, and the somewhat convoluted 14B discussion reduce clarity in places. Adequate figures and tables.

- **Contribution (1-4)**: **3**. Genuine new knowledge: a systematic isolation of a confound, a concrete protocol proposal, and a cross-scale mechanistic gradient. The components exist in prior work; the integration is the contribution. Not field-shifting but clearly above-bar.

- **Significance (1-4)**: **3**. The paper is likely to be cited by future CoT faithfulness work as a methodological warning. The community will benefit from the protocol recommendation. Not a "memorable finding" in the sense of paradigm-shifting, but a useful methodological clarification.

- **Overall (1-10)**: **6**. This is a clear-accept paper: solid methodology, converging evidence, actionable deliverable, honest limitations. The abstract overclaim is the only issue that would push it toward borderline; correcting it secures the 6 and possibly approaches 7 with stronger mechanism discussion.

- **Confidence (1-5)**: **4**. Confident in the assessment; the experiments are well-described and the contribution is clearly above the poster-tier mean.

---

## 9) Final Recommendation (Venue-Calibrated)

**Recommendation: Accept (Borderline Oral / Strong Poster) — Score 6**

**Justification**: This is a methodologically rigorous paper that identifies a real confound in widely-used CoT evaluation protocols, demonstrates it with converging evidence across architectures and scales, and proposes an actionable solution. The contribution is integration-level rather than paradigm-shifting, but the experimental discipline (pre-registration, cross-architecture replication, extraction robustness, scale gradient) places it comfortably above the ICLR poster mean. The abstract overclaim about "five architecture families" should be corrected, and a tighter mechanism discussion would strengthen the paper, but these are addressable in revision.