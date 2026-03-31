---
name: epic-ticket-breakdown
description: >
  Use this skill when Ben wants to break an epic down into individual tickets or tasks.
  Triggers include: "break this into tickets", "what tickets do we need", "split this up",
  "how would you structure the work", "what are the dev tasks", or any time Ben has an
  epic summary (ideally from epic-kickoff) and wants to move toward implementation.
  Produces a structured ticket list with suggested owners, acceptance criteria stubs,
  and logical sequencing. Use after epic-kickoff has been run, or if Ben provides
  enough context directly.
---

# Epic Ticket Breakdown Skill

## Purpose

Takes an epic summary (from `epic-kickoff` or provided directly) and produces a structured, sequenced list of tickets ready to be created in a tracker (e.g. Jira).

---

## Input

Expect one or more of:
- Output from `epic-kickoff` (preferred)
- A pasted design brief or epic description
- Answers to clarifying questions from the kickoff stage
- A Figma link (note it; don't block on it if not available)
- A project name — if mentioned, read the following files from the vault before producing tickets:
  - `Projects/<name>/overview.md` — goal, roles, Figma, constraints
  - `Projects/<name>/jira-tickets.md` — existing tickets to avoid duplicating
  - `Projects/<name>/tech-notes.md` — technical decisions and architecture context
  - `Projects/<name>/learnings.md` — insights and gotchas worth building into acceptance criteria

Vault root: `/Users/youdb01/Library/Mobile Documents/iCloud~md~obsidian/Documents/Work`

If the input feels thin or ambiguous, flag it before producing tickets — a bad breakdown wastes more time than a short clarifying question.

---

## Ticket Structure

For each ticket, produce:

```
**[T-N] Ticket title**
Type: [Feature / Spike / Bug / Chore / Design]
Suggested owner: [Role — UXer / Dev / Tester / PM]
Depends on: [T-N, or "none"]
Size hint: [S / M / L / XL — rough only]

**What:**
One or two sentences describing what needs to be done.

**Acceptance criteria:**
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

**Open questions:**
- Anything that needs resolving before this ticket can be started or signed off
```

---

## Sequencing Rules

Group tickets into phases:

### Phase 1: Discovery & Design
- UX explorations, design sign-off, any spike work
- Nothing should be built until Phase 1 outputs exist

### Phase 2: Core Build
- Main implementation tickets
- Order by dependency — list blockers first

### Phase 3: QA & Iteration
- Tester tickets, edge cases, accessibility checks
- Performance / analytics instrumentation

### Phase 4: Release & Review
- Feature flag / release ticket
- Metrics review / experiment readout (if applicable)

Not every epic needs all four phases — omit phases that don't apply and say why.

---

## Role Mapping

Use these defaults when suggesting ticket owners:

| Role | Typical ticket types |
|---|---|
| UXer | Design explorations, design sign-off, UX spike |
| Dev | Implementation, technical spike, performance work |
| Tester | QA tickets, accessibility checks, regression |
| PM | Metrics definition, stakeholder sign-off, experiment setup |
| Work stream owner | Phase 1 kick-off, Phase 4 retrospective |

If a role hasn't been confirmed (TBC from kickoff), note it as such rather than guessing.

---

## Tone & Style

- Ticket titles should be action-oriented: "Add Figma embed support to live text posts" not "Figma embeds"
- Acceptance criteria should be testable — avoid vague phrases like "works correctly"
- Be honest about uncertainty: if a ticket's scope is unclear, say so in the open questions
- British spelling throughout

---

## Output Note

At the end of the breakdown, add a short section:

**What to do next:**
- If tickets look good → suggest taking them into the tracker and tagging `epic-stakeholder-brief` to brief the relevant people
- If Figma hasn't been reviewed yet → suggest running `epic-figma-notes` before finalising Phase 2 tickets
- If experiment/metrics setup is needed → flag it as a PM action before Phase 3
