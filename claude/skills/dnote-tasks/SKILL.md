---
name: dnote-tasks
description: Track a project's bugs, features and todos as notes in dnote, in a `<project>-tasks` book, with finished ones in `<project>-tasks-done`. Use when the user says "create task", "file a ticket", "add a todo", asks what's open or in progress, or starts or finishes a task, and when you find a bug or gap during other work. Needs the dnote skill for the dnote CLI basics.
---

# dnote tasks

Tasks are dnote notes in the book `<project>-tasks`, where `<project>` is the
repo's directory name in lowercase (e.g. `rogg-tasks`). Done tasks move to
`<project>-tasks-done`, so `<project>-tasks` holds only open, wip and later
tasks. Use the dnote skill for CLI basics: always pass `--json`, and run `dnote sync -y`
once after changes.

## Format

The first line holds the status, type, priority and title:

```
[<status>] <type>/<priority>: <title>
```

- status: `open`, `wip`, `done`, or `later`. Done tasks may carry the PR:
  `[done #58]`.
- type: `bug`, `feature`, or `todo`.
- priority: `high`, `medium`, or `low`.
- title: one short line that says what is wrong or wanted.

Example: `[open] bug/high: ADD-PATH NLRI parser panics on a bare path ID`

Some older notes have only a status tag (`[later] ...`) or no tag. Treat a
note with no tag as open.

The body must have enough detail to act on with no other context:

```
[open] bug/high: <title>

<one paragraph: the problem or the feature>

## Context
How it was found (with the date, YYYY-MM-DD) and why it matters.

## Design
Features only: proposed config, API, and architecture decisions.

## Location
Key files and functions, as path:line.
```

Use absolute dates. Never store secrets.

## List tasks

```bash
dnote view <project>-tasks --json | python3 -c '
import json, sys
for n in json.load(sys.stdin):
    print(n["id"], n["body"].splitlines()[0])
'
```

For done tasks, list `<project>-tasks-done` the same way. Read one task with
`dnote view <id> --json`.

## Create a task

Before adding, search both books for a duplicate:
`dnote find "<keywords>" -b <project>-tasks --json --limit 10`, and the same
with `-b <project>-tasks-done`. If an open one exists, update it instead. If a
done one matches, mention it, and reopen it only if it is the same problem.

```bash
dnote add <project>-tasks --json <<'EOF'
[open] bug/medium: <title>

<summary>

## Context
...

## Location
...
EOF
```

When the user says "create task" or "file a ticket", write it right away.
Gather details from the conversation and ask only about what is unclear.
When you find a bug or gap during other work, file it, then tell the user
in one line.

## Update a task

To change the status or rewrite the body, read the note, then replace the
whole body:

```bash
dnote edit <id> -c "$(cat /path/to/new-body.md)" --json
```

To add findings without rewriting: `dnote edit <id> --append -c "..." --json`.

- Starting work: set `[wip]`.
- While working: add findings, design changes and decisions to the note.
- Finishing: set `[done]` (or `[done #<pr>]`) and add a section:

```
## Resolution
What changed, and which tests cover it.
```

  Then move it: `dnote edit <id> -b <project>-tasks-done --json`. The id stays
  the same. If the book does not exist yet, create it with
  `dnote add <project>-tasks-done -c "placeholder" --json`, move the task, then
  remove the placeholder (dnote has no command to create an empty book).
- Reopening a done task: set the status and move it back to `<project>-tasks`.

Don't delete tasks. Mark them done. Run `dnote remove` only when the user
asks.
