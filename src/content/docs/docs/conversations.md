---
title: Conversations
description: Each Agent writes to one active conversation and keeps the earlier ones, which you can list, read, rename and continue from the web chat or the CLI.
---

Each Agent writes to one active conversation at a time and keeps the earlier ones. Starting a new
conversation gives the Agent an empty history; old conversations and their saved files stay
available to read, rename and continue.

A conversation starts as `Conversation N` and takes its name from the first message you send in
it (the first line, 60 characters at most), unless you named it yourself.

- **Web:** the menu at the top right of the chat lists the Agent's conversations, the newest
  first; **Show older** at its end adds the next ones. Pick an earlier one to read it; **Continue
  this conversation** makes it the active one. The menu also starts a **New conversation**,
  renames the one on screen, and shows its [requests to the model](/docs/developer-tools/) while
  Developer tools are on or it has some recorded. `/new` in the composer starts a new
  conversation, and what you type after it (`/new Plan the launch`) waits in the message box of
  the new one.
  A saved file in **Files** links to the conversation it came from.
- **CLI:**

  ```sh
  bazilion conversation list <agent> [--json]
  bazilion conversation show <agent> <conversation-id> [--json]
  bazilion conversation new <agent> [--title "Next task"]
  bazilion conversation rename <agent> <conversation-id> "Weekly report"
  bazilion conversation select <agent> <conversation-id>      # continue an earlier one
  bazilion conversation requests list <agent> <conversation-id>  # its requests to the model
  ```

