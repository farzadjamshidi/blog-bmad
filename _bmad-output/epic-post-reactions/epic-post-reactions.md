---
tracker_id: "3"
remote: "https://github.com/farzadjamshidi/blog-bmad/issues/3"
type: epic
title: "Post reactions that belong to a user"
invariants: [INV-1, INV-2, INV-3]
sources: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md"]
companions: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md"]
after: []
refined: true
risk: medium
---

# Post reactions that belong to a user

## Description

Reactions do not record who made them. A user can react to one post many times, and any logged-in user can remove anyone's reaction through the API. This epic gives each reaction one owner and lets users remove their own reactions from the post page.

## Outcome

Each user has at most one reaction of each type per post, sees their own reactions highlighted, and can remove only their own.

## Invariants

- **INV-1 — One owner:** Every reaction shall have exactly one owner.
- **INV-2 — One of each type:** The database shall hold at most one reaction per user, post and type.
- **INV-3 — Owner-only removal:** The API shall let only the owner remove a reaction.

## Requirements

- **REQ-01 — Add a reaction:** WHEN a user adds a reaction type they do not have on a post, the API shall save one reaction owned by that user.
- **REQ-02 — Repeated add:** IF a user adds a reaction type they already have on a post, THEN the API shall return the existing reaction as a success.
- **REQ-03 — Remove own reaction:** WHEN the owner removes a reaction, the API shall delete only that reaction.
- **REQ-04 — Refuse other users:** IF a user tries to remove another user's reaction, THEN the API shall reject the request as forbidden.
- **REQ-05 — Current counts:** WHEN a reaction is added or removed, the API shall return the new counts and engagement score on the next read of that post.
- **REQ-06 — Own reactions:** WHEN a user reads a post, the API shall identify which reactions on that post belong to that user.
- **REQ-07 — Highlight:** WHILE a user has a reaction on the open post, the web app shall highlight the icon of that reaction type.
- **REQ-08 — Select again to remove:** WHEN a user selects a highlighted reaction icon, the web app shall remove that user's reaction of that type.
- **REQ-09 — Missing reaction:** IF a user tries to remove a reaction that does not exist, THEN the API shall report that the reaction was not found.
- **REQ-10 — Deleted user:** WHEN a user profile is deleted, the API shall delete all reactions owned by that user.
- **REQ-11 — Old reactions:** WHEN the database migration runs, the migration shall delete every reaction that has no owner.
- **REQ-12 — Failed request:** IF a request to add or remove a reaction fails, THEN the web app shall show an error message.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants |
| --- | --- | --- | --- |
| **1. Reactions have owners** | The API enforces ownership and uniqueness, and tells each user which reactions are theirs (`blog`). | REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-09, REQ-10, REQ-11 | INV-1, INV-2, INV-3 |
| **2. Reaction icons toggle** | Users see their own reactions and add or remove them from the post page (`blog-blazor`). | REQ-07, REQ-08, REQ-12 | None |

## Done when

- A user completes journey UJ-1 (react, then remove) in the browser against the local backend.
- A direct API request to remove another user's reaction is refused, and the count does not change (UJ-2, INV-3).
- INV-1, INV-2, REQ-10 and REQ-11 pass against the SQL Server container.
- Every other requirement passes its test.

## Boundaries

- Non-goal: showing who reacted to a post. Users see only counts and their own highlights.
- Non-goal: new reaction types, reactions to comments, and changes to reaction weights.
- Non-goal: notifications about reactions.
- Non-goal: usage targets, because this is a dev-only project.

## References

- prd — _bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md, sections "Journeys and flows", "Requirements" and "Rules, edge cases and failure modes"
- conventions — repositories/blog/AGENTS.md
- conventions — repositories/blog-blazor/AGENTS.md

## Notes

- Decision (2026-12-18): the two stories, their order and their coverage come unchanged from the PRD's slice map. There is one story per repository, because each needs its own pull request.
- Decision (2026-12-18): the migration deletes all existing reactions, because none has an owner. Every count and engagement score restarts at 0.
