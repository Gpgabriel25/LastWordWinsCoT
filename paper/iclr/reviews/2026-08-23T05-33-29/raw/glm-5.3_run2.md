# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

**Desk-reject compliance check:** No anonymity violations detected in the manuscript text (author block is anonymized; no repo links; AI-use statement present; ICLR 2027 style file appears to be used). The source contains non-compiling comments with internal experiment IDs/dates (e.g., "TPU v5litepod-64") — not identity-revealing, but authors should strip these. Page count cannot be verified from the source; the main text is dense and appears near the 9-page boundary — authors should verify compliance.

---

## 1) Core Thesis & Significance

The paper argues that CoT corruption studies conflate *answer-text placement* with *computation*: when chains end with an explicit "The answer is X" statement, corrupting the suffix overwrites the answer rather than disrupting reasoning, so positional sensitivity profiles track format, not computational structure. The evidence is a four-pronged causal battery: (i) a within-dataset format ablation (removing only the answer statement collapses suffix sensitivity ~19× at 3B), (ii) a 2×2 factorial crossing reasoning correctness with answer-line content (A≈C≫B>D), (iii) conflicting-answer override experiments across families and scales, and (iv) answer-relocation/counterbalance controls, plus a proposed three-prerequisite protocol.

The problem is practically relevant: corruption-style analyses genuinely are used to make claims about step-level causal structure, and if the central finding holds, a class of published positional conclusions is uninterpretable without format controls. The contribution is integration-level (a confound isolated via a battery of controls) rather than a new method or theory, but it is crisply summarizable — a reviewer can state the claim in one sentence, and the 19× collapse and A≈C≫B>D factorial are memorable. Novelty is moderate rather than high: the ingredients (sycophancy/anchoring to stated answers, recency effects, CoT unfaithfulness) are individually known, and once stated, the confound is intuitive. The paper's value is in *isolating and quantifying* it with unusually thorough controls.

## 2) Technical Soundness

The experimental logic is sound and the design is genuinely strong: within-subject format ablation, factorial decomposition, extraction-invariance checks, neutral-filler controls distinguishing content from recency, counterbalanced placement, base-model controls for the instruction-tuning confound, and self-generated-chain controls for the provenance objection. The sign-negation artifact at 7B is disclosed and shown to not affect the primary endpoint (CC accuracy = 0 under both extraction policies). The pre-specified endpoint hierarchy (H1/H2/H3) is above-average statistical hygiene.

Issues, classified:

**(a) Fatal flaws:** None that I can identify. The core 3B–8B claims are well-supported.

**(b) Significant concerns (decision-relevant but fixable):**
- **The abstract's headline count does not match the evidence.** "At 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500)" — from Table 3, models with CC ≤0.02 are Phi-3-mini (3.8B, N=200), Qwen-7B (N=200), Mistral-7B (N=500), DeepSeek-R1-7B (N=100): four families, mixed scales, mixed N. This claim as stated is inaccurate and must be corrected.
- **The 7B format-ablation replication is messy.** Qwen 2.5-7B on neutral-stripped format has baseline 0.273 (vs. 0.99 in other 7B runs), and suffix corruption *improves* accuracy (+0.117). The headline 7B number is a conditioned "within-stable" subsample (N=76). The authors are transparent, but the clean format-ablation result is at 3B (and reasonably at 8B, Δ=−0.027); the 7B row leans on rescue analyses. The paper should say this plainly rather than citing "9.3× attenuation" in the protocol section as if it were unqualified.
- **Scale-attenuation claims aggregate heterogeneous protocols.** The 14B within-family point is non-significant (p=0.384) and the significant 14B evidence comes from a different family (Phi-4, N=100) under a different protocol branch; the 32B point is a single model, N=100, with QO=0.30 (the QO-conditioning check is good, but N=70 conditioned). The monotone-gradient narrative is directionally plausible but stitched together. The abstract's scope qualification helps, but the body sometimes presents the gradient as "established."
- **Unreconciled numbers for the same construct.** Factorial B-cell (3B: acc 0.40, fw 0.56, N=300) vs. conflicting-chain Qwen-3B (acc 0.28, fw 0.63, N=500) — same nominal condition, different values, no explanation of the protocol difference in the main text.
- **"Generation is step-causal (ECR < 5%)" is under-supported in the main text.** ECR is never defined, no method, no table, no figures in the main body — yet it is contribution (iv) and a load-bearing part of the "generation/consumption dissociation" conclusion. Either define and support it properly or demote it.
- **The "Application to Prior Work" section overstates.** The Lanham et al. (2023) re-analysis is a *style* replication on different data and models. Lanham et al.'s primary paradigms were truncation and fact-editing rather than step corruption-and-reconsumption; the footnote partially discloses this, but the section title and framing ("The original conclusion... is an artifact") imply a re-analysis of published results that was not performed.

**(c) Typical limitations:** Greedy decoding only; single prompt template; GSM8K-heavy evidence with MATH/commonsense replications; behavioral (not mechanistic) evidence, acknowledged by the authors.

## 3) Empirical Rigor

