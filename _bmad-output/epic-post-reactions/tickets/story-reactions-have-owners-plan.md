---
title: "Reactions have owners"
type: feature
ticket: '1'
created: '2026-12-18'
status: built
baseline_revision: '896e6e99a57a938e0f24c0edab9dde15593d77b6'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md", "repositories/blog/AGENTS.md"]
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Traces:** REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-09, REQ-10, REQ-11, INV-1, INV-2, INV-3 (GitHub issue #4)

**Problem:** Reactions in `blog` have no owner, so a user can add the same one repeatedly and any logged-in user can remove anyone's.

**Approach:** Store an owner on each reaction, enforce one per user, post and type in the database, allow only the owner to remove it, and add the caller's own reactions to the post read.

## Boundaries & Constraints

**Always:**
- INV-1: Every reaction shall have exactly one owner.
- INV-2: The database shall hold at most one reaction per user, post and type.
- INV-3: The API shall let only the owner remove a reaction, with no exception for moderators or the post's author.
- Existing routes and response fields stay as they are; only add to the post read.
- Deleting a post still deletes its reactions.
- The owner comes from the caller's token, never from the request body.

**Never:**
- Return a reaction's owner, or anything else that tells a user who else reacted.
- Add a profile-delete endpoint or a new permission.
- Change the web app (story 2), reaction types or weights.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|---------------------------|----------------|
| REQ-01 | Add | User A adds Like and Love, B adds Like; A may be the post's author | Three reactions, each with the right owner | Post missing: 404 |
| REQ-02 | Repeat | A adds Like twice | Both 200 with the same id; count rises by 1 | None |
| REQ-02, INV-2 | Race | A sends the same add in parallel | All 200 with the same id; one row | Unique-index violation is handled, not returned |
| REQ-03 | Remove own | A has Like and Love, B has Like; A removes their Like | 204; only A's Like is gone | None |
| REQ-04, INV-3 | Remove another's | Other user, post's author, moderator | Reaction stays | 403 |
| REQ-09 | Missing | Already removed, unknown id, id on another post, or lost a parallel remove | Nothing changes | 404 |
| REQ-05 | Fresh counts | Read, add or remove, read again within 30 s | Second read has the new counts and score | None |
| REQ-06 | Shared cache | A and B read the same post within 30 s | Each gets only their own reactions (id and type) | None of their own: empty list |
| REQ-10 | Profile deleted | Profile has reactions on its own and another user's post | Profile and its reactions are gone; others' stay | None |
| REQ-11 | Migration | Database holds old reactions | Migration succeeds; none remain | None |
| INV-1 | Direct insert | Row without an owner | Database rejects it | SQL error |

</frozen-after-approval>

## Code Map

Paths are under `repositories/blog/`.

- `Blog.Domain/Aggregates/PostAggregate/PostInteraction.cs` -- the reaction entity; `CreatePostInteraction(postId, type)` has one caller.
- `Blog.DAL/Configurations/PostCommentConfig.cs` -- pattern for a `NoAction` profile key; register new configs in `Blog.DAL/DataContext.cs`.
- `Blog.Application/Post/CommandHandlers/CreatePostInteractionCommandHandler.cs`, `DeletePostInteractionCommandHandler.cs` -- no ownership today; the delete passes `null` to `RemoveInteraction` when the reaction is missing. Both call `Posts.Update(post)`, which rewrites the whole post row and can undo a parallel edit.
- `Blog.Application/Post/PostAuthorization.cs` -- all ownership rules live here.
- `Blog.Application/Identity/External/ExternalUserProvisioner.cs` -- `RetryAfterRaceAsync` is the pattern for a lost insert race: clear the change tracker, then read the winner's row.
- `Blog.Application/UserProfile/CommandHandlers/DeleteUserProfileCommandHandler.cs` -- deletes the user's comments first, in a transaction; reactions need the same.
- `Blog.API/Controllers/V1/PostController.cs` -- `SetCallerFlagsAsync` sets per-caller values after caching, on hits and misses. The interaction actions never clear `post:{id}`, and the comment above `CacheKey` says so.
- `Blog.API/Dtos/V1/Post/Responses/CreatePostInteractionDtoRes.cs` -- id, post id and type, no owner; reuse it for own reactions.
- `Blog.API/Middleware/ErrorHandlingMiddleware.cs` -- `DbUpdateConcurrencyException` is unmapped, so a lost parallel remove would return 500. Do not change; handle it in the handler.
- `Blog.Application.Test/CommentDeleteTests.cs`, `TestHelpers.cs` -- test style and user helpers. The test project does not reference `Blog.API`.

## Tasks & Acceptance

**Execution:**
- [x] `Blog.Domain/Aggregates/PostAggregate/PostInteraction.cs` -- add `UserProfileId` and require it in the factory; no navigation property -- INV-1.
- [x] `Blog.DAL/Configurations/PostInteractionConfig.cs`, `Blog.DAL/DataContext.cs` -- required `NoAction` key to `UserProfile`; unique index on post, user, type -- INV-1, INV-2.
- [x] `Blog.DAL/Migrations/` -- generate `AddPostInteractionOwner`; delete all rows first; remove the generated zero-GUID column default -- REQ-11, INV-1.
- [x] `Blog.Application/Post/PostAuthorization.cs` -- add an owner-only rule for removing a reaction -- INV-3.
- [x] Create command and handler -- take the owner; return the existing reaction on a repeat or lost race; drop `Posts.Update` -- REQ-01, REQ-02.
- [x] Delete handler -- return `null` when missing or lost to a parallel remove, then check the owner; drop `Posts.Update` -- REQ-03, REQ-04, REQ-09.
- [x] `Blog.Application/Post/Queries/`, `QueryHandlers/` -- add a query for the caller's reactions on a post -- REQ-06.
- [x] `DeleteUserProfileCommandHandler.cs` -- delete the user's reactions in the same transaction -- REQ-10.
- [x] `GetPostByIdDtoRes.cs`, `PostMappingProfiles.cs`, `PostController.cs` -- add `OwnInteractions`, ignored in mapping and set after caching; pass the owner on add; clear the cache after add and remove; correct the `CacheKey` comment and the "Post not found" text for a missing reaction -- REQ-05, REQ-06.
- [x] `Blog.Application.Test/PostInteractionTests.cs` -- cover REQ-01 to REQ-04, REQ-06 and REQ-09 rows that need no real database.

**Acceptance Criteria:**
- REQ-06: The post read shall keep every existing field unchanged and add only `ownInteractions`.
- WHEN a post is deleted, the database shall delete its reactions.

## Implementation Notes

- Work is on branch `feature/reactions-have-owners` in `repositories/blog`. Migration: `20261218193712_AddPostInteractionOwner`.
- `SetCallerFlagsAsync` is now `SetCallerValuesAsync`, because it sets more than flags.
- An add that fails because the post was deleted meanwhile returns `null` (404).
- **Automated:** `dotnet test Blog.Application.Test` passes, 49 of 49 (9 new). No pending model changes.
- **Scratch SQL Server database (dropped afterwards), run by the implementer:** REQ-11 (3 old reactions before, 0 after), INV-1, INV-2, REQ-10, post deletion, and 5 rounds each of 20 parallel adds and removes all passed.
- **Live API with two Keycloak users, run by the implementer:** REQ-02 (20 parallel adds), REQ-04 (post's author), REQ-05, REQ-06 and REQ-09 passed. The moderator's 403 is covered by a unit test only.
- The dev database is migrated and the `api` container rebuilt. Apply the migration and deploy the API together: the old API cannot add reactions to the new schema.

## Plan Change Log

## Review Triage Log

**Pass 1 (2026-12-18, quick lens):** high 0, medium 1, low 0, false 0, maybe-false 0. No patches, no loopback.

| Finding | Verdict | Route | Evidence |
|---------|---------|-------|----------|
| Add accepts an undefined reaction type, which makes every uncached read of that post return 500; only its owner can now remove it | medium | defer | Real by inspection: `CreatePostInteractionDtoReq.Type` has no validation, and `GetPostQueryHandler` calls `Reaction.FromType`, which throws an unmapped exception. The missing validation predates this change. The change does narrow recovery, because INV-3 stops other users from removing the row. |

## Design Notes

- Own reactions are a separate list, not a field on each count: counts come from the shared cache and own reactions are read fresh, so the two can briefly differ.

  ```json
  "ownInteractions": [{ "id": "…", "postId": "…", "type": 0 }]
  ```

- Every post read, cached or not, gains one small indexed query.
- A read that overlaps a write can still cache old counts for up to 30 s. Comments have the same limit, and this story does not change it.
- Database-only checks use a throwaway harness outside the repo, following the story's check methods.

## Verification

**Commands** (in `repositories/blog`):
- `dotnet test Blog.Application.Test` -- expected: all pass (40 before this change).
- `dotnet ef migrations has-pending-model-changes --project Blog.DAL --startup-project Blog.API` -- expected: no pending changes.

**Manual checks:**
- On a scratch database in the SQL Server container: migrate to `ClearPasswordHashes`, insert old reactions, apply the new migration, then check REQ-11, INV-1, INV-2, REQ-10 and post deletion.
- Migrate the dev database, run `docker compose up -d --build api`, and get tokens for two users from the `blog-e2e` client. Check REQ-02 (parallel), REQ-04, REQ-05, REQ-06 and REQ-09 by direct API requests.
