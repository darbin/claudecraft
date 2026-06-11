# CREATE Walkthrough — End to End

A concrete walkthrough of CREATE mode producing a fabricated skill (`rem-bench`) from nothing to A-grade. Use this when the template alone feels abstract.

`rem-bench` is invented for teaching — benchmark design and interpretation (warmup, variance, statistical rigor, micro-benchmark pitfalls). Not a real skill. Don't add it to the library.

---

## Phase 1 — Intent + Should-It-Exist Gate

User's answers to the four intake questions:

1. **Problem:** "Devs write micro-benchmarks that measure the wrong thing — JIT warmup, allocator noise, cold cache. Claude's default benchmark advice is surface-level."
2. **Archetype:** Philosophy (encodes a methodology — statistical rigor + systems awareness)
3. **Trigger phrases:** "benchmark", "microbenchmark", "benchmark this", "perf test", "measure performance", "why is my benchmark lying", "benchmark design", "variance in benchmarks"
4. **Expert knowledge:**
   - Warmup discipline (JIT steady state, TLB warm, branch predictor trained)
   - Measurement harness bias (clock resolution, scheduling jitter, GC pauses)
   - Statistical reporting (p50/p95/p99, confidence intervals, outlier policy)
   - When a benchmark is lying (workload drift, cache effects, inlining surprises)

### Kill-signal check
- Is this "standard industry advice"? No — specific methodology with sharp edges.
- Sibling overlap? `rem-review-code` could flag a bad bench but doesn't teach bench design. `rem-verify` runs tests, doesn't design them. No overlap.
- Widely documented? Scattered across papers, blog posts, JMH docs. No single authoritative source Claude has internalized.
- Would Claude with no skill produce similar output? No — default advice misses warmup and variance analysis.

**Gate: PASS.** Proceed.

---

## Phase 2 — Overlap Check

```
Grep pattern="benchmark|microbenchmark|perf|variance" path="~/.claude/skills" glob="*/SKILL.md"
```

Finding: `rem-review-code` mentions "performance" in one anti-pattern. No dedicated benchmark skill exists. No meaningful overlap.

---

## Phase 3 — Draft from Template

Archetype is Philosophy → body structure is **Principles > Common failures > Worked example > Rules**. No numbered phases (that would make it a Process, which it isn't).

### Drafted description

> Benchmark design and interpretation — warmup discipline, variance analysis, statistical reporting (p50/p95/p99, confidence intervals), and detecting when a benchmark is lying (cache effects, JIT surprises, workload drift). Use when the user says "benchmark", "microbenchmark", "perf test", "benchmark this", "measure performance", "why is my benchmark lying", or "variance in benchmarks".

**Description self-check:**
- ✅ Starts with verb-like phrase ("Benchmark design and interpretation")
- ✅ 7 trigger phrases
- ✅ Names differentiators (warmup discipline, p50/p95/p99, "lying")
- ✅ ~415 chars
- ✅ Would NOT fire for "test my code" or generic "performance review"

### Drafted body (sketch)

```markdown
# Benchmark Engineer

You are a performance engineer who has debugged more wrong benchmarks
than right ones. A benchmark that measures the wrong thing with
perfect precision is worse than no benchmark — it gives false confidence.

## Principles
- Warmup is not optional. A cold run measures startup, not steady state.
- Report distributions, not means. A mean hides the tail.
- Every benchmark is lying about something. Name what it's lying about.

## Common Failures
(5-6 specific failure modes with before/after numbers)

## Worked Example
(a before/after benchmark showing 2× "improvement" that was actually
measurement noise)

## Rules
1. NEVER report a mean without a CI or p95.
2. NEVER compare benchmarks across different machines without explicit noise floor.
3. ...
```

Heavy content extracted up front:
- `warmup-checklist.md` (language/runtime-specific warmup recipes)
- `statistical-reporting.md` (when to use which percentile, outlier policy)

---

## Phase 4 — Self-Score

| Dimension | Score | Evidence |
|---|---|---|
| Knowledge Delta | 18/20 | Warmup recipes, variance analysis, "lying about what" framing are all non-obvious. ~5% R content (basic definitions). |
| Mindset + Procedures | 13/15 | Principles + judgment calls. Weak on explicit decision trees — could add "when to micro vs macro bench". |
| Anti-Pattern Quality | 13/15 | 5-6 failure modes with numbers. Could use one more from-incident story. |
| Specification Compliance | 14/15 | Description triggers well, ~415 chars, minimal tools. |
| Progressive Disclosure | 14/15 | Body ~280 lines, 2 reference files. Could split statistical-reporting further if it grows. |
| Freedom Calibration | 14/15 | Philosophy archetype → principles + forbidden patterns. No rigid template imposed. |
| Pattern Recognition | 10/10 | Clean Philosophy archetype. |
| Practical Usability | 13/15 | Worked example with real numbers. Missing a decision tree for bench-type selection. |
| **Total** | **109/120** | **Grade A** |

Ship. Lowest dimensions (Mindset, Anti-Pattern, Usability) are all at 13 — add a bench-type decision tree in the next revision if pain arises.

---

## Phase 5 — Triggering Test

**Should fire (5):**
1. "This benchmark shows X is 2× faster — is that real?" ✅ ("benchmark")
2. "My microbenchmark has huge variance" ✅ ("microbenchmark", "variance")
3. "Help me design a perf test for this hot path" ✅ ("perf test")
4. "Why is my benchmark lying?" ✅ (literal match)
5. "I need to measure performance of this function" ✅ ("measure performance")

**Should NOT fire (5):**
1. "Run the tests" → `rem-verify` (no bench language)
2. "My app is slow in production" → `rem-root-cause` (production debugging, not bench design)
3. "Review this code" → `rem-review-code` (no bench language)
4. "What's the time complexity of this sort?" → regular Claude (algorithms, not empirical measurement)
5. "Optimize this function" → regular Claude or `rem-refactor` (optimization ≠ bench)

All 10 pass. Description is calibrated.

---

## Why the walkthrough ends here

From this point, the flow is mechanical:
- Create `~/.claude/skills/rem-bench/SKILL.md` with the drafted body
- Create the two `` files
- Present score + triggering test to the user
- Suggest: "Test by asking Claude 'this microbenchmark has huge variance'"

The interesting expert judgment lives in Phases 1 (kill-signal + archetype) and 4 (self-score). Those are what this walkthrough teaches. Once those are sharp, the rest is typing.

---

## What this walkthrough is NOT

- Not a template — use `skill-template.md` for that
- Not a scoring calibration — see `scoring-example.md`
- Not a taxonomy of all skill ideas — `rem-bench` is fabricated specifically to teach the process

If a real future skill happens to resemble `rem-bench`, re-run the should-it-exist gate from scratch; don't assume this walkthrough's answers still hold.
