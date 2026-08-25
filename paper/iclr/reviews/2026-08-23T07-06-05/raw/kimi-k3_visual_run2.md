# Paper Visual Audit

## Scope
- Pages reviewed: 1–19
- Total pages: 19 (main text pp. 1–9; references begin p. 9; appendices pp. 10–19)

## Summary
The paper uses the correct ICLR 2027 template with line numbers, proper anonymization ("Anonymous authors"), a Broader Impact statement, and the required AI Use Statement (p. 9). Main text fits within 9 pages before references — no desk-reject risks detected. Tables are generally clean and well-typeset (Tables 1–9 render correctly). The main visual problems concentrate in the two key schematic figures: Figure 2 has overlapping/clipped text labels in its left label column, and Figure 1 carries confusing duplicate "N=100" sub-labels that contradict its own caption (N=300). Figure 4 has likely marker/color collisions between families. Table 2's footnote apparatus is overloaded and hard to parse. Overall: solid submission, but the two central figures — which carry the paper's main claim — need repair.

## Findings

- **Severity**: high
- **Page**: 3
- **Element**: figure
- **What is wrong**: In Figure 2 (the five-condition protocol schematic), the left-side condition labels overlap: "(2) Suffix corrupt" and "(3) Suffix corrupt (stripped)" collide vertically (lines ~112–115), and the red annotation text ("collapse 19×", "ratio", arrow markers) overlaps the Δ values (−0.76, −0.04) in the right column. The "Key:" note at the bottom is in very small italic text.
- **Why it matters**: This is the paper's central methodological schematic; garbled, overlapping labels make the five-condition design — the basis of the main claim — hard to read and look unpolished to reviewers.
- **Minimal fix**: Increase row spacing in the label column (or shorten labels to "Suffix corrupt" / "Suffix corrupt, answer removed"), move the red "collapse 19×" annotation outside the value column, and enlarge the key/legend font.

- **Severity**: medium
- **Page**: 2
- **Element**: figure / caption
- **What is wrong**: Figure 1's two mini-tables each carry the sub-label "Qwen 2.5-3B, N=100", while the caption states "(Qwen 2.5-3B, N=300)". Unlike Figure 2's caption (which explains the N=100-vs-300 distinction), Figure 1's caption does not. The boxed in-figure annotation ("Same model, same examples…") also largely duplicates the caption text.
- **Why it matters**: A reader sees a direct numeric contradiction between the figure labels and the caption for the paper's headline result (19× collapse), inviting doubts about which N the statistics come from.
- **Minimal fix**: Either relabel the sub-captions to N=300 or add the same clarifying sentence used in Figure 2's caption ("panel annotations illustrate one N=100 example batch"); trim the redundant boxed text.

- **Severity**: medium
- **Page**: 16
- **Element**: figure
- **What is wrong**: In Figure 4, "Mistral" and "Distill" appear to use near-identical red downward-triangle markers, and their points at 7B (FW ≈ 0.98 / 1.00) overlap with Qwen-base (0.90), making the markers hard to distinguish. The gray annotation boxes ("Override dominant", "Override fades", "Near-zero") overlap the plot area near data points.
- **Why it matters**: This figure is the main cross-scale evidence (the 3B→32B attenuation gradient); indistinguishable series and occluded points weaken the central mechanistic claim.
- **Minimal fix**: Give each family a distinct color *and* marker shape, add slight horizontal jitter or callout labels for the clustered 7B points, and move annotation boxes into empty plot regions.

- **Severity**: medium
- **Page**: 5
- **Element**: table
- **What is wrong**: Table 2 carries seven distinct footnote symbols (↑, *, **, ‡, ∥, ¶, §) with a dense, small-font footnote block set in a ragged multi-column layout with hanging wrapped lines (e.g., the ‡ and ¶ notes wrap awkwardly across the column boundaries).
- **Why it matters**: The footnotes encode essential provenance (N per cell, extraction caveats); their current density makes the main cross-model evidence table genuinely hard to audit.
- **Minimal fix**: Consolidate footnotes (e.g., one "N=100 unless noted" note), set the notes as a single full-width block with one symbol per line, and consider moving per-row N's into a dedicated column.

