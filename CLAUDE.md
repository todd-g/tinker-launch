# Tinker Launch

A local project dashboard for rapid scaffolding and management of new projects. Automates GitHub repo creation, local folder setup, Claude/MCP defaults, and tech stack boilerplate. Includes a port registry to track which project runs on which localhost port.

## Tech Stack
- Next.js (latest stable, App Router)
- Tailwind CSS 4 with shadcn/ui (sidebar-08 variant)
- SQLite via better-sqlite3 (local database at `~/.tinker-launch/tinker.db`)
- Vercel for hosting
- Use Vercel CLI for deployments

## Development
- Run `npm run dev` for Next.js dev server (port 3001 - reserved for this dashboard)
- SQLite database auto-creates on first run — no setup needed

## Working Agreement

**Autonomy.** Once we've agreed on a plan or task list, execute it to completion without checking in. Don't stop to ask "should I continue?" between items. Only stop for: (1) destructive or production-facing actions — deploys, deletes, migrations, anything touching prod data; (2) a genuine fork where my answer changes what you'd build; (3) being truly blocked. New ideas I mention mid-run go onto the task list, not into an immediate detour.

**Transient errors.** On rate limits, overloads, or 5xx errors from any API or tool, wait and retry up to 3 times before stopping. Never end a work session over a transient infrastructure error without retrying.

**Approach visibility.** When starting a feature or refactor, state your approach in ≤3 lines as you begin — what you'll reuse vs. create, and what existing behavior must not change — then proceed immediately. This is not a request for approval; do not wait for a reply. It exists so I can interrupt early if the approach is wrong. Prefer extending existing components over duplicating them.

**UI self-verification.** After visual changes, check your own rendered output (screenshot or inspect: one content width, one type scale, semantic colors correct, new controls actually visible on the target page) and fix what you find before showing me. Don't present UI work, or ask me to look, until your own check passes.

## Multi-Model Routing

Short mirror of the global routing config, so it travels with the repo. The global file has the full matrix and the call mechanics.

**Claude drives; Opus, Astra and Neon all build; all three review.** Opus 5.5 is the PM: it plans, delegates, checks work against the finish line, and keeps going until the list is done. Fable 5.2 takes over when the planning itself is the hard part.

| Work | Goes to |
|---|---|
| Design direction, architecture, hard specs, getting unstuck | Fable |
| Hard well-specified builds, migrations, ports, infra, 3D and graphics, audio/video, second opinion on big calls | GPT-6.3 Astra |
| Performance, optimization, deleting code, long grinds against a benchmark, bulk reading and root-causing | Gemini 4 Neon |
| Multi-turn feature work, house-pattern changes, copy | Opus |
| Product UI | Opus or Astra |
| Everyday settled-spec work | Astra and Neon, alternating |
| Lookup, test runs, Claude-side tools | Sonnet 5.5 at `medium` |

| Written by | First review (every non-trivial diff) | Second review (substantial, risky, disputed) |
|---|---|---|
| Opus / Fable / Sonnet | Astra | Neon |
| Astra | Neon | Opus |
| Neon | Opus | Astra |

- **Finish line:** Astra and Neon hand back early. Every brief needs a checklist or number, the command that proves it, "don't hand back with items open", and what's out of bounds. Check it yourself when it returns, and send the same thread back with what's left.
- **Review:** the driver decides which findings get fixed, up to 3 rounds. Never forward a raw review to Neon; it implements everything.
- **Reaching them:** T3 `delegate_task`, with provider `codex` and model `gpt-6.3-astra` (`reasoningEffort: high`), or provider `antigravity` and model `gemini-4-neon` (`thought_level: high`). Outside T3, Astra runs through the `codex` CLI and Neon isn't reachable, so its builds go to Astra or Opus and Opus reviews Astra's code.
- **Isolation:** build in a worktree, but check `git status` first. This repo has a lot untracked and uncommitted, and a fresh worktree has only committed work. Point any builder at this file, and read the `git diff`, not the summary.
- **Effort:** `high` at most, and `medium` for Sonnet.
- **Show your model mix:** end substantial tasks with a one-line footer of what was routed where, including when everything stayed in Claude.

