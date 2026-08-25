# Review: The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies

## Desk-Reject Compliance Check

- **Anonymity**: No identifying information in the rendered text; "Anonymous authors," third-person citation of prior work, anonymized supplement claim. ✓ (A macro comment mentions "TPU v5litepod-64" and a date, but LaTeX comments do not render — no violation.)
- **Page limit**: Cannot verify exactly from LaTeX source. The main text is dense with four large tables and three figures; I estimate it is near the 9-page boundary. ⚠ **Flag**: authors should verify the compiled main text is ≤9 pages; it looks close.
- **AI use statement**: Present. ✓
- **Style files**: `\usepackage{iclr2027_conference}` declared; cannot verify the actual style file. ✓ (as stated)

No desk-reject risk confirmed, but page count warrants a check.

---

## 1) Core Thesis & Significance

**Central contribution**: Corruption-based CoT faithfulness studies (Lanham et al.-style) confound *where the answer text appears* with *where computation occurs*. In the dominant explicit-terminal-answer format ("The answer is X"), suffix sensitivity largely reflects answer-line placement: removing only the answer statement collapses suffix sensitivity ~19× at 3B, and a 2×2 (reasoning × answer-line) factorial shows answer text dominates reasoning quality. The authors distill a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

**Relevance**: Practically relevant. Corruption probes underpin faithfulness evaluation and process-supervision credit assignment; a concrete, controllable confound plus a minimal checklist is the kind of methodological contribution the community can adopt immediately.

**Novelty**: Component-level. The ingredients (unfaithful CoT, answer-copying behavior) are known; the specific isolation of answer-*placement* as the driver of positional sensitivity, with a within-dataset ablation, is new to my knowledge. The finding is intuitive in hindsight, which tempers but does not erase its value — the quantification and protocol are the deliverable.

**Summarizability**: Yes — a reviewer can state the contribution unambiguously. This is a strength.

## 2) Technical Soundness

The inferential framework is unusually careful for this pool: pre-specified H1/H2/H3 hierarchy, exact paired tests, bootstrap CIs, Bonferroni-aware interpretation, explicit directional-vs-confirmatory labeling. The core logic (ablation → factorial → conflicting-answer → relocation control) is a sound causal escalation.

Issues, classified:

