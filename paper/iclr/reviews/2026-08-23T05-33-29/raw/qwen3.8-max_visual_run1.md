# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The paper is generally clean: correct ICLR template, line numbers, anonymity intact, main text ends on page 9 with an AI Use Statement present. Tables 1–9 render intact and are readable. The main visual weaknesses are in the figures: Figure 3 has legend/label collisions and clipped annotations, Figure 4 has a duplicated/truncated legend and an overlapping annotation box, and Figure 2 suffers from a detached legend plus large whitespace bands and a near-illegible micro-annotation. Minor issues: tangled Table 2 footnote block, inconsistent leading-zero formatting in Figure 1, and a stretched paragraph heading in §D.7.

## Findings

- **Severity**: high
- **Page**: 15
- **Element**: figure (Figure 3)
- **What is wrong**: In the top panel, the legend is drawn inside the axes and the tallest bar (DeepSeek‑R1‑7B, FW≈0.97) strikes through the legend text "FW (followed-wrong)". In the bottom panel, the "+0.97" value label is clipped by the top panel edge, the negative gap labels (−0.21, −0.29) collide with the axis line, and the rotated y‑axis label "FW−QO" is partially cut off.
- **Why it matters**: Figure 3 is the primary protocol-uniform scale summary; clipped or struck-through text forces readers to guess values and looks unpolished at review time.
- **Minimal fix**: Move the legend outside the plotting area (e.g., above the top panel or below the x‑axis), expand the y‑limits or place value labels inside the bars, and add left-margin room