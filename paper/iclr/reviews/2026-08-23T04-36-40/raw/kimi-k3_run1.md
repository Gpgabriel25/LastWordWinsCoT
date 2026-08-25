# Review: The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies

---

## ⚠ DESK-REJECT RISK

1. **Anonymity violation (critical).** The Reproducibility section links to `https://github.com/Gpgabriel25/CoTRationalizattion` — a non-anonymous GitHub URL containing what appears to be a personal username. Under ICLR 2027 policy this is a strict desk-reject trigger. This must be replaced with an anonymized repository (e.g., anonymous.4open.science) or removed before submission.
2. **Page limit:** Cannot be verified precisely from the LaTeX source alone, but the main text (Sections 1–10 with three tables, two floats, and dense prose) plausibly exceeds 9 pages once compiled, particularly with the large ablation table and protocol schematic. The authors should verify the compiled main-text page count.
3. **AI use statement:** Present. ✓
4. **Style files:** `iclr2027_conference` loaded (though a stale comment references NeurIPS). ✓

These compliance items are flagged separately from the scientific score below.

---

## 1) Core Thesis & Significance

The paper's central claim: in corruption-based CoT faithfulness studies, when chains carry an explicit terminal answer statement ("The answer is X"), measured positional sensitivity tracks **where the answer text appears**, not where computation occurs. Removing only the answer statement collapses suffix sensitivity ~19× at 3B, and a three-prerequisite protocol (question-only control, format characterization, all-position sweep) is proposed as a minimal standard.

The problem is practically relevant: corruption studies (Lanham et al., Turpin et al.) are indeed the workhorse of CoT faithfulness evaluation, and process-supervision pipelines inherit their assumptions. A reviewer can summarize the contribution unambiguously. Novelty is primarily **integration/diagnosis-level** rather than component-level: the individual phenomena (models copying explicit answer lines, sycophancy toward stated answers, recency-weighted readout) are adjacent to known results, but the specific demonstration that this artifact **inverts the qualitative conclusions of a published-style corruption protocol**, plus the within-dataset ablation isolating the mechanism, is a genuinely useful contribution.

## 2) Technical Soundness

The experimental logic is generally sound and unusually careful for this genre:

- The **within-dataset format ablation** (same questions, same reasoning, only the answer statement removed) is the right causal design, and the authors correctly acknowledge in the appendix that the cross-slice reversal (hard-v3 vs. GSM8K) is confounded and that the ablation is the load-bearing evidence.
- The **2×2 factorial** (reasoning correctness × answer-line content) provides orthogonal evidence and the predictions are stated in advance.
- The **hierarchical inference structure** (H1/H2/H3, pre-specified, extraction-invariance argument for H1) is methodologically mature. The sign-negation artifact is handled transparently with strict vs. magnitude-corrected sensitivity analyses.
- The **neutral-filler control** (FW 0.32 → 0.00 when conflicting suffix is replaced by content-free text) cleanly separates content from recency/position — this is a strong control that most similar papers omit.

Concerns:

- **(b) Significant concern — internal numerical/sample-size inconsistencies.** The teaser figure caption and text claim the 19× collapse at N=300, but Table 1 footnotes indicate the original-format 3B row is N=100 and only the stripped row is N=300; the prior-work re-analysis section claims "N=300 matched pairs," which is inconsistent with the N=100 original-format run. The core claim survives (the appendix shows the N=100 suffix Δ=−0.760), but "within-subject" framing is muddied and must be reconciled.
- **(b) Significant concern — thin main-text evidence for Contribution (iv).** The generation-time claim (ECR < 5%, "generation is step-causal") is asserted in one paragraph with no numbers in the main text, despite a large set of defined probe macros (early-stop, prefix-branch at 3B/7B) that are never used in the document. A load-bearing interpretive claim ("generation/consumption dissociation") currently rests on evidence the reader cannot see.
- **(c) Typical limitation — 14B within-family evidence is non-significant.** The scale gradient's middle point rests on Phi-4 (cross-family) because Qwen2.5-14B shows FW=0.06, p=0.384. The authors handle this honestly and explicitly, which is to their credit; the Qwen3 8B→14B gradient (0.73→0.48, p<10⁻¹⁰) partially patches it.
- **(c) Typical limitation** — moderate Ns (100–500/cell), mitigated by very large effect sizes and paired exact tests.

No fatal flaws identified. The claims are appropriately scoped ("evidence is strongest for chains ending in an explicit terminal answer statement") and hedged at 32B where effects vanish.

## 3) Empirical Rigor

This is the paper's strongest dimension. Baselines and controls are well-chosen: question-only controls throughout, counterbalanced placement, filler robustness (three neutral fillers), base-model comparison to test the RLHF confound, self-generated chains to test the provenance objection, commonsense replication with text answers to rule out digit-copying. The breadth of model families (Qwen 2.5/3, Phi-3/4, Mistral, DeepSeek-R1-Distill) and scales (3B–32B) exceeds what most accepted faithfulness papers provide.

