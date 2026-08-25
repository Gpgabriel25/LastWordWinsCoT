# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The paper uses the correct ICLR 2027 template with proper anonymity ("Anonymous authors"), a visible AI Use Statement (p. 9), and main text that ends on page 9 with references beginning on the same page — compliant with the ≤9-page limit, though exactly at the boundary. Tables are generally clean and well-typeset (Tables 1, 3, 5–9). The main visual weaknesses are concentrated in the figures: Figure 3's legend obscures a data bar, Figure 4 contains a duplicated legend entry, and Table 2's dense multi-symbol footnote apparatus is hard to parse. Several minor consistency and float-placement issues exist but do not block comprehension.

## Findings

- **Severity**: high
- **Page**: 15
- **Element**: figure (Figure 3, top panel)
- **What is wrong**: The legend ("FW (followed-wrong)" / "QO (question-only)") is placed inside the axes at the upper right and overlaps the DeepSeek-R1-7B FW bar, which reaches 1.00 — the single largest and most decision-relevant value in the panel. The top of the red bar is hidden behind the legend box. Additionally, the "+0.97" annotation for the bottom panel's last bar floats in the gap between the two panels, visually ambiguous as to which panel it belongs to.
- **Why it matters**: The obscured bar is the paper's headline "complete override" datum for DeepSeek-R1-7B; a reviewer cannot verify its height at a glance, and the floating annotation invites misreading.
- **Minimal fix**: Move the legend outside the axes (e.g., above the panel or to the right), or set `ylim` headroom and place the legend in the empty upper-left. Reposition the "+0.97" label directly above its bar inside the bottom panel.

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 4)
- **What is wrong**: The legend lists "Qwen3" twice (two purple star entries with identical labels). The "Override fades (CC acc → 0.4–0.9)" annotation box also overlaps the purple Qwen3 connecting line, and the red Mistral marker at ~7B collides with the "Override dominant" callout box.
- **Why it matters**: A duplicated legend entry signals the figure was not proofed and leaves the reader guessing which series is which (e.g., Qwen3-8B vs. Qwen3-14B). Annotation/marker collisions reduce readability of the cluster near FW ≈ 1.0.
- **Minimal fix**: Disambiguate the two Qwen3 entries (e.g., "Qwen3-8B", "Qwen3-14B") and nudge annotation boxes into empty plot regions.

- **Severity**: medium
- **Page**: 5
- **Element**: table (Table 2)
- **What is wrong**: The table carries seven different footnote markers (†, *, **, ‡, ¶, ‖, §, and "↑"), and the footnote block below is densely packed in an irregular two-column layout that is difficult to scan. Using "↑" as a footnote marker is especially confusing in a paper where arrows denote directional/inferential caveats elsewhere (e.g., "Δ=−0.76 → −0.04"). Boldface cells (e.g., 0.210, 0.130, 0.011) are never defined in the caption.
- **Why it matters**: This is the paper's central cross-scale evidence table; readers must be able to decode which rows carry caveats without hunting through a cluttered footnote wall.
- **Minimal fix**: Consolidate footnotes (fewer markers, numbered sequentially), replace "↑" with a standard symbol, set the footnote block in a single justified column, and add "Bold = dominant corruption position" (or equivalent) to the caption.

- **Severity**: medium
- **Page**: 7
- **Element**: layout / float placement
- **What is wrong**: Section 7.2.1 ends page 6 with "Results (N=100, Qwen-2.5-7B-Instruct, GSM8K-v1):" but the corresponding bullet-point results appear on page 7 *after* Table 3, which belongs to Section 7.1. The colon dangles across a page turn and an intervening full-width float.
- **Why it matters**: Readers following the relocation-control result must jump past an unrelated table to find the promised results, weakening the logical flow of a core claim.
- **Minimal fix**: Push Table 3 to the top of page 7 and let the 7.2.1 bullets immediately follow their lead-in, or move the "Results (N=100...):" sentence to the top of page 7.

