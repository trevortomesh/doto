# How the list gets synced

Short answer: **it doesn't — and that is the design.** A `.doto`
store has no sync service, no cloud copy, and no database. There
is one file, in one place, and every interface reaches *that
file*. What people call "syncing" a Doto store is really just
answering one question: **how do your devices and your agent all
reach the same file?**

## The pattern that works: one home, one network

1. **The file lives on one always-on machine** — a home server,
   a desktop that stays up, a small Linux box. That machine is
   the source of truth. Nothing else holds a copy that counts.
2. **Everything joins one private network.** A mesh VPN such as
   [Tailscale](https://tailscale.com) is the easy way: the
   server, your laptop, your phone, and your agent (if it runs
   on its own machine or VM, it gets its own node on the
   network) all see each other directly, from anywhere, with no
   ports opened to the internet.
3. **Interfaces talk to the file over that network.** A web app
   is served by the home machine. A desktop or phone app reads
   and writes through a small service on the home machine. Your
   agent connects to the home machine and edits the file in
   place. A graphical panel (see
   [interfaces/muse-space/](../interfaces/muse-space/)) holds a
   *snapshot* the agent refreshes from the file.

```mermaid
flowchart TB
    subgraph tailnet["One private network (e.g. Tailscale)"]
        server["Home server (Linux)<br/>tasks.doto — the source of truth"]
        laptop["Laptop<br/>web app · editor"]
        phone["Phone<br/>panel · reminders mirror"]
        agent["AI agent<br/>voice · graphical panel · triage"]
        server <--> laptop
        server <--> phone
        server <--> agent
    end
```

Every arrow ends at the same file. There is nothing to reconcile
because there is never a second version of the truth — only
views of it, some live and some snapshots.

## Rules that keep it boring

- **One writer topology.** Interfaces may cache, mirror, or
  snapshot, but writes land in the one file. If a tool keeps its
  own copy and syncs later, it is not an interface anymore; it
  is a fork waiting to happen.
- **Mirrors say what they are.** A mirror (for example, due
  tasks copied into a phone's reminder list) is one-directional
  except for explicit, narrow write-backs — a check-off in the
  mirror completing the task in the file is a good one; editing
  a title in the mirror and expecting it to flow back is not.
- **Snapshots carry a timestamp.** Any view that is not live
  shows when it was taken. A stale view that admits its age is
  a tool; a stale view that doesn't is a trap.
- **The network is private.** The file never sits on a public
  share or a third-party sync folder with other tenants. A mesh
  VPN, your home LAN, or SSH to your own machine — the store
  travels only on wires you control.

## What about git, Dropbox, iCloud Drive…?

- **Git: yes, for history.** The store is one text file with one
  truth per line; committing it gives a clean audit trail and a
  backup. Git is a fine *backup and transport* for the file. It
  is a poor *live* store for several writers at once — merges
  are a human's job.
- **Synced folders (Dropbox, iCloud, Syncthing): carefully.**
  They are built to copy files between machines, which creates
  exactly what Doto avoids: multiple copies that can diverge
  and "conflicted copy" files. If you use one, treat it as
  transport to the one home machine, not as several homes.
- **A worked example** of the one-home pattern, with the actual
  topology and prompts, is in
  [examples/trevors-setup/](../examples/trevors-setup/).
