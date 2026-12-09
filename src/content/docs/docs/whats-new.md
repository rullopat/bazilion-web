---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.88.0 bundles Pi 1.8.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.88.0

Published **2026-12-09**. A file opens in a viewer as large as the window, with full screen and
zoom, and **Previous** and **Next** (or ← and →) go to the files around it: in a conversation, the
files it shows; in Files, the gallery as it is filtered. A Markdown file's switch says which way
it is shown. The embedded Pi engine stays at 1.8.0, and the database schema at 16. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.88.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.88.0`. The schema is the same as 0.87.0's, so 0.87.0 opens a home
0.88.0 has run.

### Added

- **A viewer that fills the screen**, with the file's name, kind and size, **Full screen** where
  the browser has one, **Download** and **Close**. Edge to edge on a phone. See
  [the viewer](/docs/results/#the-viewer).
- **From one file to the next**: **Previous** and **Next**, or ← and →, with where it is among
  them (`3 of 7`).
  - In a conversation, an earlier one too, the files it shows in order: delivered, sent, and
    named by a reply.
  - In Files, the gallery as it is filtered. **View** on the chosen file opens it, and **Close**
    leaves the choice on the file shown last.
  - A PDF keeps its own **Previous page** and **Next page**.
- **Zoom** for pictures (from fitted to the window), PDFs (from the width) and text (from its
  own size); the percentage puts it back.
- A delivered picture in the chat opens the viewer; its name leads to it under Files.
- The address names the file, so a link opens it and Back closes it. Focus comes back to the
  file shown last.

### Fixed

- A Markdown file's switch said **Source** whether it showed its preview or its source. It is
  **Preview | Source** now, with the one shown marked.

### Limits

- A delivered file that a reply also names is visited twice: once as its tile, once as the link.
- With two files side by side in Files, **View** opens one file, without Previous and Next.
- Video and sound do not zoom: their players have full screen of their own.
- The limits of 0.87.0 hold.

## Bazilion 0.87.0

Published **2026-12-09**. About you, a Team's notes, its memory notes, a skill's `SKILL.md` and an
Agent template's files are written in a Markdown editor: a toolbar, shortcuts, lists that go on,
Write, Split and Preview, and an outline of the headings. It edits the Markdown itself, so what is
saved is what you typed. The embedded Pi engine stays at 1.8.0, and the database schema at 16. See
the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.87.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.87.0`. The schema is the same as 0.86.0's, so 0.86.0 opens a home
0.87.0 has run.

### Added

