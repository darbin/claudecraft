# Fix Risk Gallery — Concrete Safe / Low / Medium / High Examples

> Loaded from SKILL.md Phase 5. Every suggested fix gets a risk label. This file shows what each label actually means with concrete before/after examples.
>
> The reviewer's job isn't to write the best fix — it's to suggest a fix whose risk is proportional to the bug. A Safe fix for a minor bug; a Medium-risk fix only for a serious bug worth the risk.

---

## Risk label definitions

| Label | Meaning | What could break | When to use |
|-------|---------|------------------|-------------|
| **Safe** | Diff is 1-5 lines, zero callers affected, no behavior change except fixing the bug | Nothing (modulo test coverage) | Preferred — always aim here first |
| **Low Risk** | Small diff, behavior-change limited to the bug path, callers unchanged | Edge cases of the fix itself (new null path, new error return) | Acceptable — explain the specific edge case |
| **Medium Risk** | Signature change, multi-file fix, refactor-adjacent | Callers need updates, test assertions may shift, behavior changes affect multiple code paths | Only if the bug warrants it; prefer a narrower Safe fix if one exists |
| **High Risk** | Architectural change, shared type change, migration | Wide blast radius, potential downstream breakage, hard to rollback | NEVER in a code review. High Risk = route to `/rem-plan` → `/rem-review-plan` → `/rem-execute` |

**Rule**: if the safe fix handles 80% of the bug's impact, prefer it. Don't suggest Medium-risk when a Safe narrower fix exists.

---

## Gallery

### Example 1 — Missing null check → Safe

**Bug**: `user.email` accessed when `user.email` may be null.

```ts
// BEFORE
const normalized = user.email.toLowerCase();
// → TypeError: Cannot read property 'toLowerCase' of null

// AFTER
const normalized = user.email?.toLowerCase() ?? '';
```

**Risk: Safe** — 1-line change, no callers, handles the null path; if callers of `normalized` assume non-empty, the `??''` hides the bug. (Add a comment if intentional.)

---

### Example 2 — Missing `await` → Safe

**Bug**: Promise fires but caller proceeds immediately.

```ts
// BEFORE
function sendWelcome(userId: string) {
  emailService.send(userId, 'welcome');  // fire-and-forget; no await, no catch
  return { ok: true };
}

// AFTER
async function sendWelcome(userId: string) {
  try {
    await emailService.send(userId, 'welcome');
  } catch (err) {
    logger.error({ err, userId }, 'welcome email failed');
  }
  return { ok: true };
}
```

**Risk: Low Risk** — function becomes async (signature change). Callers must already `await` it to observe completion, but existing callers were fire-and-forgetting anyway — so behavior is still "send runs eventually"; just now errors are caught. Check callers to confirm.

**Why not Safe**: the signature change (sync → async) technically affects callers' typing even if runtime behavior is unchanged.

---

### Example 3 — SQL injection → Safe

**Bug**: User input concatenated into raw SQL.

```ts
// BEFORE
const rows = await db.query(`SELECT * FROM users WHERE slug = '${slug}'`);
// → SQL injection via `slug`

// AFTER
const rows = await db.query('SELECT * FROM users WHERE slug = $1', [slug]);
```

**Risk: Safe** — parameterized query; same behavior for valid inputs; blocks injection. Zero caller impact.

---

### Example 4 — Missing auth check → Low Risk

**Bug**: `/api/admin/delete-user` has no session check.

```ts
// BEFORE
export async function POST(req: Request) {
  const { userId } = await req.json();
  await db.user.delete({ where: { id: userId } });
  return Response.json({ ok: true });
}

// AFTER
export async function POST(req: Request) {
  const session = await auth();
  if (!session || session.role !== 'ADMIN') return new Response('Forbidden', { status: 403 });
  const { userId } = await req.json();
  await db.user.delete({ where: { id: userId } });
  return Response.json({ ok: true });
}
```

**Risk: Low Risk** — adds 1 auth call + guard. Could break if `auth()` currently throws on the admin subdomain (check for middleware assumption). The forbidden response is a new observable behavior for unauthenticated callers.

**Why not Safe**: non-zero chance `auth()` behavior differs here; existing callers may rely on the current permissive state.

---

### Example 5 — N+1 query → Medium Risk

**Bug**: Loop makes N individual DB calls instead of 1 batch query.

```ts
// BEFORE
const posts = await db.post.findMany({ where: { published: true } });
const enriched = await Promise.all(posts.map(async (p) => ({
  ...p,
  author: await db.user.findUnique({ where: { id: p.authorId } })
})));

// AFTER — batch
const posts = await db.post.findMany({ where: { published: true } });
const authorIds = [...new Set(posts.map(p => p.authorId))];
const authors = await db.user.findMany({ where: { id: { in: authorIds } } });
const authorMap = new Map(authors.map(a => [a.id, a]));
const enriched = posts.map(p => ({ ...p, author: authorMap.get(p.authorId) }));
```

**Risk: Medium Risk** — shape is equivalent but:
- `author: undefined` vs `author: null` if the user was deleted (previous `findUnique` returned null; Map.get returns undefined). Callers expecting `null` break.
- Null-check semantics downstream change (`author ?? ...` vs `author ? ... : ...`).
- Error handling: previously any single failed fetch crashed `Promise.all`; now missing authors are silent.

**Safer alternative**: use Prisma's `include: { author: true }` relation — behavior matches callers' original expectation. Often this is the actual Safe fix.

