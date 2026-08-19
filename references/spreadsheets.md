# Spreadsheet guidance

## Start by choosing the workbook type

Distinguish:

- **Analysis workbook:** supports exploration, transformations, helper calculations, and repeated analysis.
- **Human delivery workbook:** supports reading, verification, and decisions.

Do not deliver an analysis workbook unchanged when the user needs a human delivery workbook. Keep complex processing in a clearly separated calculation workbook or calculation area; do not make it a prerequisite for understanding the conclusion.

## Default human delivery structure

Prefer no more than four primary sheets unless the business questions genuinely require more:

1. **结论总览:** objective, scope, confirmed conclusions, key numbers, evidence links, unresolved items.
2. **关键证据:** human-readable joined records that directly support the conclusions.
3. **原始明细:** order-, SKU-, transaction-, or record-level source detail.
4. **口径说明:** dates, sources, formulas, inclusion/exclusion rules, duplicates, estimates, limitations.

Organize additional sheets by user question, not by processing stage. Avoid chains such as “raw -> clean1 -> clean2 -> helper -> summary” in the primary reading path.

## Make evidence relationships visible

- Put the fields needed to verify a claim in one evidence table whenever practical.
- State at the top of each sheet: what question it answers, what it proves, and what it does not prove.
- Provide hyperlinks from conclusions to evidence and from evidence to source detail.
- Aim for important evidence to be reachable within two navigation steps.
- Do not keep a critical relationship only in formulas, hidden columns, hidden sheets, color conventions, or the creator's memory.
- When two sources must be matched, display the match key and both sides of the comparison in the same row.

## Reduce structural burden

- Show only decision-relevant columns by default; keep supporting detail available but separate.
- Use functional sheet and column names.
- Distinguish input, formula, result, warning, and source areas visually and with text, not color alone.
- Freeze headers, apply useful filters, set readable widths, and keep units visible.
- Preserve formulas where ongoing recalculation is required, but do not make users reverse-engineer cross-sheet formulas to understand a conclusion.

## Protect meaning and safety

- Separate actual, calculated, estimated, and manually entered values.
- Display `0` as zero; reserve blank or `—` for genuinely unavailable values and explain the convention.
- Show data cutoff, date range, currency, aggregation direction, and denominator.
- Label incomplete periods and estimated results.
- State which cells may be edited and protect important formulas when appropriate.
- Include a small reconciliation or control total so users can confirm that the workbook is complete.

## Validate

Ask whether a first-time user can answer within a short orientation:

- What does this workbook prove?
- What is the main conclusion?
- Which sheet contains the supporting evidence?
- How do two related tables or sources connect?
- Which conclusions remain unconfirmed?

If the answer requires reconstructing the data-processing pipeline, redesign the workbook.
