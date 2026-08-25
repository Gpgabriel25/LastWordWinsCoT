# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ DESK-REJECT RISK (Flagged First, Separate from Scientific Score)

1. **Anonymity violation (critical).** The Reproducibility section contains a non-anonymous repository link: `\url{https://github.com/Gpgabriel25/CoTRationalizattion}`. The username `Gpgabriel25` is author-identifying, and the repo name itself appears to leak an earlier project title. Under ICLR 2027 policy this is a strict desk-reject trigger regardless of scientific merit. This must be replaced with an anonymized link (e.g., Anonymous GitHub) before any review of content is meaningful.
2. **Infrastructure-identifying comment.** The macro block contains `Phase 1 completed Apr 20 2026, TPU v5litepod-64`. LaTeX comments don't render in the PDF, so this is not itself a violation, but it signals that identifying metadata may exist elsewhere in the compiled artifact; the authors should scrub the compiled PDF and any supplementary files.
3. **Page limit.** Main-text length cannot be exactly verified from source alone, but the main body (through Conclusion) is long and dense and plausibly approaches or exceeds 9 pages once Tables 1–3 and figures are laid out. This needs verification against the compiled PDF.
4. **AI use statement.** Present. ✓
5. **Style files.** `iclr2027_conference` is loaded. ✓ (Cannot verify the file itself is unmodified.)

## 1) Core Thesis & Significance

The paper argues that corruption-based CoT faithfulness studies (Lanham et al., Turpin et al., Pfau et al.) are confounded: when chains end in explicit terminal answer statements ("The answer is X"), positional corruption sensitivity tracks *answer-text placement* rather than computation. A within-dataset ablation (removing only the answer line) collapses suffix sensitivity ~19× at 3B; conflicting-answer experiments show near-total override at 3B–8B across five families, attenuating at 14B and near-zero at 32B. A three-prerequisite protocol (question-only control, format characterization, all-position sweep) is proposed.

The problem is practically relevant — corruption studies are indeed a standard faithfulness tool. Novelty is **component-level**: the phenomenon that models defer to explicit answer text is adjacent to well-known results on unfaithful explanations (Turpin et al.) and sycophancy, but the systematic isolation of the confound, the scale gradient, and the factorization (reasoning × answer-line) are genuinely new as an integrated package. A reviewer can summarize the contribution unambiguously.

## 2) Technical Soundness

**Well-supported:** The within-dataset format ablation is the cleanest evidence — same model, same examples, only the answer sentence removed, suffix Δ −0.760 → −0.040. The 2×2 factorial (A≈C ≫ B>D) is a nice orthogonal demonstration. The counterbalanced placement + neutral-filler control (suffix FW 0.39 → 0.00 with content-free suffix) correctly separates content from recency. The self-generated chain experiment rules out the provenance objection. The scale gradient is documented with protocol-uniform subsets, and the QO-conditioning check at 32B is a careful touch.

**Genuine concerns:**

- **(b) Significant concern — magnitude-correction headline numbers.** The 7B "FW = 1.00" result depends on a magnitude correction for a "sign-negation artifact" (raw FW = 0.30). The authors handle this reasonably — CC accuracy = 0.00 under both extraction policies, and they designate the extraction-invariant endpoint as primary — but a sign-negation artifact affecting 67/69 SC errors at 7B is a strange, under-explained phenomenon, and a skeptical reviewer will wonder whether the extraction pipeline itself is buggy. The appendix treatment is adequate but this deserved a main-text sanity demonstration (e.g., qualitative examples of the artifact).
- **(b) Significant concern — "published-style protocol" framing.** The claim to demonstrate that a Lanham et al.-style protocol "produces qualitatively different positional conclusions under format control" rests on a re-implementation without the original code, data, or models (acknowledged in a footnote). What is actually shown is that *the authors' own corruption protocol* on Qwen-2.5-3B flips conclusions. This does not establish that any published paper's specific conclusion is an artifact — Lanham et al. used different models, early-answering probes, and multiple datasets. The current framing is defensible but sits at the edge of overclaiming; softening "published-style" implications or adding one genuine external replication would fix it.
- **(c) Typical limitation — heterogeneous protocols.** Sample sizes range from 60 to 1,000, dataset versions (GSM8K-v1 vs v2) and formats (strong-suffix vs standard) vary across rows of the same tables. The authors are aware (they designate "protocol-uniform" decision-critical subsets), and the key claims survive on the uniform subsets, but the sprawling macro zoo (60+ result macros) makes independent verification laborious.
- **(c) Typical limitation — mechanism unidentified.** Instruction-following vs. template completion vs. recency-weighted readout is explicitly left open. Fine for a behavioral confound paper, and the base-model comparison (FW higher without RLHF) is a genuinely informative data point here.
- **(c) Baseline-drop caveat in neutral-stripped 7B.** Neutral-stripped 7B baseline collapses to 0.273, making the suffix "inversion" (+0.117) hard to interpret; the authors correctly label it directional and lean on the within-stable subset. Handled honestly.

No fatal flaws. The core causal claim (answer placement drives positional sensitivity in explicit-answer-line formats) is supported by at least three independent experimental designs.

## 3) Empirical Rigor

Substantial. Nine model–family configurations across 3B–32B, three task types (GSM8K, MATH, commonsense), paired exact tests, bootstrap CIs, pre-specified endpoint hierarchy (H1/H2/H3), Bonferroni-aware labeling, greedy decoding. The breadth of controls exceeds most accepted ICLR behavioral papers: filler-variant robustness, counterbalanced placement, neutral-content suffix control, self-generated chains, base-vs-instruct, distillation probe, cross-format (MATH original vs stripped).

