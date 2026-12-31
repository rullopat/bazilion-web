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
- `/compact` in the web chat, or `bazilion agent chat-compact <agent>`, does the same at once. It
  is a model call, like each automatic summary. What you type after it (`/compact keep the budget
  figures`) tells the summary what to keep, as `chat-compact --instructions` does.
- The meter beside the message box, before **Send**, says how full the window is (`41k / 272k`,
  amber past 80%).
- `/context`, or `bazilion agent chat-context <agent>`, shows what the next turn would carry,
  each part once: the prompt and the project's `AGENTS.md`, every tool with its description,
  skills, what is written about you and history size, and how full the window is.
- `bazilion agent chat-trim <agent> --keep N` keeps the first N messages for the next turn.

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
