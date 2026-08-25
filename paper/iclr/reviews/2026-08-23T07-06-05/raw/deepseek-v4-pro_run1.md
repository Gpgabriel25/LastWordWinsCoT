⚠ DESK-REJECT RISK COMPLIANCE CHECK
- **Anonymity**: No author-identifying information detected in the manuscript or supplementary references. Citations to prior work are in the third person. No non-anonymous repo links are present.  
- **Page limit**: The main text (before references and appendices) appears to respect the 9‑page limit, but I cannot verify exact line counts without compilation. The appendix is clearly separate and not counted.  
- **AI use statement**: Present and clearly stated.  
- **Style files**: The manuscript uses the official `iclr2027_conference` style file.  

No desk‑reject violations are evident.

---

## 1) Core Thesis & Significance  
The paper identifies a systematic confound in chain‑of‑thought (CoT) corruption studies: when chains end with an explicit answer statement (the dominant benchmark format), positional sensitivity in corruption experiments primarily reflects where the answer text appears, not where computation occurs. The authors propose a three‑prerequisite protocol (question‑only control, format characterisation, all‑position sweep) to isolate this confound and demonstrate it across multiple model families, scales, and tasks.  

The problem is practically relevant: faithfulness evaluation of CoT reasoning is a major concern, and many existing studies rely on corruption probes. The novelty lies in the careful experimental dissection of a previously overlooked format‑driven artefact, rather than in a new model or algorithm. The contribution is unambiguously stated and supported by a progression of causal experiments.

---

## 2) Technical Soundness  
The paper is behaviourally grounded, with no theoretical claims beyond the scope of the experiments. The experimental design is strong:  
- A within‑dataset format ablation (removing only the answer statement) directly isolates the confound.  
- A 2×2 factorial crosses reasoning correctness with answer‑line content, providing orthogonal evidence.  
- Conflicting‑answer experiments (correct reasoning, wrong answer line) are the cleanest causal test and are extraction‑invariant.  
- Answer‑placement controls and generation‑time probes rule out alternative explanations.  

Hypotheses are pre‑specified, and statistical tests are appropriate (paired sign tests, bootstrap CIs).  

**Issues classification**:  
- (a) Fatal flaw: none. The core claims are well supported.  
- (b) Significant concern: The confound is demonstrated only for explicit‑answer‑line formats, and the paper acknowledges this scope. The reliance on greedy decoding and a single prompt template is a limitation but is openly discussed and unlikely to overturn the main findings.  
- (c) Typical limitations: Behavioural experiments cannot fully dissect internal mechanisms; the paper correctly treats this as an open question.  

Overall, the technical soundness is high.

---

## 3) Empirical Rigor  
The experiments are sufficient to support the central claim. The paper uses multiple models (Qwen, Phi, Mistral, DeepSeek), scales (3B–32B), and tasks (GSM8K, MATH, commonsense). The protocol is consistently applied, and the results are robust:  
- The format ablation collapses suffix sensitivity by ~19× at 3B and shows attenuation at larger scales.  
- The 2×2 factorial shows answer‑text dominance over reasoning quality.  
- Conflicting‑answer tests show near‑zero accuracy at 7B across families, with attenuation at 14B and near‑zero override at 32B.  
- Re‑analysis of a published‑style protocol demonstrates that format control reverses positional conclusions.  

Baselines (question‑only, original format) are fair. Trade‑offs are quantified. Overclaiming is minimal: the paper consistently qualifies its findings to explicit‑answer‑line settings and notes the scale‑dependent attenuation. The generation‑time probes (ECR <5%) further bound the interpretation.  

A minor concern is that some sample sizes (N=100) are moderate, but the effect sizes are large and statistical significance is achieved; the paper also includes larger‑N replications (e.g., N=500, N=1000) where needed. The empirical rigour is solid.

---

## 4) Competitive Realism Check (Calibrated)  
Compared to typical accepted ICLR papers, this work is above the poster mean (5.35). It presents a clear, well‑executed empirical study with actionable methodological recommendations. The weaknesses—limited to explicit‑answer‑line formats, behavioural‑only evidence—are within the normal variance of accepted work. The paper would likely receive scores ≥5 from at least two reasonable reviewers, and its strong experimental design would push it into the accept/solid‑poster range. I consider it a clear accept.

---

## 5) Weakest Link Analysis  
The single issue most likely to flip accept/reject is the **generality of the confound**: the paper’s strongest evidence is confined to chains with explicit terminal answer statements. While the authors correctly note that this is the dominant evaluation format, a reviewer might argue that the confound is less severe for other formats (e.g., more natural, narrative CoT). However, the paper already scopes its claims accordingly and provides a protocol for formats where the answer line is present.  

**Status**: Addressable in revision (by further clarifying the scope and perhaps adding a forward‑looking note on extension to other formats), but the current presentation already handles this well. Therefore, the decision is **decision‑stable**.

---

## 6) Convergence Test (Minimal‑Change Threshold)  
If the authors made no further changes, this paper has a **≥50% acceptance chance at ICLR** in its current form. The evidence is strong, the writing is clear, and the methodological contribution is tangible.  

The minimal change to further improve acceptance probability would be a brief discussion of how the protocol could be adapted to less‑structured CoT formats, but this is not required for acceptance.

---

## 7) Structural Sharpness & Scope Control  
The paper is centred on one dominant contribution: the identification and isolation of the format confound. Every experiment (format ablation, factorial, conflicting‑answer, placement controls, generation probes) strengthens the core argument. The re‑analysis of prior work is a compelling demonstration of the confound’s practical impact.  

Content that is neutral: some of the extended appendix details (e.g., distillation exploration) could be trimmed, but they do not introduce new attack surfaces. The paper does not over‑extend; it stays focused on the confound and its methodological implications.

---

## 8) ICLR Formal Scores  

- **Soundness (4/4)**: The experimental design is rigorous, hypotheses are pre‑specified, and the causal‑intervention approach leaves little room for alternative explanations. The paper is technically correct and well‑supported.  
- **Presentation (4/4)**: Clear, well‑organised, and effectively illustrated with tables and figures. The protocol schematic is particularly helpful. The writing is concise and accessible.  
- **Contribution (3/4)**: The identification of a previously undocumented confound and a concrete protocol is a valuable contribution to the faithfulness‑evaluation community. It is not a paradigm‑shifting breakthrough, but a solid, impactful methodological insight.  
- **Significance (3/4)**: The paper will likely influence how corruption studies are conducted and interpreted, especially for explicit‑answer‑line benchmarks. The findings are memorable and actionable. The impact is somewhat bounded by the specific format, but still substantial.  
- **Overall (7/10)**: Strong accept. The paper is well above the poster mean, with a clear contribution, thorough evaluation, and a practical recommendation. It is a model of careful empirical work that deserves a place at ICLR.  
- **Confidence (4/5)**: I am confident in the assessment, given the extensive evidence and the paper’s transparency.

---

## 9) Final Recommendation (Venue‑Calibrated)  

**ICLR: Accept (7)**  

This paper identifies a systematic, format‑driven confound in CoT corruption studies and provides a well‑designed experimental suite to isolate it. The three‑prerequisite protocol is a practical and immediately useful contribution. The work is rigorous, clearly presented, and addresses a real methodological need. I recommend acceptance.