# Interfaces

Doto ships no interface of its own — the file is the product. But the
format is *compatible* with any interface an agent can provide:
graphical, textual, or voice. You pick the surface; your agent builds
or operates it; the `.doto` file stays the single source of truth
underneath all of them.

This directory collects a working prompt and setup notes for each
kind of interface. Every one of them reads and writes the same file,
under the same rules (see [SPEC.md](../SPEC.md)). Run several at
once if you like — they are all guests of the file.

| Interface | What it is | Guide |
|-----------|------------|-------|
| **Graphical — Muse Space** | A private panel in the Muse app (Today / Next views, tap-to-complete), operated by your Muse agent against the real file | [muse-space/SETUP.md](muse-space/SETUP.md) · [muse-space/PROMPT.md](muse-space/PROMPT.md) |
| **Voice** | Your agent as a spoken interface: it presents work one item at a time and takes rulings — done, set aside, reschedule — in conversation | [voice/PROMPT.md](voice/PROMPT.md) |
| **Command line** | A terminal agent (or a small script) working the file directly: list, add, complete, reschedule | [cli/PROMPT.md](cli/PROMPT.md) |

Two more surfaces are covered elsewhere in this repository:

- **The agent as interface, no UI at all** — the prompt block in the
  main [README](../README.md#hand-it-to-your-agent) is the baseline
  every interface here builds on.
- **Paper** — a bullet-journal page is a capture interface too; see
  [Paper is an interface too](../README.md#paper-is-an-interface-too).

## The rules every interface keeps

Whatever the surface, the contract with the file is the same:

- **One file, one source of truth.** An interface holds a view or a
  snapshot, never a second store. If a view and the file disagree,
  the file wins.
- **Never delete a task.** Closing a task means setting its status
  to `done` or `dropped` and logging why. Interfaces may hide closed
  tasks; they may not erase them.
- **Every change is logged.** An interface that changes a task
  appends a dated `log:` line, like any other writer.
- **Ids are stable.** No interface renumbers, renames, or reuses ids.
- **Comments are content.** `#` lines are the human's section breaks
  and notes; interfaces preserve them verbatim and render them when
  it helps (a section divider is a comment, drawn).

## Syncing

Interfaces on different devices all reach the same file — how that
file is shared is a separate question, answered in
[docs/syncing.md](../docs/syncing.md). A worked example of one
person's whole setup — voice, a Muse Space, a web app, a reminder
mirror, and the network that ties them together — is in
[examples/trevors-setup/](../examples/trevors-setup/).
