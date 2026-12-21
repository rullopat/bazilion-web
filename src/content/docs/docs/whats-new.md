---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.98.0 bundles Pi 1.10.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.98.0

Published **2026-12-21**. The ninth release candidate for 1.0: a local server's list of models is
read again when you ask, and multi-gufo, which runs chat, pictures, speech, transcription, video
and music models behind one address, is a provider of its own. The embedded Pi engine stays at
1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.98.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.98.0`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.6 open
a home 0.98.0 has run.

### Added

- **A local server's list of models, read again.** **Refresh** in the settings of LM Studio,
  Ollama, llama.cpp or multi-gufo, beside **Choose models**, and on its part of **Chat models**,
  asks the server again and keeps the ticks. Its settings then say what it lists that is not in
  Chat. A model in Chat that the server no longer lists stays there until you take it out, marked
  "No longer listed by the server", and `bazilion provider models <id>` marks it too. See
  [Chat models](/docs/configuration/#chat-models).
- **multi-gufo.** It runs Gufo's models behind llama-swap, and connects under **Add a provider**
  or **On this computer**. Bazilion goes by what its listing says each model makes: **Chat** offers
  its chat models, and **Images**, **Video**, **Music and sound**, **Speech** and
  **Transcription** each offer the models it lists for them, as `multi-gufo:<model>`. Memory
  search can use its embedding model. A tool says when the model it calls is still loading, and no
  request has a time limit of its own. See [multi-gufo](/docs/configuration/#multi-gufo).

### Fixed

- **A picture made in the background** now goes the way of a video or a sound: an update waits
  for it, stopping Bazilion ends it, and its Agent is told at the next start that it was not made.
- **A long recording was refused for a transcription model that states no limit.** Without Docker,
  a file over 25 MiB for Mistral's model was refused as "larger than the 0 MB … takes". It is now
  read whole, and the provider says if it is too large.

### Limits

- A multi-gufo video can be lost when llama-swap swaps its model out for another request while it
  renders; the Agent is told the job was not found. Gufo now says when a job runs, which a busy
  check proposed for llama-swap would read.
- Sound effects need a music model that makes them, and speech models that make a voice from words
  or a recording are not offered yet. multi-gufo's speech is WAV, which Telegram shows as a file.

## Bazilion 0.97.6

Published **2026-12-20**. One fix to the eighth release candidate for 1.0: while Telegram cannot
be reached, the log says why once, and when updates come again, instead of a line every few
seconds. The embedded Pi engine stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.6).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.6`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.5 open
a home 0.97.6 has run.

### Fixed

- **A Telegram outage filled the log.** While the network or Telegram was away, the bot logged
  every try, a dozen lines a minute, as `Network request for 'getUpdates' failed!`, which never
  said why. Now the log says the reason once (such as `getaddrinfo ENOTFOUND api.telegram.org`
  for no network, or `Telegram answered 502: Bad Gateway`), again only when it changes, and how
  long it lasted when updates come again. The bot token never shows in it. See
  [Telegram troubleshooting](/docs/telegram/#troubleshooting).

### Limits

- `bazilion telegram bot status` still shows the bare `Network request … failed!` while
  Telegram is away; the log has the reason.
- A local fallback model is not loaded for its window: if its server has not loaded it, it needs a
  window set by hand.

## Bazilion 0.97.5

Published **2026-12-20**. One addition to the eighth release candidate for 1.0: the commands and
MCP tool calls waiting for your approval are listed and answered from any terminal. The embedded
Pi engine stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.5).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.5`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.4 open
a home 0.97.5 has run.

### Added

- **Approvals from any terminal.** The CLI answered approvals only inside its own `agent chat`,
  so a follow-up queued from the CLI waited for the web UI or Telegram. Now:

  ```sh
  bazilion approval list [--agent <agent>] [--json]
  bazilion approval allow <id> [--always | --prefix "<words>"]
  bazilion approval deny <id>
  ```

  `list` shows what waits, of every Agent or of one: the first 8 characters of its id, the Agent,
  the command or the call, its risks and when it expires. `allow` and `deny` take the id or its
  beginning. `--always` does what **Always** does on the card and on Telegram: a rule for the
  beginning of a shell command, or an MCP tool that asks no more, for every Agent; `--prefix`
  keeps a rule for other words. See
  [dangerous-command approval](/docs/coding-environment/#dangerous-command-approval).

### Limits

- A command joined to another, and a request to use your Chrome, are allowed once only, as on the
  card.
- A local fallback model is not loaded for its window: if its server has not loaded it, it needs a
  window set by hand.

## Bazilion 0.97.4

Published **2026-12-19**. One fix to the eighth release candidate for 1.0: on a busy computer,
the Changes view no longer says a repository's layout is not supported. The embedded Pi engine
stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.4).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.4`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.3 open
a home 0.97.4 has run.

