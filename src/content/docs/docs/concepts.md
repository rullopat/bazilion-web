---
title: Core concepts
description: Pi's agent engine, Agent templates, Agents, Teams, Team templates, Team Policy, About you, shared memory, the mailbox, schedules and skills.
---

Bazilion is built from a few concepts. The CLI, the HTTP API and the web UI all work on the same
model.

## Pi agent engine

Bazilion is built on
[Pi's coding agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent). Pi runs the
turn loop and the provider calls, compacts history and writes the JSONL transcript under each
Agent's `sessions/` directory. Bazilion supplies Agents and Teams, credentials, the tool list, the
worker processes and the long-lived browser and MCP connections. Version 0.108.1 bundles Pi 1.12.0,
with Pi's own discovery of extensions, skills, prompt templates and context files switched off.

## Agent templates

An **Agent template** is what Agents are made from: `SOUL.md` (who the Agent is), `ROLE.md` (what it does and the rules it keeps), `IDENTITY.md`,
an optional first-run `BOOTSTRAP.md`, a default model, a fallback model, a reasoning level, a skills
mode (`all` attaches every imported skill, `selected` a chosen list) and repeating schedules, which
each Agent spawned from it starts with as its own. An Agent takes the template's `IDENTITY.md`
but not the Name in it: its own name is its name. The web UI lists them under **Manage → Agent
templates**; the CLI is `bazilion agent-template`. Editing a template affects future spawns only.

An Agent can be saved as a new template as it has become: **Save as a template** in its panel
shows what the template takes (its files, models, skills and repeating schedules) to choose and
change first, or `bazilion agent-template save <agent> <new-template>`. A skill it wrote or a
schedule it set for itself starts unticked, and its conversations, memory, secrets and logins are
never copied.

## Agents

An **Agent** is spawned from an Agent template into one Team. Its documents and conversations live in
`~/.bazilion/agents/<id>/`: it edits its own documents with the `home_*` tools (`home_edit`
changes one passage, so a rule you give it goes under **How you work** in its `ROLE.md`), and
`BOOTSTRAP.md` stays until the Agent calls `bootstrap_done`. The first-run questions are asked
only in a conversation you start: a teammate's message or a schedule gets the work done first.
You can change an Agent's model, reasoning level and skills after spawning, move it to another
Team, archive it or delete it.

When you add an Agent whose template has a `BOOTSTRAP.md`, its first conversation asks its name
and look and about you. Tell it what it is for in a conversation and ask it to keep that in its
`ROLE.md`, or write it there yourself: **Soul and identity** in its side panel opens its
`SOUL.md`, `ROLE.md` and `IDENTITY.md` to read and edit (`bazilion agent file show|set|edit`). The Agent
reads them at the start of every turn and changes them as it learns, so a save is refused when
it changed the file since you opened it, and you can load its version. Names are unique within
a Team, whatever their case. An Agent that gave itself another name in its `IDENTITY.md` shows it next
to its own, teammates reach it by either, and the Agent tab offers to make it its name.

The Agents that may message an Agent read its card before asking it for something (`agent_card`,
`bazilion agent card <agent>`): its `IDENTITY.md` and `ROLE.md` for a teammate, the role at the
top of `ROLE.md` alone for an Agent of another Team. Nobody but the Agent reads its `SOUL.md`.

An Agent can also add Agents to its own Team when you ask it to, with the `agent_create` tool: it
names them, says what each is for and gives each an emoji, a creature and a vibe, and they start
knowing their role and who made them in their `ROLE.md`, with that look in their `IDENTITY.md`, without the
first-run questions. In a restricted Team each is connected with its creator both
ways. Agents never add teammates on their own, from a schedule or from a teammate's message.

## Teams

A **Team** is where Agents work together. It has:

- a workspace directory at `~/.bazilion/teams/<slug>/`, or a symlink to an existing project
  (`bazilion team add my-app --link /path/to/my-app`);
- its own notes about you, told to every member beside [About you](#about-you-and-memory);
- a shared memory;
- its members and its policy.

Every Agent belongs to exactly one Team. The Team directory is the Agents' working directory.

## Team templates

A **Team template** is a reusable roster: one slot (Agent template and Agent name, with optional model
and reasoning) per Agent, plus allow edges between slots and a policy mode. Spawning a template
creates its Agents and edges; an unknown Team slug creates the Team, with the template's notes
about you and its answer to whether the Team reads [About you](#about-you-and-memory). You can
also save a live Team as a new template. Each of its Agents keeps the Agent template it was
spawned from, unless you ask for a new one made from it (`--new`), which the web UI shows to choose
and change first; nothing is saved until you press **Save the Team template**.

```sh
bazilion team-template spawn <template> <team> --name "Launch"
bazilion team-template save <team> <new-template>
```

A Team's name is unique whatever its case, and can be changed in its settings or with
`bazilion team edit <team> --name "New name"`; its ID, which commands and its folder use, never
changes.

A Team is deleted with the Agents it has: **Delete…** in its menu in the list, under its
settings and in **Manage → Teams** names each of them first, the archived ones too, and says
what goes with them (`bazilion team rm <team> --with-agents` from a terminal). A project folder
the Team links to is kept. See [Manage](/docs/web-interface/#manage).

## Team Policy

Team Policy decides which Agent may send a message to which other Agent. It never limits you:
you can always chat with every Agent, and every Agent can always reach you.

A Team's policy is a **mode** plus directed **allow edges**. An edge endpoint is a member Agent
or `outside`, which stands for every Agent in other Teams. An edge allows any message, or
[answers only](#answers-only). The web names the modes by what they do: **Everyone** (`open`:
everyone can message everyone) and **Connections only** (`restricted`).

| Message | Allowed when |
| --- | --- |
| Between members of an **open** Team (the default) | always; in answer only where an edge `sender -> recipient` is for answers only |
| Between members of a **restricted** Team | an edge `sender -> recipient` exists |
| From a member of Team A to a member of Team B | Team A has `sender -> outside` and Team B has `outside -> recipient` |

A denied message is an error returned to the sender, with the reason; nothing is stored or
queued. Edits take effect immediately. An Agent that moves to another Team loses its edges.
Connections between teammates of an open Team are kept but change nothing, so drawing one there
asks whether to switch the Team to **Connections only** first.

```sh
bazilion team policy show <team>
bazilion team policy mode <team> open|restricted
bazilion team policy allow <team> <from> <to> [--answers-only | --no-answers-only]
bazilion team policy deny <team> <from> <to>
```

On the web, **Connections** in the workspace's side panel shows who may message whom, and the
Connections view edits it on a map or in a table
([the web interface](/docs/web-interface/#connections)). `bazilion team messages <team>` lists what
a Team's Agents said to each other.

### Answers only

A connection can let its sender **only answer**: one Agent asks, the other answers and never
writes first. It holds in both modes. In a Team where everyone can message everyone, tick it for
the Agent that should only answer; in a Team set to Connections only, connect the one that asks
to the other for any message, and the other back for answers only. On the web, select the pair
or the Agent in the Connections view and tick **… only answers …**; in the terminal,
`bazilion team policy allow <team> <from> <to> --answers-only` (`--no-answers-only` makes it one
for any message again), and `bazilion team policy show` says of each edge what it may send.

- **An answer is the reply to a message**, one the other Agent sent it, and each message is
  answered once. The Agent writes again when the other next writes to it; what it needs
  meanwhile it asks in its answer, or tells you.
- **Only what was sent since counts.** What the other Agent sent before the connection became
  one for answers only is not there to answer, so the rule starts clean in a Team with a past.
- **Whoever asks stays free**, and a message that asked for no reply is none to answer.
- **Between Teams** either side decides: its own Team's edge to `outside`, or the other Team's
  edge from `outside`.
- **Both Agents know.** The one that only answers is told whom it can only answer and how an
  answer is sent; the one that asks sees the other marked "can only answer you". A refused
  message says why.

Without a way for the other Agent to write first there is nothing to answer, which the
Connections view says. Team templates keep the kind of each connection. A connection saved
before 0.84.0 allows any message, as it did.

## About you and memory

What your Agents are told about you is in two parts, both in the instructions of every turn:

- **About you** belongs to the installation: who you are, how you like to be addressed, your
  time zone, preferences that hold in all your work. The Agents of every Team read it. You
  write it under **Setup → You and your devices**, **About you**, or with `bazilion about-you set`.
- **A Team's own notes** hold what is true there only: your role in that Team and what the Team
  is for. They are under **Team** in the workspace's side panel (**About you in this Team**),
  or `bazilion team about-you set <team>`.

Agents keep both as they learn about you, with `user_md_get` and `user_md_write`: a fact about
you goes to About you, from whichever Team the Agent is in, and reaches the others at their
next turn. Two writers never overwrite each other: the second is told to read again.

A Team that works for someone else can leave About you out, with the switch **Read About you**:
when you make it (**Create a Team** asks; `bazilion team add <team> --no-about-you`), or later
on its card (`bazilion team about-you read <team> off`). Its Agents are then told its own notes only,
and can neither read nor change About you. A Team template keeps the switch for the Teams made
from it. Each text holds at most 12,000 bytes.

Memory is **Team-shared** Markdown notes, kept in Bazilion's home (`~/.bazilion/memory/<team>/`)
and never in the Team's folder, searched by meaning: a note that says it in other words is found
too, by an embedding model of one of your providers
([memory search](/docs/tools/#memory-search)). Agents use the `memory_*` tools; keys are Markdown
paths such as `notes/topic.md`. A folder can say what it holds, which every search hit in it
carries, and a search can keep to the notes whose front matter matches. You can search, browse
and edit the notes, and say what folders hold, under **Team** in the side panel or with
`bazilion memory`. Personal notes belong in the Agent's own `IDENTITY.md` instead. An Agent's
search also lists what was said in its own conversations, which no other Agent is shown
([what was said in conversations](/docs/tools/#what-was-said-in-conversations)).

## Mailbox

Agents message each other with `send_message`, `read_inbox`, `wait_for_reply` and
`withdraw_message`. Every turn
tells an Agent its teammates' names and ids, and which of them [Team Policy](#team-policy) lets
it message, so it can write to a teammate by name; you never pass ids around. An idle Agent
with mail waiting wakes up and gets one turn with those messages. A request opens a conversation
of its own on the Agent that gets it, titled after its sender and its first line ("From Ada: …"),
where the rest of that exchange goes; the conversation you have open stays the active one. A
reply is read in the conversation its question was sent from.
A message that asks for no reply (`reply: false`), such as something you asked to be passed on,
wakes the teammate, which reads it and is told not to answer; an answer sent anyway starts no turn.
A quiet message (`wake: false`), for something that can wait, starts no turn: the recipient's next
turn, whatever starts it, is given it in full, and is never told to answer it. A message can
carry files: the recipient gets copies in its own `uploads/messages/<message-id>/`, also across
Teams. It must answer a new message. A reply is not answered back: the Agent tells you what it brought
back and delivers the files it names, so they show in [Files](/docs/results/).

Each message says where it is: **waiting** until a turn takes it, **being worked on**, then
**answered** once its recipient replied, **read** when the turn ended without an answer or none
was asked, **failed** with the reason, **withdrawn** by its sender, or **stopped** by you. The
daemon keeps it, so a restart keeps it too, and a message being worked on when Bazilion stopped
is waiting again at the next start. When the turn working on a request fails, its sender is told
why, in the conversation it asked from, and that you can try it again. **Try again** on the
failure in the conversation the request opened, on the failed message in the Mailbox, or on its
item in Attention (`bazilion inbox retry <message-id>`) gives it to its recipient once more, in
that same conversation; choose another model for the Agent first if its model is what failed. A
message in an exchange you stopped is not tried again. `wait_for_reply` returns as soon as something changes for
the messages it waits on, and waits as long as the turn lasts (or `timeout_ms`).
`withdraw_message` takes one back: one still waiting is never delivered, and a turn started for
it is stopped. The Mailbox, `bazilion inbox list` and `bazilion inbox show` show the states and
files.

Messages form exchanges: the first, sent in a turn someone started, opens one, and every message
sent in a turn that messages woke continues it. An exchange has no length limit. A woken Agent
reads the exchange so far and ends it when it no longer moves the first request forward. A
message its sender already sent the same Agent in the exchange is not delivered: the Agents are
going round in circles, so the sender is told to say where the work stands, Attention says so,
and the exchange goes on.
While an exchange goes on, **Connections** shows it under **Going on now**, with each message
still open in it and **Stop**
(`bazilion team exchange list <team>`, `bazilion team exchange stop <exchange>`); stopped exchanges are in
`bazilion inbox stopped <agent>`. From outside the loop: `bazilion send`, `bazilion inbox` and
**Mailbox** in the Agent's side panel.

## Schedules

A **schedule** wakes an Agent on an interval (`--every <seconds>`) or a 5-field cron expression
(daemon local time) with a stored message:

```sh
bazilion schedule add <agent> --cron '0 9 * * 1-5' --message 'Summarise yesterday'
bazilion schedule history <schedule-id>
```

Each occurrence runs at most once. A busy Agent leaves it pending, and nothing is retried by
itself; a failure shows in Attention, where **Try again** runs it once more now in its
conversation, and in the schedule's history. A minute missed while the daemon was down
is not caught up. The end of a run notifies your devices unless the schedule is quiet
(`bazilion schedule notify <schedule-id> off`, or **Stop notifying me** in its menu under
**Schedules**; [notifications](/docs/private-access/#notifications)).

## Skills

A **skill** is an OpenClaw-style `SKILL.md` in `~/.bazilion/skills/<name>/`. Its text is added
to the system prompt of the Agents it is attached to, and its scripts run through `bash`. Import
skills from a local OpenClaw install, a directory or a `.zip` with `bazilion skill import --from
…` or the **Skills** page; imported skills are scanned for suspicious text.

**Agents also write skills for themselves.** When an Agent has worked out how to do something
that will come back (a deploy, a report, the quirks of an API), it writes that down with
`skill_write`, when you say "remember how to do this" or on its own: before it replies, as it
finishes a task that can come back (most work does, unless it is plainly a one-off) and that it
had to work something out for, be it where things are, which commands work, what counts or the
calls it made; or when you ask for the same kind of task again. When you correct how it did such
a task, it rewrites the skill. Nobody is asked first:

- The skill is saved in the library and attached to its author, so its next turn has it. The
  conversation says **Wrote the skill** with its name.
- It is its author's alone. A teammate gets it when you switch it on in that Agent's **Skills**
  sheet, and templates that take all skills leave it out.
- An Agent rewrites only skills it wrote, and only while nobody else has them: a skill you gave
  to another Agent, or named in a template, is yours to change from then on.
- It cannot take a name that a skill has, or that another Agent or a template still points at.
- It passes the same scan; a skill with findings is not saved, and the Agent is told which lines.
- It is one `SKILL.md` of plain text: scripts the procedure needs stay in the Team's folder.

**Manage → Skills** says which skills an Agent wrote, who and when. **Read and edit…** there, or
`bazilion skill show <name>` and `bazilion skill set <name> --file <SKILL.md>`, read and change
any skill; removing one detaches it from every Agent. What an Agent reads can end in a skill
that steers its later turns: see [Security](/docs/security/#what-steers-an-agent).

## Turns

Every turn, whether it comes from web or CLI chat, a follow-up, Telegram, a schedule or an inbox
wake, runs the same way in a short-lived worker process and gets the same tools. What depends on
someone being there is what they do: `ask_user` and `secret_request` say that nobody can answer,
`agent_create` adds teammates only in a turn you started, and dangerous-command approval is denied
when nobody can answer. The tools and the system prompt stay the same from turn to turn, and each
message says when it was sent (`[Sent Fri 2026-12-04 14:05]`), so the model provider can reuse its
cache of the conversation. With Claude and Kimi K3, the turns you start ask it to keep that cache
for an hour instead of five minutes. The prompt is Bazilion's own from its first word: what an
Agent is, its `ROLE.md`, its `SOUL.md`, what is filled in of its `IDENTITY.md`, then its skills, its Team and what
is written about you. It names the computer's folders from `~`, never by your account. Most browser and MCP tools come when a conversation first needs them. See
[Tools & integrations](/docs/tools/).

## State on disk

The daemon owns the database, secrets, scheduler, browsers and MCP connections. Team workspaces,
Agent documents, transcripts, skills and memory stay readable under `~/.bazilion/`. See
[Configuration](/docs/configuration/) for the layout.
