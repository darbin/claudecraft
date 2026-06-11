# claudecraft

> Battle-tested Claude Code skills and plugins for verification-first development, independent code review, and skill engineering.

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-8A2BE2)
![Plugins](https://img.shields.io/badge/plugins-3-brightgreen)
![Skills](https://img.shields.io/badge/skills-19-brightgreen)

**claudecraft** is a [Claude Code](https://claude.com/claude-code) plugin marketplace. Each skill encodes hard-won engineering discipline - decision frameworks, failure modes, and anti-patterns - so Claude works like a senior engineer who has been burned before, not a generic assistant. No vibes; every claim is verified, every plan is reviewed, every finding is checked by an independent pass.

## Install

```bash
# 1. add the marketplace
/plugin marketplace add darbin/claudecraft

# 2. install the bundles you want
/plugin install rem-dev-core@claudecraft     # core dev workflow
/plugin install rem-review@claudecraft       # independent review
/plugin install rem-meta@claudecraft         # skill engineering + meta
```

Then invoke any skill as `/<plugin>:<skill>` - for example `/rem-dev-core:rem-plan` or `/rem-review:rem-audit`.

## What's inside

| Plugin | What it's for | Skills |
|---|---|---:|
| **rem-dev-core** | Verification-first dev pipeline: plan it, build it, prove it | 8 |
| **rem-review** | Find what's wrong, independently | 4 |
| **rem-meta** | Build better skills and workflows | 7 |

### rem-dev-core - plan, build, prove

- `/rem-dev-core:rem-plan` - Write a verification-first implementation plan a fresh agent can execute without prior context.
- `/rem-dev-core:rem-review-plan` - Validate a plan before any code: prior-art claims, breakage risk, contract conformance, conventions.
- `/rem-dev-core:rem-execute` - Execute an approved plan with git-worktree isolation and TDD, one task at a time (RED to GREEN).
- `/rem-dev-core:rem-verify` - Prove work is done by running fresh build, typecheck, test, and lint and showing the output.
- `/rem-dev-core:rem-branch` - Finish a branch: verify tests pass, then merge, open a PR, keep, or discard.
- `/rem-dev-core:rem-test` - Test strategy, generation, and quality audit; find untested paths and match project patterns.
- `/rem-dev-core:rem-refactor` - Systematic safe refactoring with verification at each step (DRY, large files, dead code).
- `/rem-dev-core:rem-root-cause` - Deep root-cause analysis: trace execution, eliminate hypotheses, find the architectural cause.

### rem-review - find what's wrong, independently

- `/rem-review:rem-audit` - Repo-wide health audit across 24 categories: security, quality, dead code, debt, a11y, API contracts.
- `/rem-review:rem-review-code` - File or diff code review for bugs, security, performance, and DRY, with independent verification.
- `/rem-review:rem-review-ux` - UX/UI and accessibility review: heuristics, hierarchy, mobile, conversion flow, dark patterns.
- `/rem-review:rem-qa` - Live-browser QA via Playwright (or Chrome DevTools): drive real flows and capture visual defects.

### rem-meta - build better skills and workflows

- `/rem-meta:rem-skill` - Build, evaluate, and improve Claude Code skills (the toolchain behind this marketplace).
- `/rem-meta:rem-feedback` - Capture typed feedback about skill mistakes so skills can learn and improve over time.
- `/rem-meta:rem-learn` - Extract permanent lessons from a session so the same mistake is never repeated.
- `/rem-meta:rem-handoff` - Save session state for clean resumption later, or resume from a previous handoff.
- `/rem-meta:rem-council` - Convene independent subagents (Skeptic, Pragmatist, and more) to decide ambiguous tradeoffs.
- `/rem-meta:rem-loop` - Autonomous multi-iteration loop patterns (PR loop: branch, implement, CI, auto-fix, repeat).
- `/rem-meta:rem-solve` - Interactive problem-solving wizard that routes a fuzzy problem to the right approach.

## Design principles

- **Verification over vibes.** A skill never claims "done" from reasoning alone - it runs the build, the tests, the lint, and shows you the output.
- **Independent review.** Plans and code are checked by a separate pass whose job is to find what is wrong, with each finding adversarially confirmed before it is reported.
- **Convention-aware.** Skills read your project's `CLAUDE.md` / `learnings.md` first and match existing patterns instead of inventing new ones.
- **Progressive disclosure.** Each skill keeps its deep reference material in `_references/` and loads it only when needed, so context stays lean.

## Compatibility

Requires a Claude Code version with plugin/marketplace support. Skills are model-agnostic and convention-aware; they read your repository's own docs before acting. Installing related bundles together (for example `rem-dev-core` + `rem-review`) gives the smoothest experience, since the skills reference one another.

## About

Generalized from a personal library of ~60 skills; references to private projects and local paths have been removed. Built and maintained by [Rem Darbinyan](https://github.com/darbin).

## License

MIT - see [LICENSE](LICENSE).
