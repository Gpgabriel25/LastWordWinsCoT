# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## Desk-Reject Compliance Check

- **Anonymity**: ✅ Clean. "Anonymous authors, Paper under double-blind review"; no repo links, no acknowledgments, prior work cited in third person. (LaTeX source comments contain internal experiment IDs and infrastructure details, e.g., "TPU v5litepod-64", but these are non-rendering comments and do not appear in the compiled document.)
- **Page limit**: ⚠ **Cannot verify** from source. My estimate of the main-text content (Sections 1–10 + tables + three figures) is 9.5–10.5 pages, i.e., plausibly over the 9-page submission limit. Authors should verify; several appendix-resident results (scale gradient, relocation controls) look like main-text material competing for the same budget.
- **AI use statement**: ✅ Present.
- **Style files**: ✅ Uses `iclr2027_conference`. (Note: `\documentclass{article}` with the style package matches template usage.)

---

## 1) Core Thesis & Significance

The paper argues that corruption studies — the dominant tool for measuring CoT faithfulness — are confounded when chains end with explicit terminal answer statements: positional "importance" tracks where the answer text sits, not where computation happens. The flagship evidence is a within-dataset format ablation (removing only "The answer is X" collapses suffix sensitivity ~19× at 3B), reinforced by a 2×2 factorial (correct answer line + corrupted reasoning yields 0.95–0.987 accuracy), conflicting-answer override tests across ~10 models, and answer-relocation controls. The deliverable is a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is practically relevant: corruption-style analyses underpin faithfulness claims and process-reward-model credit assignment. Novelty is component-level but crisp — the *specific* isolation of answer placement as the driver of positional sensitivity, with a matched-examples within-dataset ablation, goes beyond the (semi-folkloric) observation that models copy the last stated answer. The contribution is unambiguously summarizable. One framing caveat: the paper's own data show the confound is strongest at 3B–14B and largely vanishes at 32B, while the studies being critiqued (e.g., Lanham et al.) used frontier-scale models. The critique of *published* conclusions is therefore narrower than the title invites, though the protocol contribution stands for the open-model regime where most academic faithfulness work happens.

## 2) Technical Soundness

The core experimental logic is sound and the statistical hygiene is above average (pre-specified H1/H2/H3 hierarchy, exact paired tests, bootstrap CIs, explicit extraction-invariance checks, honest labeling of directional vs. confirmatory results). The handling of the sign-negation artifact (Appendix C) is exemplary — showing CC accuracy is 0.00 under both strict and magnitude-corrected extraction is exactly the right robustness move.

Issues, classified:

**(a) Fatal flaws**: None.

**(b) Significant concerns**:
1. **The ECR claim is unsupported in the visible paper.** The abstract, contribution (iv), and conclusion all assert "generation-time probes confirm answers are not early-determined (ECR < 5%)", yet ECR is never defined in the main text, and §"Generation-Time Evidence" is two sentences with no numbers, no design, no table. An abstract-level claim with zero in-text evidence is a real claims-vs-evidence gap, and it props up the paper's interpretive spine (the "generation/consumption dissociation"). Either move the evidence into the main text or cut the claim.
2. **Abstract counting error.** "CC accuracy drops to ≤ 0.02 across five architecture families (at 7B, N=500)" is not supported by Table 3: I count four models at ≤0.02 (Phi-3-mini, Qwen-7B, Mistral-7B, DeepSeek-R1-Distill-7B), spanning three architecture families (DeepSeek-Distill is Qwen-based). The claim is directionally supported but numerically wrong as stated; this dents confidence in the bookkeeping.
3. **Baseline instability under the stripping manipulation.** Removing the answer statement drops Qwen-7B's baseline 0.606→0.273 (flagged honestly, with a within-stable N=76 subset used instead) but *raises* Phi-3-mini's 0.34→0.90 — an inversion never discussed anywhere. When the manipulation itself shifts baseline by ±30–55 points in opposite directions across models, cross-format delta comparisons beyond the 3B flagship are on shaky ground. The 3B result (0.970→0.960) is clean and carries the paper.
4. **Region segmentation is never specified.** For a paper about positional corruption, how prefix/middle/suffix regions are defined (step counts? fractions? handling of short chains? what makes a step "eligible"?) is core methodology and is absent from the main text.
5. **Protocol/format proliferation with mixed extraction policies.** GSM8K-v1, v2, stripped, neutral-stripped, strong-suffix variants interact with strict vs. magnitude-corrected extraction differently across tables (e.g., Table 2's 7B baseline 0.606 vs. Table 3's SC 0.99 — reconcilable via the sign artifact, but only if the reader does the appendix archaeology). The paper gestures at "protocol-uniform" subsets, but the reader cannot easily audit which number came from which pipeline.
6. **The 14B attenuation evidence is cross-family assembled.** The within-family Qwen-14B test is non-significant (p=0.384); the load-bearing 14B point is Phi-4 (FW=0.30), which confounds scale with family. The Qwen3 8B→14B gradient (0.73→0.48) helps. The paper is transparent about this, but the "monotonically decreasing gradient ... is now established" language overstates what is a patchwork of N=100–200 runs.

**(c) Typical limitations**: greedy decoding only; single prompt template; no frontier-scale models; self-reported pre-specification without timestamped registration; exploratory distillation analysis (self-labeled as such — good).

## 3) Empirical Rigor

The experimental battery is the paper's strength and is well above typical ICLR poster fare: ~10 models across families and scales, a within-subject matched-examples ablation, a properly crossed factorial, relocation controls (FW 0.59 suffix → 0.02 prefix header, p<10⁻¹⁰), counterbalanced placement with a neutral-filler control (suffix FW 0.32 → 0.00 with content-free filler — this cleanly separates content from recency), a base-vs-instruct comparison ruling out RLHF as the driver (FW 0.90 vs. 0.59), and a self-generated-chain experiment ruling out chain provenance (FW 0.69 vs. 0.63). Trade-offs are quantified where relevant (baseline-drop caveats, QO-conditioning for the 32B result).