- **Severity**: low
- **Page**: 7
- **Element**: caption
- **What is wrong**: Table 3's caption is a six-line wall of text enumerating every model's N, dataset version, and correction policy.
- **Why it matters**: Key per-row provenance is buried in prose; reviewers must parse a paragraph to learn each row's sample size.
- **Minimal fix**: Add an "N / slice" column to the table and shorten the caption to the shared protocol description.

- **Severity**: low
- **Page**: 15
- **Element**: figure
- **What is wrong**: In Figure 3's bottom panel, positive bars are purple and negative bars gray, but this color encoding is never stated in the legend or caption.
- **Why it matters**: The conditioned gap FW−QO is the decision-critical diagnostic; its sign encoding should be self-evident.
- **Minimal fix**: Add one caption clause ("purple = positive gap, gray = negative") or a small legend.

- **Severity**: low
- **Page**: 19
- **Element**: text
- **What is wrong**: The bold inline heading "Distillation hypothesis (preliminary)." (line 987) is rendered with stretched inter-word spacing across the line, looking like a mis-justified heading.
- **Why it matters**: Minor, but visually jarring in an otherwise clean appendix.
- **Minimal fix**: Merge it into a single bold lead-in phrase without forced justification, e.g., "\textbf{Distillation hypothesis (preliminary).}" followed by the paragraph on the same line.

- **Severity**: low
- **Page**: 4
- **Element**: layout
- **What is wrong**: The wrapped continuation line of bullet **B** in §6.1 is indented differently from the continuation lines of bullets A, C, and D.
- **Why it matters**: Cosmetic inconsistency in a prominently placed enumerated design list.
- **Minimal fix**: Rebuild the list with a uniform `itemize`/description environment.

## High-Value Missing Visuals

- **Page or section**: §6.3 / Table 2 (p. 5)
- **Proposed visual**: A compact grouped bar chart of positional Δ (prefix / middle / suffix) for original vs. answer-stripped formats across the key models (Qwen 2.5-3B, 7B, 14B, Phi-3-mini, DeepSeek-R1-7B).
- **Why it improves the paper**: The 19× suffix-sensitivity collapse is the paper's headline finding, but it currently exists only as numbers inside dense tables (Fig. 1 mini-tables, Table 2). A single visual "before/after" of the suffix bar would make the mechanism claim immediately graspable.
- **Evidence it would clarify or support**: Δ_suffix = −0.760 → −0.040 (3B), the 9.3× attenuation at 7B, and the MATH replication — all currently tabulated in Table 2.

- **Page or section**: §7 (Three-Prerequisite Protocol, p. 6)
- **Proposed visual**: A small flowchart/checklist diagram of the three prerequisites (question-only control → format characterization → all-position sweep) with the decision outcome at each gate.
- **Why it improves the paper**: The protocol is the paper's main methodological deliverable; a one-glance schematic would aid adoption far more than the current enumerated list, and Figure 2 already shows the authors can produce such schematics.
- **Evidence it would clarify or support**: The "Concrete application" paragraph (a→b→c procedure) and the §9.2 re-analysis demonstrating reversed conclusions under format control.

## Overall Visual Verdict
- **Status**: Needs Polish
- **Top 1-3 visual fixes** before the next reviewer round:
  1. Fix the overlapping condition labels and annotation collisions in Figure 2 (p. 3) — the paper's central schematic.
  2. Reconcile the N=100 sub-labels vs. N=300 caption in Figure 1 (p. 2).
  3. Disambiguate the overlapping series markers in Figure 4 (p. 16) and simplify Table 2's footnote block (p. 5).