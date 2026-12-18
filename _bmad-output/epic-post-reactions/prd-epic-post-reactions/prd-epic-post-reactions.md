---
title: "Post reactions that belong to a user"
template: prd-epic
label: "Epic PRD"
version: 1.2.0
status: final
created: "2026-12-18"
updated: "2026-12-18"
sources:
  - "User brief, 2026-12-18"
  - "repositories/blog (current reaction code and AGENTS.md)"
  - "repositories/blog-blazor (current post page and AGENTS.md)"
---

# Post reactions that belong to a user

## Table of Contents

- [Context](#context): the problem, scope, success and terms
- [Invariants](#invariants): rules that must always hold
- [Journeys and flows](#journeys-and-flows): react, remove, and be refused
- [Requirements](#requirements): numbered, testable behavior
- [Rules, edge cases and failure modes](#rules-edge-cases-and-failure-modes): what happens in each unusual case
- [Instrumentation](#instrumentation): how the result is checked
- [Chunky story slice map](#chunky-story-slice-map): two stories and requirement coverage

## Context

**Problem.** A reaction does not record who made it. A user can react to the same post many times, which inflates the counts and the engagement score. Any logged-in user can remove anyone's reaction through the API. The post page offers no way to remove a reaction.

**Goal.** Each reaction belongs to one user. A user has at most one reaction of each type per post, and can remove only their own.

**Success.** Every invariant and requirement below passes its test. This is a dev-only project, so there are no usage targets.

**Out of scope**

- Showing who reacted to a post. Users see only counts and their own highlights.
- New reaction types, reactions to comments, and changes to reaction weights.
- Notifications about reactions.

**Terms**

| Term | Meaning |
| --- | --- |
| Reaction | One user's Like, Wow or Love on one post. The code calls it an "interaction". |
| Owner | The user who made the reaction. |
| Engagement score | The sum of reaction weights on a post: Like 1, Wow 2, Love 3. |

**Systems.** The API and database (`repositories/blog`) and the web app (`repositories/blog-blazor`).

## Invariants

- **INV-1 — One owner:** Every reaction shall have exactly one owner.
- **INV-2 — One of each type:** The database shall hold at most one reaction per user, post and type.
- **INV-3 — Owner-only removal:** The API shall let only the owner remove a reaction.

A user can hold a Like, a Wow and a Love on the same post at once. INV-3 has no exception for moderators or the post's author. Deleting a whole post or a whole user still deletes the related reactions.

## Journeys and flows

**UJ-1 — Sara reacts, then changes her mind**

1. Sara opens a post with 3 Likes. The Like icon is not highlighted, because none of the Likes is hers. (REQ-06)
2. She selects Like. The count becomes 4 and the icon is highlighted. (REQ-01, REQ-05, REQ-07)
3. She also selects Love. Both icons are now highlighted. (REQ-01)
4. She selects Like again. The count returns to 3, the highlight goes away, and her Love stays. (REQ-03, REQ-05, REQ-08)

**UJ-2 — Omid tries to remove Sara's reaction**

1. Omid opens the same post. Sara's Love is in the count, but Omid sees no highlight. (REQ-06)
2. He sends a request straight to the API to remove Sara's Love. The API refuses, and the count does not change. (REQ-04)

## Requirements

**API and database**

- **REQ-01 — Add a reaction:** WHEN a user adds a reaction type they do not have on a post, the API shall save one reaction owned by that user.
- **REQ-02 — Repeated add:** IF a user adds a reaction type they already have on a post, THEN the API shall return the existing reaction as a success.
- **REQ-03 — Remove own reaction:** WHEN the owner removes a reaction, the API shall delete only that reaction.
- **REQ-04 — Refuse other users:** IF a user tries to remove another user's reaction, THEN the API shall reject the request as forbidden.
- **REQ-05 — Current counts:** WHEN a reaction is added or removed, the API shall return the new counts and engagement score on the next read of that post.
- **REQ-06 — Own reactions:** WHEN a user reads a post, the API shall identify which reactions on that post belong to that user.
- **REQ-09 — Missing reaction:** IF a user tries to remove a reaction that does not exist, THEN the API shall report that the reaction was not found.
- **REQ-10 — Deleted user:** WHEN a user profile is deleted, the API shall delete all reactions owned by that user.
- **REQ-11 — Old reactions:** WHEN the database migration runs, the migration shall delete every reaction that has no owner.

**Web app**

- **REQ-07 — Highlight:** WHILE a user has a reaction on the open post, the web app shall highlight the icon of that reaction type.
- **REQ-08 — Select again to remove:** WHEN a user selects a highlighted reaction icon, the web app shall remove that user's reaction of that type.
- **REQ-12 — Failed request:** IF a request to add or remove a reaction fails, THEN the web app shall show an error message.

REQ-02 returns success because the web app retries failed requests automatically. An error could otherwise appear for a reaction that was saved.

## Rules, edge cases and failure modes

| Case | Result | Covered by |
| --- | --- | --- |
| Double-click, two tabs or an automatic retry sends the same add twice, even at the same moment | One reaction is saved, and both requests succeed | REQ-02, INV-2 |
| A moderator or the post's author removes someone else's reaction | Refused as forbidden | REQ-04, INV-3 |
| The reaction was already removed, for example in another tab | Not found; the web app shows an error | REQ-09, REQ-12 |
| A user reacts to their own post | Allowed, as today | REQ-01 |
| Two users open the same post within the cache period | Each user sees only their own highlights | REQ-06 |
| Reactions that exist before the migration | All are deleted, because none has an owner; every count and engagement score restarts at 0 | REQ-11 |

## Instrumentation

None beyond tests. Check INV-2 and REQ-11 against the SQL Server container, because the in-memory test database ignores unique indexes.

## Chunky story slice map

There is one story per repository, because each needs its own pull request. Story 1 merges first. The current web app keeps working with it, because a repeated add succeeds.

1. **Reactions have owners (`blog`).** The API enforces ownership and uniqueness, and tells each user which reactions are theirs. Delivers the API side of UJ-1 and all of UJ-2.
2. **Reaction icons toggle (`blog-blazor`).** Users see their own reactions and add or remove them from the post page. Completes UJ-1.

| Story | Covers |
| --- | --- |
| 1. Reactions have owners | INV-1, INV-2, INV-3, REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-09, REQ-10, REQ-11 |
| 2. Reaction icons toggle | REQ-07, REQ-08, REQ-12 |