Overclaiming check: (i) the "five families" claim is factually wrong as stated (above); (ii) "we replicate the GSM8K corruption protocol of Lanham et al." should consistently carry the "published-*style*" qualifier — the re-implementation uses 100%-of-region corruption with operator swaps, not the original protocol, and the paper's own footnote admits this. The abstract's "published-style" phrasing is accurate; the section text occasionally slips into "the protocol of \citet{lanham2023}". The core headline numbers (19×, factorial ordering A≈C≫B>D, relocation effect) are correctly supported.

## 4) Competitive Realism Check

Against actual accepted ICLR papers: the controlled-ablation depth here exceeds most accepted empirical papers; many accepted posters have far weaker controls and far less honest statistics. The weaknesses (organization, one ghost claim, abstract bookkeeping) are worse than average in presentation but within acceptance variance in substance. At least two reasonable reviewers scoring ≥5: very likely — the factorial Condition C result (corrupted reasoning + correct answer → 0.95) and the neutral-filler counterbalancing result are the kind of clean, memorable demonstrations that anchor positive reviews. A third reviewer might dock for "isn't this obvious?" — but confound papers whose point is obvious-in-hindsight are a legitimate and citable genre (the paper's value is quantification and the protocol).

## 5) Weakest Link Analysis

The single issue most likely to flip the decision: **the ECR/generation-time claim**. It appears in the abstract, the contributions list, and the conclusion, yet has no visible supporting evidence. If a reviewer concludes that contribution (iv) is asserted rather than shown, trust in the rest of the claims erodes and the paper's interpretive framing (generation/consumption dissociation) loses its foundation. However, the confound result itself does not depend on it. Verdict: **addressable in revision** (add the ECR design and numbers to the main text, or cut the claim); unlikely to flip the decision alone given the strength of Experiments 1–4. The secondary risk — "does this matter at the scale where the critiqued studies ran?" — is partially fundamental to the framing but is honestly blunted by the paper's own scale-gradient reporting.

## 6) Convergence Test

- **No further changes**: ~50–60% acceptance probability. The substance clears the bar, but the ECR gap, the abstract counting error, and the disorganization give an adversarial reviewer enough surface to push to 4.
- **Minimal change to clear the threshold**: (1) add ECR definition, design, and numbers to the main text (or delete the claim everywhere); (2) fix the "five architecture families" claim; (3) state region-segmentation rules; (4) restructure so each core experiment's design and results are contiguous. These are evidence- and clarity-based changes, not editorial polish, and would make this a comfortable accept.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound + protocol), which is good. But the accreted-lab-notebook structure actively obscures it:

- **(a) Strengthens the core**: factorial table; relocation + counterbalancing + neutral-filler controls; self-generated-chain experiment; base-vs-instruct control. Notably, the counterbalancing and self-generation results (currently appendix) are among the strongest mechanism-isolating evidence and arguably deserve main-text placement over, e.g., the commonsense 7B extension.
- **(b) Neutral**: commonsense replication, Mistral third-family replication, detailed stats appendix.
- **(c) New attack surface**: the hard-v3 slice-development narrative (Appendix A) is legacy material with no main-text role — cut it; the Qwen3-generation gradient, distillation analysis, and 32B deep-dive add scale claims that invite the cross-family confound critique — compress into one protocol-uniform table with family and N columns; the 19× number is repeated ~six times across abstract/intro/figures/tables — once is enough.

Recommended scope reduction: merge all GSM8K variants into a single "protocol registry" table (variant × models × N × extraction policy), demote the distillation analysis to one sentence, and delete the slice-development narrative.

## 8) ICLR Formal Scores

- **Soundness (3/4)**: Core experiments are well-designed with careful, honest statistics and strong robustness checks; deductions for the unsupported ECR claim, the abstract's family-count error, and unspecified region segmentation.
- **Presentation (2/4)**: The central results are identifiable and the teaser figure is effective, but the organization is genuinely broken (Experiment 1's results live under Experiment 2's section; the protocol section is sandwiched between experiments), key acronyms (ECR, CT) go undefined, and GSM8K-variant bookkeeping is unauditable from the main text.
- **Contribution (3/4)**: A crisp, actionable methodological confound isolated with matched-examples controls; the three-prerequisite protocol is a concrete community deliverable. Not conceptually deep, but more than folklore — the factorial and neutral-filler results quantify the mechanism properly for the first time to my knowledge.
- **Significance (3/4)**: Likely to be cited by faithfulness and PRM evaluations that run on open models; the strongest effects are confined to ≤14B, and applicability to the frontier-scale studies named in the critique is unestablished, capping impact.
- **Overall (6/10)**: Clear accept. The experimental battery is comfortably above the poster mean in rigor and breadth; the gaps (ECR evidence, organization, abstract precision) are addressable without new experiments.
- **Confidence (4/5)**: Confident in the assessment of the presented evidence; I could not view the referenced figures (PDFs unavailable) and cannot verify compiled page count.

## 9) Final Recommendation

**Accept (6).** This is the kind of methodological confound paper ICLR does well: a clean within-dataset ablation, a properly crossed factorial, and a battery of mechanism-isolating controls (relocation, counterbalancing, neutral filler, base-vs-instruct, self-generated chains) that leave the central claim hard to dispute at 3B–14B. The paper needs its generation-time claim either substantiated or excised, its abstract arithmetic corrected, and a structural cleanup — all achievable in rebuttal/camera-ready — but the underlying evidence comfortably meets the acceptance bar.