# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19

## Summary
The submission uses the correct ICLR 2027 template (line numbers, "Under review" header, anonymous author block) and is largely clean. Anonymity is preserved (no author names, acknowledgments, or identifying URLs; the `microsoft/phi-4` and `deepseek-ai/...` strings are model hub paths, not author identifiers). An AI Use Statement is present (p. 9), and the main text ends on page 9 with references beginning on the same page — at, but not over, the 9-page limit. Tables are generally well-formed. The main visual weaknesses are: (1) two small annotation/legend rendering problems in Figures 3 and 4 (clipped error bar, awkward legend wrap, duplicate legend labels), (2) Figure 2's tiny in-figure text and a title/caption mismatch, and (3) Figure 1 being table-based where a bar chart would communicate the headline 19× collapse far better. No desk-reject risks.

## Findings

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 3, top panel)
- **What is wrong**: The FW bar for DeepSeek-R1-7B (value ≈ 0.98–1.0) reaches the top plot boundary and its Wilson error bar appears clipped by the upper frame of the panel.
- **Why it matters**: A clipped confidence interval hides the uncertainty on one of the five key scale points; reviewers may read it as a plotting error or missing data.
- **Minimal fix**: Extend the y-axis upper limit to ~1.1, or cap error bars with a small headroom margin in the plotting call.

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 3, top-panel legend)
- **What is wrong**: The legend label "FW (followed-wrong)" wraps mid-word ("follo / wed-wrong") because the legend box is too narrow.
- **Why it matters**: A broken legend label looks unpolished in the paper's key scale-gradient figure and momentarily confuses parsing.
- **Minimal fix**: Widen the legend box or shorten labels to "FW" / "QO" (the caption already defines both).

- **Severity**: medium
- **Page**: 15
- **Element**: figure (Figure 4)
- **What is wrong**: (a) The legend contains two entries both labeled "Qwen3" (the purple star and the darker purple star appear identically named), making the 8B vs. 14B Qwen3 points indistinguishable from the legend. (b) The annotation box "Override fades (CC acc → 0.4–0.9)" overlaps the purple Qwen3 line segment.
- **Why it matters**: Duplicate legend labels are a genuine comprehension bug in the figure supporting the central scale-attenuation claim; the overlapping callout obscures a data series.
- **Minimal fix**: Rename entries (e.g., "Qwen3-8B", "Qwen3-14B") or annotate points directly; move the "Override fades" callout into empty space in the lower-right region.

- **Severity**: medium
- **Page**: 3
- **Element**: figure (Figure 2)
- **What is wrong**: (a) In-figure text (row labels, "Suffix Δ" values, the key box, and the six-entry legend) is rendered very small — near or below the caption font size. (b) The figure's internal title says "Three-Condition Design" while the caption and text describe a five-condition design.
- **Why it matters**: This is the protocol schematic a reviewer will look for first; sub-caption-size text strains readability, and the 3-vs-5-condition mismatch creates a visible internal inconsistency.
- **Minimal fix**: Increase in-figure font sizes ~20–30% (the figure has horizontal room), and retitle to "Five-Condition Design" (or "Three-Condition Core + Controls").

- **Severity**: medium
- **Page**: 2
- **Element**: figure / caption (Figure 1)
- **What is wrong**: The caption states "(Qwen 2.5-3B, N=300)" but both table footnotes inside the figure read "Qwen 2.5-3B, N=100". The inconsistency is visible on the rendered page.
- **Why it matters**: Sample size is load-bearing for this paper's headline 19× collapse claim; a visible N mismatch invites reviewer doubt about which number is real.
- **Minimal fix**: Reconcile the N (presumably the figure footnotes should read N=300, or the caption should explain the N=100 pilot vs. N=300 main run).

