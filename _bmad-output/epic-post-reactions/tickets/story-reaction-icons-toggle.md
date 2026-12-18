---
tracker_id: "5"
remote: "https://github.com/farzadjamshidi/blog-bmad/issues/5"
id: 2
type: story
title: "Reaction icons toggle"
parent: epic-post-reactions
covers: [REQ-07, REQ-08, REQ-12]
invariants: []
context: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md", "repositories/blog-blazor/AGENTS.md"]
after: [1]
assignee: ""
refined: true
hitl: false
risk: low
tracker_status: backlog
---

# Reaction icons toggle

## Description

On the post page, users see their own reactions highlighted and select an icon to add or remove a reaction. It uses the own-reaction data that story 1 adds to each post read. All work is in `blog-blazor`.

## Requirements

- **REQ-07 — Highlight:** WHILE a user has a reaction on the open post, the web app shall highlight the icon of that reaction type.
- **REQ-08 — Select again to remove:** WHEN a user selects a highlighted reaction icon, the web app shall remove that user's reaction of that type.
- **REQ-12 — Failed request:** IF a request to add or remove a reaction fails, THEN the web app shall show an error message.

## Invariants & Boundaries

- Binding invariants: none beyond the API rules that story 1 enforces.
- Must not change: selecting an icon that is not highlighted adds a reaction of that type.
- Must not change: the page shows all three reaction types with their counts, including types with a count of 0.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-07 | Open a post where the user has a Love and another user has a Like | Love is highlighted; Like is not | Component test and browser |
| REQ-07 | Select Like and Love on a post with no own reactions | Both icons are highlighted, and each count rises by 1 | Browser |
| REQ-08 | Select the highlighted Like while also having a Love | The Like count falls by 1 and its highlight goes away; Love stays highlighted | Component test and browser |
| REQ-12 | An add request gets a 5xx response, and another gets no response | An error message appears each time | Component test |
| REQ-12 | A remove request gets a 4xx response, and another gets no response | An error message appears each time | Component test |
| REQ-12 | Remove a reaction that was already removed in another tab | An error message appears | Browser, two tabs |

Verify: on a post with other users' Likes, a user selects Like twice. The count goes up by one with a highlight, then returns to the start with no highlight.

## References

- parent — _bmad-output/epic-post-reactions/epic-post-reactions.md, section Requirements
- prd — _bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md, sections "Journeys and flows" (UJ-1) and "Rules, edge cases and failure modes"
- conventions — repositories/blog-blazor/AGENTS.md, "Conventions that differ from defaults" (status checks, `Snackbar` errors, hand-copied response types) and "Known pitfalls" (automatic retries)

## Notes

- Decision (2026-12-18): after a failed add or remove, the page shows the error message and does not reload the post. A reaction removed in another tab can stay highlighted until the user reloads the page.
- Decision (2026-12-18): there is no UX design for this story, so the builder chooses how the highlight looks.
- Decision (2026-12-18): risk is low, because the API enforces every rule.
