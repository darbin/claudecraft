# Stack-Specific Verification Scans

> Loaded from SKILL.md when the project stack matches. These are pre-build scans that catch failure modes `yarn build` / `tsc` / `yarn test` don't see — either because the failure mode lives in static patterns or because the failure happens at a stage the build doesn't exercise.

---

## Next.js Turbopack-only violations (pre-build static scan)

> As of Next 16 / Turbopack, verified 2026-06. These patterns are version-coupled — run the version guard below before trusting any VIOLATION.

### Version guard — run BEFORE any Next.js scan

```bash
# Prefer the installed version; fall back to the declared range
NEXT_MAJOR=$(node -p "require('next/package.json').version.split('.')[0]" 2>/dev/null)
[ -z "$NEXT_MAJOR" ] && NEXT_MAJOR=$(node -p "(((require('./package.json').dependencies||{}).next)||((require('./package.json').devDependencies||{}).next)||'').replace(/^[^0-9]*/,'').split('.')[0]" 2>/dev/null)
echo "next major: ${NEXT_MAJOR:-unknown}"
```

Guard rules:

- **Scan 3 (`params`/`searchParams` Promise) is Next 16+ semantics. If `NEXT_MAJOR <= 15`, SKIP Scan 3 entirely** — direct `params.foo` access is CORRECT on Next 15 and earlier, and running the scan emits false VIOLATIONs that halt the whole pipeline (Step 1.5 halts on any VIOLATION).
- Scans 1-2 are App Router / Turbopack constraints (Next 13+): run them only when an `app/` or `src/app/` directory exists.
- Version undetectable (no node_modules, weird range): run the scan but downgrade `VIOLATION` to `POSSIBLE VIOLATION` and verify the Next major manually before halting.
- Apply this same guard pattern to any future version-coupled scan: read the installed version first, skip or downgrade when the version doesn't match the failure mode.

**Why**: Turbopack enforces constraints TypeScript never checks:
- `ssr: false` in Server Components (Turbopack fails build; tsc passes)
- `'server-only'` imports in Client Components (Turbopack fails; tsc passes)
- Metadata / layout API misuse (build-time failure)
- Edge runtime violations (build-time failure)

Running these scans BEFORE `yarn build` catches violations in seconds instead of waiting for the full 2-3 minute build to fail.

### Scan 1 — `ssr: false` in Server Components

```bash
echo "--- Scanning for ssr:false in non-client files ---"
grep -rn "ssr: false\|ssr:false" src/ --include="*.tsx" --include="*.ts" 2>/dev/null | while IFS= read -r match; do
  file=$(echo "$match" | cut -d: -f1)
  if ! head -3 "$file" | grep -q "'use client'"; then
    echo "VIOLATION (ssr:false in Server Component): $match"
  fi
done
```

**What it catches**: `dynamic(() => import('...'), { ssr: false })` used in a file without `'use client'` at the top. Fails `yarn build` with "ssr:false is not allowed in Server Components" — but tsc is happy.

### Scan 2 — `'server-only'` in Client Components

```bash
echo "--- Scanning for server-only imports in 'use client' files ---"
grep -rln "server-only" src/ --include="*.tsx" --include="*.ts" 2>/dev/null | while IFS= read -r file; do
  if head -3 "$file" | grep -q "'use client'"; then
    echo "VIOLATION (server-only in Client Component): $file"
  fi
done
```

**What it catches**: `import 'server-only'` in a file with `'use client'`. Runtime error — Turbopack bundles the file client-side, the `'server-only'` package throws.

### Scan 3 — `params` / `searchParams` not awaited (Next 16+ ONLY — see version guard)

```bash
echo "--- Scanning for non-awaited params/searchParams (Next 16+) ---"
if [ -n "$NEXT_MAJOR" ] && [ "$NEXT_MAJOR" -le 15 ] 2>/dev/null; then
  echo "SKIP — Next $NEXT_MAJOR detected; params/searchParams are plain objects on Next 15 and earlier"
else
  grep -rn "\.params\.\|\.searchParams\." src/app --include="*.tsx" --include="*.ts" 2>/dev/null | while IFS= read -r match; do
    file=$(echo "$match" | cut -d: -f1)
    # Skip type-only references (type annotations)
    if ! grep -l "Promise<" "$file" >/dev/null 2>&1; then
      echo "POSSIBLE VIOLATION (params accessed without await, Next 16): $match"
    fi
  done
fi
```

**What it catches**: In Next.js 16, `params` and `searchParams` are Promises. Direct `.foo` access without `await` compiles but errors at runtime.

### Integration

Run scans in order. If any emits `VIOLATION`, report as FAIL immediately — do NOT proceed to `yarn build`. Saves 2-3 minutes per failed build.