- **A Markdown editor wherever Markdown is written**: About you, a Team's notes, its memory notes,
  a skill's `SKILL.md` and an Agent template's `SOUL.md`, `IDENTITY.md` and `BOOTSTRAP.md`.
  Headings, emphasis, links and code are marked as you type, and nothing is rewritten on the way.
  See [writing Markdown](/docs/web-interface/#writing-markdown).
  - A toolbar for headings, bold, italic, bulleted, numbered and check lists, links, quotes and
    code; a second press takes the marks off.
  - ⌘B, ⌘I, ⌘K for a link and ⌘F to find and replace. Enter goes on with a list; Tab puts an item
    under the one above it, Shift+Tab takes it back.
  - An address pasted over selected words links them.
  - **Write**, **Split** and **Preview**, drawn as chat messages are, and an outline of the
    headings to jump to. The editor grows with its text.
  - **Escape then Tab** leaves it; in a dialog the first Escape is the editor's.
- The editor's code is fetched only by a page that shows one.

### Fixed

- A page letting go of the live feed could put an error in the browser's console.

### Limits

- The chat's box, schedule prompts and mailbox messages stay plain boxes.
- Pictures cannot be pasted into a note.
- In the editor, ⌘K makes a link instead of opening Jump to.
- The limits of 0.86.0 hold.

## Bazilion 0.86.0

Published **2026-12-09**. Files show as what they are, in Files and in the chat: one viewer for
pictures and SVG, video and sound, PDF, Markdown, HTML and text. The files you send are tiles in
your message, and a path an Agent names in its reply opens that file. Saved results have no size
limit. The embedded Pi engine stays at 1.8.0. The database schema goes from 15 to 16, kept by the
upgrade. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.86.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.86.0`. The first start moves every saved result out of the database
into `results/` in the home, then compacts the database once: a home with many large results takes
a moment longer to start that once. The schema changes, so 0.85.0 refuses a home 0.86.0 has run:
to go back, put back the copy of the database the upgrade made, as
[going back](/docs/compatibility/#going-back) says. What changed since is lost.

### Added

- **One viewer for every file**, the same in Files and in the chat: a tile shows the file's face,
  and choosing it opens the viewer, with **Download**. Pictures, SVG included, as pictures (an
  SVG's scripts do not run); video and sound in a player, or a word that this browser cannot play
  the format; PDF pages drawn in the page, a tile showing the first and the viewer paging and
  zooming; Markdown rendered, with **Source**, a picture it names shown by its words rather than
  fetched; HTML in the sealed frame; text read a part at a time (**Show more**); anything else by
  its kind and size. See [the viewer](/docs/results/#the-viewer).
- **The files you send are tiles in your message**, with the same faces: they open in the viewer
  and download again, and **Edit** keeps them.
- **A path an Agent names in its reply** (`out/q3.csv`, a Markdown link, `/workspace/notes.md`) is a
  link that opens the file in the viewer, when it is a file of the Agent's workspace or uploads. A
  link that leads out of them is not followed.

### Changed

- **Saved results have no size limit.** They are files in the home (`results/`) instead of rows of
  the database, and `deliver_file` copies a file of any size a piece at a time: the limits of
  25 MiB a file and 1 GiB in all are gone. Backups hold the files, and `bazilion uninstall` removes
  them.
- **Download all** (`bazilion result download --team …`) takes up to 4 GiB, as much as a zip
  holds, instead of 512 MiB, and the CLI writes a download as it arrives.
- The `canvas` tool's SVG drawing is a picture in the chat, not a page.

### Limits

- Office documents, CSV as a table and highlighted code are not shown as such: they show as text
  or by their kind, with **Download**. The viewer does not edit.
- Telegram sends files as before, up to the 50 MB a bot may send.
- Video and sound play only in the formats the browser plays.
- The limits of 0.85.0 hold.

## Bazilion 0.85.0

Published **2026-12-08**. **Setup → Models** starts from what your Agents can do, one line per
ability, with each account and what it gives below; and a **fallback model** answers a reply the
provider refused, so a plan that runs out no longer stops your Agents. The embedded Pi engine stays
at 1.8.0. The database schema goes from 14 to 15, kept by the upgrade. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.85.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.85.0`. The schema changes, so 0.84.2 refuses a home 0.85.0 has
run: to go back, put back the copy of the database the upgrade made, as
[going back](/docs/compatibility/#going-back) says. What changed since is lost.

### Added

- **A fallback model.** When a provider refuses a reply for good (a usage limit, an outage, an
  expired sign-in), the fallback model answers that turn instead, once, and the next turn starts on
  the Agent's own model again. Choose one for every Agent under **Fallback** on **Setup → Models**
  (`bazilion config set BAZILION_FALLBACK_MODEL <provider:model>`), or per Agent under **Model** in
  its **Agent** tab (`bazilion agent edit <agent> --fallback-model <provider:model|off|"">`). The
  conversation says who did not reply, why, and who answered instead, and marks each reply the
  fallback wrote; when the fallback fails too, the failure names both. The terminal prints
  `[fallback: …]` and Telegram a line. See [the fallback model](/docs/configuration/#the-fallback-model).

### Changed

- **Setup → Models starts from what your Agents can do.** One line per ability (Chat, Fallback,
  Images, Video, Music and sound, Speech, Transcription, Command review) names the model that does
  it and its account. Chat and Fallback show how your Agents are spread over models, each count
  opening to their names; every other ability has a chooser, which connects a missing account and
  comes back with it chosen. **Accounts** lists each account with what it gives and its chat
  models inside it, with what each reads, its window and who runs on it. When abilities have no
  account, the page names the ones that would turn on the most.
- **Add a provider** says what each provider gives and narrows its list to the ones that give an
  ability; `bazilion provider list` has the same column.

### Limits

- The fallback is for chat replies: images, video, music, speech and transcription keep one model
  each, with no fallback.
- One fallback, tried once a turn: there is no list of fallbacks tried in turn.
- A fallback that reads text only answers without the pictures of the conversation.
- The limits of 0.84.2 hold, except that a refused reply can now be answered by another model.

## Bazilion 0.84.2

Published **2026-12-08**. A reply the model's provider refused says why: which provider and model
did not reply, and what the provider said, the same way for every provider. When ChatGPT's weekly
usage ran out, every reply had read only `This reply failed.` The embedded Pi engine stays at
1.8.0, and the database schema does not change. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.84.2).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.84.2`. Going back to 0.84.1 needs nothing.

### Fixed

- **A reply the provider refused says who did not reply and why.** A usage limit reached, a key
  refused, a provider that is down: the conversation said `This reply failed.` and nothing else
  once the turn was over, though the provider had said why. It now shows the provider and the
  model that did not reply, the provider's own words, and a link to choose another model for the
  Agent; send your message again to retry. Replies that failed before the upgrade show their
  reason too. The terminal, Telegram, your devices' notifications and a schedule's runs say it in
  one line: `ChatGPT (gpt-6.2-sol) did not reply: …`. What to do when a plan's usage runs out is
  in [Daily operations](/docs/operations/#a-reply-the-provider-refused).
- **A refusal the Agent got past by asking again is no longer reported as an error.** When a
  provider failed for a moment and the Agent's next attempt was answered, the chat and Telegram
  still showed the failure, and `bazilion agent chat` exited with 1. Now nothing is said of it.

### Limits

- The message is the provider's own: Bazilion does not reword it, and a provider that says
  nothing useful is shown as it is.
- Nothing switches to another model by itself when a limit is reached: you choose it.
- The limits of 0.84.1 hold.

## Bazilion 0.84.1

Published **2026-12-08**. Six fixes, found by a review of the last three releases: a turn stopped
while an Agent copies a large file for the browser stops at once and leaves nothing; Telegram's
commands that make or close a topic no longer hold up the bot; **Edit** is offered on your last
message again after a summary made in the middle of a turn; and `bazilion open` on Linux says
when no browser opened. The embedded Pi engine stays at 1.8.0, and the database schema does not
change. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.84.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.84.1`. Going back to 0.84.0 needs nothing.

### Fixed

- **A turn stopped while an Agent copies a large file for the browser stops at once, and leaves
  nothing of the copy.** `browser_upload` hands a page a copy of the file, and a video of several
  gigabytes takes a while to copy. The copy was made in one go, during which the turn heard
  nothing: **Stop** ended it by force after three seconds, and the half-made copy stayed in the
  home until Bazilion next started. The copy is now made a piece at a time, a stop ends it and
  removes it, and whatever a turn that was ended by force left behind is removed as soon as it
  is gone.
- **`/spawn`, `/spawn_team`, `/talk` and `/close` no longer hold up the bot while they wait for
  Telegram's pace.** Making or closing a topic waits for its place among what the bot sends to
  the group. While one of these commands waited, the bot took no other message and no tap on
  **Approve**: a Team of eight spawned into a busy group kept everything else waiting for tens of
  seconds. The bot now goes on with the next message, and the command is answered when its turn
  comes; one that fails then says why in the chat, and when only a new Agent's topic could not
  be made, that the Agent is there. See [Telegram](/docs/telegram/).
- **Edit is offered on your last message again when a summary kept a turn from its middle on.**
  A conversation opens at what its latest summary kept. When a long turn was summarized while it
  ran, that is the second half of the turn: the message that asked for it lay in the part before,
  and a page loaded afterwards offered no **Edit** for it until you had sent another message.
  The conversation now opens one part earlier in that case
  ([compact and context](/docs/conversations/#compact-and-context)). A turn summarized more than
  once while it ran opens at what the latest summary kept, as before.
- **An old conversation whose last message was saved without a time no longer comes back whole
  after your next message.** The page was sent the whole conversation at the end of the turn,
  every earlier part drawn at once, until it was reloaded.
- **What another source added to an open conversation could come in without its mark.** When the
  page's own messages changed in the instant it was asking for what had arrived, the new messages
  showed without "new".
- **`bazilion open` on a Linux computer without a browser says so, also when the daemon gave no
  sign-in link.** Without a link (a home whose `auth.json` cannot be read) it said "opened"
  whatever the command that opens a browser answered. The plain address now goes the same way as
  a link: a browser that asks for it, within two minutes, is what says it opened.

### Limits

- A conversation summarized in the middle of a turn shows one part more than what the summary
  kept. The Agent reads what it read before.
- A turn summarized more than once while it ran opens without your last message: **Edit** is
  offered again once you have sent another.
- The other limits of 0.84.0 hold.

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