- **Severity**: low
- **Page**: 3
- **Element**: figure (Figure 2)
- **What is wrong**: Internal labels of the schematic (condition names, "Suffix Δ" annotations "−0.76 / −0.04 / 19× collapse", and the legend strip) are set in very small type, near the edge of comfortable readability at print size. There is also a large whitespace band between the figure and the resuming text ("valid but arithmetically…").
- **Why it matters**: Figure 2 is the protocol definition figure; if annotations are squint-inducing, reviewers may skip it and misunderstand the five-condition design.
- **Minimal fix**: Increase in-figure font sizes by 1–2 pt and tighten the float spacing.

- **Severity**: low
- **Page**: 2
- **Element**: figure (Figure 1)
- **What is wrong**: The boxed callout text ("Same model, same examples, same reasoning — only the answer statement removed. Suffix sensitivity collapses ≈19× …") duplicates the caption almost verbatim. Numeric precision is also inconsistent (box: Δ=−0.76 → −0.04; caption: Δ=−0.760 → −0.040).
- **Why it matters**: Redundant text wastes space in a 9-page-limited paper, and inconsistent precision looks unpolished.
- **Minimal fix**: Keep either the callout or the caption sentence, and harmonize decimal places (paper-wide: FW values appear as both 0.63 and 0.647/0.920 in different tables).

- **Severity**: low
- **Page**: 11
- **Element**: layout
- **What is wrong**: Table 4 renders *above* the Appendix B heading ("Detailed Statistical Tables") whose only content is the sentence "Table 4 reports full statistical details…". The table visually belongs to Appendix A's region but is referenced by B.
- **Why it matters**: Minor navigational confusion in the appendix.
- **Minimal fix**: Move the Table 4 float after the Section B heading, or merge the one-sentence Section B into Appendix A.

- **Severity**: low
- **Page**: 18
- **Element**: text
- **What is wrong**: The bold run-in heading "Distillation hypothesis (preliminary)." is stretched across a full justified line with large inter-word gaps before the paragraph continues.
- **Why it matters**: Cosmetic, but noticeable ragged spacing in an otherwise clean document.
- **Minimal fix**: Put the bold lead-in and following text on the same typeset paragraph (it appears a forced line break separates them).

## Format Compliance Check
- Anonymity: ✅ no author names, affiliations, acknowledgments, or deanonymizing links visible (`deepseek-ai/…` is a public model identifier, not an author artifact).
- Page limit: ✅ main text ends on page 9 (References begin on the same page). At the limit — any added content will overflow.
- AI Use Statement: ✅ present (p. 9).
- Template: ✅ ICLR 2027 header, margins, and citation style correct.
- No ⚠ DESK-REJECT RISK items identified.

## High-Value Missing Visuals

- **Page or section**: §6.2 (Table 1, p. 4)
- **Proposed visual**: A compact grouped bar chart of the 2×2 factorial (cells A/B/C/D, grouped by model scale 3B vs 8B), with accuracy on the y-axis and fw-rate annotated on the wrong-answer cells.
- **Why it improves the paper**: The paper's central claim — "whether the answer line is correct matters far more than whether reasoning is correct" (Δacc ≈ 0.56–0.94 vs ≈ 0.01–0.05) — currently lives only in a four-cell table. A two-panel bar chart would make the answer-line dominance ordering (A≈C ≫ B>D) visible in one glance.
- **Evidence it would clarify or support**: Table 1 values (A: 1.00/1.000, B: 0.40/0.353, C: 0.95/0.987, D: 0.02/0.047) and the "Cross-scale convergence" paragraph on p. 5, which argues the ordering replicates across scales — exactly the pattern a grouped bar chart displays best.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1–3 visual fixes** before the next reviewer round:
  1. Fix Figure 3: move the legend off the DeepSeek-R1-7B FW=1.00 bar and re-anchor the floating "+0.97" annotation.
  2. Fix Figure 4: remove the duplicated "Qwen3" legend entry (label as Qwen3-8B / Qwen3-14B) and de-collide the annotation boxes.
  3. Clean up Table 2's footnote apparatus: fewer, numbered markers; replace "↑"; single-column footnote block; define boldface in the caption.