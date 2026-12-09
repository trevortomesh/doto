# The command-line interface

For a terminal agent — or a person scripting their own tools —
the file needs no interface at all beyond a prompt and a shell.
Give a CLI agent the baseline prompt from
[Hand it to your agent](../../README.md#hand-it-to-your-agent),
plus the working rules below, which are written for an agent
that edits the file with ordinary text tools.

```text
Working rules for editing my .doto store from the command line:

- Read the whole file before editing it. The store is small
  enough to hold in context; partial reads cause duplicate
  tasks.
- A task is a block: a "!task <id>" header line, then one
  "key: value" line per fact, blocks separated by exactly one
  blank line. When you parse, the first occurrence of a field
  in a block wins; a status value may carry pipe-delimited
  annotations after the status token.
- Edit surgically. Change the lines the task requires and
  leave every other byte alone — including "#" comment lines,
  unknown fields, and other tasks' log lines.
- On every change, append a dated log line to the task:
  "log: YYYY-MM-DD <what changed>", using today's date.
- New tasks get a fresh id, p-YYYYMMDD-<suffix>, with a suffix
  that is not already taken in the file.
- Never delete a task, and never renumber an id. To close a
  task, set its status and log why.
- After editing, verify: re-read the changed block and report
  the change in one line. If the file fails to parse the way
  SPEC.md describes, stop and show me what you found instead
  of guessing.
```

## Notes

- **The store is git-friendly.** It is one text file with
  one truth per line, so `git diff` shows exactly what any
  interface changed. Committing the store is a cheap audit
  trail on top of the per-task logs.
- **Small scripts are welcome guests too.** A twenty-line
  script that lists today's tasks is a perfectly good
  interface. It follows the same rules: read the file, respect
  the format, never invent a second store.
