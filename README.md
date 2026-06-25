# Task Arcade

The team workspace where **cleared tasks become a 3D world you build together** — a manager assigns a task worth points (15 / 30 / 45 / 60), a member clears it and places a build component of that tier into a shared isometric world, and the build lands **under review** until the manager **approves** (it establishes) or **rejects** (it demolishes).

This is a complete **Lemma pod** — clone it, import it, deploy the desk, and you have a running app. Rewire it for your team's work.

> Built on [Lemma](https://lemma.work) — the open-source workspace where humans and AI agents work as one team. Licensed under [AGPL-3.0](./LICENSE).

---

## Quickstart — clone to running

**Prereqs:**
- The `lemma` CLI: `uv tool install lemma-terminal` (or see the [Lemma platform](https://github.com/wineforyourplate/lemma-platform) repo to run the full stack locally)
- Authenticated: `lemma auth login`
- An org selected or created: `lemma orgs list`

```bash
git clone https://github.com/wineforyourplate/task-arcade.git
cd task-arcade

# 1. Create the pod in your org
lemma pods create task-arcade --org <your-org>

# 2. Import the bundle (tables, functions, agents, workflows, schedules, surface)
lemma pods import .

# 3. Build + deploy the desk app
cd desks/arcade-desk/source
npm install
npm run build
lemma apps deploy task-arcade ./dist --pod <pod-id> --yes
```

Open the deployed app URL. **The first person to sign in becomes the manager** of an empty world — no invite popup, no auto-join. From there, assign your first task and watch the world grow.

> **Local dev of the desk:** the desk reads `window.__LEMMA_CONFIG__`, which Lemma injects only when the app is deployed as a Lemma app. For local Vite dev, proxy the config in `vite.config.ts` or develop against a deployed pod. `npm run dev` won't connect to a pod on its own.

---

## What's in the pod

A Lemma pod is a directory of plain files — tables, functions, agents, workflows, permissions, apps. Everything here is imported with `lemma pods import`. Build order follows dependencies: **tables → functions → agents → workflows → schedules → surface → desk**.

### Tables (`tables/`)
| Table | Purpose |
|-------|---------|
| `sprints` | Sprint cycles (active / completed) with a points goal |
| `team_members` | Roster — name, email, role (`manager` / `member` / `viewer`), color |
| `catalogue_items` | The build menu — 17 components across 4 point tiers |
| `tasks` | The core table. Unified task **and** placement: status flows `assigned → cleared → under_review → established \| demolished`, with `component` + `world_x/z` filled when placed |
| `agent_actions` | Audit log for the Quartermaster agent (nudges, standups, recaps, hype) |

### Functions (`functions/`)
Deterministic, role-enforced Python entrypoints. Role is resolved from `ctx.user_email` → `team_members.role`.
| Function | Who | What |
|----------|-----|------|
| `assign_task` | manager (or self-assign as member) | Creates a task with points, assignee, sprint |
| `clear_task` | assignee only | Marks a task done — unlocks the catalogue at that tier |
| `place_component` | assignee only | Places a build on a cleared task (sets component + coords, status → `under_review`) |
| `review_task` | manager only | Approve → `established`, reject → `demolished`. Sets reviewer email |

### Agent (`agents/quartermaster/`)
**Quartermaster** — the coordination agent. Runs on a `WORKSPACE_CLI` toolset with read access to all tables + execute on `assign_task`. It nudges stalled tasks, posts daily standups, writes end-of-day and weekly recaps, and celebrates milestones. It **never** approves or rejects — that's always a human decision.

### Workflows (`workflows/`) + Schedules (`schedules/`)
Four scheduled workflows run the coordination layer on cron:
- `daily_standup` (9am weekdays) → morning board snapshot
- `stall_check` (10am weekdays) → nudge stalled tasks
- `daily_recap` (5pm Mon–Thu) → end-of-day digest
- `weekly_recap` (5pm Fri) → Friday recap with top builders

Plus `milestone_check` — a DATASTORE trigger that fires when a task goes `established`, celebrating first 60-pt builds, build counts, and builder point totals.

### Surface (`surfaces/slack/`)
A Slack surface skeleton (disabled by default). Wire it up by creating a Slack connector account, replacing `account_id` in `slack.json`, and enabling it. See [Lemma's connectors docs](https://lemma.work/docs).

### Desk (`desks/arcade-desk/`)
The product UI — a Vite + React 19 + `@react-three/fiber` isometric 3D app. Pages: **World** (the hero — sprint panel + 3D grid + task→place card), **Review** queue, **Catalog**, **Stats**, **Recap**, plus a **Quartermaster** chat page at `#/quartermaster`. Role-gated: managers assign + review, members clear + place, viewers read-only.

---

## Seeded demo data (optional)

The pod ships **empty**. If you want to see a populated world immediately — a 6-member team, 4 sprints, 17 catalogue items, 56 tasks with a mix of established builds and pending reviews — run the seed script:

```bash
./seed/seed.sh <pod-id>
```

Or, if `LEMMA_POD_ID` is set in your environment:

```bash
./seed/seed.sh
```

**What it does:** drops + recreates the `tasks` table (schema can't be mutated in-place), re-imports functions + the agent + the milestone schedule, then loads the demo records.

> ⚠️ **Never run this on a pod with real data.** It drops the tasks table. To clear seeded data later, re-import the tables empty: `lemma pods import tables/`.

After seeding, rebuild + redeploy the desk to see the populated world.

---

## First-user behavior

When the desk loads for a brand-new user:

1. **First sign-in** → if `team_members` is empty, the user is auto-created as **manager**. They own the pod.
2. **Subsequent users** → if they're not in `team_members`, they see a clean *"You're not on this team yet — ask the team's manager to invite you"* state. No silent auto-add, no viewer popup.
3. **To add a teammate:** a manager inserts a `team_members` row directly (via the CLI or a future in-app invite screen), then the teammate refreshes.

This replaces the old auto-add-as-viewer behavior. A real onboarding wizard (name team → invite → connect sources) is scaffolded in the CSS (`.onboard-*`) but not yet wired — a good place to contribute.

---

## Customize it

This is a template. Make it yours:

| You want to... | Edit... | Then... |
|----------------|---------|--------|
| Change the agent's behavior or tone | `agents/quartermaster/instruction.md` | `lemma pods import agents/quartermaster` |
| Add build components / change tiers | `tables/catalogue_items/catalogue_items.json` + seed data | `lemma pods import tables/catalogue_items` |
| Change the points model | `tables/tasks/tasks.json` (the `points` ENUM) + the 4 functions | Drop + recreate the tasks table (schema is immutable in-place) |
| Wire Slack | `surfaces/slack/slack.json` + create a connector account | `lemma surfaces upsert slack` + `lemma surfaces enable slack` |
| Reskin the 3D world | `desks/arcade-desk/source/src/App.tsx` + `arcade.css` | `npm run build` + `lemma apps deploy task-arcade ./dist --pod <id> --yes` |
| Change the cron schedule | `schedules/*/...json` | `lemma pods import schedules/<name>` |

**Re-import after backend edits:** `lemma pods import <folder>` (partial imports work — you don't have to re-import the whole pod). **Rebuild + redeploy after desk edits.**

---

## Build your own pod with Lemma

Task Arcade is one example of what a Lemma pod can be. A pod is just a directory of files — tables, agents, workflows, permissions, apps. That makes pods portable: export one, edit it, import it back, or import one somebody else built.

The fastest way to build your own:

```bash
lemma pod init my-pod           # scaffold a starter bundle
lemma table init tickets        # add a table
lemma agent init triage         # add an agent
lemma agents grant triage tickets:read,write   # grant permissions
lemma pods import .             # ship it
```

The full pod-building reference lives in the [Lemma skills](https://github.com/wineforyourplate/lemma-platform/tree/main/lemma-skills) and at [lemma.work/docs](https://lemma.work/docs). The key rules:

1. **Build in dependency order:** tables → functions → agents → workflows → schedules → surfaces → desk.
2. **Zero access by default.** Agents and functions get NO access to anything until you grant it explicitly — every table they touch, every function they call.
3. **Not everything bundles.** File contents and integration auth configs don't travel in the bundle — set those up with CLI commands and record the steps in your README.

Clone this pod as a working reference, then strip it down or build up from `lemma pod init`.

---

## Verify your deployment

```bash
lemma pods describe              # full inventory of your pod
lemma functions run assign_task --data '{"title":"test","assignee_email":"you@example.com","points":30,"source":"slack","sprint_id":"<id>"}'
lemma agents chat quartermaster "what's pending my approval?"
lemma query run "SELECT status, count(*) FROM tasks GROUP BY status"
```

---

## License

AGPL-3.0 — see [LICENSE](./LICENSE). If you modify and offer the software over a network, you must release your modified source under the same terms. The Lemma name, logos, and marks are trademarks of Lemma and are not granted by the software license. Fork the code, not the brand.
