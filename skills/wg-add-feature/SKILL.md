---
name: add-feature
description: Turn a feature request into a beads issue — grill the requirements, then create the bead with the right label (ready-for-work, waiting-on-user, or e2e-testing) and wire dependencies. Use when the user asks to add a feature, create a bead for a feature, or invokes /add-feature.
triggers:
  - phrase: "/add-feature"
  - phrase: "add a feature"
  - phrase: "new feature"
  - phrase: "create a bead"
---

# Add Feature

Turn a feature request into a beads issue. Nothing more — no implementation, no
branches, no gates, no PRs. This skill ends when the bead exists and its
dependencies are wired.

## 1. Check for beads

Run `bd list`. If `bd` is missing, fails, or the repo has no beads
initialized, stop:

> This repo has no beads task tracking, so there is nowhere to record the
> feature. Run `bd init` (or ask me) if you want to set it up — no bead was
> created.

Do not fall back to a markdown TODO or any other tracker.

## 2. Grill the requirements

Before anything is created, load the `grilling` skill and interview the user
about the feature: what it does, what it is explicitly *not*, who/what it
touches, and how success is verified. Follow `grilling`'s design-tree rounds —
numbered questions with recommended answers, recomputing the frontier each
round — until nothing is silently assumed.

`grilling` ends only when the user confirms shared understanding. That
confirmation is the gate: no bead until they say so.

## 3. Draw the boundaries

Every quantity and behavior in the feature has a limit unless the user
stated one. Take each from the settled requirements and name its boundary:

- **Count** — page size, max/min items, caps (e.g. minimum items on the
  initial page).
- **Trigger** — when it kicks in (e.g. an animation starts when the
  element enters the viewport).
- **Cutoff** — where it stops applying: max depth, expiry, scope edge.

One line each, `quantity → limit`. If the user never stated one, propose
a sensible default and get a yes/no — never leave a quantity unbounded.
If the behavior is not a number ("move A to B"), the boundary is its
scope edge: what else in the system the move must not disturb.

Record the confirmed limits in the bead description as a `Limits:` list,
one line per boundary. A limit only doubles as an acceptance criterion if
the user named it as how success is checked.

## 4. Ask about the parent

Before asking for the label, show every open issue in one flat list — epics
and regular tasks together, each with its id and title:

```bash
bd list --status open,in_progress -n 0
```

`--limit 0` lifts the 50-row default; `in_progress` matters because a bead
already being worked still needs to appear.

Then ask: "which of these should the new bead's parent be? (pick an epic, or
none)". Never pre-select, recommend, or choose one yourself — list, ask, wait.

Only epics can be parents; regular tasks are dependencies, asked after the
bead is created. Remember the picked parent for the create step.

## 5. Ask about the label, then create

Once requirements and the parent decision are settled, ask which label it
carries:

- `ready-for-work` — the default; the drain can pick it now.
- `waiting-on-user` — planned, waiting on the owner to green-light.
- `e2e-testing` — a test task; it also keeps `ready-for-work` so the test
  drain can pick it.

```bash
bd create "<title>" --type feature --labels ready-for-work
bd create "<title>" --type feature --labels waiting-on-user     # parked
bd create "<title>" --type task --labels e2e-testing,ready-for-work  # test task
```

A test task's description opens with a `Runner:` line (which runner, where it
runs, which deployment) and ends with the process: write the test, run it,
validate, fix the test until it passes, then end. Only testIDs may change in
the app to make a test pass.

- `<title>` — one line distilled from the grilled requirements.
- Description — the settled requirements, verbatim enough that a future
  session can implement without re-interviewing the user. The distilled
  decisions, not the question transcript. Pass long descriptions with
  `--body-file -` (stdin) instead of `-d`.
- Acceptance — pass the grilling's "how success is verified" answer via
  `--acceptance`; omit if it never came up.
- Priority — only set it if the user stated one during grilling; never invent
  one.

After creating the bead, wire the chosen parent if one was picked:

```bash
bd update <new-bead> --parent <picked-id>
```

## 6. Link dependencies

Ask which of the open tasks the new bead should depend on: "which of these
should the new bead depend on? (pick any, or none)". Never pre-select,
recommend, or choose one yourself — list, ask, wait.

For each picked task, verify the arrow direction once with `bd dep --help`
(conventions drift between bd versions) and wire it:

```bash
bd dep add <new-bead> <picked-id>   # new depends on picked
```

Epics don't block; if the user picks an epic here, update the bead's parent
instead:

```bash
bd update <new-bead> --parent <epic-id>
```

If the user says none, leave the bead standalone.

Report the new bead id, its links, and stop.
