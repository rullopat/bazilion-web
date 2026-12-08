---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.84.0 bundles Pi 1.8.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.84.0

Published **2026-12-08**. The timeline is the conversation's scroll bar, and the only one; a
connection can let an Agent only answer; and Agents upload files in the browser by themselves,
of any size, dropped too, in their own browser and in your Chrome. Four fixes in open pages. The
embedded Pi engine stays at 1.8.0; the database moves to schema 14. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.84.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.84.0`. The database is upgraded when 0.84.0 first starts, with a
copy from before kept in `upgrades/`; 0.83.1 refuses a home that 0.84.0 has run, so going back
means putting that copy in place ([upgrading](/docs/getting-started/#upgrade)). The connections
you have are unchanged: each allows any message, as before. Bazilion's extension for Chrome
needs no update. Reload a Bazilion page left open across the update.

### Added

- **A connection can let an Agent only answer.** Between two Agents a connection was for any
  message or absent, so an Agent that was asked something could either not answer at all or
  write whenever it liked. In the Connections view, select the pair or the Agent and tick
  **… only answers …** (or `bazilion team policy allow <team> <from> <to> --answers-only`): that
  Agent then writes to the other only in reply to a message the other sent it, once for each
  message, and never first. It holds in a Team where everyone can message everyone as well as
  in one set to Connections only, towards other Teams too, and Team templates keep it. Only
  what the other Agent sends from then on can be answered. Both Agents are told, a refused
  message says why, and the map shows such a connection with an open arrowhead. See
  [answers only](/docs/concepts/#answers-only).
- **Agents upload files in the browser by themselves.** A page that wanted a file (an
  attachment, a picture, a video, a document to import) needed you: an Agent could press the
  button, and the file dialog was yours to answer. With `browser_upload` an Agent gives the page
  files of its workspace or uploads, of any size: in a file field, in the file dialog a button
  opens, which is answered for it and never shows, or dropped on an area that takes files only
  when they are dragged onto it. A file dialog that an Agent's plain click opens is not shown
  either: the Agent is told to give the files itself. It works in an Agent's own browser and in
  [your Chrome](/docs/tools/#your-running-browser) through Bazilion's extension, which needs no
  update. The page gets a copy made at that moment, so nothing an Agent in the Docker sandbox
  puts in the file's place afterwards is sent instead. See
  [the managed browser](/docs/tools/#managed-browser).

### Changed

- **The timeline is the conversation's scroll bar, and the only one.** A conversation had two
  bars at its right: the browser's own, and the timeline, which looked like one and was not. The
  browser's is no longer drawn there, and the timeline does its work: the band for what is in
  view is a handle you drag, a press on the rail beside it brings the handle to the pointer, and
  the wheel scrolls the conversation over the rail too. A handle held still keeps the
  conversation still while a reply is written below. Pointing says what a mark is when the
  pointer is on it, and the handle is never shorter than a pointer can take. With **Timeline**
  switched off in the conversation menu, and on a phone, the conversation has the browser's bar
  as before. See [the web interface](/docs/web-interface/#live-and-notifications).

### Fixed

- **An open conversation could miss the last message of a turn started elsewhere** (from
  Telegram, a schedule, another Agent's message or the terminal): the reply showed only at the
  next change or after a reload.
- **A list changed elsewhere and changed back at once could stay as it was in between** on a
  page that had loaded it between the two changes, such as a Team moved and moved back.
- **A message sent in the instant after opening something in the conversation** (an Agent's
  steps, a summary) could stay below the view, with "1 new message" offered. What you send goes
  to the end, and you with it.
- **Choosing the mark of your latest message on the timeline no longer stops a conversation
  following its end.**

### Limits

- One answer for each message: an Agent that only answers and acknowledged a task cannot report
  on it later until it is written to again. Both Agents are told so. A message that was never
  answered can be answered at any later time.
- In your Chrome, a page is sent the files themselves when they come to less than 50 MB for one
  call. Larger files and dropped ones Chrome reads from a copy Bazilion keeps while it holds
  the tab: one the page has not sent when Bazilion stops or updates, or when you press
  **Cancel** on Chrome's bar, is given again. For those the extension must be allowed to read
  files (**Allow access to file URLs**, on unless you switched it off).
- A browser reached at a debugging address takes less than 50 MB for one call, and no drop.
- A file dialog that a page opens by itself, later than the Agent's click, still shows.
- The timeline has no control of its own for the keyboard: its marks do, and the keys scroll
  the conversation. Not tried with a finger on a tablet.
- Uploads were tried in a Chrome started for the tests, with the extension loaded, not on a
  real site.

## Bazilion 0.83.1

Published **2026-12-07**. Three fixes in the conversation: it stays at its end while a reply is
written, the round button that takes you back down shows as soon as you scroll up, and the line
that says the day stands above an Agent's steps. The embedded Pi engine stays at 1.8.0, and the
database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.83.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.83.1`. Going back to 0.83.0 needs nothing.

### Fixed

- **A conversation stays at its end while a reply is written, and lets you go up.** Since 0.80.0
  a reply's words are laid out a moment after the rest of the conversation is drawn. When a reply
  came in a few lines at a time, as it does from a fast model, the new lines came in below what
  had been the end, Bazilion took that for you scrolling up, and stopped following: you were left
  in the middle of the reply without having touched anything. The conversation now goes to its
  end whenever it gets longer while you are there. Nothing takes you back down while you scroll
  up, so you can leave the end while a reply is written. What you open yourself at the end (an
  Agent's steps, one step, a summary) stays where you opened it instead of being followed.
- **The round button that takes you back down a conversation shows as soon as you scroll up.**
  Since 0.82.0 it showed only once the end was more than a whole view away: in a window of
  ordinary height, going back a few messages never brought it up, and a conversation shorter
  than two views never showed it at all. It now shows as soon as the end is more than a couple
  of lines below you, and stays until you are back there or press it. See
  [the web interface](/docs/web-interface/#live-and-notifications).
- **The line that says the day stands above an Agent's steps.** Where a day started with the
  Agent at work, as a summarized conversation often does where it opens, the line stood under
  the first block of steps. This was a limit of 0.83.0.

### Limits

- A couple of lines above the end still count as the end: stop there, and what comes in next
  takes you to it.
- Steps of a turn that is still running have no time yet: a day that starts with them gets its
  line above them once the turn is over.
- The other limits of 0.83.0 hold.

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
