---
name: epic-kickoff
description: >
  Use this skill whenever Ben starts a new Epic or is about to kick off a piece of work on the Live Team.
  Triggers include: "I've got a new epic", "we're starting work on X", "kicking off a new project",
  "here's a design brief", "starting a new workstream", or any time Ben pastes in a Figma link, design
  brief, or initiative description and wants to know what to do next. Also trigger when Ben mentions
  Epic-level concepts like UX assignee, workstream, tester, PM, initiative, or Live Pages work.
  This skill produces a plain-English epic summary and a focused set of clarifying questions to resolve
  before work begins. Always use this as the starting point — other epic skills build on its output.
---

# Epic Kickoff Skill

## Purpose

Takes whatever Ben brings — a pasted brief, Confluence link, Figma URL, initiative description, or a mix — and produces:

1. A structured **Epic Summary** in plain English
2. A focused list of **Clarifying Questions** to resolve before work starts
3. A **suggested next step** pointing to whichever sub-skill is most relevant

---

## Domain Context

Ben works on the **BBC Live Team**. The team builds and iterates on Live Pages — event-driven pages covering sport, news, and public service content.

Epics sit within initiatives. Each epic has:
- A **UXer**, **PM (project manager)**, **tester**, and **work stream owner** assigned
- A **Figma document** and **design brief**
- A set of **individual tickets** (the implementation tasks)
- A connection to a **Live Team initiative**

### Loading initiatives

At the start of every kickoff, read the file at `references/initiatives.md`. This file is maintained by Ben and contains all current and past initiatives with their workstreams and problem areas.

**If Ben has not already specified which initiative this epic belongs to**, list the initiative names from `references/initiatives.md` and ask:

> "Which initiative is this epic working towards? [list options from file]"

Wait for a response before producing the Epic Summary. Once confirmed, use the relevant initiative's context (goal, problem areas, workstreams) to populate the **Workstream** and **Initiative fit** fields in the summary.

**If the epic clearly maps to an initiative** based on what Ben has provided (e.g. he mentions the initiative by name), confirm it briefly rather than asking: *"I'll treat this as sitting under [Initiative Name] — let me know if that's wrong."*

**If Ben wants to add a new initiative**, direct him to add it to `references/initiatives.md` using the template at the bottom of that file.

---

## Input Handling

Ben may provide any combination of:

| Input type | How to handle |
|---|---|
| Pasted text brief | Read directly |
| Project name (e.g. "BBC Fours", "Key Highlights Carousel") | Read `Projects/<name>/overview.md` automatically before doing anything else. Also read `Projects/<name>/tech-notes.md` and `Projects/<name>/jira-tickets.md` if they exist — use these to inform the summary and questions. |
| Confluence/wiki link | Note the URL, ask Ben to paste the relevant content if you can't fetch it |
| Figma URL | Note it for use with `epic-figma-notes` skill later; extract any written description if available |
| Initiative name | Match against `references/initiatives.md` |
| Partial info | Work with what's there; use the clarifying questions to fill gaps |

### Loading project files

If Ben mentions a project by name, resolve it to the vault path:
- Vault root: `/Users/youdb01/Library/Mobile Documents/iCloud~md~obsidian/Documents/Work`
- Project files: `Projects/<project-name>/overview.md`, `tech-notes.md`, `jira-tickets.md`, `learnings.md`

Read whichever of these files exist before producing any output. Use them to:
- Pre-populate the Epic Summary (goal, roles, Figma link, known constraints)
- Surface gaps or open questions that aren't yet resolved in the notes
- Avoid asking questions already answered in the project files

---

## Output Format

### 1. Epic Summary

Produce a concise summary using this structure:

```
**Epic:** [Name or best guess at name]
**Workstream:** [Which workstream this sits in, based on domain context]
**Initiative fit:** [One sentence on how this epic contributes to the Live Team goal]
**Goal:** [What success looks like for this epic]
**Assigned roles:** [List what's known: UXer, PM, tester, work stream — mark unknowns as TBC]
**Figma:** [URL if provided, otherwise TBC]
**Key constraint or risk:** [Anything that stands out from the brief as a likely blocker or open question]
```

### 2. Clarifying Questions

Produce a short, prioritised list of questions Ben should get answers to before work begins. Aim for 5–8 questions. Focus on:

- Anything that would block ticket creation or design sign-off
- Ambiguities in scope (what's in vs out)
- Dependencies on other epics or teams
- Anything the design brief leaves undefined
- Metrics: how will success be measured?

Format as a numbered list. Group into two buckets if helpful: **Before kickoff** (blockers) and **Before build** (can wait a little).

### 3. Suggested Next Step

End with a short paragraph pointing Ben toward the most relevant next skill:

- If roles and goals are clear → suggest `epic-ticket-breakdown`
- If stakeholder alignment is needed first → suggest `epic-stakeholder-brief`
- If Figma has been shared and needs reviewing → suggest `epic-figma-notes`
- If all three are needed → say so and suggest the order

---

## Tone & Style

- Plain English, no filler
- British spelling
- Concise — the summary should fit on one screen
- Don't invent information; mark anything unknown as TBC
- If the brief is thin, say so clearly and lean harder on the clarifying questions

---

## References

See `references/initiatives.md` for all Live Team initiatives, their goals, problem areas, and workstreams. **This file should be kept up to date by Ben as initiatives are added or change.** A template for adding new initiatives is included at the bottom of that file.