What reaches an Agent goes to its active conversation: a message in the chat, the CLI or its
Telegram topic ([one topic, many conversations](/docs/telegram/#one-topic-many-conversations)).
Four things go to a conversation of their own: a schedule runs where it was set, a follow-up
where it was sent, a reply from another Agent where the question was sent from, also when you
have moved on to another conversation since, and a request from another Agent in a conversation
it opens, titled "From <sender>: <its first line>", where the rest of that exchange goes too
([Mailbox](/docs/concepts/#mailbox)). The menu marks such a conversation, and opening one does
not make it the active one.

Starting or switching a conversation is refused while the Agent is running a turn; try again
when it finishes. A helper's conversation cannot be continued while the helper still works in
it: two writers of one conversation would each lose what the other wrote. A conversation whose
history file is missing or unreadable cannot be continued.

A conversation's pictures (screenshots, photos you send, what an Agent looks at) are kept in it
whole, however many there are: the page loads each one when it comes into view, so a long
conversation full of them opens as quickly as one without.

## A turn in progress, everywhere

A turn runs in Bazilion, not in the page that started it. Every page that shows its conversation
follows it as it goes on: the one that sent the message, another tab, your phone, a page opened
halfway through; and whatever started the turn, a message of yours, a terminal, Telegram, a
schedule, a follow-up or something the Agent had left running.

A page that comes to a turn already running is given what was saved since the messages it
shows, and what is on its way: the reply as far as it is written, the steps that run with what
each has printed so far and those that have ended beside them, a summary being made, a command
or a question that waits for you, and what you told the Agent that it has not read yet. From
there it has every word and step, to the turn's end. **Stop**, the card of a command or a
question that waits, and [**Tell now**](/docs/follow-up-queue/#tell-a-working-agent-now) work
from any of them. A page whose connection broke joins the turn again.

In a terminal, `bazilion agent watch <agent>` follows the Agent's running turn to its end
(`--conversation <id>` for a turn of another conversation than the active one). When no turn
runs there it says so and ends. On a terminal it says
[what the model is at](/docs/web-interface/#what-an-agent-is-doing) meanwhile
(`… reading 18k tokens, 45%, about 40 s left`), on a line that the next output takes the place
of, as `bazilion agent chat` does. A helper's run is not followed this way: the Agent's
**Helpers** sheet says where each one is.

A turn can say nothing for a long while: it waits for you, or runs a command that prints
nothing. Its stream is kept open meanwhile, on a page and in a terminal alike. A device whose
session you revoke under **Setup → From other devices** stops reading the turn at once; the
turn itself goes on.

If the active conversation's history file is missing or unreadable, the chat says so; start a new
conversation to continue. Nothing recreates or replaces a missing history.

Editing the last message in the web chat is refused when the Agent has switched to another
conversation since the page loaded; reload and try again.

A reply the model's provider refused says which provider and model did not reply and what the
provider said, with a link to choose another model for the Agent; send your message again to
retry. See [a reply the provider refused](/docs/operations/#a-reply-the-provider-refused).

With a [fallback model](/docs/configuration/#the-fallback-model), a refused reply is answered
instead: a note says who did not reply and why, who answered in its place, and that the next
message goes to the Agent's own model again; each reply the fallback wrote carries its name. When
the fallback fails too, the failure names both.

## Search

Search finds the messages, yours and the Agents' replies, that hold every word you give, in every
Agent's conversations, newest first. It looks at what a conversation shows, summarised messages
included: tool output is not searched. A stored key is never found, and is taken out of what a
result shows.

- **Web:** type three characters or more in **Jump to** (⌘K or Ctrl+K). **In conversations** lists
  the messages found, with the words marked; opening one shows its conversation at that message,
  with its earlier messages shown when the message is among them.
- **CLI:** `bazilion conversation search "launch email" [--agent <id or name>] [--limit 20]
  [--json]` prints each message's Agent, conversation and time, the text around the words, and
  the command that shows the whole conversation.

Each conversation's use (tokens, and cost for a provider paid per use) is under its title in the
conversation menu and in `bazilion conversation list`; **Manage → Usage** adds them up
([the web interface](/docs/web-interface/#manage)).

## Compact and context

- A conversation that nears the model's window is summarised during a turn: older messages
  become one summary the Agent reads in their place, and the last 20,000 tokens or so stay as they
  are. It stays one conversation, and the summarised messages stay in its file. A reply the full
  window would have cut short is redone after the summary.
- On the page, a summarised conversation opens at what was kept, under a line with **Show the
  summary**. A turn summarised while it ran opens one part earlier, with the message that asked
  for it, so that you can still edit it (one summarised more than once opens at what the latest
  summary kept). What came before is one line for each time older messages were summarised:
  **Earlier messages**, from when to when, and how many. **Show them** reads those messages then
  and puts them under their line, with the summary that replaced them at their end; **Hide them**
  takes them away again. Search still finds them. `bazilion conversation show` prints the whole
  conversation.
- The Agent can reread the summarised messages: when the summary leaves out a detail it needs,
  such as an exact value, a link or your own words, it searches and reads them with `recall`. The
  step shows as **Searched older messages for …** or **Reread older messages**. A search lists the
  messages that hold every word first, then those that hold some of them, so a question written
  as a sentence finds something too. The same tool searches the Agent's other conversations, every
  message of them, and reads one, when you refer to something said or found there; it never sees
  another Agent's conversations. The Agent's memory search finds what its conversations said as
  well, beside its Team's notes
  ([what was said in conversations](/docs/tools/#what-was-said-in-conversations)).
- A turn need not wait for it: see [summaries ahead of time](#summaries-ahead-of-time).
- `/compact` in the web chat, or `bazilion agent chat-compact <agent>`, does the same at once. It
  is a model call, like each automatic summary. What you type after it (`/compact keep the budget
  figures`) tells the summary what to keep, as `chat-compact --instructions` does.
- The meter beside the message box, before **Send**, says how full the window is (`41k / 272k`,
  amber past 80%).
- `/context`, or `bazilion agent chat-context <agent>`, shows what the next turn would carry,
  each part once: the prompt and the project's `AGENTS.md`, every tool with its description,
  skills, what is written about you and history size, and how full the window is.
- `bazilion agent chat-trim <agent> --keep N` keeps the first N messages for the next turn.

## Summaries ahead of time

A turn that gets to the end of the window waits while its model writes the summary: minutes,
with a large window on a model of your own, in the middle of the work. So Bazilion has the
summary made before that turn, right after the one that brought the conversation near.

After each turn that ran to its end it looks at how the conversation's turns have filled the
window since its latest summary, which the model says with every reply. When one more turn as
long as the longest of them would reach the point where the conversation is summarised, and
nothing waits for the Agent (a follow-up, a schedule's run, a teammate's message), the summary
is made now, the way `/compact` makes one. The Agent shows as **Working: summarizing the
conversation** meanwhile, and the next turn starts from the summary. The page shows it as any
other summary, and what it stands for stays in the conversation: for you, for `recall` and for
the memory search.

- **A message you send meanwhile waits**, as it would behind a turn, and is read once the
  summary is there. That wait is the one its turn would have had in its middle.
- **Stop ends it**, and what waited behind it starts. A change you make to the Agent or its
  conversation (another conversation, a new one, an edit of your last message, an archive) is
  not held up by it either: the change ends the summary and takes its place.
- **A model on your own server** (LM Studio, Ollama, llama.cpp, llama-swap) answers one request
  after another. There a summary starts only while nothing else runs on that server (no turn, no
  helper, no other summary), and only with the model the turn left loaded: no model is loaded
  for a summary. It gives way to whatever starts on that server.
- **A summary that was ended is not started again by itself**: the conversation's next turn asks
  for it when it ends. None is made after a turn that failed, that you stopped, or that the
  fallback model answered.
- **What it costs.** It is counted in **Usage** like any other summary. One made ahead is made
  sooner than a turn would have made it, so a long conversation is summarised somewhat more
  often: up to about twice as often where a single turn takes a large share of a small window.
  A conversation nobody goes on with is summarised once for nothing.
- An update does not wait for it, and nothing of it is kept in the home: what is being made when
  Bazilion stops is given up.
- A conversation whose model reports no token counts, and a helper's, are summarised only when a
  turn gets to the end of the window.

**Summarize ahead of time**, under **Setup → System → Long conversations**, switches it off, as
`bazilion config set BAZILION_SUMMARIES_AHEAD false` does: a conversation is then summarised
when a turn gets there, and that turn waits meanwhile. It is on unless you switch it off.

## API

| Route | |
| --- | --- |
| `GET /api/agents/:id/conversations?limit=20&offset=0` | Newest first, with `selectedId` (the active one) |
| `POST /api/agents/:id/conversations` | `{title?}`: start a conversation and make it active |
| `GET /api/agents/:id/conversations/:conversationId` | Its messages (409 when its history is unreadable) |
| `PATCH /api/agents/:id/conversations/:conversationId` | `{title}`: 1–200 characters |
| `POST /api/agents/:id/conversations/:conversationId/select` | Make it the active one (409 while a turn runs or when its history is unreadable) |

Each conversation's transcript is Pi's session file `agents/<id>/sessions/<conversation-id>.jsonl`;
the database keeps titles and which conversation is active. Backups include both.
