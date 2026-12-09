# A worked example: Trevor's setup

This is one real setup, in production, running a store of 500+
tasks. It is documented as an example to copy from — not as the
required shape. Everything here is an agent-built guest of one
file.

## The topology

One Linux machine at home is the source of truth. Every device —
and the agent — reaches it over a private Tailscale network.
Nothing is exposed to the public internet, and no third-party
service holds a copy of the store.

```mermaid
flowchart TB
    subgraph tailnet["Tailscale network (private)"]
        omarchy["Linux home server<br/>tasks.doto — source of truth<br/>web app + small services"]
        mac["Mac laptop<br/>web app · native widget"]
        phone["iPhone<br/>Muse app (Space + voice)<br/>Apple Reminders mirror"]
        lumi["Lumi — the Muse agent<br/>her own node on the network<br/>voice interface · Space operator<br/>triage, briefings, follow-ups"]
        omarchy <--> mac
        omarchy <--> phone
        omarchy <--> lumi
        lumi <--> phone
    end
```

- **The file** lives on the Linux server. The web app and the
  small services around the store run there too.
- **The agent (Lumi)** runs on her own machine — a separate node
  on the same tailnet. She reads and writes the file on the
  server directly. She is not software on the server; she is a
  peer of it on the network.
- **The phone** reaches the server for the web app, carries the
  Reminders mirror (below), and is where the voice interface
  and the Muse Space live.
- **The laptop** mostly uses the web app and a small desktop
  widget fed by the server.

## The interfaces in daily use

- **Voice, first.** Most triage happens in conversation with the
  agent, one item at a time, under the prompt in
  [interfaces/voice/PROMPT.md](../../interfaces/voice/PROMPT.md).
- **A private Muse Space** as the graphical panel — Today and
  Next views, tap-to-complete, snapshot synced by the agent.
  Built with [interfaces/muse-space/PROMPT.md](../../interfaces/muse-space/PROMPT.md);
  setup in [interfaces/muse-space/SETUP.md](../../interfaces/muse-space/SETUP.md).

  ![Mock screenshot of the Doto Space — fictional tasks](space-today.png)

  *The Space's Today view. Mock screenshot with fictional tasks
  — the real panel is private and stays that way.*

  ![Mock screenshot of the Doto Space Next view — fictional tasks](space-next.png)

  *The Next view: everything open that isn't due yet, in file
  order, sections drawn from the file's own comment lines.*

- **A web app** on the home server for sit-down triage (the one
  pictured in the main README's screenshots).
- **Apple Reminders as a mirror, not a store.** Open tasks due
  today or earlier are mirrored into a "Doto" list on the phone,
  and the store's inbox is mirrored into a "Doto Inbox" list
  that doubles as a Siri capture bucket. Checking a task off in
  Reminders completes it in the file at the next sync pass;
  untagged items captured in the inbox list become inbox tasks
  in the file. Titles and dates edited in Reminders never flow
  back — the file is the truth, the mirror is a window.

## What the agent does with the store

Beyond answering questions, the agent runs standing work against
the file: a morning briefing drawn from it, a periodic sweep
that resurfaces tasks that have gone quiet, capture triage from
mail and voice notes, and follow-up tracking. All of it reads
and writes the same file under the same rules — the briefings
and sweeps are just more interfaces, ones that speak first.

## Copying this setup

You need: one always-on machine, a private network joining it
to your devices and your agent, and the prompts in
[interfaces/](../../interfaces/). The general pattern — and why
it avoids sync conflicts by never having anything to sync — is
in [docs/syncing.md](../../docs/syncing.md).
