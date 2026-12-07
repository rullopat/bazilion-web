---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.83.0 bundles Pi 1.8.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.83.0

Published **2026-12-07**. Finding your way in a long conversation: one that was summarized opens
at what was kept, with the messages before it a line each, and a timeline at the right of a
conversation marks your messages, the days and the summaries. The embedded Pi engine stays at
1.8.0, and the database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.83.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.83.0`. Going back to 0.82.0 needs nothing.

### Added

- **A timeline at the right of a conversation.** A thin rail stands for all of the conversation
  that is on the page, as a scrollbar does: a mark for each message of yours, a line where a day
  starts, a ring where earlier messages were summarized, and a band for what is in view. Point at
  a mark and it says when the message was written and how it starts; click, and you are there.
  By keyboard, Tab reaches the timeline, the arrow keys, Home and End go from mark to mark, and
  Enter goes to the one that has the focus. An earlier conversation you read has it too.
  **Timeline** in the conversation menu hides it and brings it back; the choice is kept for the
  browser. See [the web interface](/docs/web-interface/#live-and-notifications).

### Changed

- **A conversation that was summarized opens at what was kept, and the messages before it are a
  line each time.** Until now a conversation showed every message it ever held, the summarized
  ones above a divider: a long one took long to open, and what the Agent still reads as it was
  written started somewhere in the middle. It now opens with the messages the latest summary
  kept, under the line with **Show the summary**. What came before is one line for each time
  older messages were summarized, **Earlier messages** with from when to when and how many, and
  **Show them** reads those messages then and puts them under their line, with the summary that
  replaced them at their end; **Hide them** takes them away. Nothing is lost: they stay in the
  conversation's file, the Agent rereads them as before, and search finds them and opens the
  conversation on the message found, with the earlier ones shown. An earlier conversation you
  read opens the same way. See
  [compact and context](/docs/conversations/#compact-and-context).
- **Edit** is offered on your last message when it is among the messages the conversation opened
  with.
- The terminal is unchanged: `bazilion conversation show` prints the whole conversation.

### Limits

- Older messages summarized during a turn you are watching get their line where it happened; the
  messages before it stay on the page until the conversation is opened again.
- When a summary kept none of your messages, **Edit** is not offered on your last one.
- A task whose progress was reported before and after a summary has a card in each part, the
  earlier one as it stood then. The notes of `/context` and other composer commands go from the
  page when older messages are summarized.
- When the messages a summary kept start with steps of the Agent, the line that says the day
  stands under those steps, not above them.
- A phone does not show the timeline, and a conversation that fits its view has no marks.

## Bazilion 0.82.0

Published **2026-12-07**. What was known and left before the 1.0 candidate: the one-time sign-in
link is no longer in a command line, the web UI takes a large request only from someone signed
in, an Agent's browser works at full pace in every tab, and the Telegram bot's own answers keep
Telegram's pace. A conversation gets a way back down. The embedded Pi engine stays at 1.8.0, and
the database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.82.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.82.0`. Going back to 0.81.2 needs nothing.

### Added

- **A way back down in a conversation.** When you have scrolled up, a round button over the end
  of the conversation takes you to its latest message. It shows once the end is more than one
  view away. When messages came in below you, it says how many (**2 new messages ↓**) and goes to
  the first of them, and from there to the end; it replaces **New messages ↓**. New is what
  arrived since you were last at the end, in this page. Sending a message now takes you to the
  end of the conversation. See [the web interface](/docs/web-interface/).

### Fixed

- **The one-time sign-in link is no longer in a command line.** `bazilion open`,
  `bazilion dashboard` and the Bazilion app started your browser with the link as an argument,
  and every user of a computer can read the command line of every process: on a computer you
  share, another user could read the link there and, for the two minutes it works, sign in
  before your browser did. On a Mac the system is now told to open the link without it being an
  argument of anything. On Linux the browser is started with a local address
  (`http://127.0.0.1:<a port>/`) that leads to the link once, and only for a program of yours:
  Bazilion asks the kernel whose connection it is, and closes any other without an answer.
  `bazilion open` now ends once it knows how opening went, and with an error when no browser
  opened, where it used to say "opened" whatever happened; `bazilion dashboard` goes on running
  without a browser and says how to sign in then, and the installer prints the link.
