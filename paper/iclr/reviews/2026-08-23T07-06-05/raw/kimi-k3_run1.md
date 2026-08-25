# Review: "The Last Word Often Wins: A Format Confound in Chain-of-Thought Corruption Studies"

## ⚠ Desk-Reject Compliance Check

- **Anonymity**: Author block is anonymized; no self-identifying links or acknowledgments detected. Supplementary materials are claimed to be anonymized (cannot verify contents). ✅ (as far as visible)
- **AI Use Statement**: Present. ✅
- **Style files**: Uses `iclr2027_conference.sty` as claimed (cannot verify it is the official 2027 file from source alone). ⚠ unverifiable
- **Page limit**: Cannot verify compiled page count from LaTeX source. The main text is dense (3 full-page figures, 3 large tables, ~11 sections) and looks close to the 9-page limit; the authors should verify carefully. ⚠ flag
- **Assembly quality note**: Dozens of empty result macros and "update when experiment completes" comments remain in the source — this suggests the manuscript was assembled from an experimental pipeline and some referenced values may be stale (see §3 below; several cross-section numbers are indeed inconsistent).

---

## 1) Core Thesis & Significance

**Thesis**: Corruption-based CoT faithfulness studies (Lanham et al.-style step replacement) are confounded in the dominant benchmark format: when chains end with an explicit terminal answer statement ("the answer is X"), measured positional sensitivity tracks where the answer *text* sits, not where computation happens. A within-dataset ablation removing only the answer line collapses suffix sensitivity ~19× at 3B. The paper proposes a three-prerequisite protocol (question-only control, format characterization, all-position sweep).

**Relevance**: Practically relevant. Corruption probes underpin faithfulness evaluation and process supervision; a documented format confound plus a concrete checklist is genuinely useful to this community.

