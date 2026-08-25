# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The submission is broadly ICLR-compliant: anonymous title page, review header/line numbers, references after main text, and an explicit **AI Use Statement** on p. 9. I did not see author names, acknowledgments, or non-anonymized repository links, so I do **not** see an anonymity or page-limit **⚠ DESK-REJECT RISK**. The main visual risks are clarity issues in key evidence displays: Figure 2 is cramped with overlapping/tiny annotations, Figure 1 has an apparent \(N=300\) vs \(N=100\) label/caption mismatch, Table 2 is footnote-overloaded, and the appendix scale-gradient figures use small fonts/annotations that weaken an otherwise strong result. Overall: scientifically legible, but several central visuals need polish before reviewers see them.

## Findings

- **Severity**: high  
  **Page**: 3  
  **Element**: figure  
  **What is wrong**: Figure 2, the five-condition protocol schematic, is visually crowded: condition labels for rows (2)/(3) appear tightly stacked and partly collide with the diagram area; the red/green “−0.76 / −0.04” and “19× collapse” annotations are very small; the right-side labels (“FW ratio”, “control”) and bottom legend are hard to read at normal zoom.  
  **Why it matters**: This is the paper’s methodological centerpiece; if reviewers cannot parse the five conditions quickly, the later claims about format control are harder to trust.  
  **Minimal fix**: Rebuild as a vector figure with larger fonts, more row separation, no text over cell boundaries, and move explanatory annotations into the caption or a clean right-margin key.

- **Severity**: medium  
  **Page**: 2  
  **Element**: caption / figure labels  
  **What is wrong**: Figure 1 caption says “Qwen 2.5-3B, \(N{=}300\)”, but the two in-figure mini-tables are labeled “Qwen 2.5-3B, \(N{=}100\)”. Figure 2 caption later tries to reconcile this by saying panel annotations illustrate one \(N{=}100\) batch, but Figure 1 itself remains internally inconsistent.  
  **Why it matters**: Sample size is decision-relevant for the headline “≈19× collapse”; a visible \(N\) mismatch invites avoidable reviewer skepticism.  
  **Minimal fix**: Harmonize the in-figure labels, caption, and main text so \(N=300\) statistics vs \(N=100\) illustrative batches are explicitly distinguished.

- **Severity**: medium  
  **Page**: 5  
  **Element**: table  
  **What is wrong**: Table 2 carries too many footnote markers (\(\dagger\), \(*\), \(**\), \(\ddagger\), \(\Vert\), \(\P\), \(\S\)) and a dense multi-line footnote block; several starred QO cells such as “0.10\(^{**}\)” / “0.10\(^{***}\)” are hard to decode quickly.  
  **Why it matters**: This table supports the format-ablation claim, but the visual noise makes the within-stable vs full-sample distinction feel more fragile than it likely is.  
  **Minimal fix**: Split into a compact main-text table with only decision-critical rows, move protocol caveats to Appendix B/C, and reduce footnote symbols to at most two or three.

- **Severity**: medium  
  **Page**: 15  
  **Element**: figure  
  **What is wrong**: Figure 3 is useful but small: legend text, Wilson-interval whiskers, bottom-panel value labels (“+0.52”, “−0.21”, etc.), and the shared x-axis labels are all near the readability floor. The top panel omits x tick labels, which is acceptable only if the shared-axis design is visually obvious.  
  **Why it matters**: This is the clearest visual summary of the scale attenuation claim; tiny annotations reduce its persuasive force.  
  **Minimal fix**: Increase panel height/font size, explicitly state “shared x-axis” under the top panel, enlarge value labels, and keep FW/QO colors consistent with Figure 4.

- **Severity**: medium  
  **Page**: 16  
  **Element**: figure  
  **What is wrong**: Figure 4 mixes families and scales on one parameter axis; connecting lines may be read as continuous trends across heterogeneous model families unless inspected carefully. The annotation boxes (“Override dominant”, “Override fades”, “Near-zero”) are small relative to their importance.  
  **Why it matters**: The paper calls this dissociation “the central mechanistic result”; ambiguity in what is connected to what can weaken that claim.  
  **Minimal fix**: Use facets or grouped points by family, connect only within-family points, clarify whether the x-axis is ordinal/log-scaled, and enlarge annotation text.

- **Severity**: low  
  **Page**: 2  
  **Element**: figure / table hybrid  
  **What is wrong**: Figure 1 relies on red shaded cells to draw attention to the suffix row, but the key evidence is still textual/numeric and the shaded emphasis is somewhat redundant.  
  **Why it matters**: Color emphasis is not harmful here, but the figure would be more robust if the crucial suffix cells remained identifiable without color.  
  **Minimal fix**: Keep shading if desired, but also bold the decisive \(\Delta\) values and ensure grayscale printing preserves the ordering.

- **Severity**: low  
  **Page**: 6  
  **Element**: text / inline code  
  **What is wrong**: The inline fragment “steps_standard\([:-1]\)” is typographically awkward in prose and may look like a broken citation or malformed bracket to a fast reader.  
  **Why it matters**: Minor, but it interrupts an otherwise clean protocol description.  
  **Minimal fix**: Rephrase as “the same reasoning body excluding the final answer step” or move the exact slicing expression to a footnote/appendix.

- **Severity**: low  
  **Page**: 19  
  **Element**: layout / paragraph heading  
  **What is wrong**: The bold lead-in “Distillation hypothesis (preliminary).” is stretched across the line with large justified inter-word gaps, creating an awkward heading-like paragraph start.  
  **Why it matters**: Cosmetic, but noticeable at the end of the appendix.  
  **Minimal fix**: Format as a `\paragraph{...}` heading or set that paragraph ragged-right.

## High-Value Missing Visuals

- **Page or section**: §7.1–§8, main text  
  **Proposed visual**: Move a compact version of the Figure 3/4 scale-gradient summary into the main text: x = model scale, y = conditioned override FW−QO, points colored by family, with a horizontal zero line and QO caveat.  
  **Why it improves the paper**: The main text currently makes the scale-attenuation claim through prose and Table 3, while the most intuitive visual evidence is buried in the appendix.  
  **Evidence it would clarify or support**: Table 3 rows for Qwen 2.5-7B/14B/32B, Phi-4 14B, Qwen3-8B/14B, and DeepSeek-R1-7B; appendix Figures 3–4 already contain the needed values.

- **Page or section**: §7, three-prerequisite protocol  
  **Proposed visual**: A one-column checklist flow diagram: QO control → format characterization → all-position sweep → interpret positional result, with “stop / uninterpretable” branches.  
  **Why it improves the paper**: The protocol is the main methodological deliverable; a compact operational flow would make it easier for future authors to adopt.  
  **Evidence it would clarify or support**: The numbered prerequisites on p. 6 and the “Concrete application” paragraph that follows.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1–3 visual fixes** before the next reviewer round:
  1. Rebuild Figure 2 as a clean, larger vector schematic with non-overlapping labels and readable legend/annotations.
  2. Reconcile all visible \(N\) labels across Figure 1, Figure 2, captions, and main text.
  3. Declutter Table 2 and standardize typography/annotation size across Figures 3–4 so the scale-gradient evidence is readable at print size.