<!-- bmad:context -->
<!-- Verified 2026-12-18 against blog f6e69cc, blog-gateway af66be4, blog-notifications d4a6e35, blog-blazor f5120e2. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## blog-bmad

Planning workspace for a blog product built from four separate .NET 8 repositories, linked as git submodules in `repositories/`. BMAD plans and tickets live in `_bmad-output/`. Product code lives only in the submodules.

## Policy

- Never push to `master` in any submodule; use a branch and a PR with code review. In this workspace repo, commit directly.
- Never commit real secrets. The passwords and client secret in `docker-compose.yml`, `realm-blog.json` and `appsettings.Development.json` are dev-only placeholders.
- Target the local dev environment only. The Azure deployment is retired; the Staging/Production settings in `blog` and `blog-blazor` are leftovers.

## Where things are

- Each repo below has its own `AGENTS.md`. Read it before working in that repo.
- `repositories/blog`: API, database, roles and permissions; also owns `docker-compose.yml` and the Keycloak realm (`keycloak/realm-blog.json`) for the whole system
- `repositories/blog-gateway`: the browser's only entry point; login, sessions, and proxying of `/api/*` and `/notification*`
- `repositories/blog-notifications`: consumes RabbitMQ events and pushes them to browsers over SignalR
- `repositories/blog-blazor`: Blazor WebAssembly frontend
- Ignore `learning-notes/...` references in comments and READMEs; that folder is not in this workspace.

## Running and verifying

- Run the whole backend from `repositories/blog` with `docker compose up -d --build`; without `--build`, code changes are not picked up. Keep the four repos side by side, because Compose builds its siblings by relative path.
- Apply EF migrations by hand; nothing runs them at startup. The command is in `repositories/blog/README.md`.
- Run the frontend with `dotnet run` in `repositories/blog-blazor/Blog.Blazor` and open `http://localhost:5030`. Login is rejected from `https://localhost:7279`, which is not in the gateway's `Oidc:AllowedReturnOrigins`.
- Run the app for changes to messaging, DI or login; a successful build does not catch those failures.

## Conventions that differ from defaults

- Submodules start on a detached HEAD: create a branch before editing. Push the submodule first, then commit its new pointer here.
- For work spanning repos, open one PR per repo and keep each one compatible with the others' current `master`.
- Keycloak owns passwords, login and registration. Roles and permissions stay in the `blog` database, never in Keycloak.
- Keep tokens out of the browser: `blog-blazor` only has the gateway's HttpOnly `bff_auth` cookie. Login, register and logout are full-page navigations to `/bff/*`, never `HttpClient` calls.
- Each service accepts only tokens with its own audience. A new service needs its own client and audience mapper in `realm-blog.json`.
- `NewCommentNotification` is duplicated in `blog` and `blog-notifications`. Change both together, keep the `Blog.Contracts` namespace identical, and make new fields optional; a name mismatch loses messages without an error.
- Route notifications by Keycloak `sub` (`RecipientSubject`), never by `UserProfileId`.
- `blog-blazor` redeclares API DTOs inside its `.razor` pages. When an API response changes, update them by hand.

## Known pitfalls

- Keep MassTransit on the same 8.x version in `blog` and `blog-notifications`; v9 fails at startup without a commercial license.
- Changes to `realm-blog.json` do not reach an existing Keycloak container. Recreating it applies them but deletes users registered at runtime; use `kcadm` to keep them.

<!-- /bmad:context -->