- **Severity**: low
- **Page**: 5
- **Element**: table (Table 2) + footnotes
- **What is wrong**: The table carries seven distinct footnote symbols (†, *, **, ‡, ‖, ¶, §) with a dense, awkwardly centered footnote block beneath; several cells carry stacked markers (e.g., "0.10∗∗", "—‖").
- **Why it matters**: The cross-scale ablation table is central evidence, but the footnote thicket slows reading and several dagger symbols are hard to distinguish at print size.
- **Minimal fix**: Consolidate footnotes (merge the †/§/¶ protocol-detail notes into one "protocol details" note), and left-align the footnote block.

- **Severity**: low
- **Page**: 3
- **Element**: caption (Figure 2)
- **What is wrong**: The caption is ~9 lines of dense prose (lines 127–135), nearly duplicating §4 text.
- **Why it matters**: Long captions bury the figure's actual message and inflate the page without adding information.
- **Minimal fix**: Trim to ~3 lines (conditions list + the 19× takeaway); move protocol details to §4.

- **Severity**: low
- **Page**: 19
- **Element**: layout
- **What is wrong**: Page 19 ends at line ~1002 with roughly half the page blank. Cosmetic only (appendix tail).
- **Why it matters**: Negligible; noted for completeness.
- **Minimal fix**: None required.

- **Severity**: info (compliance check)
- **Page**: 9
- **Element**: layout
- **What is wrong**: Main text (through Conclusion) ends on page 9, with Broader Impact / Reproducibility / AI Use Statement / References following on the same page. The paper is exactly at the 9-page main-text limit.
- **Why it matters**: No violation, but any added content will push over the limit.
- **Minimal fix**: None; keep a buffer when revising.

## High-Value Missing Visuals

- **Page or section**: §5 / Figure 1 (page 2) and Table 2 (page 5)
- **Proposed visual**: Replace (or augment) the Figure 1 table pair with a grouped bar chart: x-axis = corruption region (prefix / middle / suffix), paired bars = GSM8K-v1 vs. GSM8K-stripped Δ accuracy, with the −0.76 → −0.04 suffix pair visually emphasized. Optionally a small heatmap version of Table 2 across models.
- **Why it improves the paper**: The entire paper rests on one comparison — suffix sensitivity collapses ~19× when only the answer statement is removed. As rendered, the reader must mentally subtract numbers across two small tables; a bar chart makes the collapse immediate and is far more persuasive in a 9-page paper where Figure 1 is the first visual impression.
- **Evidence it would clarify or support**: The Δ=−0.760 → −0.040 collapse (Figure 1 caption, §6.3) and the same reversal across Qwen/Phi rows of Table 2.

- **Page or section**: §7.1 / main text (currently Figure 4 lives on page 15 in the appendix)
- **Proposed visual**: Promote a compact version of the Figure 4 scale-attenuation plot (FW vs. model scale, by family) into the main text, after fixing the legend/overlap issues noted above.
- **Why it improves the paper**: The generation/consumption dissociation and scale gradient (strong override at 3B–8B, attenuation at 14B, near-zero at 32B) is described as "the central mechanistic result," yet the main text presents it only through prose numbers in Table 3. The figure already exists — it is simply misplaced in the appendix.
- **Evidence it would clarify or support**: FW 1.00 (7B) → 0.30 (Phi-4 14B) → 0.010 (32B) gradient and the five-family 3B–8B consistency claim (§7.1, Figure 4 caption).

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Fix Figure 3/4 rendering bugs: clipped DeepSeek error bar, broken "follo/wed-wrong" legend wrap, duplicate "Qwen3" legend labels, and the overlapping "Override fades" callout.
  2. Resolve the Figure 1 N=100 vs. N=300 caption mismatch and Figure 2's "Three-Condition" vs. five-condition title mismatch, and enlarge Figure 2's in-figure text.
  3. Convert Figure 1 into a bar chart of the original-vs-stripped positional deltas and move a cleaned Figure 4 into the main text — the two claims the paper most needs reviewers to see at a glance.