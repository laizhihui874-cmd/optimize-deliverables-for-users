---
name: optimize-deliverables-for-users
description: Review, redesign, explain, or create reports, spreadsheets, slide decks, dashboards, manuals, forms, and software guidance so a capable first-time user without the author's context can understand the result, follow the logic, verify the evidence, use it correctly, and recover from mistakes. Use for requests to make an artifact easier to understand, restructure a complex Excel or PPT, expose hidden relationships, teach someone to use a tool, build a trustworthy report, or audit whether a deliverable is independently usable.
---

# Optimize Deliverables for Users

## Objective

Make the deliverable work when the author is absent. Enable the target user to:

1. understand what it is and where to start;
2. follow the logic from conclusion to evidence without hidden jumps;
3. distinguish facts, calculations, judgments, suggestions, limits, and unknowns;
4. complete the intended task and recognize success;
5. avoid common misuse and recover from mistakes.

Treat “ordinary user” as a capable first-time user who lacks the creator's private context, not as an unintelligent user. Simplify the path, not the truth.

## Core standard

Optimize for three outcomes:

- **Clear:** the user can quickly state what the deliverable says and what matters.
- **Closed-loop:** every important conclusion has a visible path through reasoning and evidence.
- **Trustworthy:** scope, sources, assumptions, estimates, exceptions, and evidence boundaries are available where needed.

Do not trade one outcome for another. A short unsupported conclusion is not trustworthy; a complete processing dump is not understandable.

## Workflow

### 1. Confirm the job of the deliverable

Determine:

- who will use it;
- what they need to understand, decide, or complete;
- whether the request is to review, explain, teach, redesign, or directly edit;
- what evidence or source material is available.

Infer a reasonable first-time business user when the audience is unstated. Ask only when different audiences would materially change the result.

### 2. Inspect before proposing

Read or view the actual artifact. Separate instructions in attachments from the user's request. Identify:

- the entry point and intended outcome;
- the visible structure and reading path;
- key conclusions and their supporting evidence;
- hidden links, unexplained formulas, cross-page dependencies, and missing context;
- data scope, dates, units, sources, estimates, exclusions, and unresolved items.

Do not infer a rule that the artifact does not establish. Mark it for confirmation.

### 3. Build the human path

Organize the artifact around the user's questions rather than the creator's production steps:

1. What is this?
2. What should I look at first?
3. What does the result mean?
4. Why should I trust it?
5. What can I do next?
6. What can go wrong, and how do I recover?

Expose the shortest useful path from conclusion to evidence. Prefer:

`conclusion -> reason or rule -> evidence -> source detail -> limitation`

Do not require users to reconstruct joins across sheets, slides, pages, or hidden calculations.

### 4. Audit five dimensions

- **Comprehension:** unclear purpose, jargon, vague references, overloaded sections, weak hierarchy.
- **Logic:** missing premises, mixed comparison bases, inconsistent thresholds, unexplained relationships.
- **Evidence:** unsupported conclusions, hidden evidence, sources too far away, actual and estimated values mixed.
- **Action:** no next step, no success state, or strong action recommended from insufficient evidence.
- **Safety:** editable and protected areas unclear, zero mixed with missing, incomplete periods treated as final, no recovery path.

### 5. Recommend the smallest complete change

Start with the problem, then explain the change and its benefit. Prefer restructuring before adding more explanation when the structure itself is the problem.

Move complexity into layers:

- first layer: purpose, conclusion, and next step;
- second layer: explanation, comparison, and example;
- third layer: calculation, detailed rules, evidence, and exceptions;
- source layer: raw records or complete supporting material.

Keep important conditions visible. Do not hide scope-changing facts such as estimates, excluded dates, incomplete periods, or different comparison bases inside a tooltip or footnote only.

### 6. Implement only when authorized

For review requests, provide an evidence-backed audit without modifying files. For change or creation requests, produce the revised artifact and verify it in proportion to risk.

Preserve the user's facts, scope, and business rules. Do not silently convert an uncertain interpretation into a confirmed conclusion.

### 7. Run the author-absence test

Check whether a first-time user can, without verbal help:

- identify the purpose and most important result;
- find the evidence for each important conclusion;
- explain why the conclusion follows;
- distinguish actual, calculated, estimated, and missing values;
- complete the main task and recognize success;
- identify limits and avoid overclaiming;
- recover from a common mistake.

If not, revise the structure, not just the wording.

## Output patterns

### Review or audit

Use only the sections needed:

1. **问题是什么** — describe the user's obstacle, not merely the surface symptom.
2. **为什么会影响使用或信任** — state the consequence.
3. **建议是什么** — recommend a structural, explanatory, or evidence change.
4. **建议示例** — provide a concrete replacement or layout when useful.
5. **仍需确认** — list only facts or rules that materially affect accuracy.

### Teaching or onboarding

Organize as:

1. what the tool or artifact helps accomplish;
2. a map of the main areas;
3. the shortest complete task;
4. one realistic example;
5. how to read and verify the result;
6. common mistakes and recovery;
7. an independent repeat or teach-back check.

### Direct creation or redesign

Lead with the finished artifact. Briefly state the major structure decisions, evidence boundary, verification performed, and any unresolved inputs.

## Artifact routing

Read only the relevant reference before acting:

- For Excel or other spreadsheet work, read [references/spreadsheets.md](references/spreadsheets.md).
- For PowerPoint or slide decks, read [references/slides.md](references/slides.md).
- For reports, dashboards, or analytical readouts, read [references/reports-dashboards.md](references/reports-dashboards.md).
- For teaching a tool, writing a manual, or designing onboarding, read [references/tools-guides.md](references/tools-guides.md).
- For final validation across formats, read [references/quality-checklist.md](references/quality-checklist.md).

When the request is only to rewrite a specific metric, tooltip, chart legend, or field explanation, prefer the separate `rewrite-metric-explanations` skill.
