# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The paper renders in the correct ICLR template with line numbers, anonymous header, and generally clean tables (Tables 3–9 are well formed). The main visual damage is concentrated in the two schematic figures: Figure 2 has colliding condition labels on the left and a detached, far-away legend; Figure 4 has an annotation box overlapping a data line. Figure 1's caption contradicts the figure's own N annotation. Table 2's footnote block is a dense symbol soup with two notes per line. A broken run-in heading on page 19 ("Distillation hypothesis (preliminary).") renders with stretched inter-word gaps. Format compliance looks safe: main text ends on page 9 before references, AI use statement present, no anonymity leaks detected.

## Findings

- **Severity**: high
- **Page**: 3
- **Element**: figure (Figure 2, left label column)
- **What is wrong**: The wrapped condition labels collide: "(standard)" from condition (2) overprints the wrapped "(3) Suffix corrupt (stripped)" label, producing interleaved, partially strikethrough-looking text. Additionally, the tiny "Δ=" glyphs next to the −0.76/−0.04 arrows on the right collide with the edges of the row boxes.
- **Why it matters**: Figure 2 is the central protocol schematic; reviewers must map rows 1–5 to conditions, and the overlapping labels make conditions (2) and (3) hard to parse at a glance.
- **Minimal fix**: Increase vertical spacing (or reduce font/label width) in the left label column so each wrapped label stays within its row; remove or reposition the micro "Δ=" annotations so they don't touch the boxes.

- **Severity**: medium
- **Page**: 3
- **Element**: figure (Figure 2, layout)
- **What is wrong**: Large empty vertical band between the schematic (ends ~line 118) and the legend (lines 124–125); the legend is a small right-aligned strip visually disconnected from the diagram it explains.
- **Why it matters**: Wastes vertical space and forces the reader to map colors from memory; the figure feels unfinished rather than publication-ready.
- **Minimal fix**: Crop the figure's internal whitespace and dock the legend directly beneath the schematic, centered, as a single-row color key.

- **Severity**: medium
- **Page**: 2
- **Element**: figure/caption (Figure 1)
- **What is wrong**: The figure's internal annotation reads "Qwen 2.5-3B, N=100" under both tables, but the caption below states "N=300". Unlike Figure 2 (which explicitly explains the N=300 vs N=100 distinction), Figure 1 gives no reconciliation.
- **Why it matters**: Sample-size inconsistency in a headline figure invites confusion or suspicion of sloppy reporting, especially since the 19× collapse claim rests on this ablation.
- **Minimal fix**: Make the caption and in-figure annotation agree (or add the same parenthetical explanation used in Figure 2).

- **Severity**: medium
- **Page**: 5
- **Element**: table footnotes (Table 2)
- **What is wrong**: Eight footnote symbols (↑, *, **, ◦, †, ‖, ¶, §) are packed into six lines with two notes sharing one line, mismatched indents, and a continuation line ("Δ=+0.117 …") that appears centered under the wrong note.
- **Why it matters**: Table 2 is the densest evidence table in the paper; readers cannot quickly match symbols to caveats, and the baseline-drop caveat—the most important qualifier—is visually buried.
- **Minimal fix**: One footnote per line, ordered by symbol, with hanging indents; move the "directional under baseline-drop caveat" qualifier to its own line attached to the ◦ note.

- **Severity**: medium
- **Page**: 19
- **Element**: text (section heading, D.7)
- **What is wrong**: The run-in bold heading renders as "Distillation          hypothesis          (preliminary)." with full-line justified inter-word spacing, i.e., a broken heading format.
- **Why it matters**: Looks like a typesetting error on the first line of an appendix section; trivially fixable but signals poor polish.
- **Minimal fix**: Reformat as a standard run-in paragraph heading (e.g., "\paragraph{Distillation analysis (preliminary).}" without forced justification) matching D.1–D.8 style.

- **Severity**: low
- **Page**: 16
- **Element**: figure (Figure 4)
- **What is wrong**: The "Override fades (CC acc → 0.4–0.5)" annotation box overlaps the purple Qwen3 line segment and sits on the 8B star marker's path; x-axis tick labels "7B 8B" are nearly touching.
- **Why it matters**: Slightly obscures the only within-Qwen3 trajectory point at 8B, which the caption explicitly discusses.
- **Minimal fix**: Shift the annotation box ~0.1 down-left into empty plot area and add minor tick spacing (or a log-scale gap) between 7B and 8B labels.

- **Severity**: low
- **Page**: 15
- **Element**: figure (Figure 3)
- **What is wrong**: In the top panel, error bars for near-zero FW rates (Qwen 32B, DeepSeek-R1-7B QO) dip below the y=0 axis line; in the bottom panel, the "−0.21"/"−0.29" value labels sit very close to the bar/axis boundary.
- **Why it matters**: Whiskers below zero for a rate that is bounded at 0 read as a plotting artifact (likely symmetric Wilson intervals drawn unclipped).
- **Minimal fix**: Clip error bars at 0 (asymmetric intervals) or note in the caption that intervals are clipped; nudge negative value labels to avoid axis collision.

- **Severity**: low
- **Page**: 19
- **Element**: layout
- **What is wrong**: Roughly the bottom half of page 19 (lines ~1010–1025) is blank after section D.8 ends.
- **Why it matters**: Minor waste of appendix space; could absorb overflow from the dense pages 13–14.
- **Minimal fix**: Let D.8 flow naturally or pull subsequent content up; not blocking.

- **Severity**: low
- **Page**: 2
- **Element**: figure (Figure 1)
- **What is wrong**: The boxed callout inside the figure ("Same model, same examples…") verbatim-duplicates the caption immediately below it.
- **Why it matters**: Redundant text doubles the vertical cost of an already tall figure stack on page 2.
- **Minimal fix**: Delete the in-figure callout box and keep only the caption.

## High-Value Missing Visuals

- **Page or section**: Section 6.3 / Table 2 (page 5)
- **Proposed visual**: A compact grouped bar or point-range plot of suffix Δ by chain format (GSM8K-v1, stripped, neutral-stripped) for 3B/7B/14B, with the baseline-drop caveat shaded.
- **Why it improves the paper**: The paper's core claim (19× collapse at 3B, 9.3×/8.5× persistence at 7B/14B, vanishing at 32B) is currently distributed across Table 2 cells, six footnotes, and three prose paragraphs; a single plot would make the dissociation between override and format-determination immediately visible.
- **Evidence it would clarify or support**: Directly visualizes the H3 position-deltas and the three-stage scale dissociation described in §D.1 (lines 709–716), which reviewers must currently reconstruct mentally.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Redraw Figure 2's left label column to eliminate the (2)/(3) label collision and dock its legend under the schematic (page 3).
  2. Reconcile Figure 1's N=100 in-figure annotation with the N=300 caption (page 2).
  3. Reformat Table 2 footnotes to one-per-line and fix the broken justified heading in D.7 (pages 5, 19).

Stop.