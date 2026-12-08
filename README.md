<p align="center">
  <img src="assets/doto-logo.png" width="140" alt="Doto logo">
</p>

<h1 align="center">doto</h1>

<p align="center">
  <strong>A plain-text task format.</strong> One file, one task per block,
  one truth per line — readable in any editor, parseable with a regex,
  diffable in git, and structured enough to run a real life on.
</p>

```text
!task p-20261125-001
title: Renew the library books
status: next
meta: domain: personal | owner: lumi
due: 2026-11-28
context: errands
log: 2026-11-25 created
```

## Why .doto?

todo.txt got the philosophy right — plain text forever — but real use
kept demanding things it can't say: more states than done/not-done,
*blocked* as a fact that composes with any state, a way to bundle
related tasks (paperclips), and provenance for tasks that arrive from
email. `.doto` makes those explicit instead of smuggling them into
tags.

- **Multi-state workflow** — `inbox`, `next`, `scheduled`, `waiting`,
  `someday`, `done`, `dropped`
- **Blocked is a field, not a status** — a task can be `next` *and*
  blocked
- **Paperclips** — a shared `clip:` label bundles related tasks
- **Email stamps** — `sender:`, `subject:`, `received:`, and an
  open-message link ride along with tasks born from mail
- **Append-only log** — every task carries its own history
- **Extensible** — unknown fields are preserved, never mangled

## Quick start

There is nothing to install. A `.doto` store is one text file.

**1. Create a file** named `tasks.doto`.

**2. Add a task.** A task is a block: a header line, then one
`key: value` line per fact, with blocks separated by a blank line.

```text
!task p-20261125-001
title: Renew the library books
status: next
meta: domain: personal | owner: lumi
due: 2026-11-28
context: errands
log: 2026-11-25 created
```

**3. Open it in any editor.** That's the whole workflow — edit the
file, and the store is updated. Tools read and write the same file;
none of them own it.

### Anatomy of a task block

| Line | What it means |
|------|---------------|
| `!task p-20261125-001` | The header. `p-YYYYMMDD-<suffix>` is the task's id — the date it was created plus a sequence number or short token. Ids are opaque; tools treat them as labels, not data. |
| `title:` | The task itself, in one line. The only field that is always required along with `status:`. |
| `status:` | Where the task is in its life: `next` means actionable now. A status line may carry pipe-delimited annotations, e.g. `status: done \| domain: personal`. |
| `meta:` | Pipe-delimited annotations that don't deserve their own field: `domain:`, `owner:`, `priority:`. |
| `due:` | A due date, `YYYY-MM-DD`. (`start:` is the mirror image — the earliest date a task should surface.) |
| `context:` | Where or with what the task can be done — `errands`, `phone`, `email`. |
| `log:` | Append-only history. New entries are added as new `log:` lines; old ones are never rewritten. |

Everything else is optional, and any field a tool doesn't understand
is preserved verbatim. The full contract is in
**[SPEC.md](SPEC.md)**; **[examples.doto](examples.doto)** is a small
annotated store showing blocked tasks, paperclips, and email stamps
in action.

## Screenshots

The reference web app, running against a small demo store:

![The Today view — what's due now, grouped by area, with a blocked task flagged in the list](assets/screenshot-today.jpg)

*The Today view — what's due now, grouped by area. The venue task
carries its blocked reason right in the list.*

![A task's detail panel showing its blocked field](assets/screenshot-task.jpg)

*A task that is `next` and blocked at the same time — blocked is a
field, so the task keeps its place in the workflow while the reason
rides along.*

![A task born from email, with its subject and a link back to the original message](assets/screenshot-email.jpg)

*A task born from email. The subject and a link back to the original
message are stamps on the task, not a separate record somewhere else.*

## The format in production

`.doto` is not a proposal. It is in daily use as the single source of
truth for a store of 500+ tasks, read and written by:

- a **web app** (pictured above) for day-to-day triage,
- **native apps** on desktop and phone,
- a **reminder sync** that mirrors due tasks into a system reminder
  list and completions back into the file, and
- **assistant-driven workflows** that capture, schedule, and complete
  tasks by editing the file directly.

None of those tools is required. Each one is a guest of the file: if
every app disappeared tomorrow, the store would still open in a text
editor, complete and legible. That is the point of the format.

## Reference

### Statuses

| Status | Meaning |
|--------|---------|
| `inbox` | Captured, not yet triaged. |
| `next` | Actionable now. |
| `scheduled` | Has a date or a future trigger. |
| `waiting` | Blocked on someone or something external. |
| `someday` | Parked deliberately; not actionable. |
| `done` | Completed. Terminal. |
| `dropped` | Abandoned without completion. Terminal. |

The first five are the **open** statuses; `done` and `dropped` are
**closed**. Blocked is deliberately not in this list — see `blocked:`
below.

### Core and optional fields

| Key | Meaning |
|-----|---------|
| `title` | The task, in one line. *(required)* |
| `status` | Lifecycle state, from the table above. *(required)* |
| `log` | Append-only, dated history. Multiple `log:` lines accumulate. |
| `meta` | Pipe-delimited annotations: `domain:`, `owner:`, `priority:`. |
| `project` | Project name; may carry an `area:` subfield. |
| `area` | Area of responsibility (standalone form). |
| `due` | Due date, `YYYY-MM-DD`. |
| `start` | Earliest start / tickler date, `YYYY-MM-DD`. |
| `context` | Where or with what the task can be done. |
| `next` | The concrete next action, when the title alone is not enough. |
| `blocked` | What the task is waiting on. A field, not a status. |
| `clip` | Paperclip label — tasks sharing a `clip:` value form a bundle. |
| `tags` | Comma- or space-separated labels. |
| `ref` | External reference, conventionally `<system>:<id>`. |
| `source` | Where the task came from. |
| `email` | Web URL that opens the source message (email-born tasks). |
| `sender` | The source message's sender. |
| `subject` | The source message's subject. |
| `received` | When the source message was received, `YYYY-MM-DD`. |

This table is a summary. **[SPEC.md](SPEC.md)** is the full v0.2
specification — file structure, conformance rules for readers and
writers, and version history.

## Status

v0.2, stable, in daily production use. Suggestions welcome via
issues.

## License

MIT — see [LICENSE](LICENSE). Use the format anywhere.
