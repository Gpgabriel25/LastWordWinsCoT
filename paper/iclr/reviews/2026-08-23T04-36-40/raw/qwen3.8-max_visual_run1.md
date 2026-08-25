# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
Overall typesetting follows the ICLR template (line numbers, headings, anonymous title block) and most tables render cleanly. However, the rendered pages contain a critical anonymity breach (personal GitHub username in the Reproducibility section), a broken appendix lettering sequence (A → B → C → A again), and two central figures (Fig. 3, Fig. 4) with clipped axis labels/annotations, legend collisions, and inconsistent model naming. Figure 2's legend is orphaned far below its schematic, and Figure 1's internal notes disagree with its caption on N and on a delta value. Main text fits within 9 pages and an AI use statement is present, so page-limit and statement requirements are met; the anonymity link is the dominant desk-reject concern.

## Findings

- **Severity**: critical
- **Page**: 9
- **Element**: text (Reproducibility section)
- **What is wrong**: ⚠ DESK-REJECT RISK — The rendered URL `https://github.com/Gpgabriele125/CoTRationalization` exposes a personal username, breaking double-blind anonymity.
- **Why it matters**: ICLR requires anonymity; a identifying repository link in the submission PDF is grounds for desk rejection.
- **Minimal fix**: Replace with an anonymized mirror (e.g., anonymous.4open.science) or state "code will be released upon acceptance"; remove the username-bearing URL from the PDF.

- **Severity**: high
- **Page**: 10–12
- **Element**: layout (appendix structure)
- **What is wrong**: Appendix lettering is duplicated/out of order: "A Slice Development Narrative" (p.10), then "B Detailed Statistical Tables" and "C Extraction Robustness" (p.11), then a second "A Extended Replications and Controls" (p.12) whose subsections A.1–A.8 run through p.19.
- **Why it matters**: In-text citations ("Appendix C", "§A.6", "Appendix A") become ambiguous; reviewers cannot trust cross-references.
- **Minimal fix**: Renumber so letters are unique and ordered (e.g., A = Extended Replications, B = Statistical Tables, C = Extraction Robustness, D = Slice Narrative); recompile and verify all `\ref` citations.

- **Severity**: high
- **Page**: 15
- **Element**: figure (Figure 3)
- **What is wrong**: Bottom panel: the rotated y-axis label ("FW − QO") is clipped at the left margin; the DeepSeek bar (+0.97) is cut off at the panel top and its value annotation is half-clipped by the panel border. Top panel: the legend box collides with the tall DeepSeek red bar.
- **Why it matters**: This figure carries the protocol-uniform conditioning check; clipped labels/annotations make key values unreadable and look careless.
- **Minimal fix**: Increase top-panel legend margin or move legend to empty upper-left; extend bottom-panel ylim (or cap the bar with a break symbol) so "+0.97" renders fully inside the axes; add left margin so the y-label is not trimmed.

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 4)
- **What is wrong**: Legend uses wrong/inconsistent family names ("Owen-2.5", "Owen-base", "Owen 3" vs. paper's "Qwen"); the "Override fades (CC acc → 0.4–0.9)" annotation box overlaps the Qwen3 line and star marker.
- **Why it matters**: Naming inconsistency reads as an error and the overlap obscures both the annotation text and a data series in the central mechanistic plot.
- **Minimal fix**: Rename legend entries to Qwen/Phi/Mistral/Distill consistently; shift the "Override fades" box to the empty region right of the 8B point (or add a white face with no line crossing).

- **Severity**: medium
- **Page**: 3
- **Element**: figure (Figure 2)
- **What is wrong**: The legend block is separated from the schematic by a large blank band (~5 lines of whitespace), appearing as an orphaned float unrelated to the diagram; schematic text (R₁…R₅, condition labels) is very small.
- **Why it matters**: Readers must map colors by eye across a gap; the figure looks broken rather than designed.
- **Minimal fix**: Anchor the legend directly beneath the schematic (remove the vertical stretch in the included graphic) and bump schematic font sizes to ≥ caption size.

- **Severity**: medium
- **Page**: 2
- **Element**: figure/caption (Figure 1)
- **What is wrong**: Internal notes say "Qwen 2.5-3B, N=100" while the caption says N=300; the right table shows Suffix Δ = −.050 but the caption and inset box state −0.040.
- **Why it matters**: Numeric disagreement between figure and caption undermines trust in the headline 19× collapse.
- **Minimal fix**: Regenerate the figure with the N=300 values (or relabel notes to N=100 and harmonize Δ to one consistent value across table, box, and caption).

- **Severity**: low
- **Page**: 11
- **Element**: table (Table 4)
- **What is wrong**: Table 4 floats at the top of the page, above the "B Detailed Statistical Tables" heading that introduces it, so it visually appears to belong to Appendix A.
- **Why it matters**: Momentary confusion about which appendix the table supports.
- **Minimal fix**: Use `[!htbp]`/`H` placement after the Appendix B heading, or move the heading text so the table follows its first citation.

- **Severity**: low
- **Page**: 1
- **Element**: layout (line numbering)
- **What is wrong**: Line numbering begins at "000" instead of 1.
- **Why it matters**: Cosmetic, but reviewers citing line numbers will be off by one or confused.
- **Minimal fix**: Set the lineno package to start at 1.

- **Severity**: low
- **Page**: 19
- **Element**: layout
- **What is wrong**: Final page ends at line ~998 leaving ~27 numbered blank lines of dead space.
- **Why it matters**: Minor aesthetic waste; could be reclaimed.
- **Minimal fix**: Let the last appendix flow to fill the page or end the document after the final paragraph.

## High-Value Missing Visuals

- **Page or section**: Page 15 (Figure 4) / Section 7.1–A.1 scale-gradient results
- **Proposed visual**: Add a second panel (or twin axis) to Figure 4 plotting format-determination sensitivity (suffix Δ under standard-format corruption) at 3B/7B/14B/32B alongside the FW curve.
- **Why it improves the paper**: The paper's central claim is a *double dissociation* (override attenuates with scale while format-determination persists then vanishes); currently the two effects are only juxtaposed in text and separate tables.
- **Evidence it would clarify or support**: The 8.5× format-determination ratio at 14B (Δ=−0.17 vs. −0.02), max |Δ|=0.020 at 32B, and FW gradient 1.00 → 0.30 → 0.010 (7B → 14B → 32B) would be visible as diverging curves in one panel.

## Overall Visual Verdict
- **Status**: Blocking Visual Issues
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Remove/anonymize the username-bearing GitHub link (⚠ desk-reject risk).
  2. Fix appendix lettering (duplicate "A", out-of-order B/C) and Table 4 float placement.
  3. Repair Figure 3 clipping/legend collisions and Figure 4 legend naming/annotation overlap; harmonize Figure 1 N and Δ values with its caption.

Stop.