- **A sign-in link signs in wherever it is opened from.** Opened from a page of another site (a
  link someone clicks in a message), it signed the browser in and then showed the login page. It
  now answers with a page that goes on to Bazilion by itself.
- **The web UI takes a large request only from someone signed in.** Any session cookie or
  `Authorization` header, made up or not, let a request's body grow to the 64 MiB meant for
  attachments, so whoever could reach the web UI could have it hold that much per request
  without signing in. A body over 64 KiB is now taken only once Bazilion's server has said that
  it knows the credential.
- **A tab that is not in front works at full pace in an Agent's own browser.** An Agent's turns
  and each of its helpers work in tabs of their own in one browser, and Chrome slows the tabs
  behind the one in front: a page a helper worked on loaded and reacted slowly, and waits could
  run out. Bazilion now starts that browser with Chrome's switches that turn this off. Your own
  Chrome is not changed.
- **Telegram: the answers to commands, new topics and 👀 reactions keep Telegram's pace too.**
  They went out at once, beside whatever an Agent was posting, and Telegram could refuse them
  for going too fast: a command got no answer, `/talk` or `/spawn` left the Agent without its
  topic, a 👀 never came or stayed after its reply. They now wait their turn in the bot's queue
  and are sent once Telegram allows. `/stop` still works at once while the group is busy. See
  [Telegram](/docs/telegram/).

### Limits

- On Linux, the local address of a sign-in is free for anyone once it has stopped answering (the
  sign-in took more than two minutes, or was stopped). Close a tab that could not reach it, and
  run `bazilion open` again: [security](/docs/security/) says why.
- A browser that runs apart from the command's network (some sandboxed browsers) gets no answer
  from that address: `bazilion open` then says that no browser opened, and
  `bazilion open --print` prints the link to open by hand.
- What you have read in a conversation is counted in the page: a reload starts at the end with
  nothing counted.
- Telegram's pinned directory message and a group's first activation are still sent at once.

## Bazilion 0.81.2

Published **2026-12-06**. An update no longer prints a stack for every open page, and a page
that asks while Bazilion's server is away is told so. The embedded Pi engine stays at 1.8.0, and
the database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.81.2).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.81.2`. Going back to 0.81.1 needs nothing.

### Fixed

- **An update no longer prints a stack for every open page.** When Bazilion's server stopped
  while pages held the live feed or an Agent's answer, as it does first in every update, the web
  server printed `TypeError: terminated` with its stack, once for each of them, in the terminal
  where `bazilion dashboard` runs and in the log of the background service. It prints nothing
  now. The page's answer is cut as before, so the page connects again once Bazilion is back.
- **A request that finds no server is told so.** While Bazilion's server was away (stopped,
  starting again, or in the instant it stops for an update), every request of a page was
  answered with a 500 whose only text was `{"status":500,"unhandled":true,"message":"HTTPError"}`,
  and the web server printed the failure with its stack each time. Where the web UI runs beside
  a server started with `bazilion serve`, that went on for as long as the server was away, since
  an open page keeps asking. The answer is now a 502 that says "Bazilion is starting, or its
  daemon does not answer. Try again in a moment.", and nothing is printed.

### Limits

- The stacks come from the release that is left, so the update to 0.81.2 still prints
  `TypeError: terminated` for each open page, one last time. The update itself is not affected.

## Bazilion 0.81.1

Published **2026-12-06**. Closing or reloading a page no longer makes Bazilion print an error
where it runs. The embedded Pi engine stays at 1.8.0, and the database schema does not change.
See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.81.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.81.1`. Going back to 0.81.0 needs nothing.

### Fixed

