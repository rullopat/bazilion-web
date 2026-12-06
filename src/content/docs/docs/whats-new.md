---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.81.0 bundles Pi 1.8.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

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

## Bazilion 0.75.1

Published **2026-12-03**. Bazilion's extension for Chrome is suggested where you need it: at the
end of first run, and in the conversation when an Agent is asked to use your Chrome before it is
added. It has Baziu for its icon. The embedded Pi engine stays at 1.7.0, and the database at
schema 11. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.75.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.75.1`. Going back to 0.75.0 needs nothing.

### Added

- **At the end of first run,** below **Start chatting**, the extension's card as on
  **Setup → Tools**: the folder with a button to copy it, the three steps, and whether Chrome is
  connected. It is optional ([your Chrome](/docs/getting-started/#your-chrome-if-you-like)).
  `bazilion provider connect` mentions `bazilion chrome-extension` on a new installation.
- **Baziu for its icon,** at `chrome://extensions` and in Chrome's extensions menu, instead of a
  grey "B".

### Changed

- An Agent asked to use your Chrome while the extension is not connected no longer asks you to
  allow a move that cannot work: it tells you the steps in the conversation, with the folder.
- The steps say to leave **Developer mode** on: with it off, Chrome's Safety check lists the
  extension as one it cannot verify and suggests removing it.

### Limits

- Chrome takes the new icon at its next start, or at once with a reload of the extension at
  `chrome://extensions`.

## Bazilion 0.75.0