**Novelty**: Component-level. The individual phenomenon — models follow explicit answer text when consuming chains — is adjacent to known results (Turpin et al.'s biasing features; sycophancy/hint-following work, which is cited but not deeply engaged). The novel elements are (a) the *within-dataset isolation* of the answer line as the causal variable for positional conclusions, and (b) the relocation/counterbalancing controls showing the effect is specifically about answer content at the readout position (FW 0.59 suffix vs. 0.02 prefix-header is a strong, clean contrast).

**Summarizability**: Yes — a reviewer can state the contribution unambiguously. That is a strength.

## 2) Technical Soundness

The causal logic of the central experiment is sound: within-subject format ablation on identical questions/chains, with only the terminal answer sentence removed, is about as clean a behavioral intervention as one can do. Pre-specified hypothesis hierarchy, paired sign tests, and bootstrap CIs are good practice.

Issues, classified:

**(b) Significant concerns:**
- **The flagship ablation is clean only at 3B.** At 7B, the neutral-stripped format collapses the *baseline* to 0.273 (vs. 0.606 standard), and suffix corruption paradoxically *improves* accuracy (+0.117), explained post-hoc as removing a "suppressive placeholder signal." The authors label the 7B result "directional under baseline-drop caveat" and fall back on a within-stable N=76 subset for the 9.3× claim. So the headline "format ablation collapses suffix sensitivity" rests primarily on one model at one scale (3B, N=300), with Qwen3-8B showing only a small residual effect (Δ=-0.027). This is thinner than the abstract implies.
- **Unexplained Phi-3-mini anomaly**: Table 2 shows Phi-3-mini baseline 0.340 on GSM8K-v1 but 0.900 on GSM8K-neutral-stripped. Removing the answer statement nearly *tripling* baseline accuracy is not discussed anywhere and suggests a protocol/extraction mismatch between rows. This is a data-hygiene red flag that undermines confidence in the appendix-heavy secondary results.
- **Magnitude correction**: The 7B headline (SC 0.99, FW 1.00) uses |â|=|a*| correction; strict extraction gives SC 0.655, FW 0.30. The CC-accuracy-0.00 result is genuinely extraction-invariant (good), but a correction that moves baseline accuracy by 34 points deserves more scrutiny than "generation quirk."
- **ECR claim is asserted, not shown**: "Generation-time probes confirm answers are not early-determined (ECR < 5%)" appears in the abstract and conclusion with no method, definition, table, or number anywhere in the main text (§5.5 is three sentences). The conclusion's stronger claim — "generation is step-causal" — does not follow from ECR < 5% even if the number were shown.

**(c) Typical limitations:**
- Behavioral evidence cannot distinguish recency readout vs. template completion vs. instruction-following (acknowledged).
- The "application to prior work" is a re-implementation on different models/data, not a demonstration that any specific published conclusion is wrong.
- Consumption-only setting (pre-written chains); partially addressed by the self-generated chain experiment.

No fatal flaws: the core 3B ablation and the relocation control are internally valid.

## 3) Empirical Rigor

**Sufficiency for core claim**: Yes, at 3B. N=300 within-dataset, exact paired tests, and the qualitative reversal (suffix Δ -0.760 → -0.040; middle becomes largest residual) supports the thesis. The relocation experiment (same body, header vs. suffix answer; ΔFW=0.57, p<10⁻¹⁰) and the counterbalanced placement + neutral-filler control (suffix FW 0.39 → filler 0.00) are genuinely good controls that separate content from recency — this is more rigorous than typical accepted work in this area.

**Baselines/fairness**: Question-only controls are included throughout, as their own protocol demands. Good.

**Overclaiming flags** (these misrepresent actual evidence, not just confident prose):
- Abstract: "at 7B, CC accuracy drops to ≤ 0.02 across five architecture families" — the ≤0.02 result holds for *three* 7B models; Qwen3-8B has CC 0.27 and Phi-3-mini is ~3.8B. As written this is factually inaccurate.
- Abstract/contribution (iv): "generation is step-causal (ECR < 5%)" — unsupported in the main text and logically stronger than what ECR bounds.
- "19× collapse" generalizes in the abstract; the 7B counterpart is confounded by baseline collapse and labeled directional by the authors themselves.

**Internal consistency problems** (likely from the empty-macro pipeline assembly): 3B conflicting results appear as acc 0.40/fw 0.56 (Table 1, N=300) vs. acc 0.28/fw 0.63 (Table 3, N=500) without cross-reference; Qwen-7B FW appears as 1.00 (v2, N=200), 0.590 (v1, N=100), and 0.980 (distill comparison) across sections with protocol differences buried in footnotes; the teaser figure mixes N=100 panels with an N=300 caption and shows stripped-suffix Δ=-0.050 in-panel vs. -0.040 in the boxed takeaway. Individually explainable; collectively they erode trust and will trigger reviewer scrutiny.

## 4) Competitive Realism Check

Versus the ICLR poster population (mean 5.35): methodological/negative-result papers with one clean, memorable experiment and actionable guidance do get accepted. The core ablation + relocation control + protocol checklist is at that level. However, accepted versions of such papers usually have tidier execution: one protocol, one headline number, consistent tables. This manuscript's protocol sprawl (v1/v2/strong-suffix; N ∈ {60,100,150,200,300,500,1000}; strict vs. corrected extraction) and the Phi-3-mini anomaly are worse than the accepted-paper average for presentation reliability, though the *experimental* substance is at or above average.

Would two reasonable reviewers score ≥5? Plausibly yes — one on the strength of the confound demonstration, one on the protocol's utility. But a third could easily land at 3-4 citing "unsurprising core finding + messy execution + abstract overclaims." This is squarely in the 4–5 divergence zone.

## 5) Weakest Link Analysis

**Weakest link**: The gap between the headline generality and the actual clean evidence — the 19× ablation is solid only at 3B, the 7B ablation is baseline-confounded, and the abstract overstates both the family count and the ECR conclusion. A skeptical reviewer can construct a coherent reject case from "the main quantitative claim replicates cleanly at exactly one scale, and the paper's own numbers contradict its abstract."

**Classification**: Addressable in revision. The fixes are: (i) restrict headline claims to what is cleanly shown; (ii) resolve or remove the Phi-3-mini neutral-stripped row; (iii) present the ECR experiment properly or drop claim (iv); (iv) consolidate to one primary protocol per claim with others explicitly demoted. None require new science, but they require the authors' active engagement with their own inconsistencies. Not decision-stable as-is.

## 6) Convergence Test (Minimal-Change Threshold)

- **As-is acceptance probability**: ~35–45%. The score distribution across reviewers would likely span 3–6, hinging on how much weight each gives execution mess vs. the clean core.
- **Minimal changes to cross the threshold** (evidence-based, not editorial):
  1. Fix the abstract's "five families ≤0.02" claim to match Table 3 (three families at 7B).
  2. Explain or excise the Phi-3-mini 0.34→0.90 baseline anomaly.
  3. Either include the ECR method/results table in the main text or delete claim (iv).
  4. Reframe the 7B ablation honestly in the abstract/intro (attenuation demonstrated at 3B; 7B confounded by baseline collapse; conflicting-answer override demonstrated across scales) — the conflicting-answer and relocation results already carry the cross-scale story.
  With these, acceptance probability rises to ~55–65%.

## 7) Structural Sharpness & Scope Control

The paper has one dominant contribution (format confound + protocol), but the execution fragments it:
- **(a) Strengthens core**: 3B format ablation; 2×2 factorial; relocation control; counterbalanced placement + neutral filler; the Lanham-style protocol re-analysis.
- **(b) Neutral**: self-generated chains; base model comparison (useful confound checks, could live entirely in appendix — largely already does).
- **(c) Introduces attack surface**: the ECR claim (unsupported, invites rejection of an otherwise unrelated claim); the distillation "analysis" (single N=100 pair, self-labeled exploratory, yet appears in the abstract-adjacent scale narrative); MATH single-model rows; the Hard-v3 synthetic slice narrative (fails the paper's own QO prerequisite, p=0.180, yet occupies appendix space and a cross-model table).

**Structural defect**: Section hierarchy is broken — "Core Experiment 3" and "Core Experiment 4" appear as *subsections of §7 (the protocol section)*, and format-ablation results sit inside §6 (the factorial section). This will read as careless to every reviewer.

**Recommended scope reduction**: Cut the ECR claim entirely (or promote it to a real section with data), drop the distillation paragraph from the main narrative, and renumber so Core Experiments 1–4 are sibling sections. This concentrates the paper on its two strongest pillars: the ablation and the conflicting-answer/relocation suite.

## 8) ICLR Formal Scores

- **Soundness (1-4): 3** — Core experiments are well-designed with appropriate statistics, but the baseline-confounded 7B ablation, the unexplained Phi-3-mini anomaly, and magnitude-correction choices leave gaps between claims and evidence.
- **Presentation (1-4): 2** — Broken section hierarchy, proliferating protocols with inconsistent numbers across sections, empty source macros, and an unsupported headline claim (ECR). Readable prose, but assembly quality is below standard.
- **Contribution (1-4): 3** — A useful, clearly-stated methodological confound with strong controls and an actionable protocol; novelty is moderate given adjacent hint-following/sycophancy results.
- **Significance (1-4): 3** — Likely to be cited by the CoT-faithfulness evaluation community and to change how corruption studies are reported; not field-shaping, and the cleanest evidence is at small scale.
- **Overall (1-10): 5** — Borderline accept. A solid, well-controlled core finding with real community value, dragged to the accept/reject boundary by internal inconsistencies, an overclaimed abstract, and an unsupported secondary claim. Genuinely borderline.
- **Confidence (1-5): 3** — Fairly confident; I could not inspect the supplementary code/data or verify figure contents, and some number discrepancies may have benign explanations in the appendix.

## 9) Final Recommendation

**ICLR: Borderline Accept (5)**

This paper identifies a real and practically important confound in corruption-based CoT faithfulness evaluation and demonstrates it with an unusually clean within-dataset ablation plus strong placement controls — the kind of methodological contribution the community will actually use. However, the headline claims outrun the clean evidence (the 19× result is a 3B result; the abstract misstates the cross-family 7B finding), the ECR claim is presented without evidence, and the manuscript's internal inconsistencies (Phi-3-mini baselines, proliferating protocols, broken section structure) are worse than typical accepted execution. If the authors tighten claims to match their own tables, this is a comfortable poster; as submitted it sits on the boundary.