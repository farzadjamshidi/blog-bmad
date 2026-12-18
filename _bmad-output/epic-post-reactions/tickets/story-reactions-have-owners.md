---
tracker_id: "4"
remote: "https://github.com/farzadjamshidi/blog-bmad/issues/4"
id: 1
type: story
title: "Reactions have owners"
parent: epic-post-reactions
covers: [REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-09, REQ-10, REQ-11]
invariants: [INV-1, INV-2, INV-3]
context: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md", "repositories/blog/AGENTS.md"]
after: []
assignee: ""
refined: true
hitl: false
risk: medium
tracker_status: backlog
---

# Reactions have owners

## Description

The API gives every reaction one owner, keeps one of each type per user and post, and lets only the owner remove it. Each post read tells the user which reactions are theirs, in enough detail for story 2 to highlight and remove them. All work is in `blog`.

## Requirements

- **REQ-01 — Add a reaction:** WHEN a user adds a reaction type they do not have on a post, the API shall save one reaction owned by that user.
- **REQ-02 — Repeated add:** IF a user adds a reaction type they already have on a post, THEN the API shall return the existing reaction as a success.
- **REQ-03 — Remove own reaction:** WHEN the owner removes a reaction, the API shall delete only that reaction.
- **REQ-04 — Refuse other users:** IF a user tries to remove another user's reaction, THEN the API shall reject the request as forbidden.
- **REQ-05 — Current counts:** WHEN a reaction is added or removed, the API shall return the new counts and engagement score on the next read of that post.
- **REQ-06 — Own reactions:** WHEN a user reads a post, the API shall identify which reactions on that post belong to that user.
- **REQ-09 — Missing reaction:** IF a user tries to remove a reaction that does not exist, THEN the API shall report that the reaction was not found.
- **REQ-10 — Deleted user:** WHEN a user profile is deleted, the API shall delete all reactions owned by that user.
- **REQ-11 — Old reactions:** WHEN the database migration runs, the migration shall delete every reaction that has no owner.

## Invariants & Boundaries

- Binding invariants: `INV-1` (one owner), `INV-2` (one of each type), `INV-3` (owner-only removal)
- Must not change: existing routes and response fields, because the current web app must keep working until story 2 merges.
- Must not change: deleting a post still deletes its reactions.
- Must not add: any response that tells a user who else reacted.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01 | One user adds Like and Love to a post; a second user adds Like | Three reactions are saved, each with the right owner | Automated test |
| REQ-01 | A user reacts to their own post | The reaction is saved | Automated test |
| REQ-02 | A user adds Like twice, one after the other | Both requests succeed and return the same reaction; the count rises by 1 | Automated test |
| REQ-02, INV-2 | A user sends the same add twice at the same moment | Both requests succeed; one reaction is saved | Parallel requests against the SQL Server container |
| REQ-03 | The owner of a Like and a Love removes the Like | Only that Like is deleted; their Love and other users' Likes stay | Automated test |
| REQ-04, INV-3 | Another user, the post's author and a moderator each try to remove the reaction | Each gets 403; the count does not change | Automated test, plus one direct API request |
| REQ-05 | Read a post, add a reaction, read again at once; repeat for a removal | Each second read shows the new counts and engagement score | API requests within the 30-second cache period |
| REQ-06 | Two users read the same post within the cache period | Each response identifies only the caller's own reactions | API requests as two users |
| REQ-09 | Remove a reaction that was already removed | 404 | Automated test |
| REQ-10 | Delete a profile that has reactions on its own post and on another user's post | The profile and all its reactions are gone; other users' reactions on the remaining post stay | Run the delete against the SQL Server container |
| REQ-11 | Run the migration on a database that holds old reactions | The migration succeeds and no old reaction remains | SQL Server container |
| INV-1 | Insert a reaction with no owner directly in the database | The database rejects it | SQL Server container |

Verify: two users react to the same post. Each sees only their own reactions as theirs, and the API refuses when one tries to remove the other's.

## References

- parent — _bmad-output/epic-post-reactions/epic-post-reactions.md, section Requirements
- prd — _bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md, sections "Journeys and flows" (UJ-2) and "Rules, edge cases and failure modes"
- conventions — repositories/blog/AGENTS.md, "Conventions that differ from defaults" (ownership checks, shared post cache) and "Known pitfalls" (cascade paths)

## Notes

- Decision (2026-12-18): risk is medium, because the migration permanently deletes data and the story changes who may remove a reaction.
- Decision (2026-12-18): REQ-10 is checked by running the delete operation itself. No API endpoint for deleting a profile is active today, and this story does not add one.