- **A closed tab no longer prints an error.** In the terminal where `bazilion dashboard` runs, and
  in the log of the background service, the web server printed `Error: aborted` each time a page
  that held the live feed was closed or reloaded, and `Client connection prematurely closed.` for
  a page that left while it read an Agent's answer. Open pages reload after an update, so the
  lines came in a row right after "Bazilion was updated" and looked like a failed update. Nothing
  had failed: the page was gone, and its request was ended as it should be. Such an answer now
  ends without a word.

### Limits

- When Bazilion's server stops while pages hold the live feed, as it does first in an update,
  the web server still prints `TypeError: terminated`, with a stack, for each of them. The update
  itself is not affected.

## Bazilion 0.81.0

Published **2026-12-06**. A long conversation refreshes without the server reading it whole, and
the Agent tab counts without reading its lists. The embedded Pi engine moves to 1.8.0: more
passing provider failures are tried again, a long ChatGPT conversation no longer sends its whole
history at each step, and MCP servers that speak only the stateless revision connect. The
database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.81.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.81.0`. Nothing to change. The schema does not change, so 0.80.0
still opens a home that 0.81.0 has run.

### Quick with a lot in it

- **What follows is read without the rest.** Since 0.80.0 the page gets only the messages that
  follow the ones it has, but the server still read the whole conversation file to find them, at
  each step of a turn that Telegram, a schedule or another tab ran. With a few thousand messages
  that was most of every refresh. The server now keeps where each message ends in the file, and
  reads only what was added: one exchange after 600 messages reads about a kilobyte instead of
  almost a megabyte. A file Pi wrote again, or a conversation that went on from an earlier
  message, is read whole, as before.
- **The Agent tab counts without reading the lists.** After each turn of any Agent, the tab read
  the Agent's schedules with their last runs, its unread messages and its secrets, only to count
  them. It now asks for the counts alone, and each list is read when you open it.

### Pi 1.8.0

- **More passing provider failures are tried again** instead of failing the turn: Gemini's
  `MALFORMED_RESPONSE` on Google Gemini and Vertex AI, Amazon Bedrock's "Too many tokens"
  throttling, and a gateway's "upstream SSE stream failed". On OpenCode Go, a request larger than
  it takes compacts the conversation instead of being sent again as it was.
- **A long ChatGPT conversation no longer sends its whole history at every step of a turn**, only
  what is new.
- **Connecting ChatGPT a second time without restarting Bazilion works.** It could fail with
  "State mismatch."
- **Groq no longer refuses a tool call that leaves out an optional argument**, and **Gemini 3**
  keeps working after a tool call on hosts that send its thought signatures in URL-safe form.
- **Claude's thinking is kept on OpenRouter's `:batch` Claude models**, and **DeepSeek** gets
  instructions that changed during a conversation the way each of its models takes them.
- **A `codemode` script that declares its own `tools` or `console` runs**; it failed with a
  `SyntaxError` before it started.
- **MCP servers that speak only the stateless revision (2026-07-28) connect.** Bazilion asks such
  a server what it offers and speaks that revision with it. One whose tool list can change is
  listed again at every turn ([MCP servers](/docs/tools/#mcp-servers)).
- **GPT Image 2 through OpenRouter** (`openrouter:openai/gpt-image-2`) is asked on OpenRouter's
  images API, the one OpenRouter serves it on. Gemini 3.1 Flash Image stays on the chat API.

### Limits

- The server keeps its place in one conversation per Agent: two tabs showing different
  conversations of the same Agent read them whole, as before.
- At the end of a turn, the whole conversation is still put together before only what follows is
  sent.
- A stdio MCP server of the stateless revision that exits after refusing the usual handshake fails
  to start; Bazilion does not start it again.
- GPT Image 2 through OpenRouter was checked against a stand-in of OpenRouter's images API, not
  OpenRouter itself.

## Bazilion 0.80.0

Published **2026-12-05**. A message an Agent passes on without asking for an answer now gets
read. The page stays quick with a long conversation or a big home. Telegram and the tools get the
fixes a review before 1.0 found. The embedded Pi engine stays at 1.7.0, and the database schema
does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.80.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.80.0`. Nothing to change. The schema does not change, so 0.79.0
still opens a home that 0.80.0 has run.