Published **2026-12-03**. Agents work in your Chrome through an extension of Bazilion's own: Chrome
asks you once, when you add it, and never again, not after Bazilion updates or restarts, nor after
Chrome or the computer does. Agents' tabs go into a tab group of their own. The embedded Pi engine
stays at 1.7.0, and the database at schema 11. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.75.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.75.0`. If Agents work in your Chrome, add the extension once (below):
until you do, an Agent asked to use your Chrome says the extension is not connected. Going back to
0.74.0 needs nothing.

### Added

- **Bazilion's extension for Chrome.** Chrome asked to allow every new connection made through its
  remote-debugging switch, and kept no answer. Bazilion now writes an extension into its home, in
  `chrome-extension/`: in Chrome, open `chrome://extensions`, turn on **Developer mode**, choose
  **Load unpacked** and pick that folder. It connects by itself whenever Bazilion and Chrome both
  run ([your running browser](/docs/tools/#your-running-browser)).
- **Where it stands:** a new card under **Browser** on **Setup → Tools** shows the folder with a
  button to copy it, the steps, and whether Chrome is connected; so do `bazilion chrome-extension`
  and `bazilion doctor`.
- **To your Bazilion only.** Beside the extension Bazilion writes a key that only your home holds,
  and each side proves it holds that key before anything else is said: no other program on the
  computer can drive your Chrome through it. Chrome's remote-debugging switch is no longer needed.
- **Only the Agents' tabs.** An Agent sees and drives only the tabs it opens and the tabs those
  open, and Bazilion no longer even sees yours. When Bazilion stops, the Agents' tabs stay open,
  as yours.
- **In a tab group,** "Bazilion", or one per Team with **A group per Team**
  (`BAZILION_BROWSER_TAB_GROUPS=team`), each in a colour of its own.

### Changed

- Bazilion no longer finds your Chrome through its remote-debugging switch: it is reached through
  the extension. A browser you start with a debugging port of its own is still reached through
  `BAZILION_BROWSER_ATTACH_URL`.

### Limits

- Chrome lets no extension open a `data:` address as a page, so an Agent cannot open one in your
  Chrome.
- Chrome does not say which tab started a download: a download of yours from the same address,
  started within moments of an Agent's, is taken for the Agent's and refused.
- A release that changes the extension writes it into the folder, and Chrome takes it at its next
  start; until then the card asks you to reload it at `chrome://extensions`. One Chrome is
  connected at a time.

## Bazilion 0.74.0

Published **2026-12-02**. Bazilion settles its names before 1.0: commands, flags, environment
variables and settings now say what the web UI says. The dark theme is lighter, and scrollbars
take Bazilion's colours. A menu no longer takes the focus from Jump to. The embedded Pi engine
stays at 1.7.0; the database moves to schema 11, which renames the settings it stores. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.74.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.74.0`. Then change your scripts and your environment once:

| Before | Now |
| --- | --- |
| `bazilion profile …` | `bazilion agent-template …` |
| `bazilion agent spawn --profile <id>` | `bazilion agent spawn --template <id>` |
| `bazilion trigger …` | `bazilion schedule …` |
| `bazilion team user-md show\|set\|clear <team>` | `bazilion team about-you show\|set\|clear <team>` |
| `bazilion team about-you <team> [on\|off]` | `bazilion team about-you read <team> [on\|off]` |
| `bazilion auth openai login\|logout\|status` | `bazilion provider chatgpt login\|logout\|status` |
| `HOST`, `PORT` (the daemon) | `BAZILION_DAEMON_HOST`, `BAZILION_DAEMON_PORT` |
| `WEB_HOST`, `WEB_PORT` (the web server) | `BAZILION_HOST`, `BAZILION_PORT` |
| `BROWSER_*` | `BAZILION_BROWSER_*` |
| `BACKUP_DIR`, `BACKUP_SCHEDULE`, `BACKUP_KEEP`, `BACKUP_RECIPIENT` | `BAZILION_BACKUP_…` |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | `BAZILION_TELEGRAM_BOT_TOKEN`, `BAZILION_TELEGRAM_CHAT_ID` |

The settings your home stores (Setup, `bazilion config set`) move to their new names by
themselves, with their values. `bazilion dashboard`, the Bazilion app and the Linux service set
the port variables from their flags, so they need nothing. A setting you put in the environment
under an old name is no longer read: give it its new name.

### Changed

- **Names, once, before 1.0.** A `PORT` or `HOST` exported in your shell for another project
  moved `bazilion serve` there, and a `TELEGRAM_BOT_TOKEN` set for another bot replaced
  Bazilion's. The CLI's words now follow the web UI's: **Agent templates**, **Schedules**,
  **About you in this Team** with its **Read About you** switch, and ChatGPT under the providers.
  A Telegram bot token left under its old name is still kept from the Agents' commands.
- **A lighter dark theme.** The dark theme was nearly black: the page, the cards and the lists
  are now a lighter, warm dark grey-brown that sets them apart from each other, and every text
  keeps the contrast WCAG AA asks for ([web interface](/docs/web-interface/)).
- **Scrollbars in Bazilion's colours,** in both themes (in Chrome, Edge and Firefox), instead of
  the browser's grey, which was light in the dark theme. The browser also draws its own controls
  dark in the dark theme, Safari's scrollbars among them.

### Fixed

- **A menu took the focus from Jump to.** Picking from a menu (the person menu, a row's
  **More**, the conversations, **New**, an Agent's or a Team's) and pressing ⌘K at once could
  leave Jump to open without the focus. The menu now leaves it with a dialog that has it, as the
  lists already did.
- **A change from the CLI or another tab could go unseen.** Bazilion looked for such changes once
  a second, so a Team moved and moved back within that second left an open page showing the order
  in between. Every change made through Bazilion now tells the open pages straight away.

### Limits

- Old names give no hint: `bazilion trigger` is an unknown command, and a variable under an old
  name is quietly not read.
- Only the CLI and the environment changed. The HTTP API keeps its paths (`/api/profiles`,
  `/api/triggers`), and Agents keep their tools (`schedule_add`, `user_md_write`).
- The database moves to schema 11, with a copy from before in `upgrades/`. 0.73.0 refuses the
  upgraded home untouched; to go back, put that copy back.

## Bazilion 0.73.0

Published **2026-12-02**. Bazilion moves to ports of its own: the web UI to `127.0.0.1:22945` and
the daemon to `127.0.0.1:22946`. Tapping a schedule's notification now opens the conversation the
run wrote in. The embedded Pi engine stays at 1.7.0, and the database is unchanged. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.73.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.73.0`. Then move to the new ports:

- **`bazilion dashboard` in a terminal:** stop it and start it again. Until then the new release
  goes on running on 4322 and 4321.
- **The Bazilion app on a Mac:** `bazilion app install`, or the installer again. **The Linux
  service:** `bazilion service install`.
- Open Bazilion at `http://127.0.0.1:22945`; bookmarks of `:4322` stop working.
- **Tailscale Serve still points at 4322:** run its command again with the new port, as
  **Setup → Access** shows it ([private access](/docs/private-access/#set-up)). Your phone keeps
  its address and its notifications.
- **Notifications in this computer's browser** were turned on at the old address, and tapping one
  opens it: turn them on again at the new one under **Setup → Access**, which replaces the old.

### Changed

- **Ports of its own.** Bazilion used 4322 and 4321, which Astro's dev server takes by itself, so
  working on a website could collide with it. The new ports are away from what developer tools
  and local AI tools take. Ports you chose with `--port` and `--daemon-port` are kept, and an app
  or a service on the defaults follows them from now on
  ([install with npm](/docs/getting-started/#install-with-npm)).
- **The CLI finds Bazilion on whatever port it runs,** without `BAZILION_SERVER`: the daemon
  writes its port in `daemon.port`, beside its pidfile.

### Fixed

- **Tapping a schedule's notification opened the wrong conversation.** A schedule runs in the
  conversation it was set in; when the Agent had moved on to another one since, the notification
  opened that other one, without the run's reply. It now opens the conversation the run wrote in:
  as the chat when the Agent is in it, to read when it is not.

### Limits

- Updating does not move the app or the Linux service by itself: installing them again does, and
  says so.
- A notification names the conversation the Agent was in when the run ended: start another one
  before tapping it, and it opens the new one.
- `bazilion open` without an app or a service looks at the default port, so until a terminal
  dashboard has been started again it says Bazilion is not running there.
- Installing the app or the service while a `bazilion dashboard` of the same home runs on the old
  ports waits two minutes and says Bazilion did not start: stop that one first.