Trade-offs are quantified (accuracy vs. position, FW vs. QO, scale vs. override). Overclaiming check: the abstract's scale claim ("strongest at 3B–7B, attenuates at 14B, approaches zero at 32B") is accurately hedged and matches the data. The one place where language exceeds evidence is the "published-style protocol" framing noted above. The Hard-v3 slice (N=60, hand-designed) appears only in appendices and does not carry the main claims — appropriate.

## 4) Competitive Realism Check

Relative to accepted ICLR papers in the CoT-faithfulness space: the experimental substance here (number of controls, scale sweep, pre-specification) is above the poster mean. The weaknesses — incremental conceptual novelty over the unfaithfulness/sycophancy literature, sprawling presentation, heterogeneous protocols, and the magnitude-correction wrinkle — are within acceptance variance. The likely reviewer split: one reviewer says "this is obviously true — of course models read the answer line" (novelty skepticism); another credits the clean isolation and the actionable protocol. Two reasonable reviewers scoring ≥5 is plausible but not guaranteed; a third landing at 4 on novelty grounds is equally plausible.

## 5) Weakest Link Analysis

The single issue most likely to flip the decision is **perceived novelty/obviousness**: whether reviewers view "positional sensitivity in corruption studies tracks the explicit answer line" as a surprising, decision-relevant finding or as an expected consequence of known answer-copying behavior. This is partially addressable in revision by (i) sharper positioning against Turpin et al. / Lanham et al. (what specifically did prior work miss?), and (ii) strengthening the external-validity claim about real published protocols. The desk-reject anonymity item dominates everything else operationally but is trivially fixable.

## 6) Convergence Test

If submitted as-is: **desk-rejected** on the GitHub link. Setting that aside and evaluating content alone: I estimate roughly 45–55% acceptance — genuinely borderline, hinging on reviewer priors about novelty. Minimal changes that push it over: (1) one clean demonstration on an actual published corruption pipeline (or explicit, prominent scoping of the claim to the authors' re-implementation); (2) tightening the main text around the three core experiments (ablation, factorial, conflicting-answer) and moving scale-gradient detail to the appendix; (3) main-text qualitative examples of the sign-negation artifact. All are evidence/framing changes, not editorial polish.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (the format confound + protocol), but it is buried under an overlong experimental tail.

- **(a) Strengthens core:** format ablation (Fig. 1), 2×2 factorial, conflicting-answer table, counterbalanced placement with neutral-filler control, self-generated chains, base-vs-instruct.
- **(b) Neutral:** MATH cross-format replication, commonsense replication, filler robustness — fine as appendix material.
- **(c) Introduces attack surface:** the Hard-v3 "slice development narrative" (documents iterative piloting, adds nothing to the argument); the duplicated "Distillation analysis" and "Base model comparison" subsections (each appears twice, once as a forward-pointer "summary" and once in full — verbatim duplication signals rushed assembly); the distillation single-pair comparison itself, which conflates scale with training distribution and invites criticism while delivering little.

Recommended scope reductions: delete the slice-development narrative and the duplicate summary paragraphs; cut the exploratory distillation claim or reduce it to two sentences; consolidate Tables 2 and the conflicting-answer table into one scale-organized table. Also fix the broken `\multirow{3}{*}` spanning five rows in Table 2, and remove the second `\appendix` command.

## 8) ICLR Formal Scores

- **Soundness (1–4): 3.** Core causal claim is supported by converging experimental designs with appropriate paired statistics; deductions for the magnitude-correction dependence of the headline 7B FW number and heterogeneous protocols across pooled tables.
- **Presentation (1–4): 2.** Dense, sprawling, with verbatim-duplicated appendix subsections, a broken multirow, 60+ result macros, and a main text that obscures a clean three-experiment story under scale-gradient detail. Reproducibility materials are promised but the link is non-anonymous.
- **Contribution (1–4): 3.** A real, previously undocumented-as-such confound with a usable protocol; incremental relative to the unfaithful-explanations literature but the isolation and factorization are novel in combination.
- **Significance (1–4): 2.** The protocol is sensible but lightweight (QO checks are already good practice); impact is a modest corrective to corruption-study methodology rather than a finding that changes how the community builds systems. Unlikely to be widely shared beyond the faithfulness subcommunity.
- **Overall (1–10): 5.** Solid poster-tier methodological negative result with strong controls and an honest scale gradient, held back by incremental conceptual novelty, messy presentation, and one borderline overclaim about prior work. (Desk-reject item tracked separately above.)
- **Confidence (1–5): 3.** Figures referenced via `\includegraphics` were not available for inspection, and exact page count could not be verified; the numeric macro ecosystem was spot-checked rather than exhaustively audited.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5) — conditional on fixing the anonymity violation, which as-is is a desk-reject.**

The core finding is real, multiply-confirmed, and methodologically useful, and the experimental rigor exceeds the typical accepted poster in this area. But the contribution sits close to known answer-copying/unfaithfulness results, the presentation needs substantial consolidation, and the claim about published protocols slightly outruns the evidence. With the GitHub link anonymized and the main text tightened around its three core experiments, this is a reasonable ICLR poster; without sharper novelty positioning against Lanham/Turpin, a novelty-skeptical reviewer panel could push it to 4.