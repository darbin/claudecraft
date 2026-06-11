# rem-dev-core

Verification-first development pipeline: plan, review-plan, execute (TDD + worktree isolation), verify, test, refactor, root-cause, finish-branch.

## Skills

- `/rem-dev-core:rem-branch` - Finish a development branch.
- `/rem-dev-core:rem-execute` - Execute an approved implementation plan with maximum discipline - git worktree isolation, TDD per task (RED to GREEN), complexity-scaled review, Codex
- `/rem-dev-core:rem-plan` - Write a verification-first implementation plan that a fresh subagent could execute without session context.
- `/rem-dev-core:rem-refactor` - Systematic safe refactoring with verification at each step.
- `/rem-dev-core:rem-review-plan` - Validate an implementation plan BEFORE code is written.
- `/rem-dev-core:rem-root-cause` - Deep root cause analysis for bugs and errors.
- `/rem-dev-core:rem-test` - Test strategy, generation, and quality audit.
- `/rem-dev-core:rem-verify` - Prove work is complete by running fresh build + typecheck + test + lint commands and showing the output.

Invoke as `/rem-dev-core:<skill-name>` after adding the `claudecraft` marketplace and installing this plugin.
