# Completeness Audit — rem-review-plan Phase 3

Run by the orchestrator (or a dedicated completeness finder) over the plan. Findings flow into Phase 8 verification like any other. Section 3.4 is ALSO loaded from SKILL.md Phase 1 (plan-vs-reality gap list).

## 3.1 Missing files & steps
- All affected files listed? Trace every import/export chain from modified files.
- Database migrations? Schema changes? Seed/fixture updates?
- Types/interfaces/DTOs/API contracts updated at every usage site?
- Build configs (webpack, vite, tsconfig, Makefile, Docker)?
- Generated code that needs regenerating (ORM clients, GraphQL types, protobuf)?
- Dependency additions/removals specified with versions?

## 3.2 Missing edge cases
- Empty/null/undefined inputs at every new function boundary
- Zero items / one item / boundary / maximum
- First run vs subsequent runs
- External service unavailable (DB down, API timeout)
- Concurrent access (two users/processes hitting the same operation)
- Different environments (dev/staging/prod)
- Auth edge cases (expired token, revoked session, guest/anon, admin vs user)
- Backward compatibility (old clients, old data in new schema)

## 3.3 Missing cleanup
- Renamed/deleted code leaves dead imports or broken references?
- Deleted routes orphan navigation/client references?
- Schema changes orphan existing data or break existing queries?
- Old tests removed or updated when the code they test changes?

## 3.4 Test infrastructure — PLN-TEST-INFRA-MISSING (HIGH)

**Trigger**: the plan specifies test commands (`yarn test`, `vitest run`, `jest`, etc.) but the test infra those commands depend on is not installed.

**Mandatory check**: for EVERY plan task whose `Verify` is a test command, OPEN the project's test config (`vitest.config.ts` / `jest.config.js` / `pytest.ini`) AND `package.json` devDependencies. Cross-reference every library the plan's tests will import (`@testing-library/react`, `jsdom`, `happy-dom`, `@testing-library/jest-dom`, etc.) against installed deps. If the env (e.g. `environment: 'node'`) doesn't match the test type (e.g. DOM rendering needs jsdom/happy-dom), or if any required library is missing, emit `PLN-TEST-INFRA-MISSING (HIGH)`.

**Required fix in the plan**: prepend a `Kind: infra` task that installs the deps + verifies the env works (sentinel test) BEFORE the first test-asserting task.

**History**: caught at execute time on 2026-04-18 after 5 review rounds missed it - the gap escaped because nobody read `vitest.config.ts` or `package.json` devDeps. A single `cat` call would have prevented a whole drift-counter halt.
