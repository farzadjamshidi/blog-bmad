---
id: 1
type: bug
title: "Creating a post ends on a missing page, and failed posts and comments lose the user's text"
parent: none
covers: []
invariants: []
context: ["repositories/blog-blazor/AGENTS.md"]
after: []
assignee: ""
refined: false
hitl: false
risk: low
severity: P2
tracker_id: "2"
remote: "https://github.com/farzadjamshidi/blog-bmad/issues/2"
tracker_status: backlog
---

# Creating a post ends on a missing page, and failed posts and comments lose the user's text

## Description

Two defects in `blog-blazor` give users the wrong result after they submit text.

1. After a post is created, the app goes to `/home`. That page does not exist, so the user sees "Sorry, there's nothing at this address."
2. When the API rejects a new post or comment, the app acts as if it worked. The user gets no error about the failed submit and loses the text.

After a successful post, the user must land on a page that exists. After a failed post or comment, the user must see an error and keep the text.

## Reproduction

Environment: local backend from `repositories/blog` (`docker compose up -d --build`), frontend at `http://localhost:5030`, logged in.

**A. Missing page after a successful post**

1. Open `/post`, enter text, and select **Create Post**.
2. Actual: the post is saved, the address changes to `/home`, and the page shows "Sorry, there's nothing at this address."
3. Expected: the user lands on an existing page.

**B. Failed post**

1. Open `/post` and enter text.
2. In `repositories/blog`, run `docker compose stop api`.
3. Select **Create Post** and wait for the automatic retries to finish.
4. Actual: the app goes to `/home` as in A. No error about the post appears, and the text is gone.
5. Expected: the user stays on `/post`, sees an error, and the text is still in the field.
6. Run `docker compose start api`.

**C. Failed comment**

1. Open an existing post and enter a comment.
2. In `repositories/blog`, run `docker compose stop api`.
3. Select **Add Comment** and wait for the automatic retries to finish.
4. Actual: the comment field is cleared, no error appears, and no comment is added.
5. Expected: the user sees an error, and the text is still in the field.
6. Run `docker compose start api`.

## Cause Hypothesis

- The Create Post page navigates to `/home`, but no page declares that route. The home page is `/`.
- The create-post and add-comment actions ignore the response status. These calls do not throw on 4xx or 5xx, so the success steps always run.
- When no response arrives at all, the add-comment action keeps the text but only logs the error to the browser console.

## Acceptance Criteria

- **BUG-01 — Page after a post:** WHEN the API confirms a new post, the app shall open a page that exists.
- **BUG-02 — Failed post, error:** IF a create-post request fails, THEN the app shall show an error message.
- **BUG-03 — Failed post, text:** IF a create-post request fails, THEN the app shall keep the user on `/post` with the entered text in the field.
- **BUG-04 — Failed comment, error:** IF an add-comment request fails, THEN the app shall show an error message.
- **BUG-05 — Failed comment, text:** IF an add-comment request fails, THEN the app shall keep the entered text in the comment field.
- **BUG-06 — Successful comment:** WHEN the API confirms a new comment, the app shall show the comment with an empty comment field.
- **BUG-07 — Regression tests:** WHEN the test suite runs, new regression tests shall fail without the fix and pass across affected cases.
- **BUG-08 — No-change proof:** IF the reproduction passes on current code, THEN the implementer shall record proof in `Notes` (superseding `BUG-01` to `BUG-07`).

A request fails when the API answers with a 4xx or 5xx status, or when no response arrives. An expired session (401) is excluded until its open question below is settled.

## References

- parent — none
- repo — https://github.com/farzadjamshidi/blog-blazor
- conventions — https://github.com/farzadjamshidi/blog-blazor/blob/master/AGENTS.md, "Conventions that differ from defaults" (status checks and `Snackbar` errors) and "Known pitfalls" (automatic retries)

## Notes

- Open question: which page should open after a successful post: home (`/`), the post list (`/posts`), or the new post?
- Open question: must the text also survive an expired session? The app already shows "Your session has expired — please log in.", but `/post` requires login, so its form is removed.
- Assumption: risk is low and severity is P2. The change is limited to two frontend pages, and users can retype lost text.
- Out of scope: adding a reaction also ignores failed responses, but the user loses no text. Duplicate posts caused by automatic retries are a separate known pitfall.