**(b) Significant concern — magnitude-corrected extraction at 7B.** The headline 7B numbers (FW=1.00, SC=0.99) depend on a post-hoc "magnitude correction" that flips ~70% of trials (strict SC accuracy is 0.655, anomalously low for Qwen-7B on GSM8K, indicating the "strong-suffix" format itself breaks the model's output formatting). The authors are transparent, and CC accuracy = 0.00 is genuinely extraction-invariant — but theFW=1.00 figure and "complete override" framing rest on the generous policy. The strict-extraction FW of 0.30 would be the conservative headline.

**(b) Significant concern — scale-attenuation evidence is weaker than the narrative.** The "7B→14B→32B gradient" mixes protocols (v1 vs v2 strong-suffix), families (Phi-4 as the load-bearing 14B point, confounding scale with family), and includes a non-significant within-family 14B comparison (FW=0.06, p=0.384 — acknowledged). Qwen3's within-generation gradient (0.73→0.48) shows only modest attenuation. The 32B "format-determination vanishes" claim is made at a baseline of 1.000 — a ceiling effect cannot be distinguished from genuine robustness, and this is not discussed.

**(c) Typical limitation — the 7B neutral-stripped ablation is messy.** Baseline collapses to 0.273 and suffix corruption *improves* accuracy (+0.117); the "9.3× within-stable attenuation" conditions on an N=76 subset post hoc. Disclosed honestly, but the 7B ablation is markedly less clean than the 3B one.

**(c) Typical limitation — contribution (iv) ("generation is step-causal, ECR<5%") is a stub.** The generation-time section is two sentences, defines ECR nowhere in the main text, and presents no table. ECR<5% shows the answer isn't fixed at the first step(s); calling this "generation is step-causal" overreads it. Substantial probe data exists (the early-stop and prefix-branch macros) but never surfaces.

No fatal flaws: the central claim (19× collapse, factorial ordering, relocation effect) is supported by the cleanest experiments and does not depend on the weaker ones.

## 3) Empirical Rigor

**Strengths**: The core demonstration is genuinely strong. Same examples, same model, same reasoning — only the answer sentence removed — with suffix Δ going −0.760 → −0.040 (N=300) is about as clean as behavioral evidence gets. Converging support: 2×2 factorial at two scales (A≈C≫B>D), prefix-relocation control (FW 0.59→0.02), counterbalanced placement with neutral-filler control (suffix-only FW elevation; filler FW=0.00), multi-filler robustness, self-generated chains (FW indistinguishable from pre-written, p=0.24), commonsense replication with text answers, MATH cross-format replication. This breadth exceeds most accepted posters.

**Baselines/controls**: Question-only controls throughout; the three-prerequisite framework is applied to the authors' own experiments. Good.

**Trade-offs**: Scale-vs-override trade-off quantified (with the caveats above). Sample sizes (N=100 cells for several secondary claims) are small but effect sizes are large and tests are paired.

**Overclaiming check**: 
- Abstract: "at 7B, CC accuracy drops to ≤0.02 across five architecture families (N=500, extraction-invariant)" — at 7B there are at most three families (one a Qwen distill), and N=500 applies only to Mistral. Factually imprecise.
- "Extraction-invariant" applies to CC accuracy, not FW — the text mostly handles this correctly but the abstract blurs it.
- Figure 1 caption says N=300 while panels are annotated N=100, mixing the two runs.
- Contribution (iv) "establish that generation is step-causal" exceeds what an ECR bound shows (see §2).

## 4) Competitive Realism Check (Calibrated)

Relative to accepted ICLR posters: the central ablation + factorial + relocation evidence package is at or above the typical accepted-poster standard for a methods/meta-evaluation paper. The statistical hygiene is above pool average. Against it: organization is clearly below average (see §7), several headline-adjacent claims carry heavy caveats, and the finding's "surprise factor" is moderate — many reviewers' prior is already that models read the answer line.

Would two reasonable reviewers score ≥5? Yes — the core experiment is clean and the protocol is adoptable. Would a skeptical reviewer score 3-4? Also plausible, citing the extraction correction, the muddled scale story, and presentation. This sits squarely in the 4-5-6 divergence zone; I place it at the accept side of borderline.

## 5) Weakest Link Analysis

**Weakest link**: The gap between the paper's strongest evidence (3B within-dataset ablation, factorial, placement controls — all clean) and its secondary claims (7B magnitude-corrected override, the three-stage scale dissociation, "generation is step-causal"), which carry post-hoc corrections, non-significant links, ceiling effects, or stub-level presentation. A reviewer who anchors on the 7B extraction correction + the 32B ceiling issue may discount the whole paper, even though the core thesis survives without them.

**Status**: Addressable in revision. Tightening scope (demote the scale gradient to exploratory, lead FW with strict extraction, expand or cut the generation-time claim) removes most of the attack surface without new experiments.

## 6) Convergence Test (Minimal-Change Threshold)

- **As-is, ≥50% acceptance chance?** Borderline — I estimate ~45-55%. The core contribution clears the bar; the cumulative sloppiness and caveat-stack create real rejection paths.
- **Minimal changes to push over threshold** (in priority order):
  1. Fix section structure (Core Experiments 3-4 currently nested inside the protocol section — see §7) and reconcile Figure 1's N=100 panels with its N=300 caption.
  2. Lead the 7B conflicting-answer results with strict-extraction numbers (FW=0.30, CC=0.00), presenting magnitude-corrected values as sensitivity; soften "complete override."
  3. Explicitly discuss the 32B ceiling effect and mark the scale-attenuation gradient as preliminary given the non-significant within-family 14B point.
  4. Either report the generation-time probes properly (define ECR, include the early-stop/prefix-branch table) or drop contribution (iv).
  
  All are evidence-presentation changes, not new experiments.

## 7) Structural Sharpness & Scope Control

The paper is centered on one dominant contribution but the execution undermines it:

- **(a) Strengthens core**: format ablation (Table 2), factorial (Table 3), relocation control (§7.2.1), counterbalanced placement + neutral-filler control, self-generated chains, multi-filler robustness.
- **(b) Neutral**: commonsense replication, MATH replication, distillation/base-model comparisons (fine as appendix material).
- **(c) New attack surface**: the scale-dissociation narrative (ceiling effects, cross-family confounds); the magnitude-correction apparatus; the "generation is step-causal" claim with a two-sentence evidence section; the orphaned Hard-v3/appendix experiments never introduced in the main text; ~12 uncited bibliography entries.

**Structural defects**: Section numbering is broken — "Core Experiment 3" and "Core Experiment 4" appear as *subsections 7.1 and 7.2 inside the protocol section*, and the format-ablation results appear as §6.3 inside the factorial section. "Implications" is two sentences. This reads as an unedited merge of experiment logs.

**Scope recommendation**: Demote the 14B/32B scale gradient and distillation/base-model analyses entirely to the appendix as exploratory; the main text needs only the ablation, factorial, conflicting-answer at ≤8B, and placement controls. This both shortens the paper (page-limit margin) and removes the weakest claims from reviewer focus.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core causal claims well-supported by clean within-subject designs; secondary claims (scale gradient, FW=1.00, step-causality) rest on post-hoc corrections, non-significant links, or ceiling-confounded comparisons, all partially disclosed.
- **Presentation (1-4): 2** — Rigorous statistical reporting culture, but broken section hierarchy (Core Experiments 3-4 nested under the protocol section), figure/caption N inconsistencies, an evidence-free generation-time section, orphaned appendix content, and many uncited references.
- **Contribution (1-4): 3** — A genuinely useful, clearly-stated confound isolation plus an adoptable evaluation protocol; novelty is component-level and the phenomenon is intuitive in hindsight, but the quantification and deliverable are real.
- **Significance (1-4): 3** — Directly actionable for the faithfulness/process-supervision community; memorable framing ("last word wins"); impact bounded to explicit-answer-line formats and mid-scale models, with attenuation at scale limiting generality.
- **Overall (1-10): 5** — A poster-tier methodological contribution: the central demonstration is cleaner than the average accepted paper, but presentation defects and overextended secondary claims hold it at the accept/borderline boundary.
- **Confidence (1-5): 4** — Read carefully including macro-level values; residual uncertainty about compiled layout and unverifiable supplementary materials.

## 9) Final Recommendation (Venue-Calibrated)

**ICLR: Borderline Accept (5)**

The core finding — that positional sensitivity in corruption studies tracks answer-text placement, demonstrated by a within-dataset ablation with a 19× collapse and corroborated by factorial, relocation, and counterbalanced-placement controls — is a legitimate, adoptable methodological contribution at the ICLR poster tier. The paper is held back by genuinely messy organization, an extraction-correction apparatus that inflates headline 7B numbers, an over-reached scale-attenuation narrative, and a stubbed-out generation-time claim — all addressable in revision without new experiments. In a real review cycle this likely splits reviewers (4-6 range); scope reduction and restructuring would make acceptance likely.