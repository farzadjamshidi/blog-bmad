---
title: "Creating a post ends on a missing page, and failed posts and comments lose the user's text"
type: bugfix
ticket: '1'
created: '2026-12-18'
status: built
baseline_revision: '74ed1249f3e8a3e13ba1de2f153931f11eb81117'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: ["repositories/blog-blazor/AGENTS.md"]
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Traces:** BUG-01, BUG-02, BUG-03, BUG-04, BUG-05, BUG-06, BUG-07, BUG-08 (GitHub issue #2)

**Problem:** In `blog-blazor`, creating a post always navigates to `/home`, which does not exist. Failed create-post and add-comment requests are treated as successes, so the user sees no error and loses the text.

**Approach:** Act on the API response. Open the new post's details page only when creation succeeds; clear the comment field only when the comment is accepted. Otherwise show a `Snackbar` error and leave the text in place.

## Boundaries & Constraints

**Always:**
- A request fails on any 4xx or 5xx status, or when no response arrives (any exception from the call).
- Call the API only through `HttpClientFactory.CreateClient("AuthorizedClient")`.
- Work on the existing `fix/post-and-comment-errors` branch in `repositories/blog-blazor`; never push to `master`.

**Never:**
- Change the API, the gateway, or the retry policy. Duplicates caused by automatic retries are a separate known pitfall.
- Change `AddInteraction`, `DeletePost` or `DeleteComment`.
- Add special handling for an expired session (401), such as keeping the text across login.
- Add a `/home` route.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|---------------|----------------------------|----------------|
| BUG-01 | Post created | 201 with body `{ "id": "<guid>", ... }` | Navigates to `post/<guid>` | No error expected |
| BUG-02, BUG-03 | Post rejected | 400 or 500 | No navigation; text still in field | Error snackbar |
| BUG-02, BUG-03 | No response to post | Call throws, e.g. `HttpRequestException` | No navigation; text still in field | Error snackbar; exception logged to console |
| BUG-06 | Comment created | 2xx, then reload of the post | New comment shown; field empty | No error expected |
| BUG-04, BUG-05 | Comment rejected | 404 or 500 | Text still in field; post not reloaded | Error snackbar |
| BUG-04, BUG-05 | No response to comment | Call throws | Text still in field | Error snackbar; exception logged to console |

</frozen-after-approval>

## Code Map

Paths are under `repositories/blog-blazor/`.

- `Blog.Blazor/Pages/Post.razor` -- `InsertPost` (line 37) ignores the response and navigates to `/home`. The only use of that route. Has no `ISnackbar` yet.
- `Blog.Blazor/Pages/PostDetail.razor` -- `AddComment` (line 236) ignores the response status; its `catch` only logs. `ISnackbar` is already injected. `LoadPostAsync` reloads the post and catches its own errors.
- `Blog.Blazor/Pages/PostDetail.razor` -- `DeletePost` (line 176) is the pattern to follow for `IsSuccessStatusCode` plus `Snackbar.Add(..., Severity.Error)`. Do not change it.
- `Blog.Blazor/Pages/Posts.razor` -- `GoToPostDetail` navigates with `$"post/{post.Id}"`; use the same form.
- `Blog.Blazor/Extensions/HttpClientExtensions.cs` -- retries live here, so exceptions reach the pages only after retries end. They may be Polly types, not just `HttpRequestException`. Do not change.
- `Blog.Blazor.Test/Components/PostHeaderTests.cs` -- existing bUnit and xUnit style. No HTTP fakes exist yet.
- `repositories/blog/Blog.API/Controllers/V1/PostController.cs` -- `Create` returns 201 with `CreatePostDtoRes`, which includes `Id`. Read-only reference.

## Tasks & Acceptance

**Execution:**
- [x] `Blog.Blazor.Test/Pages/StubHttpClientFactory.cs` -- add a small `IHttpClientFactory` over a delegate-based `HttpMessageHandler` -- lets page tests choose a status, a body or an exception.
- [x] `Blog.Blazor.Test/Pages/PostTests.cs` -- cover every create-post row of the matrix -- BUG-07.
- [x] `Blog.Blazor.Test/Pages/PostDetailTests.cs` -- cover every comment row of the matrix -- BUG-07.
- [x] Run the new tests against the unfixed pages and record the failures in Implementation Notes -- BUG-07, and settles BUG-08.
- [x] `Blog.Blazor/Pages/Post.razor` -- inject `ISnackbar`; in `InsertPost`, check the status, read the new id, navigate to the details page, and show an error on failure -- BUG-01 to BUG-03.
- [x] `Blog.Blazor/Pages/PostDetail.razor` -- in `AddComment`, check the status before clearing the text and reloading, and show an error on failure or exception -- BUG-04 to BUG-06.

**Acceptance Criteria:**
- BUG-07: WHEN the test suite runs, the regression tests shall pass with the fix, and the tests for BUG-01 to BUG-05 shall fail without it.
- BUG-08: IF the reproduction passes on the unfixed code, THEN the implementer shall stop and record proof instead of changing the pages.

## Implementation Notes

- **Before the fix (2026-12-18):** the new tests ran against the unfixed pages: 7 failed, 2 passed (the BUG-06 guard and the existing `PostHeaderTests`). The bug reproduces, so BUG-08 does not apply.
  - `CreatedPost_OpensItsDetailsPage`: address was `/home` instead of `post/<guid>`.
  - `RejectedPost_...` (400, 500) and `RejectedComment_...` (404, 500): no snackbar.
  - `NoResponseToPost_...`: unhandled `HttpRequestException`.
  - `NoResponseToComment_...`: no snackbar.
- **After the fix:** `dotnet test Blog.Blazor.Test` passes, 9 of 9.
- **Manual checks:** A, B and C, plus a successful comment, matched "Expected" in headless Chrome against the local backend, logged in as the dev user. With `api` stopped, the gateway answered 502 to all four attempts (the first plus three retries) before the snackbar appeared. `api` was started again.
- A 2xx create-post response with an unreadable body also shows the create error, although the post was saved.

## Plan Change Log

## Review Triage Log

**Pass 1 (2026-12-18, quick lens):** high 0, medium 0, low 3, false 1, maybe-false 0. No patches, no loopback.

| Finding | Verdict | Route | Evidence |
|---------|---------|-------|----------|
| `Post.razor`, `InsertPost`: a 2xx response with an unreadable body shows the create error, and retrying duplicates the post | low | reject | Real: `ReadFromJsonAsync` is inside the `try`. `PostController.Create` always returns `CreatePostDtoRes` with an `Id` on success, so users are unlikely to meet it, and a fix needs an extra branch and message. |
| `AGENTS.md` in `blog-blazor` says the tests cover only one component | low | defer | Real: the new tests cover two pages. The fix edits an agent-context file, so it is recorded in `deferred-work.md`. |
| Console logging in the "no response" rows is not asserted | low | reject | Real test gap, but both `catch` blocks log and the test output shows the exceptions. Asserting it means redirecting the global console for a diagnostic line. |
| Frontmatter `ticket: '1'` does not match issue #2 | false | reject | `'1'` is the ticket's local `id`, as the workflow requires. Issue #2 is its `tracker_id`. |

## Design Notes

- The BUG-06 test guards behavior that already works, so it passes before the fix too.
- Add a small response class with only `Id` nested in `Post.razor`, following the repo's hand-copied DTO convention.
- Repeat the `DeletePost` check in both actions rather than extract a helper: two short call sites with different messages and success steps do not justify one.
- Catch `Exception`, as the neighboring actions do, because the resilience handler throws its own types.
- Messages: "Couldn't create the post. Please try again." and "Couldn't add the comment. Please try again."

## Verification

**Commands:**
- `dotnet test Blog.Blazor.Test` (in `repositories/blog-blazor`) -- expected: all tests pass.

**Manual checks:**
- With the local backend running and a logged-in user at `http://localhost:5030`, repeat reproductions A, B and C from the ticket. Each must match its "Expected" line. Start the `api` container again afterwards.
