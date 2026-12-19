---
title: "Reaction icons toggle"
type: feature
ticket: '2'
created: '2026-12-19'
status: built
baseline_revision: 'f50821bf5641a66082372aa9726d8237150f13c4'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: ["_bmad-output/epic-post-reactions/prd-epic-post-reactions/prd-epic-post-reactions.md", "repositories/blog-blazor/AGENTS.md"]
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Traces:** REQ-07, REQ-08, REQ-12 (GitHub issue #5)

**Problem:** On the post page, users cannot see which reactions are theirs or remove them, and a failed reaction request shows nothing.

**Approach:** Use `ownInteractions` from the post read to highlight the user's own reaction icons. Selecting a highlighted icon removes that reaction; selecting any other icon adds one. Show a `Snackbar` error when either request fails.

## Boundaries & Constraints

**Always:**
- A request fails on any 4xx or 5xx status, or when no response arrives.
- Selecting an icon that is not highlighted adds a reaction of that type.
- The page shows all three reaction types with their counts, including 0.
- After a failed add or remove, show the error and do not reload the post.

**Never:**
- Change the API, the gateway or the retry policy.
- Decide ownership in the web app; use only what the API returns.
- Show who reacted, or change comment and post actions.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|---------------|----------------------------|----------------|
| REQ-07 | Own and others' | User has a Love; another user has a Like | Love is highlighted; Like is not | None |
| REQ-07 | Add | Select Like, then Love, with no own reactions | Both highlighted; each count rises by 1 | None |
| REQ-08 | Remove | Select the highlighted Like while also having a Love | That reaction's id is deleted; Like count falls by 1 and loses its highlight; Love stays | None |
| REQ-12 | Add fails | 5xx, or no response | Icons and counts unchanged; no reload | Error snackbar |
| REQ-12 | Remove fails | 4xx, or no response | Icons and counts unchanged; no reload | Error snackbar |
| REQ-12 | Removed in another tab | Select a highlight that is out of date | Highlight stays until the page is reloaded | Error snackbar |
| REQ-08 | Second click too soon | Click again while a reaction request or its reload is running | No second request | None; icons are disabled meanwhile |

</frozen-after-approval>

## Code Map

Paths are under `repositories/blog-blazor/`.

- `Blog.Blazor/Pages/PostDetail.razor` -- the only page to change.
  - Markup: a clickable `div` per entry in `InteractionsCount`, calling `AddInteraction`.
  - `LoadPostAsync` appends missing types at the end, so icons can change places when a count reaches or leaves 0. It catches its own errors.
  - `AddInteraction` ignores the response status. `AddComment` is the pattern to follow: status check, then `Snackbar`, and a `catch` that logs and shows the same error.
  - `GetPostByIdDtoRes` is the hand-copied response class; it needs `OwnInteractions`.
- `Blog.Blazor/Pages/PostDetail.razor.css` -- scoped styles for the page.
- `Blog.Blazor/Components/BlogIcon.razor` -- draws the icon by type name. Reuse; do not change.
- `Blog.Blazor.Test/Pages/PostDetailTests.cs`, `StubHttpClientFactory.cs` -- page test setup with fake responses and exceptions.
- API contract: `POST api/v1/Post/{id}/Interaction` with `{ type }`; `DELETE api/v1/Post/{id}/Interaction/{interactionId}` returns 204, or 404 when missing. The post read returns `ownInteractions: [{ id, postId, type }]`, possibly empty.

## Tasks & Acceptance

**Execution:**
- [x] `Blog.Blazor/Pages/PostDetail.razor` -- add `OwnInteractions` to the response class; show each type as a button in fixed `InteractionType` order, highlighted when owned -- REQ-07.
- [x] `Blog.Blazor/Pages/PostDetail.razor` -- on select, remove the own reaction by id or add one; reload on success, show an error on failure; disable the buttons while running -- REQ-08, REQ-12.
- [x] `Blog.Blazor/Pages/PostDetail.razor.css` -- style the buttons and the highlight.
- [x] `Blog.Blazor.Test/Pages/PostDetailTests.cs` -- cover every matrix row with the fake API; extend the existing setup.

**Acceptance Criteria:**
- REQ-07: The highlight shall be exposed to assistive technology, not shown by color alone.
- WHEN the test suite runs, the existing comment tests shall still pass.

## Implementation Notes

- Work is on branch `feature/reaction-icons-toggle` in `repositories/blog-blazor`.
- `ToggleInteraction` replaces `AddInteraction`. The page now draws icons from the enum, so the loop in `LoadPostAsync` that appended missing types is gone.
- Each button has an `aria-label` such as "Like: 2", because `BlogIcon` titles the Wow icon "Favorite".
- `StubHttpClientFactory` gained an optional `hold` delegate, needed to test a click during a running request.
- **Automated:** `dotnet test Blog.Blazor.Test` passes, 21 of 21 (12 new).
- **Browser, run by the implementer in headless Chrome against the local backend:** all three manual checks passed, plus a double-click and simulated 500 and dropped connections for add and remove. Test data was removed.
- Disabling the buttons drops keyboard focus after each toggle. Failed requests show the error only after the automatic retries, about 6 to 11 seconds.

## Plan Change Log

## Review Triage Log

**Pass 1 (2026-12-19, quick lens):** high 0, medium 1, low 1, false 0, maybe-false 0. No patches, no loopback.

| Finding | Verdict | Route | Evidence |
|---------|---------|-------|----------|
| If the reload after a successful toggle fails, the page stays out of date with no message; selecting a removed reaction again then shows a remove error | medium | defer | Real: `LoadPostAsync` catches and only logs its errors, so `ToggleInteraction` cannot see them. This predates the change and affects the first load and the comment reloads too. |
| A reload started by a comment action or a live notification can finish after a toggle's reload and restore older data | low | reject | Real: `LoadPostAsync` assigns `_post` unconditionally, and `_reactionBusy` covers only reaction clicks. It needs two loads to overlap and finish in reverse order, the next load corrects it, and a fix adds request tracking. |

## Design Notes

- Use native `<button type="button">` elements with `aria-pressed`, plus a visible border and background when pressed. The current `div` cannot be reached by keyboard.
- One "busy" flag covers all three icons. Without it, a double-click on a highlighted icon sends a second remove, gets 404 and shows an error for a removal that worked. It also stops two reloads from finishing out of order.
- Fixed order keeps an icon from moving under the pointer between two clicks.
- Messages: "Couldn't add the reaction. Please try again." and "Couldn't remove the reaction. Please reload the page and try again." The second fits a reaction that is already gone, where retrying alone does not help.
- Known limit: if the response to a successful remove is lost, the automatic retry gets 404 and the page shows an error. The plan does not work around it.

## Verification

**Commands** (in `repositories/blog-blazor`):
- `dotnet test Blog.Blazor.Test` -- expected: all pass (9 before this change).

**Manual checks** (browser at `http://localhost:5030`, local backend, logged-in user; remove any test data afterwards):
- On a post with another user's Like, select Like twice: count up by 1 with a highlight, then back with none.
- Select Like and Love: both highlighted. Remove Like: Love stays.
- Open the post in two tabs and remove a reaction in one, then in the other: an error appears.