### Messages

- **A message passed on without asking for an answer gets read.** Suppose you asked an Agent to
  pass a note to a teammate without asking for an answer. Before, it could only send the note as a
  quiet message, and quiet meant "not now": the teammate's next turn was told only that something
  was unread, so the note could stay unread for good.
  - `send_message` now takes `reply: false`. The teammate wakes and reads the message at once, and
    is told that no reply is asked. An answer sent anyway starts no turn of the sender's.
  - `wait_for_reply` says that no answer will come, instead of waiting.
- **A quiet message is given in full.** A message sent with `wake: false` still starts no turn.
  The recipient's next turn, whatever starts it, now gets the message itself, not a count of
  unread ones. The message is read once that turn has run.
- What `send_message` answers says what happens to the message: read now, or waiting for the
  recipient's next turn, with no reply asked when that applies. The Agent can then tell you
  ([mailbox](/docs/concepts/#mailbox)).

### The page stays quick

- **Typing beside a long conversation** drew the whole conversation again and parsed every
  reply's Markdown once more. Beside a few hundred messages, a key took over a tenth of a second
  to show. Now a key draws only the message box.
- **Another Agent at work** made most of the page draw again about once a second: the list of
  Agents, the Overview, a Team's page, Files, the requests to the model and the Connections map.
  Now only what that Agent's state changes is drawn.
- **A choice or a key typed beside a long list** drew the whole list again: in Manage, Jump to,
  Changes, a provider's models or a template's skills. Now only the rows that change are drawn.
  Dragging the list's width draws the page once, when you let go.
- **A long conversation was sent whole again** at each step of a turn that Telegram, a schedule
  or another tab ran, and at the end of each turn: about 10 MB at a time for a few thousand
  messages. Now the page says which messages it has and gets only the ones that follow.

### Telegram

- **A long reply stays in one piece.** A file, a question or a tool line could land between the
  parts of a reply too long for one message. Now the parts go out together and in order.
- **Disconnecting Telegram and stopping Bazilion no longer wait for the bot.** Each used to wait up
  to 25 seconds. When Bazilion itself stops, what the bot was still to send goes out while it
  stops.
- **A slow attachment no longer holds up the group.** A file now downloads while the bot goes on
  with everything else. Only the messages sent after it in the same topic wait for it. A download
  stops when Telegram has sent nothing for half a minute, and the bot says so.
- **The bot keeps to Telegram's pace, and no reply is dropped.** The bot posts at most one message
  a second and 20 a minute in the group. When Telegram asks it to slow down, it waits as long as
  Telegram says, then sends the message. Replies, questions, approvals and files go ahead of
  verbose tool lines, and the lines that wait arrive together in one message
  ([Telegram](/docs/telegram/)).

### Tools

- **A page fetched with a key no longer goes to Firecrawl.** `web_fetch` with headers sometimes
  got back a sign-in or error page. Its address then went to Firecrawl, which fetched the page
  again without the key: Firecrawl learned the address, and a credit was spent on a page nobody
  could read. A fetch with headers now never falls back to Firecrawl.
- **`deliver_file` sends the files Bazilion's own tools saved:** a page saved as a PDF, a
  download, a long page, or a file an MCP tool returned. It takes them by the path the Agent was
  given, in the uploads as in the workspace.
- **A ChatGPT sign-in server that does not answer no longer holds up every ChatGPT call.** Each
  call stops waiting when it is stopped or reaches its own deadline. A token refresh left without
  an answer for 45 seconds ends with an error.
- **An Agent's tabs in your Chrome stay open beside its own browser.** Moving between the two
  closes neither. `BAZILION_BROWSER_MAX_SESSIONS` counts only the browsers Bazilion runs.
- **A pop-up whose page closed at once stays with the helper that opened it**, and closes with
  the helper's tabs (the limit noted in 0.78.0).

### Limits

- Telegram's pace does not cover the bot's answers to commands, the topics it creates or its 👀
  reactions.
- To send only the messages that follow, the server still reads the whole conversation file.
  The Agent tab still reads its full lists to count them. Both are planned for 0.81.0.

## Bazilion 0.79.0

Published **2026-12-04**. **Developer tools** show how a conversation reaches the model: each request
a turn sends, how much of it the provider read from its prompt cache, and where a request started
differently from the one before, which is where the cache stops helping. And the bar above a
conversation no longer breaks in a narrow column. The embedded Pi engine stays at 1.7.0, and the
database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.79.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.79.0`. Nothing to change: Developer tools stay off until you turn
them on. The schema does not change, so 0.78.0 still opens a home that 0.79.0 has run.

### Added

- **[Developer tools](/docs/developer-tools/): the requests sent to the model.** Turn on **Record
  requests to the model** under **Setup → System** (`BAZILION_RECORD_REQUESTS`), and **Requests
  to the model** in a conversation's menu shows:
  - one bar per request, its prompt tokens split into those read from the cache and those
    processed, with a mark where the start changed;
  - the list, with each request's model, tokens, times and how it started (`Same start`, or
    `Changed at tools › schedule_add › description` with how much of the prompt was kept);
  - one request in detail: its tools, system prompt, messages and settings with their sizes,
    what changed since the request before, and the body as sent, to copy or download.

  `bazilion conversation requests list|show|rm` show and delete the same from a terminal.
  Recording is off by default, since it keeps about as much again as the conversations; keys and
  tokens Bazilion knows are left out of what it keeps, and backups leave the requests out.

![Dev's requests to the model: five bars, the fourth processed almost whole after Dev's SOUL.md changed.](/screenshots/requests.webp)

### Fixed

- **The bar above a conversation no longer breaks in a narrow column.** Beside the list and the
  side panel, a long Agent or Team name squeezed the Team to an empty pill, cut the model and
  the conversation's title to a letter or two, and pushed the side-panel button out of the bar.
  What does not fit on the bar's line now goes to the next: the Agent and its Team, the model,
  then the conversation menu with the panel button, none of them cut.

### Limits

- Not recorded: the summaries made when a conversation is compacted, a command review's verdict,
  and the requests of image, video, speech and search tools.
- How much of a changed start was kept is an estimate in characters, not the provider's tokens;
  on a local server whose chat template orders the prompt otherwise, the place found is a guess.

## Bazilion 0.78.0

Published **2026-12-04**. A conversation starts the same way every turn, so the model provider's
prompt cache holds: before, the tools held the current minute, and each turn processed the whole
conversation again, about 70 seconds a turn at 50–70k tokens on llama.cpp and the full input price
on cloud providers ([#178](https://github.com/rullopat/bazilion/issues/178)). And what a review of
the web UI and the tools before 1.0 found, fixed. The embedded Pi engine stays at 1.7.0, and the
database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.78.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.78.0`. The first turn of each conversation after the update reads
the whole conversation once more; the turns after it are read from the provider's cache. The
schema does not change, so 0.77.0 still opens a home that 0.78.0 has run.

### Tools

- **The prompt cache holds.** Each message tells the Agent when it was sent
  (`[Sent Fri 2026-12-04 14:05]`), on this computer's clock, and messages from other Agents
  waiting unread are told with the turn's message, instead of in the tools and the system prompt.
  Every turn of an Agent gets the same tools: where nobody can answer, `ask_user` and
  `secret_request` say so, and `agent_create` refuses in a turn you did not start
  ([questions](/docs/questions/)).
- **Helpers that browse at the same time each work in tabs of their own.** Before, they shared
  one tab and one snapshot inside their Agent's browser, so one helper could read or click
  another's page. Now each one's tabs, snapshot, console, requests and downloads are its own, one
  helper's long wait holds up no other, and a helper's tabs close when it ends
  ([helpers](/docs/tools/#helpers)).
- **Videos and sounds survive a network blip.** A status check or download that fails on the
  network, or gets a 429 or 5xx, is asked again, so a job you pay for is no longer reported as
  failed while the provider goes on making it. When Bazilion stops, the jobs stop, and at the next
  start the Agent is told. An update waits for media being made, as it waits for turns.
- **MCP tools that send or change things ask first** for many more verbs: push, deploy, execute,
  run, pay, order, book, approve, close, comment, click, type, fill, navigate, kill and others,
  and a name that joins two actions (`search_and_replace`) asks when either does. Read-only names
  such as `get_type` or `list_order_items` still run without asking
  ([tools that ask first](/docs/tools/#tools-that-ask-first)).
- **When Bazilion stops, the Agents' tabs in your Chrome stay open**, those of a call or a helper
  it stopped too. Stopping a conversation's or an Agent's session still closes its tabs.
- **The browser status speaks to you:** once the extension has connected, a lost connection says
  "Chrome is not open, or the extension is reconnecting" instead of the install steps.

### Web UI

- **The window meter is never cut:** it sits under the message box, at the right, whole at every
  width, phones included.
- **Teams can be renamed**, in the Team's settings or with `bazilion team edit <team> --name
  <name>`. **Use template** asks the new Team's name and ID, as **Create a Team** does, and
  `bazilion team-template spawn` takes `--name`. Team names are unique whatever their case.
- **The conversation menu shows every conversation:** **Show older** adds the next ones. `/new`
  starts a new conversation and keeps what you typed after it in the message box; `/compact`
  compacts in place, and what you type after it says what the summary keeps
  ([conversations](/docs/conversations/)).
- **Download backup encrypts** to the age recipient saved under **Setup → System**, when there
  is one ([backup](/docs/backup-recovery/)).
- **Team templates can be exported and imported** from **Manage → Team templates**, as the same
  file `bazilion team-template export|import` writes and reads.
- First run says when it could not make your first Agent, with **Try again**. Manage → Agents
  keeps your order. The Team template map is drawn as a Team's Connections map is, **Map /
  Table** for both. Attention kinds have one name each, and token counts are written one way
  everywhere (`24k`, `1M`).

### Limits

- A pop-up whose opener closed first (a sign-in flow, for example) in the Agent's own browser
  goes to the Agent's own tabs, not the helper's. In your Chrome such a tab is never an Agent's.

## Bazilion 0.77.0

Published **2026-12-04**. Bazilion settles the names 1.0 will keep: every command, flag, setting and
value that meant two things, or kept an old name, now says one thing, and the CLI refuses a flag a
command does not take. Your scripts need changing once; your home moves by itself. An update no
longer waits forever while Bazilion's extension is connected. The embedded Pi engine stays at
1.7.0; the database moves to schema 13. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.77.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.77.0`. The update from 0.76.0 still runs that release's code: if
**Updating…** stays for more than a few minutes while Bazilion's extension is connected, reload the
extension at `chrome://extensions`, and the update goes on. The database is upgraded when 0.77.0
first starts, with a copy from before kept in `upgrades/`; 0.76.0 refuses a home that 0.77.0 has
run, so going back means putting that copy in place
([upgrading](/docs/getting-started/#upgrade)). Then change your scripts and your environment
once:

| Before | Now |
| --- | --- |
| `bazilion agent delete <id>` | `bazilion agent rm <id>` |
| `bazilion agent-template delete <id>` | `bazilion agent-template rm <id>` |
| `bazilion agent-template update <id> …` | `bazilion agent-template edit <id> …` |
| `bazilion agent-template edit <id> --file IDENTITY.md` | `bazilion agent-template file edit <id> IDENTITY.md` |
| `bazilion agent chat-compact <id> --force` | `bazilion agent chat-compact <id> --yes` |
| `bazilion agent skill add <id> <skill> --allow-warnings` | `bazilion agent skill add <id> <skill> --force` |
| `bazilion agent secret set <id> <NAME> --from-file <path>` | `… --file <path>` |
| `bazilion team-template spawn … --user-md-file <path>` | `… --about-you-file <path>` |
| `bazilion serve --port <n> --host <h>` | `bazilion serve --daemon-port <n> --daemon-host <h>` |
| `bazilion mcp add … --args "-y server"` | `bazilion mcp add … --arg -y --arg server` |
| `bazilion result archive --team <t> --output f.zip` | `bazilion result download --team <t> --output f.zip` |
| `bazilion inbox read <id>` | `bazilion inbox mark-read <id>` |
| `bazilion inbox exchanges <team>`, `inbox stop <id>` | `bazilion team exchange list <team>`, `team exchange stop <id>` |
| `bazilion memory read <team> <note>` | `bazilion memory show <team> <note>` |
| `bazilion queue remove <agent> <id>` | `bazilion queue rm <agent> <id>` |
| `bazilion provider models-set <name> <list>` | `bazilion provider models <name> <list>` |
| `bazilion notification settings`, `notification configure …` | `bazilion telegram notices show`, `telegram notices set …` |
| `bazilion notification devices`, `notification remove-device <id>` | `bazilion notification device list`, `notification device rm <id>` |
| `bazilion approval rules`, `approval rm <id>` | `bazilion approval rule list`, `approval rule rm <id>` |
| `bazilion login --clear` | `bazilion logout` |
| `BAZILION_BROWSER_ATTACH=true` / `false` | `BAZILION_BROWSER=chrome` / `own` |
| `BAZILION_WEB_SEARCH_ROUTE` | `BAZILION_WEB_SEARCH` |
| `BAZILION_BASH_APPROVAL=dangerous` | `BAZILION_BASH_APPROVAL=ask` |
| Attention kinds `trigger_failure`, `agent_loop_break` | `schedule_failure`, `exchange_stopped` |

The settings your home stores (Setup, `bazilion config set`), the Attention items you
acknowledged and the kinds Telegram notifies you of move to the new names by themselves. A
setting in the daemon's own environment does not: change it where you set it.

### Changed

- **A flag a command does not take is refused**, with exit status 2, as are a flag left without
  its value, words beyond a command's arguments, an unknown command and a missing argument.
  Before, `agent list --json` printed a table, a typo such as `--no-notfy` was dropped without a
  word, and `memory write t k We launch` stored "We" ([compatibility](/docs/compatibility/)).
- **A command that deletes for good asks first** on a terminal, and `--yes` skips the question.
  Without a terminal it is refused unless `--yes` is given, so a script says so and nothing waits
  for an answer. `--force` now only
  overrides a safety check, such as a skill's scan findings. `attention acknowledge` needs no
  `--yes` any more.
- **Keys stay off the command line:** `bazilion login` asks for the token, `mcp add|set --env
  NAME` for the variable's value and `mcp add --ask-token` for the bearer token, without
  showing them.
- MCP commands take a server's name; `--agent` takes an id, a prefix or a name everywhere;
  `mcp show` and `result show` print text, JSON with `--json`; `update --json` goes with
  `--check` only; a piped `agent chat` exits non-zero when one of its lines failed.
- A Team template file (`team-template export` and `import`) says `aboutYou`, and each slot's
  `agentTemplate`; a file exported before 0.77.0 is refused with what to rename in it.
- In the HTTP API and `--json`, a saved result's `sessionId` is `conversationId`, and its
  `imageModel` is `model`.

### Fixed

- **An update could wait forever** while Bazilion's extension was connected to your Chrome: the
  extension connected again while Bazilion was stopping, and held it open. A stopping Bazilion
  now ends every connection, and takes none from the extension.

## Bazilion 0.76.0

Published **2026-12-03**. A new guide, [Compatibility](/docs/compatibility/), says what every 1.x
release will keep working, from 1.0: your home, the CLI's commands and flags, setting names and
values, the files Agents read and write, backups, Linux and macOS. And the fixes a review of the
whole application before 1.0 found: long conversations full of pictures, backups that could not
be restored, a start refused after a crash, replies between Agents in the wrong conversation. The
embedded Pi engine stays at 1.7.0; the database moves to schema 12. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.76.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.76.0`. The database gains one column, with a copy from before kept
in `upgrades/`; 0.75.1 refuses a home that 0.76.0 has run, so going back means putting that copy
in place ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **[Compatibility](/docs/compatibility/).** From 1.0, a change that would break your home, a
  command or flag, a setting, the files Agents read and write, or a backup waits for 2.0. The
  HTTP API and the `--json` output of commands may change in any release.
- **One topic, many conversations** in the Telegram guide: the topic follows the Agent's active
  conversation, and shows its replies from every conversation
  ([Telegram](/docs/telegram/#one-topic-many-conversations)).

### Fixed

- **Long conversations with pictures.** Each turn's last message carried every picture of the
  whole conversation: past 40 MB every turn of it was reported as failed, and past 64 MB it
  could not be opened. A conversation now says where each picture is, and the page loads each
  one when it comes into view, whatever the conversation's size.
- **Backups that could not be restored.** Restore refused a symbolic link pointing outside the
  home, such as the one in any Python environment an Agent made, and hard links. It now keeps
  both as they were, and still never writes through a link. `backup restore --force` refuses a
  folder that is not a Bazilion home instead of deleting it
  ([restore](/docs/backup-recovery/#restore)).
- **Bazilion refusing to start after a crash** whose `daemon.pid` named a process number another
  program had taken since. Closing the terminal that runs `bazilion dashboard` or
  `bazilion serve` now stops Bazilion cleanly.
- **A reply between Agents is handled in the conversation that asked**, also when you have moved
  to another one since ([conversations](/docs/conversations/)). Messages an Agent was handling
  when Bazilion stopped are delivered again at the next start instead of being lost.
- **The CLI sends your token only to the Bazilion of its home**, on the port that Bazilion says
  it listens on, never to whatever answers on its usual port while it is stopped.
- **An Agent's tabs never open Bazilion's own pages**, even with private addresses allowed: in
  your Chrome they are signed in as you ([security](/docs/security/)).
- Archiving, deleting or moving a busy Agent is refused before its helpers are stopped; a
  helper's conversation cannot be continued while the helper still works in it; an archived
  Agent runs no turn, also through `bazilion agent chat`; a schedule whose conversation can no
  longer be read runs in the active one instead of never.
- An unreadable `update.json` keeps the release from before an update, and the file is written
  so that a power cut leaves it whole. The message for a database Bazilion does not know no
  longer suggests a reset.

### Changed

- `bazilion config set NAME` and `bazilion telegram config set --chat <id>` ask for a value left
  out without showing it, so that a key need not be on the command line
  ([settings](/docs/configuration/#settings-and-secrets)).
- An Agent's secret cannot be named after a trust, proxy or Docker setting
  (`NODE_TLS_REJECT_UNAUTHORIZED`, `HTTP_PROXY`, `DOCKER_HOST` and their kind): one stored that
  way before stays listed, to be removed, and reaches no command
  ([secrets](/docs/questions/#secrets-an-agent-asks-for)).
- A browser that signs in again (each start of `bazilion dashboard`, `bazilion open`, the
  Bazilion app) ends the session it had, so **Browser sessions** on **Setup → Access** lists one
  per browser; the times there are in your time zone.

### Limits

- The one-time code of a sign-in link is on the command line of the program that opens your
  browser, which other users of the computer can read. It works once, for two minutes, and your
  browser uses it at once; a later release keeps it off the command line.
- Your browser sends Bazilion's session cookie to any page on 127.0.0.1, whatever its port: on a
  computer you share, open no page there you do not know ([security](/docs/security/)).