### Fixed

- **The Changes view could say "This repository layout is not supported (git_timeout)".**
  Reading a Team's repository had five seconds in all, two and a half of them to copy its Git
  metadata, and ran out on a busy computer, an Agent at work for instance. Now a
  [review](/docs/coding-review/) takes as long as the computer takes; one the page no longer waits
  for, because it moved on or was closed, is stopped, with its Git commands.

### Limits

- The review's size limits stay: 1 MiB of output per Git command, and 64 MiB in 16,384 entries
  for the copy of the Git metadata.

## Bazilion 0.97.3

Published **2026-12-19**. Fixes to the eighth release candidate for 1.0: a follow-up you queue
waits for your approval instead of refusing what needs it, and a model on llama.cpp, LM Studio or
Ollama gets its context window from its server, with nothing to set by hand. The embedded Pi
engine stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.3).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.3`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.2 open
a home 0.97.3 has run.

### Fixed

- **A queued follow-up refused everything that needed approval.** A follow-up queued in the web
  chat or the CLI had nobody to approve, so a command that needs approval, or an MCP tool that
  asks first, was refused at once. Now it [waits for you](/docs/follow-up-queue/), as in a chat:
  its card shows in the open conversation without a reload, and it is in Attention, on your
  devices, and in the Agent's Telegram topic after half a minute. The open conversation also shows
  the approvals of a turn started on Telegram, and drops a card once it is answered elsewhere or
  runs out.
- **A model on a local server needed its context window set by hand.** llama.cpp's model list
  gives only the context a model was trained with; Bazilion now reads the window each request gets
  from the server's properties, also on a server that runs several models. LM Studio and Ollama
  say the window only once the model is loaded, so a turn on a model they have not loaded yet has
  the server load it first, as the turn's own request would, and reads the window then; **Stop**
  ends the wait. **Setup → Models** loads nothing: such a model's row says its window comes from
  the server once a turn loads the model. See [Context windows](/docs/configuration/#context-windows).

### Limits

- A fallback model on a local server is not loaded for its window, so that it does not take the
  memory of the model in use: one its server has not loaded still needs a window set by hand.
- The CLI answers approvals only in its own `agent chat`: a follow-up queued from the CLI waits for
  an answer in the web chat, in Attention or on Telegram.

## Bazilion 0.97.2

Published **2026-12-19**. Fixes to the eighth release candidate for 1.0: an Agent answering a
Telegram message can get a command or an MCP tool approved in its topic, an MCP tool that asks
first can be allowed for good with **Always**, and an Agent offers a schedule instead of adding
one nobody asked for. The embedded Pi engine stays at 1.10.0 and the database schema at 18. See
the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.2).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.2`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.1 open
a home 0.97.2 has run.

### Added

