---
title: Growth and retention
description: What grows in a Bazilion home, what is pruned by itself, and what you can safely delete.
---

| Path | Holds | Grows with |
| --- | --- | --- |
| `bazilion.db` | Agents, messages, the list of saved results, settings, encrypted secrets | Use |
| `results/` | Saved results' files | Deliveries |
| `agents/<id>/sessions/*.jsonl` | Conversation transcripts, tool output included | Turns |
| `agents/<id>/uploads/` | Files attached to chats | Attachments |
| `agents/<id>/requests/<conversation>/` | The requests sent to the model, each message and tool kept once | Turns, while [Developer tools](/docs/developer-tools/) are on |
| `teams/<slug>/` | Team work tree | The Agents' work |
| `memory/<team>/` | A Team's shared memory notes | The Agents' memory tools |
| `memory/.index.sqlite` | The search index of every Team's notes | Notes written, embedded |
| `models/` | The models [memory search](/docs/tools/#memory-search) runs on, up to 2.25 GB | Downloaded once, for the search chosen |
| `profiles/`, `skills/` | Agent templates and installed skills | You |
| `browsers/<agent-id>/` | Managed browser profiles (cookies, logins) | Browsing |

Conversations, messages and uploads are never pruned: they are the record. Finished follow-ups and
their attachments are deleted seven days after they end. Saved results are files under
`results/`, of any size; they do not expire, and deleting one (the Files view or
`bazilion result rm`) frees its share.

## Inspect

```sh
du -sh ~/.bazilion/* ~/.bazilion/agents/*
sqlite3 ~/.bazilion/bazilion.db "SELECT name, SUM(pgsize) FROM dbstat GROUP BY name ORDER BY 2 DESC"
```

## Reclaim space

- Delete an Agent you no longer need (`bazilion agent rm <id>`), which removes its directory
  and conversations.
- Reset an Agent's browser (`bazilion agent browser reset <agent>`).
- Delete saved results you no longer need.
- The memory search index, `memory/.index.sqlite` in the home, can be deleted while Bazilion is
  stopped; the next start makes it again from the Markdown notes, and embeds them again.
- The models in `models/` go when **Memory search** is set to **By their words**, and those a
  search no longer uses with **Remove them** (`bazilion memory remove-models`).

Do not delete session files by hand: the database still lists those conversations, and the active
one's next turn continues from its file. SQLite reuses freed pages, so the database file does not
shrink right away when you delete something.

## Logs

The daemon writes no log files. It logs to stdout, so under a service manager such as systemd the
journal holds and rotates the log.
