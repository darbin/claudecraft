# Plan Gotchas

> Reference loaded by rem-plan when the plan touches matching domain.
> Each gotcha is a specific failure mode from real plan execution — not general advice.

## Cross-cutting

- **Shared types have more downstream consumers than you expect.** Always grep for importers. Never trust your memory of the codebase blast radius.
- **Signature changes + call-site updates must be in adjacent tasks.** Splitting them across non-adjacent tasks causes intermediate build failures. Either update all call sites in the signature-change task, or make it the next task.
- **Horizontal plans (all DB first, all API second, all UI last) collapse at first wrong assumption.** If task 3 reveals the schema was wrong, tasks 5-12 all need rewriting. Prefer vertical slices: each task group delivers one complete behavior through all layers. Vertical plans survive surprises.
- **Every new API endpoint needs auth middleware.** Check the project's standard auth pattern and include it in the task.

## When the plan touches migrations / schema

- Schema migration tasks must come BEFORE any code that uses the new schema. Ordering mistakes cascade into "column not found" failures across all subsequent tasks.
- Destructive migrations (column drops, type changes) need reverse SQL in the task body, not just the header's Rollback section.

## When the plan touches Next.js App Router

- Tasks adding hooks or browser APIs — verify the component has `'use client'`.
- Tasks adding DB queries — verify the component is NOT `'use client'`.
- Server/client data boundary: named exports from a `'use client'` file are silently unavailable in server components.

## When the plan touches tests

- Tests asserting on error *messages* are brittle. Prefer asserting on behavior (status codes, thrown error types) over exact message strings.
- `Kind: test` tasks missing a `RED` expected-failure line are not TDD — they're post-hoc tests pretending to be.
