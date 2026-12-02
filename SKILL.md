---
name: spec-driven-build
description: Use when the user wants to build a new app or product end to end with AI agents. Runs a spec-driven workflow - grill requirements into spec files, extract a UI design language from reference images, plan vertical-slice tickets in state.md, then build and independently test one ticket at a time with fresh sub agents. Trigger on "build an app", "spec this out", "plan and build", "start a new project".
---

# Spec-Driven Build

Flow: idea -> specs -> UI language -> ticket plan -> build/test loop.
Every phase ends with a review gate where the user checks the output. Never skip a gate.

## Project layout

```
project/
├── CLAUDE.md                  # one line: "Read state.md first and follow it exactly."
├── state.md                   # ledger + standing instructions (created in Phase 3)
├── spec/
│   ├── 01-tech-stack.md
│   ├── 02-architecture.md
│   ├── 03-features.md
│   ├── 04-functionalities.md
│   ├── 05-data-and-api.md
│   ├── 06-ui-design.md
│   └── 07-implementation-plan.md
└── design-inspirations/
    ├── notes.md               # what to take from each image
    └── *.png
```

## Phase 1: Specs (grill the user)

Input: the user's app idea in their own words.

1. Ask questions in rounds of max 5. Give a recommended answer to every question so the user can reply "yes" or tweak it.
2. Cover: users, core flows, features, non-goals, data, auth, integrations, deploy target, tech stack, constraints.
3. Keep asking until no gaps remain. Do not write any file until the user says "go".
4. Write clean, concise spec files into `./spec/`. Concrete over wordy. No filler.
5. Run a consistency pass across all files. Fix contradictions and list what changed.

File contents:
- `01-tech-stack.md`: languages, frameworks, libraries, hosting, versions
- `02-architecture.md`: modules, boundaries, the small public interface of each module, folder structure
- `03-features.md`: what the user can do, plus a **Non-goals** section
- `04-functionalities.md`: how each feature behaves (rules, validation, edge cases, errors)
- `05-data-and-api.md`: data model and API contract (endpoints, request and response shapes)
- `06-ui-design.md`: stub for now, filled in Phase 2

**Gate 1:** the user reads every spec file and fixes mistakes. Anything wrong here gets copied into every ticket.

## Phase 2: UI design language

The user puts 5-10 reference images (one cohesive direction) in `./design-inspirations/` and a short `notes.md` saying what to take from each (layout, cards, colors, motion).

Then:
1. Study every image in `./design-inspirations/` and extract the visual patterns.
2. Define the design language: color palette, typography, layout and grid, components, illustration style, decoration, animations, and design rules (do and don't).
3. Rewrite `./spec/06-ui-design.md` fully. The UI must take heavy inspiration from the reference images.
4. Include a design tokens section (colors, type scale, spacing, radius, shadows, motion timings) so the scaffold ticket can set them up once.

**Gate 2:** the user checks `06-ui-design.md` against the images.

## Phase 3: Implementation plan + state.md

Create `./spec/07-implementation-plan.md` and `./state.md`. state.md is the first file any new agent reads.

Planning rules:
1. Every ticket is a vertical slice, not a horizontal one.
2. Every ticket can be done by a fresh agent with no prior context.
3. Few, deep modules with small interfaces, as defined in `02-architecture.md`.
4. Never mix frontend and backend in one ticket. Write the API contract first so frontend tickets can build against mocks.
5. Frontend tickets must use the frontend-design skill, `06-ui-design.md` and the reference images.
6. Every ticket lists its blockers and the spec files to read before starting.
7. T-00 is scaffolding: project structure, lint, typecheck, test runner, design tokens. Record the commands in state.md.
8. Every ticket has acceptance criteria.
9. One ticket must fit in one agent session. Split it if it doesn't.

Ticket format:

```
### T-03: <title>
Type: FE | BE
Goal: one sentence, the user-visible outcome
Blockers: T-01, T-02
Read first: spec/02-architecture.md, spec/05-data-and-api.md
Touch: modules/files expected to change
Acceptance criteria:
- [ ] ...
How to test: ...
```

state.md must contain the standing instructions and loop below, copied in word for word, so the user never retypes them.

**Gate 3:** the user checks that every feature maps to a ticket and every frontend ticket has acceptance criteria and a reference image.

## Phase 4: Build and test loop

Per ticket:
1. Read state.md. Pick the first ticket whose blockers are all `passed`.
2. Set status `in-progress`. Create a git worktree and branch `ticket/T-XX`.
3. Spawn an implementer sub agent. For FE tickets it loads the frontend-design skill, reads `06-ui-design.md` and looks at the reference images.
4. Set status `needs-test`. Spawn a fresh tester sub agent. It gets only the spec files, the ticket's acceptance criteria and the code. It does not get the implementer's notes or reasoning.
5. The tester writes tests that challenge the work, checks every acceptance criterion, checks design adherence (FE), runs the full suite, commits the tests and writes a report.
6. Pass: merge the branch to main, remove the worktree, set `passed`, add a handoff note.
7. Fail: the implementer fixes the bugs and the tester re-runs. The implementer may not edit the tester's tests. After 3 failed rounds set `blocked`, stop and ask the user.
8. Start the next ticket only after the current one is `passed`. Run tickets in parallel only if they have no blockers between them and touch different modules.
9. Update state.md after every status change. Collapse finished tickets to one line.

Statuses: `todo -> in-progress -> needs-test -> passed | blocked`