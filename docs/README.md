# Docs index

Active documentation in this repository.

## Active

| Document | What it holds |
| --- | --- |
| [`specs/2026-04-13-core-runtime-types-design.md`](specs/2026-04-13-core-runtime-types-design.md) | Design of the `@json-ui/core` runtime types module (`packages/core/src/runtime.ts`). Implemented. |
| [`specs/2026-04-13-react-external-data-store-design.md`](specs/2026-04-13-react-external-data-store-design.md) | Design of the `DataProvider` external-store mode (`store?: ObservableDataModel`). Implemented. |
| [`specs/2026-04-13-headless-renderer-design.md`](specs/2026-04-13-headless-renderer-design.md) | Design of the `@json-ui/headless` package: session API, normalized tree, hooks, serializers. Implemented. Prerequisite 3 (the Neural Computer side) lives in the `neural-computer` repo. |

## Root-level documents

| Document | What it holds |
| --- | --- |
| [`../README.md`](../README.md) | Project overview and quick start. |
| [`../CLAUDE.md`](../CLAUDE.md) | Repo conventions for agents: workspace layout, strict-TS gotchas, API back-compat rules, review pattern. |
| [`../AGENTS.md`](../AGENTS.md) | Agent workflow rules (Bun, typecheck, build order). |
| [`../CHANGELOG.md`](../CHANGELOG.md) | Keep a Changelog log for all packages. |
| [`../todo.md`](../todo.md) | Open work items. |

## Archive

Completed implementation plans moved to [`archive/`](archive/) on 2026-12-28. Each file keeps its original name and carries a one-line archive note with the commit evidence:

- [`archive/2026-04-13-core-runtime-types-plan.md`](archive/2026-04-13-core-runtime-types-plan.md) — Plan 1.
- [`archive/2026-04-13-react-external-data-store-plan.md`](archive/2026-04-13-react-external-data-store-plan.md) — Plan 2.
- [`archive/2026-04-13-headless-renderer-plan.md`](archive/2026-04-13-headless-renderer-plan.md) — Plan 3.

New plans go to `docs/plans/` while they are open; move a plan to `docs/archive/` when its code has shipped.