---

### Example 6 — Remove unused export → Safe

**Bug**: `formatCurrency` exported but no importer.

**Fix**: delete the export.

**Risk: Safe** — IF verified no dynamic imports, no test imports, no barrel re-exports (see `review-cues.md`). If verified, zero callers, zero change.

**Caveat**: "Safe" conditional on the verification being done. If reviewer just ran one grep, it's Low Risk until the full verification (dynamic imports, test files, barrels, template-literal imports) is confirmed.

---

### Example 7 — Changed shared type → High Risk (route to rem-plan)

**Bug**: `User` type has `email: string | null` but code treats it as `string`.

**Options**:
- Option A: Make `email` required (`string`) → breaks every `User` consumer that expects `string | null`
- Option B: Fix each consumer to handle null → multi-file, spans the schema

**Risk: High Risk** — either option touches 10+ files minimum. This is a type-system refactor, not a review finding.

**Reviewer action**: NOT suggest a fix in the review. Emit the finding + route:

```markdown
CR-TYPE-001 (HIGH): `User.email` typed `string | null` but 14 consumers treat as non-null.
Fix: requires coordinated type update across consumers — route to `/rem-plan` with the finding ID.
```

High-risk fixes NEVER go into code reviews directly. rem-review-code's job is to stop + delegate.

---

### Example 8 — Add error boundary → Low Risk

**Bug**: Page crashes user out to blank screen on render error.

```tsx
// BEFORE — no boundary
export default function Page() {
  return <LikelyBuggyComponent />;
}

// AFTER — boundary
export default function Page() {
  return (
    <ErrorBoundary fallback={<ErrorMessage />}>
      <LikelyBuggyComponent />
    </ErrorBoundary>
  );
}
```

**Risk: Low Risk** — new element wrapping + new dependency (ErrorBoundary component). Tests asserting on the tree structure may need update. If ErrorBoundary already exists project-wide, risk drops to Safe.

---

### Example 9 — Add transaction wrapper → Medium Risk

**Bug**: Multi-step DB write has no transaction; partial failure leaves data inconsistent.

```ts
// BEFORE
await db.order.create({ data: order });
await db.inventory.update({ where: { id }, data: { count: { decrement: 1 } } });
// → if 2nd fails, order exists without inventory decrement

// AFTER
await db.$transaction(async (tx) => {
  await tx.order.create({ data: order });
  await tx.inventory.update({ where: { id }, data: { count: { decrement: 1 } } });
});
```

**Risk: Medium Risk** — new transaction wrapper:
- Default Prisma transaction timeout is 5s — large batches may timeout
- Connection pool behavior changes under load
- If other writes in the same request were outside the transaction, atomicity is incomplete

**Alternative Safe fix**: if the 2nd write is idempotent, add a retry with idempotency key rather than a transaction. Context-dependent.

---

### Example 10 — Fix typo in user-facing string → Safe

**Bug**: Button text says "Submitt" instead of "Submit".

**Risk: Safe** — 1-char change; test snapshots may need update (which is a visible diff, not a bug).

---

### Example 11 — Replace `any` with proper type → Medium Risk

**Bug**: `function handle(data: any)` — no type safety.

**Fix attempt**: `function handle(data: UserInput)`.

**Risk: Medium Risk** — the "proper" type often reveals that callers were passing the wrong shape all along. The fix breaks call sites that relied on `any` hiding the mismatch.

**Safer alternative**: narrow gradually. Use `unknown` + type narrowing. Or add the type and fix call-site errors in follow-up commits.

---

### Example 12 — Refactor while fixing → WRONG (don't do this)

**Bug**: Function has a null-check bug. Function is also 80 lines and could be split.

**Wrong fix**: split the function AND fix the null check in the same diff.

**Right fix**: fix the null check only (Safe). Flag the 80-line function separately as MEDIUM / DRY / Overengineering — route to `/rem-refactor` as a separate concern.

**Why**: mixing bug-fix with refactor loses atomicity. If the refactor introduces a different bug, git blame on the null-check line shows a diff that did both; rollback means losing the null-check fix too.

**Rule**: one fix per finding. Never refactor while fixing.

---

## Meta-rule: the "smallest change" test

Before suggesting ANY fix, ask:

> "What is the minimum diff that makes this specific bug go away?"

If your fix is larger than that minimum, you're doing a refactor-adjacent change. Extract the actual bug-fix; separate the refactor into its own finding.

**Anti-pattern**:

| Bug | Minimum fix | Overreach |
|-----|-------------|-----------|
| Missing null check at line 45 | Add `?.` to line 45 | Rewriting the whole function "for clarity" |
| SQL injection at line 67 | Parameterize line 67 | Rewriting the query layer |
| Missing auth guard | Add `if (!session)` | Adding a `withAuth()` HOC across the file |

The minimum fix is almost always Safe. The overreach is Medium/High.

---

## Reviewer discipline

1. **Label every suggested fix** with one of the 4 labels.
2. **Justify Medium/High** — if you're suggesting beyond Safe, explain what specifically could break.
3. **High Risk = route out** — don't attempt High Risk fixes in a review; emit the finding + route to `/rem-plan`.
4. **Prefer Safe even if less elegant** — an ugly Safe fix beats a pretty Medium-risk one in a review context. Refactors have their own skill.
5. **Never combine fix + refactor** — one diff, one concern.
