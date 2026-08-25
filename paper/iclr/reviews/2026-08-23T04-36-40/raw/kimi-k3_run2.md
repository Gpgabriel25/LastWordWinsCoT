# Blind Peer Review — ICLR 2027

## ⚠ DESK-REJECT RISK ITEMS (checked first, separate from scientific score)

- **ANONYMITY VIOLATION (fatal):** The Reproducibility section contains a non-anonymous code link: `\url{https://github.com/Gpgabriel25/CoTRationalizattion}`. "Gpgabriel25" is a personal GitHub username and directly identifies an author. Under ICLR 2027's strict anonymity enforcement, this is a desk-reject item. It must be replaced with an anonymized repository (e.g., anonymous.4open.science) or removed.
- **Page limit:** Cannot be verified from the LaTeX source alone. The main text (through Conclusion) includes two figures and three tables and appears plausibly within 9 pages, but compilation is required to confirm.
- **AI use statement:** Present. ✓
- **Style files:** `\usepackage{iclr2027_conference}` is used; whether the file is unmodified cannot be verified from the source.

---

## 1) Core Thesis & Significance

The paper identifies a confound in corruption-based CoT faithfulness studies: for chains ending in explicit terminal answer statements ("The answer is X"), positional corruption sensitivity tracks *where the answer text appears* rather than *where computation occurs*. Evidence: a within-dataset format ablation (≈19× collapse of suffix sensitivity at 3B), a 2×2 reasoning×answer-line factorial, conflicting-answer override tests across ~9 models, answer-relocation and counterbalanced-placement controls, and a scale-gradient analysis (3B→32B). The deliverable is a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

The problem is practically relevant — corruption probes (Lanham et al., Turpin et al.) are widely used. Novelty is **integration/demonstration-level**: the underlying phenomenon (models defer to explicit answer text) will not surprise many researchers, but the systematic isolation, the within-dataset causal ablation, and the scale-dependent dissociation (override attenuates faster than format-determination) are new to my knowledge. A reviewer can summarize the contribution unambiguously, which is a strength.

## 2) Technical Soundness

The core causal logic is sound: the within-subject format ablation holds task, examples, and protocol constant while removing only the answer statement, and the relocation/counterbalanced-placement experiments cleanly separate position from content (FW drops 0.59→0.02 when the wrong answer moves to a context header; neutral filler at the suffix position yields FW=0). The pre-specified hypothesis hierarchy (H1 extraction-invariant CC accuracy primary) is methodologically commendable.

However, there are genuine methodological gaps:

- **(a) Extraction validity and the "magnitude correction" (significant concern, potentially decision-relevant).** The headline 7B FW numbers (1.00 for Qwen-7B, 0.98 for Mistral-7B) depend on counting sign-inverted outputs as matches. Under strict extraction FW is 0.30. The paper's defense is that H1 (CC accuracy = 0.00) is invariant, which is true and appropriately made primary — but a model systematically producing "−x" instead of "x" suggests a broken or adversarial prompt/extraction pipeline, not merely a "generation quirk." Raw outputs should be shown. FW=1.00 claims built on this correction are fragile.
- **(a→b) Unexplained baseline anomalies (significant concern).** Phi-3-mini scores 0.34 on GSM8K-v1 (published results are ~2× higher); Qwen-2.5-7B scores 0.606 on GSM8K (N=1000). Most troubling: Phi-3-mini's baseline jumps from 0.41 (stripped-v1) to 0.90 (neutral-stripped-v1) across two formats that differ only by a placeholder sentence. Wild baseline swings across near-identical formats raise measurement-pipeline concerns that the paper never addresses.
- **(b) Internal numeric inconsistencies (significant concern, fixable).** The teaser figure's stripped-format sub-table (baseline 1.000, suffix .950, Δ=−.050, N=100) contradicts its own caption (Δ=−0.040, N=300) and Table 2 (baseline 0.960, suffix 0.920). The 19× figure (−0.760→−0.040) comes from yet a third set of numbers. The suffix FW for Qwen-3B is 0.63 (Table 3, N=500) vs. 0.39 (counterbalanced placement, N=500) without reconciliation. Table 2's `\multirow` counts are wrong (5 rows under `\multirow{3}`).
- **(b) Cross-protocol mixing in the scale gradient (significant concern).** The headline gradient "FW≈1.00 (7B) → 0.30 (14B) → 0.01 (32B)" mixes the v2 strong-suffix protocol (7B, N=200) with v1 protocol-uniform runs (14B/32B, N=100). The paper itself defines a "protocol-uniform" primary evidence set (where 7B FW=0.59, not 1.00), then cites the cross-protocol gradient anyway, including the phrase "under matched conditions" for conditions that are not matched.
- **(c) Abstract overstatement (typical but worth fixing).** "At 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500)" — the table shows only three ~7B families at ≤0.02; Qwen3-8B is at 0.27, and only Mistral has N=500. The claim conflates scales and sample sizes.
- **(c) "Pre-specified" framing (typical limitation).** Appendix A honestly describes iterative slice development (easy→hard-v1→v2→v3), and leftover macro comments ("update when experiment completes," EXP-27 through EXP-37 numbering, dated TPU run notes) indicate opportunistic sequential experimentation. The transparency is good; the "four pre-specified experiments" framing in the abstract/intro overstates the design discipline.
- **(c) Generation-time evidence (typical limitation).** Contribution (iv) ("generation is step-causal, ECR<5%") receives three sentences in the main text with no numbers; the supporting macros never appear in the main text. As presented, this claim is not evaluable by a main-text reader.