## Deployments & Credentials

This project uses credential files managed by Tinker Launch. The `.envrc` file contains environment variables for Vercel authentication. Credentials are stored in `~/.tinker-launch/credentials.yaml`.

**Using cli.sh (recommended for agents):**
```bash
./cli.sh vercel              # Deploy to Vercel
./cli.sh vercel whoami       # Check which Vercel account is active
```

**If direnv is installed:**
The credentials auto-load when you `cd` into this directory. You can then run commands directly:
```bash
vercel
```

**Important:** Never commit `.envrc` - it contains sensitive tokens and is gitignored.

## Other Commands
- `gh` - GitHub CLI for repo creation

## Linear Integration

**Use the GraphQL API directly — do NOT use the Linear MCP.**

The Linear MCP is limited to one workspace. This project supports multiple workspaces via `LINEAR_API_KEY` in `.envrc` (set per-project in Settings → Credentials).

```bash
# GraphQL endpoint
https://api.linear.app/graphql

# Auth header
Authorization: Bearer $LINEAR_API_KEY
```

Example query:
```ts
const res = await fetch("https://api.linear.app/graphql", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.LINEAR_API_KEY}`,
  },
  body: JSON.stringify({ query: `{ viewer { id name } }` }),
});
```

API keys are stored in `~/.tinker-launch/credentials.yaml` under `linear_keys`, keyed by workspace slug. Use `getLinearKey(credentials, project.linearSlug)` from `src/lib/credentials.ts` to resolve the key for a given project.

## Project Structure
```
/app              - Next.js App Router pages
/components       - React components (shadcn/ui)
/lib              - Utilities (port registry, GitHub integration, SQLite DB, activity tracking)
/scripts          - Window tracking daemon and LaunchAgent plist
/templates        - Default files for new projects
```

## Core Features
1. Create new projects with minimal input (repo name, project name, org, description)
2. Auto-generate GitHub repo, local folder, git init
3. Port registry to track localhost assignments
4. Dashboard view of all projects with status

## Build Philosophy: Maximum Observability & Control

Every feature we build gets a companion **Admin section** with full observability. For some utilities, the Admin *is* the entire UI. This means:

- **Full CRUD** for every data model we touch — no entity should exist without a way to view, create, edit, and delete it from Admin.
- **Job logs** for any background process, parser, sync, or scheduled task. Every run should be logged with timestamp, status, duration, and details. Logs should be viewable in Admin.
- **Action buttons** to manually kick off any job or process from Admin. If something can run automatically, it should also have a button to trigger it on demand. Example: a parser should have a "Run Parser" button in Admin, plus a log of all parse runs with their results.
- Think of Admin as the control panel for the entire system — if it exists, it should be visible and controllable from Admin.

## Documentation Section (In-App)

Every project must include a **Documentation section** within Admin, styled similar to Docusaurus (sidebar navigation, markdown rendering, category grouping). This serves as the living documentation for the project.

### Dev Progress Logs
Always maintain a **dev Progress log** within the Documentation section. Use the `/progress` skill to generate progress entries after each work session. Progress logs follow this format:

- **Location**: `docs/progress/`
- **File naming**: `YYYY-MM-DD_HHMM--[descriptive-slug].md`
- **Structure**: Each entry includes Context, What Changed (with subsections), Files Modified, and Key Takeaways
- **Frequency**: One log per focused work session

This ensures we always have a clear trail of what was built, why, and what changed.

## Git Author by Org

When committing, use the correct email based on the GitHub org:
- **Personal** (toddgalloway): `toddgalloway@gmail.com`
- **minimagroup**: `todd@minima.nyc`
- **Super-Green**: `todd@super.green`

Set the author on commits accordingly (e.g., `git commit --author="Todd Galloway <todd@minima.nyc>"`).

## shadcn/ui Guidelines

- **Never roll your own sidebar.** Always use the `sidebar-08` block from shadcn/ui as the base. Customize it as needed, but start from the block — do not build sidebar navigation from scratch.
- When using shadcn/ui blocks, check the [blocks library](https://ui.shadcn.com/blocks) first before building custom layouts.
