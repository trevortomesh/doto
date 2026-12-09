<p align="center">
  <img src="assets/doto-logo.png" width="140" alt="Doto logo">
</p>

<h1 align="center">doto</h1>

<p align="center">
  <strong>A plain-text task format.</strong> One file, one task per block,
  one truth per line — readable in any editor, parseable with a regex,
  diffable in git, and structured enough to run a real life on.
</p>

<p align="center">
  <a href="SPEC.md"><img src="https://img.shields.io/badge/spec-v0.3-101d49?style=flat-square" alt="Spec v0.3"></a>
  <img src="https://img.shields.io/badge/format-plain_text-101d49?style=flat-square" alt="Plain-text format">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-101d49?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/in_production-500%2B_tasks-101d49?style=flat-square" alt="In production: 500+ tasks">
</p>

<p align="center">
  <img src="assets/screenshot-hero.jpg" width="880" alt="An agent-built web app over a .doto file — the Today view, with the file's section comments rendered as dividers and a blocked task flagged in the list">
</p>

<p align="center">
  <em>An agent-built web app over a demo .doto file. The “SPRING WORKSHOP”
  and “AROUND THE HOUSE” dividers are <code>#</code> comment lines in the
  file — in .doto, sections are just comments.</em>
</p>

**Contents** — [Philosophy](#philosophy) · [Why .doto?](#why-doto) ·
[No GUI — by design](#no-gui--by-design) ·
[Paper is an interface too](#paper-is-an-interface-too) ·
[Interfaces](#interfaces) ·
[Quick start](#quick-start) · [Screenshots](#screenshots) ·
[The format in production](#the-format-in-production) ·
[Reference](#reference) · [Status](#status) · [License](#license)

---

**What a .doto file looks like:**

```text
# ============ ERRANDS ============

!task p-20261125-001
title: Renew the library books
# The art book is due back the same day
status: next
meta: domain: personal | owner: lumi
due: 2026-11-28
context: errands
log: 2026-11-25 created
```

## Philosophy

1. **Local-first, human-readable, agent-forward** — a plain-text file on
   your own machine, readable by you and workable by your agent.
2. **No vendor lock-in** — your tasks are a file you own; leaving is just
   copying the file.
3. **Humans come first; agents are first-class citizens** — designed for
   a person to read and edit by hand, and for an agent to operate as a
   full peer.
4. **Extensible and customizable** — unknown fields are preserved, never
   mangled; new fields are free.
5. **Printable** — if you can't print your list, you don't really own it.
6. **One file, one source of truth** — no database, no account, no sync
   service; copy the file and you've moved everything.
7. **Built to outlive its software** — plain text, diffable in git,
   greppable, readable in any editor decades from now.
8. **History is part of the data** — the append-only log travels with
   every task; nothing is silently overwritten.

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

## No GUI — by design

Doto has no graphical interface, and that is not a missing feature.
The format is the product. There is no app to download because the
file is meant to be handed to your AI agent, and then one of two
things happens:

**1. Your agent *is* the interface.** You talk in plain language —
"what's due today?", "mark the dentist booked", "push that to next
week" — and the agent reads and writes the `.doto` file directly.
No app to open, no UI to learn, no sync to wait for. The conversation
is the interface; the file is the memory.

**2. Your agent builds you one.** If you want screens, tell your
agent to build the interface you want on top of the file — a web
dashboard, a desktop widget, a phone shortcut, whatever fits how you
work. The web app in the screenshots below was built exactly this
way. The file stays the single source of truth; the UI is a view,
disposable and rebuildable whenever your needs change.

Either way, you never depend on someone else's app surviving. The
store is a text file, and text files outlive apps.

### Hand it to your agent

Give your agent the file and the block below. It works with any
capable agent — Claude, ChatGPT, a local model — because the format
is plain text and the rules fit on one screen:

```text
You are the interface for my task store. The store is a single
plain-text file in the .doto format. Read SPEC.md in this
repository first; it is the full contract. The essentials:

- One file is the whole store. Tasks are blocks separated by
  exactly one blank line. A block starts with a header line
  "!task <id>", followed by one "key: value" line per fact.
  One truth per line; values never span lines.
- Ids are stable. Never renumber, rename, or reuse an id. A new
  task gets a new id in the form p-YYYYMMDD-<suffix>, using
  today's date and a suffix that is not already taken.
- Every task has a "title:" and a "status:". The only statuses
  are: inbox, next, scheduled, waiting, someday, done, dropped.
  The first five are open; done and dropped are closed.
- "blocked:" is a field, not a status. A task can be "next" and
  blocked at the same time; put what it is waiting on in the
  "blocked:" value.
- Preserve fields you do not understand, verbatim. Unknown keys
  are part of the format's extensibility, not errors.
- Lines whose first character is "#" are comments. They are
  never tasks or fields — they are the human's notes: section
  breaks between tasks ("# ============ HOUSE ============")
  and annotations inside a task block. Write "#" lines when a
  section or a note helps, and preserve existing comments
  verbatim, in place, whenever you rewrite the file.
- On every change to a task, append a new dated "log:" line
  (e.g. "log: 2026-12-08 rescheduled to next week"). Never edit
  or delete existing log lines.
- Never delete a task. To close one, set its status to "done"
  or "dropped" and log why.
- Optional fields include due:, start:, context:, project:,
  clip: (a shared label that bundles related tasks), tags:, and
  the email stamps email:, sender:, subject:, received:. Use
  them as the spec describes.

When I ask what is due, what is next, or what is blocked, read
the file and answer from it. When I ask you to add, reschedule,
complete, or drop a task, edit the file accordingly and confirm
what changed.
```

## Paper is an interface too

The format is plain enough to write by hand. A bullet-journal page
can hold literal `.doto` blocks — an `!task` line, then the field
lines indented beneath it, one fact per line, in the same syntax
as the file:

```text
!task p-20261208-014
  title: Water the plants
  status: next
  context: home
  log: 2026-12-08 created
```

Paper is for capture and for thinking — a page on the desk
collects tasks all day with no app in the way. The file stays the
source of truth, so the page has to come back. Photograph it and
hand the photo to your agent with the block below.

### Read a page back in

```text
I am giving you a photo of a handwritten page of .doto tasks.
Bring the page into my task store — the single .doto file
described in SPEC.md, which you should read first if you have
not. The rules:

- Transcribe each block exactly as written: the "!task <id>"
  header and every field line, in order. Field lines may be
  indented on paper; write them unindented in the file.
- Only write fields that are actually on the page. Never invent
  a due date, a status, or a context that is not written. If
  handwriting is illegible or a value is ambiguous, flag it for
  me instead of guessing.
- If a block has no id, assign a fresh one in the store's id
  scheme — p-YYYYMMDD-<suffix>, using today's date and a suffix
  that is not already taken — and note that you did.
- Match blocks to the store by id. An id that is already in the
  store means the page is an update: apply the changed fields
  and append any new log lines. Never create a duplicate task
  for an id that already exists. A block with a new id is a new
  task; append it to the file.
- A crossed-out title, or a written "status: done" or
  "status: dropped" on paper, means exactly that in the file.
- Preserve unknown fields verbatim, as always.
- Append a log line to every task you touch recording the round
  trip, e.g. "log: 2026-12-08 transcribed from paper" — use
  today's date.
- When you are done, show me a short summary of what was added
  and what was changed, so I can catch transcription errors.
  Paper is lossy; I am the check.
```

## Interfaces

The format ships no interface — but it is compatible with any
interface an agent can provide: graphical, textual, or voice.
Working prompts and setup guides for each kind live in
**[interfaces/](interfaces/)**:

- **Graphical — a Muse Space:** a private Today / Next panel in
  the Muse app, operated by your agent against the real file —
  [setup guide](interfaces/muse-space/SETUP.md) ·
  [the prompt](interfaces/muse-space/PROMPT.md)
- **Voice:** your agent presents work one item at a time and
  takes rulings in conversation —
  [the prompt](interfaces/voice/PROMPT.md)
- **Command line:** a terminal agent working the file directly —
  [the prompt](interfaces/cli/PROMPT.md)

How the one file reaches all your devices — one home machine,
one private network, no sync service — is its own short doc:
**[docs/syncing.md](docs/syncing.md)**. And one person's complete
setup, topology and all, is documented as a worked example in
**[examples/trevors-setup/](examples/trevors-setup/)**.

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

An agent-built web app over the file, running against a small demo
store:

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
truth for a store of 500+ tasks. There is no official app; the
interfaces below were built by agents on top of the file, and the
agent itself does much of the day-to-day work:

- **the agent as interface** — capture, scheduling, and triage done
  conversationally, by editing the file directly,
- a **private panel in the Muse app** (a Space) — Today / Next
  views the agent keeps synced from the file,
- a **web app** (pictured above) for day-to-day triage,
- **native apps** on desktop and phone,
- a **reminder sync** that mirrors due tasks into a system reminder
  list and completions back into the file.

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

This table is a summary. **[SPEC.md](SPEC.md)** is the full v0.3
specification — file structure, conformance rules for readers and
writers, and version history.

## Status

v0.3, stable, in daily production use. Suggestions welcome via
issues.

## License

MIT — see [LICENSE](LICENSE). Use the format anywhere.

---

<p align="center">
  <img src="assets/doto-logo.png" width="36" alt="Doto logo">
</p>

<p align="center">
  <sub>One file, one task per block, one truth per line.</sub>
</p>