## 3) Empirical Rigor

The experimental *coverage* is well above the ICLR mean: ~9 models across 5+ families, 3 benchmarks, sample sizes up to N=1000, paired exact tests, bootstrap CIs, a Bonferroni-aware policy, self-generated-chain controls (ruling out provenance artifacts), commonsense replication with text answers (ruling out digit-copying), base-vs-instruct comparison, and filler robustness. The relocation and counterbalanced-placement experiments are genuinely elegant controls that many accepted papers would lack.

Weaknesses: (i) no comparison against any alternative explanation beyond the three listed as open questions (instruction-following vs. template completion vs. recency) — the neutral-filler and relocation controls do address recency, which is good; (ii) the factorial's Condition C relies on the same extraction pipeline with the low-baseline anomalies noted above; (iii) single seed/temperature (greedy) only, acknowledged; (iv) the "published-style protocol re-analysis" replicates Lanham et al. without their code or data — appropriately hedged with footnotes, and I do not count this against the paper given the hedging.

Overclaiming check: the abstract's "five architecture families (N=500)" and "under matched conditions" (for the cross-protocol gradient) exceed the evidence as noted; the rest of the framing is commendably bounded ("our evidence is strongest for chains ending in an explicit terminal answer statement").

## 4) Competitive Realism Check (Calibrated)

Relative to the ICLR 2026 accept pool: this paper's *substance* — a clean, useful confound demonstration with a concrete adoptable protocol — is comfortably in poster territory. Methodological-caution papers with less thorough controls are accepted regularly. The phenomenon's attenuation at 32B limits frontier relevance but does not negate the contribution (small/mid-scale faithfulness studies are a large fraction of the literature).

The dragging factors are the presentation/data-consistency issues and extraction concerns, which are worse than the typical accepted paper but mostly fixable. Would two reasonable reviewers score ≥5? Likely yes — the core ablation and controls are convincing even to a skeptic — but a careful reviewer who cross-checks the figure/table numbers or probes the magnitude correction could land at 4. This is a genuine borderline-accept case.

## 5) Weakest Link Analysis

**Weakest link: measurement/extraction validity** — the combination of (i) the sign-negation magnitude correction driving FW from 0.30→1.00, (ii) unexplained baseline swings (Phi-3: 0.34 vs. 0.90 across near-identical formats), and (iii) unreconciled numbers across figure/tables/text. A skeptical reviewer can construct a coherent "the pipeline is noisy and the headline numbers are unstable" narrative from these.

