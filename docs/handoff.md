# Handoff — where the work stands

Written on 8 December 2026 by the orchestrator, for the maintainer resuming
from another machine. One page; it is deleted or rewritten when the state
below changes. Decisions stay in `docs/adr/`; this page only says where things
are.

## Branch and live service

- Branch `reset-2026-10-18`, head `1ce2a49`, pushed; the working tree is
  clean, no stash. Nothing has reached `main` since the reset of 18 October
  2026 (ADR 0001 to 0022 all live on this branch).
- The maintainer's `opnview-serve` container runs that same commit `1ce2a49`
  from the worktree `opnview-live` (detached at the commit), database kept
  across every redeploy. Last verified healthy on 1 November 2026: no plugin
  refused, flows arriving, rollups recomputing, netflow join caught up.
- The live database still holds 47 `opnview_aside.aside_*` tables (the
  netflow and pf_states copies from the step 6a incident, and the rollups'
  rebuilds). They are listed in `plugin_aside_table`; nothing has been dropped.
  The maintainer decides their fate after looking at them.

## Done on the branch (ADR 0021, all six steps, 6 reduced)

| Step | Commit | What |
|---|---|---|
| 1-4 | earlier | Widget semantics, refresh and reads moved to the plugins (see the ADR's progress table). |
| 5 | `45c67aa` | The measure choice is the figures library's (`plugins/figures/figures.js`: `figures`, `measure.serve`, `measure.windowState`); `measure.go`, `speculation.go`, `host.figures` deleted. |
| 6a | `49d583d`, fixes `abb6f41`, `70686af` | Declarative engine, `widget/loader.go` and the operator directory deleted; `on_delete: "cascade"` in table declarations; the rollups' keys to the installation model are back. |
| 6b | `1ce2a49` | The retention purge is the plugins' own (`before_purge` / `purge` manifest keys, 41 statements in 9 plugins); `purge.sql` names no plugin table; `t.purge()` in the harness. |

The suite (`docker compose run --rm checks`) was green at `1ce2a49`.

## Waiting on the maintainer

1. **Live validation on screen** of steps 5, 6a and 6b: the volume widgets
   (netflow / logged / best_available measures) and the first daily purge run
   by the plugins. Until then nothing moves to `main`.
2. **ADR 0022** (`docs/adr/0022-the-end-of-the-bridge.md`, Status: Proposed):
   the inventory of the Go that still names plugin tables through the bridge,
   and seven proposed steps to end it. Accept, amend or refuse; no step is
   built before.
3. **The 47 aside tables**: drop or keep. The listing command is in the
   section above; the drop is one `DROP TABLE opnview_aside.<name>` plus one
   `DELETE FROM plugin_aside_table WHERE name = '<name>'` per table, after
   checking the live counts.

## Known, not fixed

- A table another plugin's table references (installation.interface) cannot
  be set aside: a declaration change of it is a refusal of the installation
  plugin today (ADR 0022, step 7).
- The recorded table declaration is the Go struct's JSON: a new Go field must
  be `omitempty` or every table rebuilds on the next start (hit on 1 November,
  fixed by `abb6f41`).
- Start-up `deadlock detected` log lines (clients.place, provider
  registration, unbound attribution_write) recur and are pre-existing.
- The script flat/hostobject/json machinery named by ADR 0017 is still not
  deleted; deleting it changes the answer bytes.
- `ROADMAP.md` predates the reset's progress and still names the core audit
  as next; it is to be rewritten once the maintainer validates the branch.

## Useful commands

```
docker compose run --rm checks
docker exec opnview-db-serve-1 psql -U opnview -d opnview -c "SELECT name, time_column, set_aside_at FROM plugin_aside_table ORDER BY name"
docker exec opnview-db-serve-1 psql -U opnview -d opnview -c "SELECT plugin, name, declared_at FROM plugin_table ORDER BY declared_at DESC LIMIT 10"
docker logs opnview-serve --since 24h 2>&1 | grep -i -E "refused|error"
```
