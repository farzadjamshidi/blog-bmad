# blog-bmad

The workspace for a blog application split over four .NET 8 repositories. It links them as Git submodules and holds the plans, tickets and agent instructions they share, managed with [BMAD](https://docs.bmad-method.org/).

There is no product code here: it lives in the four repositories below. This is a learning project that runs on your local machine only.

## Repositories

| Repository | What it does |
|---|---|
| [`blog`](https://github.com/farzadjamshidi/blog) | ASP.NET Core API, database, roles and permissions. Also has the Docker Compose file and Keycloak setup for the whole system |
| [`blog-gateway`](https://github.com/farzadjamshidi/blog-gateway) | The browser's only entry point to the backend: proxy, login and sessions |
| [`blog-notifications`](https://github.com/farzadjamshidi/blog-notifications) | Sends live comment notifications to the browser |
| [`blog-blazor`](https://github.com/farzadjamshidi/blog-blazor) | Blazor WebAssembly frontend |

```mermaid
flowchart LR
    UI[blog-blazor] -->|HTTP, SignalR| GW[blog-gateway]
    GW -->|/api| API[blog]
    GW -->|/notification| N[blog-notifications]
    GW -->|login| KC[Keycloak]
    API --> DB[(SQL Server)]
    API -->|new comment| MQ[RabbitMQ]
    MQ --> N
```

Redis (cache and sessions) and MongoDB (logs) also run in Docker Compose.

## Run it locally

You need Git, Docker with Compose, and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

**1. Clone the workspace with its submodules**

```bash
git clone --recurse-submodules https://github.com/farzadjamshidi/blog-bmad.git
cd blog-bmad
```

If you already cloned it and the folders in `repositories/` are empty, run `git submodule update --init`.

**2. Start the backend**

```bash
cd repositories/blog
docker compose up -d --build
```

**3. Create the database schema**

Do this on the first run and whenever there are new migrations. Nothing applies them automatically. SQL Server can need a short time to start before this works.

```bash
dotnet tool install --global dotnet-ef --version "8.*"   # only once
dotnet ef database update \
  --project Blog.DAL --startup-project Blog.API \
  --connection "Server=localhost,1433;Database=BlogDb;User Id=sa;Password=LocalDev_Only_P@ss1;TrustServerCertificate=True;"
```

**4. Start the frontend**

```bash
cd ../blog-blazor/Blog.Blazor
dotnet run
```

**5. Open `http://localhost:5030`**

Register a new user, or log in as the test user `alice@example.test` with the password `alice12345`. Use exactly this address: login is refused from `https://localhost:7279`.

| Service | Address | Login |
|---|---|---|
| Frontend | `http://localhost:5030` | |
| Gateway | `http://localhost:8082` | |
| API health check | `http://localhost:8080/health` | |
| Keycloak admin | `http://localhost:8180` | admin / admin |
| RabbitMQ admin | `http://localhost:15672` | guest / guest |

All passwords here are placeholders for local development. Don't reuse them anywhere else.

## Tests

From the workspace folder:

```bash
dotnet test repositories/blog/Blog.Application.Test
dotnet test repositories/blog-blazor/Blog.Blazor.Test
```

## What is in this repository

| Path | Content |
|---|---|
| `repositories/` | The four code repositories, as submodules |
| `_bmad-output/` | Requirements, tickets, build plans and deferred work |
| `_bmad/` | BMAD configuration |
| `.claude/skills/` | The BMAD skills for Claude Code |
| `AGENTS.md` | Rules that cross repositories. Each code repository has its own `AGENTS.md`, too |

Tickets for all four repositories are in this repository's [issues](https://github.com/farzadjamshidi/blog-bmad/issues?q=is%3Aissue).

## Making a change

Changes are made with BMAD: its agents write the requirements, the tickets, the plan and the code, and you answer their questions and approve each step.

You need [Claude Code](https://claude.com/claude-code), [uv](https://docs.astral.sh/uv/) for BMAD's scripts, and the [GitHub CLI](https://cli.github.com/), version 2.94 or later, logged in with `gh auth login`. Open the workspace folder in Claude Code, not one of the submodules, and type the commands below there.

### Choose where to start

| Your change | Start at |
|---|---|
| A feature, or anything that touches more than one repository | Step 1 |
| A bug or a small change that needs a ticket | Step 2 |
| A ticket that already exists | Step 3 |
| A very small fix | Step 3, with a sentence instead of an issue number |

If you aren't sure, type `/bmad` and ask.

### 1. Write the requirements

```text
/bmad-agent-pm help me write short requirements for <feature>.
<The problem, the goal, the repositories it affects, and the limits.>
```

The agent reads the code, writes a short requirements document (PRD) and asks about open decisions. Commit the PRD when you agree with it.

If the design has several possible shapes, discuss it with `/bmad-agent-architect` before you continue.

### 2. Create the tickets

In a new session:

```text
/bmad-agent-po create the epic and its stories from <path to the PRD>
```

For a bug, describe it instead: `/bmad-agent-po create a bug ticket for <problem>`.

Plan one story per repository, with the API before the frontend. After your approval, the agent publishes the tickets as [issues](https://github.com/farzadjamshidi/blog-bmad/issues?q=is%3Aissue) in this repository.

### 3. Build a story

In a new session, with the issue number:

```text
/bmad-build 4
```

1. **The agent writes a plan and waits.** Read it slowly and answer every note in it before you approve.
2. **It builds the story** on a new branch in the submodule, runs the tests, and has the code reviewed by a separate agent.
3. **It reports the result.** Check what was tested, what wasn't, and what the review found.
4. **It asks before it pushes.** Say yes to push the branch and open a pull request in that repository.

If the next story depends on this one, ask the agent to describe the new API fields in a comment on that story's issue.

### 4. Merge and finish

Review and merge the pull request on GitHub yourself. Then tell the agent:

```text
I merged the PR. Update the submodule pointer, mark the story as done,
push main and close the issue.
```

Closing the issue on GitHub isn't enough, because BMAD keeps its own status in `_bmad-output/`. Repeat steps 3 and 4 for the next story.

### 5. Finish the epic

Look at `deferred-work.md` in the epic's folder: problems that were found but not fixed are listed there, not in the issues. For a larger epic, run `/bmad-retrospective` to check all its stories together.

### Rules for every change

- Never push to `master` in a code repository. Use a branch and a pull request.
- A change in two repositories needs two pull requests, and each must work with the other's current `master`.
- Commit plans and tickets directly to `main` in this workspace.

The agents get these rules from `AGENTS.md`. For a complete example with the real conversation, read [part two](https://farzadjamshidi.dev/blog/bmad-across-four-repositories-part-two/) of the article.

## Read more

- [Part one: One Workspace, Not Four Installs](https://farzadjamshidi.dev/blog/bmad-across-four-repositories-part-one/)
- [Part two: A Feature, Step by Step](https://farzadjamshidi.dev/blog/bmad-across-four-repositories-part-two/)
