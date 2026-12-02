# state.md

> Read this file first, before doing anything. Follow the standing instructions and the loop exactly. Update this file after every status change.

## Standing instructions

Read state.md. Use sub agents and git worktrees wherever needed. After implementation, spawn fresh, unbiased sub agents to create comprehensive test cases that challenge the work, check that the acceptance criteria are met, check that the design principles are followed, and run the full test suite.

Frontend tickets must use the frontend-design skill, `spec/06-ui-design.md` and the reference images in `design-inspirations/`.

## Commands

- install:
- dev:
- test:
- lint / typecheck:

## Statuses

todo -> in-progress -> needs-test -> passed | blocked

## Loop

For each ticket:

1. Read this file. Pick the first ticket whose blockers are all `passed`.
2. Set status to `in-progress`. Create a git worktree and a branch named `ticket/T-XX`.
3. Spawn an implementer sub agent. For FE tickets it must load the frontend-design skill, read `spec/06-ui-design.md` and look at the reference images.
4. Set status to `needs-test`. Spawn a fresh tester sub agent. It gets only the spec files, the ticket's acceptance criteria and the code. It does not get the implementer's notes or reasoning.
5. The tester writes tests that challenge the work, checks every acceptance criterion, checks design adherence (FE tickets), runs the full test suite, commits the tests and writes a report.
6. On pass: merge the branch to main, remove the worktree, set status to `passed` and add a handoff note.
7. On fail: the implementer fixes the bugs and the tester re-runs. The implementer may not edit the tester's tests. After 3 failed rounds, set status to `blocked`, stop and ask the user.
8. Start the next ticket only after the current one is `passed`. Run tickets in parallel only if they have no blockers between them and touch different modules.
9. Update this file after every status change. Collapse finished tickets to one line.

## Tickets

Full ticket details (goal, acceptance criteria, how to test) live in `spec/07-implementation-plan.md`.

| ID | Title | FE/BE | Blockers | Read first | Status | Branch |
|----|-------|-------|----------|------------|--------|--------|
| T-00 | Scaffold: structure, lint, typecheck, test runner, design tokens | BE | - | spec/01, spec/02 | todo | |
| T-01 | | | T-00 | | todo | |

## Handoff notes

Short notes from the last agent for the next one. Newest first.

-

## Decisions log

Choices made during the build that aren't in the specs.

-

## Blocked

Anything waiting on the user. Include the ticket ID, what failed and what is needed.

-