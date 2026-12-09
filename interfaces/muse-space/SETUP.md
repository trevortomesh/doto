# Setting up a Doto Space in Muse

A **Space** is a page your Muse agent builds and maintains inside
the Muse app. This guide sets one up as a graphical front panel
for a `.doto` store: a Today view, a Next view, and tap-to-complete
controls — all operated by Muse against your real file.

![Mock screenshot of a Doto Space — fictional tasks](../../examples/trevors-setup/space-today.png)

*The panel from the worked example in
[examples/trevors-setup/](../../examples/trevors-setup/), with
fictional tasks. Yours will show your own.*

## Before you start

1. **A `.doto` store.** One `tasks.doto` file — see the
   [quick start](../../README.md#quick-start) if you don't have
   one yet.
2. **A Muse agent that can reach the file.** Muse must be able
   to read and write your store: a file on a machine Muse can
   access, or one served over your own network. (One way to wire
   this up is in [docs/syncing.md](../../docs/syncing.md).) If
   Muse cannot reach the file, stop here — the Space has nothing
   to be a panel *for*.
3. **Spaces in your Muse app.** The feature this guide uses.

## Setup

1. **Hand Muse the format.** Point it at this repository's
   [SPEC.md](../../SPEC.md) and your store, and give it the
   baseline agent prompt from
   [Hand it to your agent](../../README.md#hand-it-to-your-agent)
   if it hasn't seen it. Ask Muse to summarize your store back
   to you — counts by status are a good check that it is reading
   the real file.
2. **Give Muse the Space prompt.** Copy
   [PROMPT.md](PROMPT.md), replace the bracketed line with your
   store's location, and send it.
3. **Check the build.** Muse creates the Space in your sidebar.
   Open it and verify:
   - the header names your file and a sync time,
   - Today shows your overdue and due-today tasks,
   - the counts match the summary from step 1.
4. **Test the write path on something small.** Mark a minor task
   done in the panel, then open your `tasks.doto` and confirm the
   task's status changed and a dated `log:` line was appended.
   The panel acting through Muse on the real file — not on a
   copy — is the whole design; this test is the proof.
5. **Leave it private.** Do not share the Space or publish a
   link. It displays your actual tasks.

## How it works day to day

- The panel is a **snapshot**. It re-syncs on the schedule Muse
  set (every few hours) and whenever you tap **Refresh**.
- **Complete** and **Set aside** take effect in the file
  immediately; the panel re-reads the file after each action, so
  what you see after a tap is the file's new state.
- Anything you change elsewhere — by voice, in an editor, in
  another interface — shows up at the next sync. The file is the
  truth; the panel catches up.

## Troubleshooting

- **Stuck on "Syncing…"** — a sync run died without reporting
  back. The prompt's self-healing rule should return the panel to
  idle within a few minutes with a message and a working Refresh.
  If yours predates that rule, ask Muse to add it (it is the
  fourth bullet in [PROMPT.md](PROMPT.md)).
- **Panel looks stale** — check the sync time in the header, then
  tap Refresh. If Refresh itself fails, Muse has lost access to
  the file; check the path or network from step 2 of
  *Before you start*.
- **A task is missing** — it is probably not in Today or Next by
  the view rules (closed, or `someday`). Search the file itself;
  the file is complete by definition.
