---
name: nido-issue
description: Write a ticket for this repo's Nido Board in the team format (what & why, acceptance criteria, DoD by type) and file it on the board. Use when asked to write, create, file or refine an issue or ticket in this repo.
argument-hint: "[what the ticket is about, or an issue number to refine]"
---

# Write a Nido Board ticket

Every ticket on the Nido Board uses the same format, so anyone on the team (or an agent) can pick it up from the issue alone. The reader has **only the issue**: nothing from chats, calls or this conversation. Keep it short: the whole body fits on one screen.

Talk to the user in their language. Write the issue in **English**.

## Steps

### 1. Collect the ask

Get what needs to happen, why it matters now, and who it is for. Pick the **type** (see [DoD by type](#dod-by-type)). For a `code` ticket, look at the repo and name the files or modules involved.

To refine an existing issue, start from `gh issue view <n> --comments`.

Done when: you can say what, why and the type in two sentences.

### 2. Close the gaps

A **gap** is anything a teammate would have to guess: a criterion that can't be checked, unclear scope, missing context that lives in someone's head. Ask the user about each one, **one question at a time**, with 2–4 concrete options and your recommendation marked (AskUserQuestion when available). Wait for the answer before the next question.

Also settle the two board fields:

- **Priority.** P0: blocks other work or has a deadline this week. P1: normal work for the coming weeks. P2: nice to have. Recommend one from the facts and let the user pick.
- **Size.** Propose one, by effort: XS under 1h, S a few hours, M about a day, L 2–3 days. XL means the ticket is too big: propose splitting it into separate tickets.

Done when: every acceptance criterion is checkable, scope is clear, and type, priority and size are decided.

### 3. Draft

Write the draft to a scratch file outside the repo, following the [template](#template). Drop the optional sections when they have nothing to say.

### 4. Publish

Show the user the title, type, priority, size and full body. After they approve, file it from the repo root:

```bash
# 1. Create the issue (refining: gh issue edit <n> --body-file <draft>)
gh issue create --title "<title>" --body-file <draft> --label <type>

# 2. Add it to the board; prints the item id (also works if it is already there)
gh project item-add 1 --owner jkalicha --url <issue-url> --format json --jq .id

# 3. Field and option ids for Status, Priority and Size
gh project field-list 1 --owner jkalicha --format json --jq '.fields[] | select(.options) | {name, id, options}'

# 4. Set Status=Backlog, Priority and Size: one call per field
gh project item-edit --project-id PVT_kwHOCeV13M4BvZOn --id <item-id> --field-id <field-id> --single-select-option-id <option-id>
```

If `gh` reports a missing `project` scope, ask the user to run `! gh auth refresh -s project` once, then retry from step 2.

Done when: the issue exists with its type label, is on the board in Backlog with Priority and Size set, and you have reported its URL.

## Template

Title: imperative and short, e.g. `Draft the AI security and data management plan`. The label carries the type; the title has no prefix.

```markdown
## What & why
2–4 sentences: what needs to happen, who it is for, and what it unblocks or why it matters now.

## Context
(optional) Links, prior decisions, and anything from chats or calls pasted in word for word. For `code`: the files or modules involved.

## Acceptance criteria
- [ ] Outcomes specific to this ticket that someone who didn't do the work can check.
- [ ] e.g. code: "Given X, doing Y shows Z". document: "Each risk listed has a mitigation".

## Out of scope
(optional) What this ticket deliberately leaves out.

## DoD
<the checklist for this ticket's type, copied verbatim from below>
```

**Acceptance criteria vs DoD.** Acceptance criteria are written fresh for each ticket: what *this* work must deliver. The DoD is the team's fixed quality bar for the type, copied as is. A check that only matters for this ticket goes in the acceptance criteria.

## DoD by type

Each type is also the issue's label.

**`code`**: features, fixes, anything that ends in a PR.
```markdown
- [ ] PR reviewed by another team member and merged into `main`
- [ ] Tests cover the acceptance criteria and pass
- [ ] README or docs updated if how something is used or run changed
```

**`document`**: thesis deliverables, plans, analyses.
```markdown
- [ ] Reviewed by another team member
- [ ] Final version linked in this issue
```

**`research`**: interviews, market research, validation.
```markdown
- [ ] Findings summarized in a comment on this issue, with sources
- [ ] Decisions or next steps that came out of it filed as new issues
```

**`admin`**: forms, paperwork, emails.
```markdown
- [ ] Done or sent, with the receipt or confirmation pasted in this issue
```