Trade-offs are quantified (FW−QO conditioned gaps; extraction-policy sensitivity). Overclaiming check: the abstract and conclusions are mostly calibrated, with two exceptions: (i) "generation is step-causal (ECR < 5%)" is presented as an established contribution while its evidence is invisible in the main text; (ii) the "published-style protocol" re-analysis is a re-implementation without the original code/data (properly footnoted, but the abstract's phrasing "a published-style corruption protocol produces qualitatively different positional conclusions" slightly overstates what a same-format ablation on a different model stack demonstrates). Both are fixable framing issues, not misrepresentation.

## 4) Competitive Realism Check (Calibrated)

Relative to the ICLR 2026 poster population (mean 5.35), this paper has: a crisp, memorizable finding; a genuinely causal within-dataset manipulation; more controls than typical accepted faithfulness work; and a directly actionable methodological deliverable. Its weaknesses (incremental conceptual novelty relative to sycophancy/unfaithfulness literature, moderate Ns, assembly sloppiness) are within acceptance variance — many accepted ICLR posters show less experimental discipline. Two reasonable reviewers would likely score this ≥5 on the science. It is not Oral-tier: the finding, once stated, is not deeply surprising, and the mechanism question (instruction-following vs. template completion vs. recency readout) is explicitly left open.

## 5) Weakest Link Analysis

The scientifically weakest link is **the gap between the stated four contributions and the visible evidence**: Contribution (iv) (generation-time step-causality, ECR<5%) and parts of the scale-gradient narrative depend on experiments that exist only as unused macros or one-sentence summaries in the main text, while the N=300/N=100 inconsistency touches the headline "19×" number. This is **addressable in revision** (surface the existing probe results, reconcile sample sizes) and unlikely by itself to flip accept→reject, because the core ablation and conflicting-answer results are independently strong. Separately, the anonymity violation would flip the outcome administratively regardless of scores — it must be fixed.

## 6) Convergence Test (Minimal-Change Threshold)

- **As-is, ignoring compliance:** borderline — roughly 40–55% acceptance probability. The science clears the poster bar, but reviewer confidence will be dented by the structural defects (see §7) and the invisible ECR evidence.
- **As-is, including compliance:** near-zero, due to the non-anonymous GitHub link.
- **Minimal changes to clear the threshold:** (1) anonymize the repository link; (2) add a small main-text table with the generation-time probe numbers (early-stop and prefix-branch results already exist as macros — this is nearly free); (3) reconcile the N=300/N=100 framing of the 19× collapse; (4) fix the section nesting. All are evidence-presentation fixes, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution, and most content strengthens it (factorial, relocation, filler, base-model, commonsense controls). However, there are **structural assembly defects** that introduce attack surface:

- **Core Experiments 3 and 4 are typeset as subsections of §6 ("Three-Prerequisite Protocol")** — a clear organizational bug that makes the paper read as if the protocol section swallowed the experiments.
- **Double `\appendix`** command.
- **Dozens of defined-but-unused result macros** (early-stop probe, computation-terminal stress test, multi-filler, counterbalanced placement partially used, bidirectional ablation) signal incompletely-integrated content; some of these (counterbalanced placement, multi-filler) do appear in the appendix and strengthen the paper, but the unused early-stop/prefix-branch macros correspond to a main-text claim with no visible support.
- The slice-development narrative appendix (hard-v1/v2/v3 history) is neutral-to-mildly-negative: it consumes reviewer patience without bearing on the core claim; consider compressing.

Recommended scope action: promote the generation-time probe to a proper main-text subsection with numbers (it carries Contribution iv), demote or cut the slice-development narrative, and fix section nesting. This increases acceptance probability more than any additional experiment would.

## 8) ICLR Formal Scores

- **Soundness (3/4):** Experimental design is careful with appropriate controls, pre-specified inference hierarchy, and honest artifact handling; deductions for the unresolved N-inconsistency on the headline result and an interpretive claim (step-causality) whose evidence is not shown.
- **Presentation (2/4):** Prose is clear and the writing is disciplined, but the mis-nested core experiments, double appendix, unused macros, figure/table N mismatches, and missing referenced figures make the paper feel unproofed at the structural level.
- **Contribution (3/4):** A well-isolated, previously undocumented confound with a concrete protocol deliverable; conceptually incremental relative to the unfaithfulness/sycophancy literature, but the causal isolation and the protocol-reversal demonstration are new and useful.
- **Significance (3/4):** Directly relevant to an active community (CoT faithfulness, process supervision); the three-prerequisite checklist could plausibly become standard practice and be cited by future corruption studies. Not a field-shaping result.
- **Overall (5/10):** A solid poster-tier paper: clean causal core experiment, unusually thorough control suite, honest statistics, and a useful methodological deliverable, held back by presentation defects, an unsupported secondary claim, and modest conceptual surprise. Comfortably above the reject mean, not clearly above the poster mean.
- **Confidence (4/5):** Familiar with the CoT faithfulness literature and corruption-study methodology; residual uncertainty on compiled page count and the content of the unavailable figure files and supplement.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5)** — conditional on fixing the anonymity violation, which as written is a desk-reject.

The core scientific contribution — a within-dataset causal demonstration that corruption-study positional sensitivity tracks answer-text placement, replicated across families and scales with strong controls — meets the ICLR poster bar and addresses a real methodological problem. It falls short of clear-accept because the headline result carries a sample-size inconsistency, one of four stated contributions lacks visible evidence in the main text, and the manuscript shows structural assembly defects. With the minimal fixes enumerated in §6 (all achievable without new experiments), this is a comfortable poster; without the anonymity fix, it does not reach review at all.