Experiments are more than sufficient for the core claim. The control battery — extraction robustness (Table 8), multi-filler (App. C.3), counterbalanced placement with a neutral-filler suffix control (0/100 follow-wrong — this is a particularly clean content-vs-position disentanglement), base-model comparison, self-generated chains, commonsense text-answer replication — exceeds what I typically see in accepted ICLR papers on faithfulness. Question-only controls are reported everywhere, and the QO-conditioning analysis for the 32B model addresses the competence-confound objection directly.

Overclaiming check: beyond the "five families" count above, the factorial claim "answer-text dominance is not attenuated at larger scale" generalizes from 3B→8B only (fine as stated, but it sits in some tension with the override-attenuation story between 8B and 14B in the conflicting experiments; a sentence reconciling these would help). The related-work characterization of the cited literature is loose in places (e.g., Pfau et al. is about filler tokens/hidden computation, not step corruption). These are framing imprecisions, not misrepresentations of the core contribution.

## 4) Competitive Realism Check

Relative to accepted ICLR posters (mean 5.35): the experimental substance here is above average — many accepted papers in this area have a single model, a single benchmark, and no extraction/position/provenance controls. The weaknesses (organizational chaos, claim-aggregation sloppiness, moderate novelty) are worse than average on presentation but within acceptance variance on substance. I would expect at least two reasonable reviewers to score ≥5; a third skeptical reviewer might press on novelty ("isn't this obvious once stated?"), but the 19× collapse, the factorial, and the neutral-filler control give the paper a concrete answer to that objection. The paper does not need to be dominant SOTA at anything — it needs to demonstrate a confound, and it does.

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is **presentation/claim-aggregation**: the section structure is broken (Core Experiment 1's results appear as §6.3 under Experiment 2; Core Experiment 3 is a subsection of the protocol section; §5 is a stub), tables mix protocols/scales/Ns without a unified summary, and the abstract's "five families" claim is not verifiable from Table 3. A skeptical reader can read this as a lab notebook rather than a paper, and that impression could flip a borderline reviewer to reject on clarity grounds. This is **addressable in revision** (restructuring + one unified protocol-uniform table + corrected claims) and is not fundamental. The weakest *experimental* link — the 7B neutral-stripped ablation — is supported by the clean 8B replication and does not, by itself, threaten the core claim.

## 6) Convergence Test

- **If unchanged: does it have ≥50% acceptance chance?** Roughly at the threshold — I would estimate slightly above 50%, carried by the experimental battery and the actionable protocol, dragged down by the disorganization.
- **Minimal change to push it clearly over:** (1) restructure the main text so the four core experiments are sequential, self-contained sections; (2) fix the "five architecture families / N=500" claim and reconcile the B-cell vs. CC discrepancies; (3) define ECR and either properly report the generation-time probe or remove contribution (iv); (4) retitle/reframe §8.2 as a "protocol demonstration" rather than a re-analysis of prior work. These are mostly presentation-and-claims fixes, but they are evidence-integrity fixes, not prose polish.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution (the format confound) and the four core experiments all **strengthen** it. However, the main text carries too much secondary material: the distillation analysis (explicitly exploratory), the base-model comparison, the commonsense ablation, and the Qwen3-generation gradient could all live in the appendix with one-line main-text pointers — they currently add attack surface (heterogeneous Ns, protocol branches, non-significant within-family comparisons) without being load-bearing. The teaser figure duplicates the first row of Table 2 and should be cut or merged. A single "protocol-uniform primary evidence" table (which the appendix gestures at) should replace the current mixed Table 3 in the main text. Recommended scope reduction: four core experiments + protocol + one unified summary table in ~8 pages; everything else to the appendix.

## 8) ICLR Formal Scores

- **Soundness (3/4):** Multi-pronged causal design with unusually thorough controls and transparent artifact handling; docked for claim/evidence mismatches (family count, unreconciled condition numbers, thin ECR support).
- **Presentation (2/4):** Readable at the sentence level but structurally broken: misplaced sections, stub sections, duplicated content, footnote-dense tables with mixed protocols, and an undefined key metric (ECR).
- **Contribution (3/4):** A crisply isolated, previously undocumented-in-this-form confound plus an actionable protocol; novelty is moderate (a methodological correction, with individually known ingredients).
- **Significance (3/4):** Anyone running corruption-based faithfulness analyses should cite and adopt the controls; the protocol has real adoption potential. Not a field-shaping result.
- **Overall (6/10):** Clear accept at poster tier. The experimental substance is comfortably above the accepted-poster mean; the presentation and claim-aggregation problems are real but addressable and do not undermine the core finding. This is at the lower end of 6.
- **Confidence (4/5):** I read the full manuscript including appendices and checked internal consistency of the main tables; I may have missed details in figures referenced but not fully specified, and I cannot verify page count or the supplementary code.

## 9) Final Recommendation

**Accept (6).** This is a methodologically valuable, experimentally thorough demonstration of a genuine confound in a widely used evaluation paradigm, with a concrete deliverable (the three-prerequisite protocol) and a control battery above the norm for accepted work at this venue. Acceptance is contingent in practice on the authors fixing factual claim aggregation (the "five families" count, ECR definition, prior-work framing) and restructuring the main text; none of the required changes touch the core evidence, which I find sound.