# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
Overall rendering is clean and template-compliant: tables (1–9) are well-formed, math renders correctly, and anonymity/AI-statement/page-limit checks pass. The main defects are in the two schematic/plot figures: Figure 2 has genuinely overlapping text in its left condition column, an illegible micro-annotation near the Δ arrows, a legend stranded far below the diagram, and a large dead zone on page 3; Figure 4 has tiny annotation boxes, one of which collides with a data marker. Figure 3 is acceptable with minor label crowding. No desk-reject risks detected.

## Findings

- **Severity**: high
- **Page**: 3
- **Element**: figure (Figure 2, left label column)
- **What is wrong**: The condition labels "(2) Suffix corrupt (standard)" and "(3) Suffix corrupt (stripped)" overprint each other; "(standard)" collides with the "(3) Suffix" line and renders as strikethrough-style garbage. Additionally, the tiny annotation text next to the arrows between "−0.76" and "−0.04" is overprinted and illegible.
- **Why it matters**: Figure 2 is the paper's protocol schematic—the single most important orienting visual. Overlapping text in a core figure reads as broken rendering and forces reviewers to guess condition names.
- **Minimal fix**: Increase row spacing (or reduce font/label length, e.g., "(2) Suffix corrupt (std)") so each condition label occupies its own row; delete or enlarge the micro-text beside the Δ arrows.

- **Severity**: medium
- **Page**: 3
- **Element**: figure layout (Figure 2)
- **What is wrong**: The legend block is stranded ~40% of the figure height below the diagram, leaving a large empty band (roughly lines 118–123), and the figure float leaves another blank gap (lines ~135–140) before body text resumes. The internal title also says "Three-Condition Design" while the schematic and caption describe five conditions.
- **Why it matters**: Wasted vertical space on a page that already pushes text down, and the title/condition mismatch invites confusion about the experimental design.
- **Minimal fix**: Dock the legend directly beneath or beside the schematic (single compact strip), let the float shrink to natural height, and retitle to "Five-Condition Design" (or explicitly label the three core conditions).

- **Severity**: medium
- **Page**: 16
- **Element**: figure (Figure 4)
- **What is wrong**: Annotation boxes ("Override dominant", "Override fades", "Near-zero") use a near-illegible micro-font, and the "Override fades (CC acc → 0.4–0.9)" box overlaps the purple Qwen3 8B star marker and line segment. X-axis ticks "7B 8B" are crowded together.
- **Why it matters**: The scale-attenuation trend is a central claim; annotations that collide with markers or vanish at print size undermine the takeaway.
- **Minimal fix**: Raise annotation font to ≥8 pt, move the "Override fades" box off the 8B marker (e.g., below the line, with a short leader), and add horizontal jitter/spacing between the 7B and 8B ticks.

- **Severity**: low
- **Page**: 15
- **Element**: figure (Figure 3, bottom panel)
- **What is wrong**: Negative-bar value labels ("−0.21", "−0.29") sit very close to the zero axis and tick-label region; small error-bar caps on near-zero bars (e.g., DeepSeek QO) are barely visible.
- **Why it matters**: Minor readability issue; values are still recoverable from the caption/text.
- **Minimal fix**: Offset negative-bar labels below the bar ends with a consistent margin, or drop per-bar labels and rely on the caption.

- **Severity**: low
- **Page**: 19
- **Element**: text/layout (Appendix D.7)
- **What is wrong**: The run-in heading "Distillation hypothesis (preliminary)." is justified with a large inter-word gap ("Distillation **hypothesis** (preliminary)"), and the page ends with ~15 empty numbered lines after the paragraph.
- **Why it matters**: Cosmetic, but sloppiness in the final appendix page slightly hurts venue fit.
- **Minimal fix**: Reword the heading (e.g., "Distillation hypothesis (preliminary).") without forced justification, and let the following section or content flow up to remove the dead zone.

- **Severity**: low
- **Page**: 2
- **Element**: figure (Figure 1)
- **What is wrong**: Sub-caption model lines ("Qwen 2.5-3B, N=100") render in a very small font directly under the table rules; the highlighted suffix row's red tint slightly reduces contrast of ".210"/"−.760".
- **Why it matters**: Values are still readable; this is a polish item only.
- **Minimal fix**: Bump the sub-caption size ~1 pt and lighten the highlight tint or bold the key numbers instead.

## High-Value Missing Visuals

- **Page or section**: §7.2 (Answer Relocation to Context-Header Prefix), pages 6–7
- **Proposed visual**: A two-row mini-schematic in the style of Figure 2 showing (a) suffix format with "answer = X" as the final step vs. (b) prefix format with the "Context:" header answer before Q, identical reasoning body shaded the same in both.
- **Why it improves the paper**: The relocation control is spatially defined (answer moved from suffix to header); a compact diagram would make the within-example control instantly parsable, mirroring Figure 2's visual language.
- **Evidence it would clarify or support**: The ΔFW = 0.570 drop (p<10⁻¹⁰) when moving the wrong answer from suffix to prefix header (lines 371–373).

No other missing visuals recommended; existing tables/figures otherwise cover the claims.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Fix Figure 2's overlapping condition labels and illegible Δ-arrow micro-text; dock the legend and remove the dead vertical band (page 3).
  2. Make Figure 4 annotations legible and non-colliding (enlarge font, move "Override fades" off the 8B marker, separate 7B/8B ticks).
  3. Clean up residual layout blemishes: D.7 heading justification gap and trailing blank space (page 19), and Figure 3 negative-bar label placement.

Stop.