Classification: **addressable in revision.** Release raw model outputs, reconcile every reported number against a single results artifact, justify or drop the magnitude correction (or re-derive conflicting answers to avoid negation), and explain the baseline anomalies. None of this requires new science. The anonymity violation is separately fatal but trivially fixable.

## 6) Convergence Test (Minimal-Change Threshold)

- As-is (scientific content, ignoring the desk-reject item): **~50% acceptance probability.** The contribution is real but the consistency/extraction issues create reviewer-variance that lands this exactly on the border.
- Minimal changes to push over threshold (evidence-based, in priority order): (1) reconcile all figure/table/text numbers and release raw outputs so FW claims are auditable; (2) explain or fix the anomalous baselines (Phi-3 0.34→0.90; Qwen-7B 0.606); (3) restrict the scale-gradient claim to the protocol-uniform subset the paper itself defines; (4) correct the abstract's "five families (N=500)" claim. These are revisions, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution (format confound + protocol), which is good. Content audit:

- **(a) Strengthens core:** format ablation, factorial, conflicting-answer tests, relocation control, counterbalanced placement, neutral-filler control, self-generated chains, base-model comparison.
- **(b) Neutral:** filler robustness, distillation probe (labeled exploratory, fine), MATH replication (has its own confusing macros — `MATHSTRIPsuffixFW=0.944` is never explained).
- **(c) Introduces attack surface:** the generation-time ECR claim (contribution iv) — asserted with essentially no main-text evidence, inviting a "claim unsupported" strike; the scale-gradient figures (two main-text/appendix figures devoted to a cross-protocol comparison the paper itself disqualifies); the slice-development narrative appendix (useful transparency, but highlights the gap with the "pre-specified" framing).

Recommended scope changes: either promote the generation-time probes to a real main-text section with numbers, or delete contribution (iv) and demote it to a footnote; consolidate the scale-gradient to protocol-uniform runs only. Also, ~12 of 17 bibliography entries are never cited in text (wang2022, ye2022, cobbe2021, uesato2022, kojima2022, madaan2022, merrill2023, saparov2023, goyal2024, baker2025, perez2023sycophancy, sharma2023sycophancy) — remove or cite them, and engage substantively with adjacent work on answer-copying/sycophancy rather than padding the list.

## 8) ICLR Formal Scores

- **Soundness: 2/4** — Core causal design is strong and H1 is extraction-invariant, but the magnitude-correction-dependent FW headlines, unexplained baseline anomalies, cross-protocol gradient, and unreconciled numbers collectively undermine confidence in the measurements as presented.
- **Presentation: 2/4** — Prose is clear, but the organization is a stitched lab notebook (subsection ordering errors, factorial section absorbing ablation results, multirow bugs, leftover macro comments), figure/table/text numbers disagree, and most references are uncited.
- **Contribution: 3/4** — A genuinely useful confound identification with strong controls and a concrete, adoptable protocol; the base phenomenon is intuitive, but the systematic isolation and scale dissociation are new.
- **Significance: 3/4** — Directly relevant to the active faithfulness/process-supervision community; the 19× collapse and the protocol are memorable and citable; impact bounded by attenuation at frontier scale.
- **Overall: 5/10** — Borderline accept. Substance meets the poster bar (5.35 mean), but measurement-consistency and extraction concerns keep it from a clear accept; all blocking issues are addressable in revision.
- **Confidence: 4/5** — I read the full manuscript including appendices and cross-checked the numbers; residual uncertainty only on compilation/page count.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5)** — with a mandatory note that the submission as written carries a **desk-reject-level anonymity violation** (non-anonymous GitHub username in the Reproducibility section) that must be fixed before anything else matters.

Scientifically, this is a solid methodological contribution with unusually thorough controls (relocation, counterbalancing, neutral fillers, self-generated chains) that would improve standard practice in CoT faithfulness evaluation — the kind of paper that gets cited in every subsequent corruption study's limitations section. It is held back from a clear accept by fixable but real problems: FW headlines resting on an ad-hoc magnitude correction, unexplained baseline instability, figure/table inconsistencies, and an abstract claim that overstates the cross-family evidence. With one careful revision pass reconciling the numbers and releasing raw outputs, this is a comfortable poster.