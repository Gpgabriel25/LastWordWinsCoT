# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The paper renders in a correct ICLR-style template with intact anonymity, an AI-use statement, and main text ending on page 9 before references — no desk-reject triggers visible. Tables (1–9) are generally well-formed and readable. The main visual weaknesses are in the figures: Figure 2's legend is detached from its schematic leaving a large dead band and contains micro-text that collides with arrows; Figure 3 has clipped/overprinted axis and value labels and a legend that collides with the tallest bar; Figure 4 has an annotation box overwritten by a data marker, duplicated legend entries, and cramped tick labels. Table 2's footnote block is a hard-to-parse jumble. None of these block comprehension entirely, but they are below venue polish bar.

## Findings

- **Severity**: high
- **Page**: 15
- **Element**: figure (Figure 3)
- **What is wrong**: Bottom panel: the "+0.97" value label is clipped by the top panel border (only half the glyphs visible), and the rotated y-axis label "FW − QO" is overprinted on / clipped by the tick labels. Top panel: the legend box sits on top of the DeepSeek-R1-7B bar, obscuring its value label and touching the error bar.
- **Why it matters**: Clipped text and label–legend collisions are classic rendered-PDF defects that make the figure look broken and hide the single most important data point (the 7B/DeepSeek override).
- **Minimal fix**: Expand y-limits or move value labels inside the bars; add left margin / move the ylabel outward; relocate the top-panel legend to an empty region (e.g., upper-left) or shrink it.

- **Severity**: medium
- **Page**: 3
- **Element**: figure (Figure 2)
- **What is wrong**: The color legend is detached from the schematic by a large empty band (it floats near the caption instead of under the panel), making the figure appear split/broken. The "19× collapse" micro-annotation between the two arrows is tiny and collides with the arrow graphics; condition labels on the left are near the legibility limit.
- **Why it matters**: Readers must map six fill colors without a nearby legend; the mechanism annotation ("19× collapse") is the key message but is the least readable text in the figure.
- **Minimal fix**: Anchor the legend directly beneath the schematic (remove the vertical gap), enlarge the "19× collapse" annotation and offset it clear of the arrows, and bump left-column label font size.

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 4)
- **What is wrong**: The annotation box "Override fades (CC acc → 0.4–0.9)" is overwritten by the purple Qwen3 line and its 7B star marker, garbling "0.4–0.9". The legend lists "Qwen3" twice with different markers, and the "7B 8B" x-tick labels are cramped together.
- **Why it matters**: The fade annotation is a core claim (attenuation at 14B); marker-over-text rendering and ambiguous duplicate legend entries undermine it.
- **Minimal fix**: Move the annotation box off the purple line (e.g., below-right with a leader arrow), disambiguate legend entries (e.g., "Qwen3-8B" vs "Qwen3-14B"), and add spacing or rotate the 7B/8B tick labels.

- **Severity**: medium
- **Page**: 5
- **Element**: table (Table 2 footnotes)
- **What is wrong**: The symbol footnotes (∗, ∗, , ‡, ¶, , §, ∘) render as a densely packed, irregularly indented block with two footnotes sharing lines and continuation lines set at odd offsets.
- **Why it matters**: Reviewers will repeatedly consult these caveats (baseline-drop caveat, N per row); the current layout forces re-reading to match symbols to rows.
- **Minimal fix**: Set each footnote as its own paragraph with a hanging indent, ordered by symbol appearance.

- **Severity**: low
- **Page**: 2
- **Element**: figure (Figure 1)
- **What is wrong**: Number formatting omits leading zeros (".210", "−.760") while the caption and body text use "0.210", "−0.760"; sub-caption font ("Qwen 2.5-3B, N=100") is very small.
- **Why it matters**: Minor consistency/legibility issue, but easy to fix and visible in a flagship figure.
- **Minimal fix**: Use consistent 0-padded decimals in the table cells and raise sub-caption size ~1 pt.

- **Severity**: low
- **Page**: 19
- **Element**: layout
- **What is wrong**: The final appendix page ends after ~20% of the page, leaving a large empty numbered region (lines ~1004–1025).
- **Why it matters**: Cosmetic; wastes a page and looks unfinished.
- **Minimal fix**: Tighten appendix text or merge final subsections so the last page fills more evenly (optional).

## High-Value Missing Visuals
- None recommended. The paper already includes a protocol schematic (Fig. 2), conditioning check (Fig. 3), and scale-gradient plot (Fig. 4); adding more plots would be redundant. Effort is better spent fixing the rendered figures above.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Figure 3: unclip the "+0.97" label and "FW − QO" axis label; move the legend off the DeepSeek bar.
  2. Figure 2: reattach the legend to the schematic and enlarge the "19× collapse" annotation.
  3. Figure 4: resolve the annotation/marker collision and duplicate "Qwen3" legend entries; reformat Table 2 footnotes for readability.

Stop.