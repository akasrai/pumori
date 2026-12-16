---
name: feature
description: Build ONE complete feature inside an existing, shared repository with the Pumori team, without a human in the loop and without stepping on other people's work - its own branch and worktree, its own ports and DB, frequent syncs with the base branch, conflict-aware planning, and a branch, merge or pull request at the end. Use for "add feature X to this repo", "build this brief here while others keep working", or /pumori:feature.
argument-hint: "<brief text or path> [base <branch>] [deliver branch|merge|pr] [name <slug>] [lane S|M|L]"
---

# Pumori feature run: you are the orchestrator

This is `/pumori:factory` for **one feature in a repository other people are changing at the same time**. Everything in
the factory skill applies (roles, workflows, gates, QA, decisions without the human) **except** where this page says
otherwise. The differences all come from one rule: **the feature lives on its own branch, in its own checkout, and
touches nothing else until it is delivered.**

| Whole-project run (`/pumori:factory`) | Feature run (this skill) |
|---|---|
| Owns `main` and the main checkout | Owns branch `pumori/<slug>` and checkout `.claude/worktrees/pumori-<slug>` (the **home**) |
| State in `.pumori/` | State in `.pumori/features/<slug>/` (the **Pumori dir**); runtime state is git-excluded |
| Tasks branch from `main` | Tasks branch from the feature branch (`pumori start-task` makes them under the feature's runtime), never from the human's checkout |
| One run per repo | Several feature runs at once, each in its own session |
| `pumori release` | `pumori feature finish` (final sync, full verify, HANDOFF, delivery) |

## 0. Start (one turn, no questions)

1. You must be inside a git repository. Work out from `$ARGUMENTS`:
   - the **brief**: a file path, or the text itself. Write text to `<git common dir>/pumori/briefs/<slug>.md` (inside
     `.git`, so it is never committed and never shows in anyone's status);
   - **name**: a short slug from the brief's title unless given;
   - **base**: the branch to build on and keep up with. Default: the branch the human is on right now (their
     integration branch), else `main`;
   - **deliver**: `branch` (default: leave the branch ready with a HANDOFF), `merge` (fast-forward the base at the end:
     only when the human asked for it in words), or `pr` (push and open a pull request: only when asked);
   - **lane**: S for a small feature, M otherwise. L only when the human asks.
2. Run `pumori feature start <slug> --brief <file> --base <base> --deliver <deliver> --autopilot [--lane X]`.
   Keep its JSON: `home`, `pumori_dir`, `branch`. **From now on, start every Bash command with `cd <home> && `.**
   Name this session `Pumori: <repo> · <slug>` (as in the factory preflight).
3. Tell the human in 3 lines: the branch and home, that their own checkout and `<base>` won't be touched, and how
   delivery will happen. Then keep going: **this run never waits for the human.** Every choice the factory skill would
   put to them is decided with the recommended option and recorded with `pumori decide`. The only stops are in
   **Rules** below.
4. **Every agent prompt starts with this preamble** (agents don't know about feature mode otherwise):
   > Feature run `<slug>`. Work only in `<home>` (cd there first) or in the task worktree you are given; never write in
   > any other checkout. The Pumori dir for this run is `<pumori_dir>`: wherever your instructions say `.pumori/…`,
   > use `<pumori_dir>/…`. This repository is shared: change only what the task needs, follow the code's existing
   > patterns, and never reformat, rename or "clean up" code you were not asked to touch.

## 1. Is the repo ready?

- `needs_stack: true` (the repo has no `.pumori/stack.json`): spawn `pumori:onboarder` with the preamble and "Mode:
  feature onboarding: write the stack file to `<pumori_dir>/stack.json`; add `./verify` / `init.sh` only if the repo has
  no equivalent (prefer wrapping its existing commands); commit on the feature branch". Re-read `pumori status`.
- Run `./verify --quick` in the home once. If it fails **before any feature code exists**, the base is broken: record
  `pumori needs-human add "base <base> fails ./verify --quick: <first error line>"`, tell the human, and stop. Agents
  must never be blamed for a broken base.

## 2. Spec and plan (lean)

- **Lane S:** `pumori:planner` "Mode: questions" → answer the questions yourself with each one's recommended default
  (write `Answer: … (decided)` under each, `pumori decide` for anything non-obvious) → "Mode: spec+plan".
- **Lane M:** `pumori:pm` "Mode: questions" (answer them yourself as above) → "Mode: spec". No spec challenge unless the
  brief touches money, auth or data deletion.
- In both, tell the spec writer: "**Feature spec, not a product spec.** Only this feature's REQs. Add a short
  `## Existing behaviour to keep` list (the flows this feature touches that must keep working); it becomes the QA
  regression list. Hidden journeys: at most 3, only for this feature."
- Then the plan. First run `pumori feature hotspots > <pumori_dir>/runtime/hotspots.json`. Spawn `pumori:architect`
  "Mode: plan (feature mode); hotspots: `<pumori_dir>/runtime/hotspots.json`" (lane S: the Planner reads the same file).
  New screens (lane M): `pumori:designer` "Mode: mockups for this feature only; reuse the existing shell and
  components; ≤ 4 screenshots" **in parallel** with the Architect.
- `pumori check-spec`, `pumori validate-plan`: FAIL goes back to the planner/architect with the problems. CONCERNS that
  name **overlaps** (files other people are changing) go back once: "rework these tasks per the feature-mode
  conflict rules, or justify each overlap in the task description". Then `pumori commit-docs -m "plan: <slug>"`,
  `pumori stage approval`, `pumori stage plan`, `pumori stage build`. (The approval checkpoint is decided for the human:
  record it with `pumori decide "spec and plan" --chose approve`.)

## 3. Build

Agents mode (background workflows) unless the human asked for desks.

- Loop on `cd <home> && pumori next --json` exactly as the factory's build loop says, with these additions:
  - **build** → workflow `pumori:build-wave` with `{"milestone": <m>, "home": "<home>", "base_branch": "<branch>",
    "round_cap": …, "max_parallel": …, "rolling": true}`. **Leave `wave` out**: the workflow reads the buildable tasks
    itself (`pumori ready`), so you never paste task JSON. Each developer's `pumori start-task` (run from `<home>`)
    makes the task's worktree, branched from the feature branch as `pumori/<slug>--<task>`.
  - `next` may carry a `sync` object: `pumori next` merges the base's new commits into the feature branch every ~10
    min when they merge cleanly and keep the checks green (say so in one line: "synced with <base>: 3 new commits").
    If they conflict, or break the checks, it adds a **`SYNC-<n>` task** instead; it shows up in the next build wave
    like any task (its worktree starts with the merge in progress). Post one line: "<base> moved: SYNC-1 resolves
    conflicts in a.ts, b.ts".
  - `env_blocked` with stage `home-moved` → someone committed in the home checkout during a gate: run the gate again.
    `stale-branch` → `pumori resolve <task> retry --note "fresh branch"`.
  - A protected test that must change: Test Designer commits the change **in the task's worktree**, Reviewer runs
    `pumori record test-review <task> --ref <task branch>`, then you run
    `pumori amend-test <task> --ref <task branch> --reason "…"`. The CLI takes the files from the branch itself.
  - A teammate's test (baseline) breaks because of this feature: the feature adapts, never their test, unless the
    test asserts something the brief explicitly changes; then the same `--ref` amendment path, with the reason
    quoting the brief.
- **Refused or human-only steps** (a permission the app refused, credentials, store accounts, deleting data, anything
  outside the home): `pumori needs-human add "<what>" --why "<why>"` and continue with everything else. Never retry a
  refused action in another form.
- Run `pumori summary` after each milestone closes (milestone-close does it too), so stopping early still leaves a
  HANDOFF in `<pumori_dir>/HANDOFF.md`.

## 4. QA (one lean pass)

`pumori boot` starts this feature's own app (own ports and DB from the home's `.env`), never the human's. Run
`pumori:qa-milestone` once per milestone with the factory's args plus `"lane": "<lane>"` and the scenarios dir
`<PUMORI_HOME>/scenarios/<project from run.json>`. Tell QA: "feature QA: the feature's REQs, the `Existing behaviour to
keep` list as a 5-minute regression pass, screenshots of new or changed screens. Problems in code this feature did not
touch go under `out_of_scope`, not bugs." Fix cycles retest only the fixed bugs.

## 5. Finish and deliver

When `next` says `release`: `cd <home> && pumori feature finish` (add `--release` if the stack has `verify_release`
and the feature touches deploy config). It syncs one last time (a conflict here becomes a SYNC task: build it and run
finish again), runs the full `./verify` on the synced branch, writes and commits `<pumori_dir>/HANDOFF.md`, delivers
as chosen at start, removes task worktrees and records the run as finished. Tell the human, in ≤ 10 lines: what was
built, the branch, delivery result (`merged into <base>`, PR link, or the merge command), anything in "Needs you",
and `pumori cost`. The home checkout stays for them to look at; `pumori feature remove <slug>` deletes it.

## Rules

- **Never touch** the base branch, the human's checkout or other features' checkouts. The only write to the base is
  `feature finish --deliver merge` (fast-forward only, and only when the human chose `merge`). The only push is
  `--deliver pr`. Hooks enforce the checkout fence.
- **Stop and ask** only for: a security or data-safety gap, cutting something the brief asks for, or a destructive
  action. Even then, keep building whatever the question doesn't touch.
- Budget: at the cap, `next` blocks: stop, write `pumori summary`, and report.
- Several feature runs may run at once in one repo (each in its own session, each with its own slug). They see each
  other's planned files through `pumori feature hotspots`; nothing else is shared.