- **Always allow this tool** for an [MCP tool that asks first](/docs/tools/#tools-that-ask-first):
  on the card in the chat, `a` in a terminal chat, and **Always allow …** on Telegram. It allows
  the call, and the tool asks no more, for every Agent, from its next call on, in the same turn
  too. It is the same as unticking the tool under **Setup → Tools**, where you tick it again to
  have it ask.

### Fixed

- **An Agent answering a Telegram message could not get anything approved.** A command that needs
  approval, or an MCP tool that asks first (sending mail, adding an event), was refused at once in
  such a turn, and the approval never reached the topic. Now it goes to the topic at once, with
  **Allow once**, **Deny** and **Always**; only you can answer it, as before.
- **Agents added schedules nobody asked for.** Told "every Monday I need…", an Agent sometimes
  set a weekly schedule on its own. Now it offers one and sets it once you say yes; asked for
  one, it sets it.

### Limits

- A follow-up queued in the web chat or the CLI still has nobody to approve: a command or tool
  that needs approval is refused there, and the Agent says so.
- Always for an MCP tool is for every Agent: the setting is the server's, not one Agent's.

## Bazilion 0.97.1

Published **2026-12-18**. One fix to the eighth release candidate for 1.0: Agents write skills on
their own for work that comes back, instead of almost only when asked. The embedded Pi engine
stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.1`. The schema is the same as 0.94.0's, so 0.94.0 to 0.97.0 open
a home 0.97.1 has run.

### Fixed

- **Agents almost never wrote a skill unless asked.** Their instructions allowed one only after
  trying more than one way, and when they expected to need it again, which one conversation
  rarely shows. Now an Agent takes it that work comes back unless it is plainly a one-off, and
  before it replies it writes down what it had to work out: where things are, which commands
  work, what counts, the calls it made. It writes one too when you ask for the same kind of task
  again, and rewrites one when you correct how it did it; the conversation shows **Wrote the
  skill**.

### Limits

- A conversation begun before the update goes on. With Claude and GPT models it keeps its old
  start, followed by the new one, until it is compacted.
- Told "every Monday I need…", an Agent sometimes adds a weekly schedule without asking, as
  0.97.0 did too; it shows under the Agent's schedules, where you can remove it.

## Bazilion 0.97.0

Published **2026-12-17**. The eighth release candidate for 1.0: with Claude and Kimi K3, a
conversation stays cached for an hour while you may still answer, and nothing an Agent is told
names your account on the computer. The embedded Pi engine stays at 1.10.0 and the database
schema at 18. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.97.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.97.0`. The schema is the same as 0.94.0's, so 0.94.0 to 0.96.0 open
a home 0.97.0 has run. On Windows, see
[install on Windows](/docs/getting-started/#install-on-windows-beta).

### Changed

- **Conversations stay cached for an hour.** Every reply sends the model the whole conversation,
  and what the provider still has of it costs a fraction. Claude, used with an API key, forgot it
  five minutes after each use, so an answer you took ten minutes to write paid for the whole
  conversation again. Bazilion now asks for an hour in the turns you start, and in other turns
  that come within an hour of the model's last answer, with Claude through Anthropic, Amazon
  Bedrock, OpenRouter, the Vercel and Cloudflare gateways or Radius, and with Kimi K3 through
  Moonshot AI. The hour costs more to write, which for Claude the first answer after such a pause
  pays back; a schedule that runs every few hours stays at five minutes.
- **Providers are told which conversation a request belongs to** where they ask for it: Moonshot
  AI, Kimi Coding, Together AI, Cerebras and the Vercel gateway. That helps them find what they
  keep of it. Other providers, and the ChatGPT sign-in, decide by themselves how long they keep a
  conversation.
- **No account name in what Agents are told.** The folders in an Agent's instructions were whole
  paths, such as `/home/you/.bazilion/teams/shop`, sent to the provider with every request; now
  they start with `~`. The file tools, files named in a reply, Changes and the check for dangerous
  commands, with the rules you saved for it, read such a path as the whole one. What a command
  prints, and where a file was saved, can still be a whole path.
- **`/context` counts everything a message sends**, each part once: every tool with its
  description, and the project's `AGENTS.md`.

### Fixed

- Holding the timeline's handle at the end of a conversation while a reply is written could
  leave you a little above the end, no longer following the reply.
- With the Vercel AI Gateway's optional address set as Setup shows it, every request failed.
- A file in a folder whose name starts with a dot, named in a reply, is shown as a file there.

### Limits

- A conversation begun before the update goes on. With Claude and GPT models it keeps its old
  start, followed by the new one: about 11,500 characters more per request until it is compacted.
  To have the new start sooner, send it a message and then type `/compact`, or start a new
  conversation.
- The hour was checked against stand-ins that answer as the providers document, not against the
  providers themselves. In [Developer tools](/docs/developer-tools/), a request to Claude after a
  pause shows the conversation read from the cache.

## Bazilion 0.96.0

Published **2026-12-17**. The seventh release candidate for 1.0: in a new conversation, each
request to a model is about a fifth shorter, and speaks of your Agent from its first word. Nothing
changes in what Agents can do. The embedded Pi engine stays at 1.10.0 and the database schema at
18. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.96.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.96.0`. The schema is the same as 0.94.0's, so 0.94.0 to 0.95.0 open
a home 0.96.0 has run. On Windows, see
[install on Windows](/docs/getting-started/#install-on-windows-beta).

### Changed

- **What an Agent is told is Bazilion's own.** Each request opened with the prompt of Pi, the
  engine Agents run on: "You are a coding assistant running inside pi", its rules, and where its
  documentation is. It now opens with what an Agent in Bazilion is, then its `SOUL.md`.
- **Browser tools wait until they are used.** A conversation starts with the ones that open a
  page, read it and switch between browsers; the first use of the browser brings the other
  seventeen for the rest of that conversation. An Agent that never browses no longer carries all
  twenty in every request. The browser is still on by default.
- **The first conversation ends whole.** Once its `BOOTSTRAP.md` is gone, nothing an Agent is told
  speaks of it.
- **`IDENTITY.md` is sent as far as it is filled in.** Fields still at their placeholders are left
  out, with the template's words on filling them in.

On a new home, what each request carries besides the conversation went from about 61,200
characters to 49,400 once an Agent's first conversation is over: about 3,000 tokens less each time
the model is asked. Once a conversation uses the browser, it is 57,700.

### Fixed

- With commands on the computer (not in Docker), a file named `.pi/SYSTEM.md` in a project a Team
  is linked to became the first words of its Agents' instructions. A repository's `.pi/` folder
  now changes nothing an Agent is told. A project's `AGENTS.md` is read as before.

### Limits

- A conversation begun before the update goes on, and one that used its browser keeps all its
  browser tools. With Claude and GPT models it keeps its old start, followed by the new one, so
  each of its requests carries about 14,000 characters more than before (about 24,000 if it first
  uses the browser after the update), until it is compacted. To have the short start sooner, send
  it a message and then type `/compact`, in that order, or start a new conversation.
- When the browser tools come, Anthropic's and OpenAI's current models keep what they have cached;
  others (Google's, Mistral's, local ones, and older ones of Anthropic's and OpenAI's) read the
  conversation anew once.

## Bazilion 0.95.0

Published **2026-12-16**. The sixth release candidate for 1.0, and its last feature: Bazilion runs
on Windows, in beta, installed with one line in PowerShell. Nothing changes on Linux and macOS.
The embedded Pi engine stays at 1.10.0 and the database schema at 18. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.95.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.95.0`. The schema is the same as 0.94.0's, so 0.94.0 and 0.94.1
open a home 0.95.0 has run. On Windows, see
[install on Windows](/docs/getting-started/#install-on-windows-beta).

### Added

- **Bazilion on Windows, in beta.** In PowerShell,
  `powershell -c "irm https://bazilion.com/install.ps1 | iex"` installs it with its own Node.js,
  checked against the checksums nodejs.org publishes, and asks for no administrator rights.
  **Bazilion** in the Start menu starts it in a window of its own and opens it in your browser,
  signed in. Agents run their commands, background jobs included, in Git for Windows' bash,
  which you install first. A Team, a skill or a memory note cannot take a name Windows keeps for
  itself (`con`, `nul`, a name ending in a dot), and a Team linked to a project folder is a
  junction there.

### Limits

- On Windows, Bazilion runs while its window is open, with no background service, and does not
  start when you log in. It says when a release is out; you update it by closing its window and
  running the line again.
- On Windows, commands run on the computer, as you: Docker is not offered there. The Changes view
  does not review changes yet, and a background job can be stopped but not sent Ctrl-C.
- On Windows, the browser is handed the one-time sign-in link as a command's argument, which
  other users of the computer could read while it works; on a shared computer, sign in with
  `bazilion token show-local`.
- The Windows beta is checked on GitHub's Windows runners only, and is outside the promise of
  [compatibility](/docs/compatibility/).
