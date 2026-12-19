# Deferred work

- source_plan: `_bmad-output/epic-post-reactions/tickets/story-reactions-have-owners-plan.md`
  summary: Reject undefined reaction types when a reaction is added in `blog`.
  evidence: `CreatePostInteractionDtoReq.Type` has no validation, so `{"type": 99}` is saved. `Reaction.FromType` then throws on every uncached read of that post, which returns 500 for all users. The gap is older than issue #4, but since that change only the reaction's owner can remove the bad row through the API.
- source_plan: `_bmad-output/epic-post-reactions/tickets/story-reaction-icons-toggle-plan.md`
  summary: Show an error in `blog-blazor` when loading or reloading a post fails.
  evidence: `LoadPostAsync` in `PostDetail.razor` only logs its errors. A failed first load leaves the page on "Loading...". A failed reload after adding a comment or toggling a reaction leaves old data on the page with no message. The gap is older than issue #5.
- source_plan: `_bmad-output/epic-post-reactions/tickets/story-reaction-icons-toggle-plan.md`
  summary: Keep keyboard focus on a reaction icon in `blog-blazor` after it is toggled.
  evidence: The icons are disabled while a request runs, so the browser moves focus to the page body and keyboard users must tab back. Using `aria-disabled` with the existing guard in `ToggleInteraction` would probably fix it.