If all scans clean: proceed to `yarn build`.

---

## Prisma seed data vs schema validation

> Pattern verified against Prisma 6.x seed workflows, 2026-06. The scan itself is version-stable; the filename→model map is per-project and MUST be derived, not assumed.

**Why**: Seed JSON (`prisma/data/*.json`) accumulates fields that don't exist in the current schema. This class of error:
- Is invisible to `tsc` (JSON is data, not types)
- Is invisible to `yarn build` (seeding doesn't run during build)
- Fails at deploy-time when the seed script runs with `PrismaClientValidationError: Unknown argument`

Pre-check seed JSON fields against the schema before claiming verification complete.

### Step A — Derive the filename→model map (per project, never hardcoded)

Do NOT assume a fixed mapping. Derive it from the project itself:

1. **Find the seed script**: `package.json` → `prisma.seed` field (typically `prisma/seed.ts` / `seed.mjs`).
2. **Read the seed script**: for each `prisma/data/<name>.json` it loads, note which `prisma.<model>.upsert/create/createMany` call consumes it. That gives `<name>.json → Model`.
3. **Cross-check** model names against `grep '^model ' prisma/schema.prisma` — every mapped model must exist.
4. **Derive the `stripped` list** from the fields the seed script deletes/destructures/resolves into relations before the upsert (e.g. slug lookups resolved to foreign keys).
5. Fill the `case` block and `stripped` variable in the scan below from steps 2 and 4.

Worked example (one project's derived map — yours WILL differ): `sites→Site, categories→Category, tags→Tag, toplists→TopList, nichepages→NichePage, communities→Community, glossary→GlossaryTerm, howto→HowToGuide, deals→Deal, countries→Country`, with `stripped="categories tags faqs siteSlug categorySlug parentSlug tagSlug"`.

### Step B — The scan

```bash
echo "--- Seed JSON vs Prisma schema validation ---"
if [ -f prisma/schema.prisma ] && ls prisma/data/*.json 2>/dev/null | grep -q .; then
  FOUND_VIOLATION=0
  for json_file in prisma/data/*.json; do
    base=$(basename "$json_file" .json)
    # Filename → model map: DERIVED from the seed script + schema.prisma (Step A above).
    # Do not copy another project's map. Example entry: sites) model="Site" ;;
    case "$base" in
      # <fill from Step A — one line per seed file>
      *) echo "UNMAPPED seed file: $json_file — derive its model from the seed script before trusting this scan"; continue ;;
    esac

    # Extract field names from schema (lines starting with lowercase or camelCase inside the model block)
    schema_fields=$(awk "/^model $model \{/,/^\}/" prisma/schema.prisma \
      | grep -E '^\s+[a-zA-Z]' \
      | awk '{print $1}' \
      | grep -v '^@@')

    # Extract top-level keys from JSON (union across all entries)
    json_keys=$(node -e "
      const d = JSON.parse(require('fs').readFileSync('$json_file', 'utf8'));
      const arr = Array.isArray(d) ? d : [d];
      const keys = new Set(arr.flatMap(Object.keys));
      process.stdout.write([...keys].join('\n'));
    " 2>/dev/null)

    [ -z "$json_keys" ] && continue

    # Fields the seed script intentionally strips/resolves before the upsert — DERIVED in Step A, not copied
    stripped="<fill from Step A>"

    while IFS= read -r key; do
      [[ " $stripped " == *" $key "* ]] && continue
      if ! echo "$schema_fields" | grep -qx "$key"; then
        echo "VIOLATION (seed field not in $model schema): $json_file -> '$key'"
        FOUND_VIOLATION=1
      fi
    done <<< "$json_keys"
  done

  [ "$FOUND_VIOLATION" -eq 0 ] && echo "OK — all seed JSON fields present in schema"
else
  echo "SKIP — no prisma/data/*.json found"
fi
```

### Fix when violation found

Always one of:
1. **Add the field to the schema** (+ migration) — if the field IS meant to persist
2. **Strip the field from the seed JSON** — if the field was data that shouldn't have been saved

Not both. Don't guess — check the plan / original intent.

### Customization

The `case "$base"` map and `stripped` list are ALWAYS derived per project via Step A — re-derive when the project adds seed files, models, or changes its seed script. An unmapped seed file is itself a finding (the scan can't validate it), not something to silently skip.

---

## Go vet + staticcheck layering

> Verified 2026-06 (staticcheck 2025.x). Version-stable; no guard needed.

```bash
# Beyond `go vet`, use staticcheck for patterns vet misses
if command -v staticcheck >/dev/null 2>&1; then
  staticcheck ./...
fi
```

Staticcheck catches: shadowed variables, unchecked errors, unused params beyond `_`, ineffective breaks in switch statements, etc. Layering beats relying on vet alone.

---

## Python type-check layering

> Verified 2026-06 (mypy 1.x). Version-stable; honors project config, no guard needed.

```bash
# mypy strict mode catches more than default
if [ -f mypy.ini ] || [ -f pyproject.toml ]; then
  mypy --strict . 2>&1 | tail -20
fi
```

If `pyproject.toml` or `mypy.ini` explicitly configures strict, honor it. If not, default-mode mypy misses a lot — but introducing `--strict` mid-project causes noise. Stick with project config.

---

## Node.js: missing dependencies in lockfile

> Verified 2026-06 against yarn classic lockfile format. For yarn berry / pnpm / npm lockfiles, adapt the grep to the lockfile's entry format first.

```bash
# Lockfile-code drift: package.json mentions X, lockfile doesn't include X
if [ -f package.json ] && [ -f yarn.lock ]; then
  missing=$(jq -r '.dependencies // {} | keys[], .devDependencies // {} | keys[]' package.json 2>/dev/null \
    | while IFS= read -r dep; do
        grep -q "^\"$dep@" yarn.lock 2>/dev/null || echo "MISSING IN LOCKFILE: $dep"
      done)
  [ -n "$missing" ] && echo "$missing"
fi
```

Catches package.json edits without `yarn install` — the most common cause of "works on my machine, breaks in CI".

---

## Astro: check + build are BOTH required

> Verified 2026-06 (Astro 5.x). `astro check` needs `@astrojs/check` installed.

```bash
npx astro check    # template/type diagnostics tsc alone misses
npx astro build    # content-collection schema errors, broken imports, adapter config failures
```

`astro check` alone misses build-time failures (content collections validate at build, adapter misconfig only surfaces on build); `astro build` alone misses template-level type errors. Full mode runs both; `quick` mode runs `astro check` only.

---

## Drizzle: schema/migration drift

> Verified 2026-06 (drizzle-kit 0.3x). Typical pairing: Fastify + Drizzle + Vitest.

```bash
npx drizzle-kit check    # detects schema.ts edited without a generated migration + migration folder collisions
```

Drift is invisible to `tsc` and to the test suite (tests usually run against an already-migrated test DB). If `drizzle-kit check` reports drift: FAIL before running tests — a green test run on a stale schema proves nothing about deploy.

---

## Monorepo: never verify root-only

> Verified 2026-06 (yarn/pnpm workspaces, turborepo 2.x).

```bash
# Detection
jq -r '.workspaces // empty' package.json 2>/dev/null
ls turbo.json pnpm-workspace.yaml lerna.json 2>/dev/null
```

If any signal is present:

- `turbo.json` exists → `turbo run lint typecheck test build` (turbo handles per-package ordering + caching)
- otherwise → iterate workspace packages and run each package's own scripts (`yarn workspaces foreach`, `pnpm -r run`)

A root-only `tsc --noEmit` or `yarn test` silently skips packages that have their own tsconfig/test config. Green at the root proves nothing about the workspace packages — report which packages were verified in the results table.

---

## When to run these scans

| Stack | Scan | When |
|-------|------|------|
| Next.js | Version guard, then Turbopack violations (scans 1-3; scan 3 only on Next 16+) | Before `yarn build` in full verification. Skip in `quick` mode. |
| Prisma | Seed-vs-schema (map derived via Step A) | Before deploy; after any seed JSON edit; after any schema change. |
| Astro | `astro check` + `astro build` | Full verification; `astro check` only in `quick` mode. |
| Drizzle | `drizzle-kit check` | After any schema.ts / migration edit, before tests. |
| Monorepo | Workspace detection → `turbo run` or per-package | FIRST, before choosing any other command — never root-only. |
| Go | staticcheck | After `go vet`, before `go test`. |
| Python | mypy --strict | Only when project configures strict. |
| Node.js | Lockfile drift | Before `yarn install` / `yarn build` if `package.json` was edited recently. |

### Scan signal vs noise

These scans are FAST (seconds). Run them liberally. A failed scan costs 5 seconds; a missed violation costs a 3-minute failed build OR a production incident.

### Adding project-specific scans

When the same "passes tsc/build but fails later" pattern hits twice, add a new scan here. Pre-build static scanning is the cheapest way to catch compounding pattern errors.

Pattern:
1. First incident: hit the failure. Fix it. Note in learnings.md.
2. Second incident: pattern is real. Write a grep-based scan that detects the signature.
3. Third incident: scan would have caught it. Add to this file. Future verification auto-catches.
