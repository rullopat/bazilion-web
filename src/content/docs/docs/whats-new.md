---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.97.2 bundles Pi 1.10.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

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
  one, it sets it. Tried 5 times per task on a local Qwen 4 model, with 0.97.1 and with this
  release: "every Monday I need a summary…" went from 4 schedules added unasked to none, each
  run offering one instead, and "set it up so that every Monday at 9…" added one every time with
  both.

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
  skill**. Tried 5 times per task on a local Qwen 4 model, with 0.97.0 and with this release: a
  weekly orders report went from 2 to 5 skills, meeting notes asked for twice from 0 to 3, a
  monthly invoice from 0 to 3, and a one-off question and a one-off photo rename stayed at none.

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

## Bazilion 0.94.1

Published **2026-12-15**. Two fixes to memory search in the fifth release candidate for 1.0: a
hit's excerpt is the note's text, never its front matter, and `bazilion memory status` says model
sizes as Setup does. The embedded Pi engine stays at 1.10.0 and the database schema at 18. See
the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.94.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.94.1`. The schema is the same as 0.94.0's, so 0.94.0 opens a home
0.94.1 has run. From a release before 0.94.0, the upgrade also does what
[0.94.0's](#bazilion-0940) does: the embedding model downloads by itself, and the schema goes
to 18.

### Fixed

- **A search hit's excerpt showed the note's front matter.** When what was found sat just under
  it, or a note was found by its meaning alone, the excerpt began with the front matter as
  written (`--- status: open ---`). It is now the note's text under its front matter, and the
  hit's line is that text's, where `memory_read` reads on. A note that holds nothing but front
  matter shows its fields alone.
- **`bazilion memory status` said model sizes in MiB** (318.1 MiB) where Setup says 334 MB. Both
  now count in thousands.

### Limits

- The limits of 0.94.0 hold; a hit found by meaning in a short note points at the first line of
  its text, under any front matter.

## Bazilion 0.94.0

Published **2026-12-15**. The fifth release candidate for 1.0: Team memory is searched by
meaning, so a note that says it in other words is found too, on a model that runs on your
computer. Agents also read part of a long note, a folder can say what it holds, and a search can
keep to the notes whose front matter matches. 1.0.0 ships the code of the last candidate once it
has proved itself on a real home. The database schema goes from 17 to 18, kept by the upgrade,
and Pi stays at 1.10.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.94.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.94.0`. After the upgrade Bazilion downloads the embedding model
(about 330 MB) into `models/` in its home, once and by itself; until it is there, notes are
found by their words, as before. Each Team's own search index gives way to one for the whole
home, made again from the notes. The schema is 18, so 0.93.0 refuses a home 0.94.0 has run: the
database from before is kept in `upgrades/` ([going back](/docs/getting-started/#upgrade)).

### Added

- **Memory searched by meaning.** Agents find the notes that say it in other words: "the train
  leaves on Friday" for "when do we travel". So do you, in a Team's memory and with
  `bazilion memory search`. **Setup → Tools → Memory search** chooses how: by their words, by
  meaning, or by meaning, reranked ([memory search](/docs/tools/#memory-search)). The model runs
  on your computer and the notes never leave it; under **Advanced** the card can name a
  provider's embedding model instead (OpenAI, Mistral, Ollama, LM Studio or llama.cpp).
- **Reranking where it fits.** By meaning, reranked adds two models (about 1.9 GB) that widen the
  question with other wordings and put what is found in order. The card says whether your
  computer has a graphics processor the models can use (Apple's Metal, CUDA or Vulkan): with one
  it offers **Turn on reranking**, a second or two a search; without one it says reranking would
  take tens of seconds. Models a search no longer uses stay until you **Remove them**
  (`bazilion memory remove-models`); **By their words** removes them all.
- **What a folder holds.** A folder of a Team's memory can say what it holds (`recipes/`: dishes
  we cooked and liked), and every search hit in it says so. Agents set it with `memory_folder`,
  you under **Folders** in the Team's memory, or with `bazilion memory folder set`.
- **Part of a long note.** A search hit says the line it was found on, and an Agent reads on from
  there (`memory_read` with `from_line` and `lines`) rather than the whole note.
- **Front matter filters.** A note can start with front matter (`status: open`), and a search can
  keep to the notes whose fields match: `where` for Agents,
  `bazilion memory search <team> "gate" --where status=open` for you.

### Limits

- A hit found by meaning points at the start of the part of the note the model read, which in a
  short note is its first line.
- On a computer without a graphics processor, a reranked search can take many seconds.
- Gemini's embedding models cannot be named: their answers leave out what qmd needs.

## Bazilion 0.93.0

Published **2026-12-14**. The fourth release candidate for 1.0, with what came up while using the
third: you read and edit an Agent's `SOUL.md` and `IDENTITY.md` from its side panel, Agents that
other Agents add have an identity of their own, memory search answers a question, and an action
that was alone in a menu is a button. 1.0.0 ships the code of the last candidate once it has
proved itself on a real home. The database schema stays at 17, and Pi at 1.10.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.93.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.93.0`. The schema is the same as 0.92.0's, so 0.92.0 opens a home
0.93.0 has run.

### Added

- **Soul and identity.** An Agent's side panel opens its `SOUL.md` (its role, personality and
  rules) and `IDENTITY.md` (its name, creature, vibe and emoji), one at a time, to read and edit.
  The Agent reads them at the start of every turn and changes them itself as it learns, so a
  save is refused when it changed the file since you opened it: you see its version and nothing
  it wrote is lost. From the CLI: `bazilion agent file show|set|edit <agent> [SOUL.md|IDENTITY.md]`.

### Changed

- **Add an Agent no longer asks "What is it for?",** and `bazilion agent spawn` no longer takes
  `--role`. Writing a role there also skipped the Agent's first conversation, the one that asks
  its name and look and about you. Tell a new Agent what it is for in a conversation, or write it
  in its `SOUL.md` under **Soul and identity**. An Agent that adds another still gives it its role.
- **An Agent added by another Agent has an identity.** `agent_create` asks for its emoji,
  creature and vibe, and Bazilion writes them into its `IDENTITY.md` with its name. Until now such
  Agents had none: no emoji, nothing under their name.
- **An action that was alone in a menu is a button:** **Unbind…** for a Telegram topic,
  **Remove** for a command rule and for a model in Chat, **Delete…** for a memory note,
  **Delete template…** on both template pages (greyed, with the reason under it, while Agents
  spawned from it remain), and **Delete…** beside **Restore** for an archived Agent with no other
  Team to move to.

### Fixed

- **Memory search found nothing for a question.** It found only the notes that held every word,
  so an Agent that searched "what did we decide about the launch date" was told there were no
  matches, and took it that nothing had been written down. Notes that hold every word still come
  first; then come those that hold some of them, the rarer words counting more. The search tool
  also tells Agents how it works: it called itself a substring search. The same search is in a
  Team's shared memory and in `bazilion memory search`. Searching by meaning comes in 0.94.0.
- **Agents spawned from a template saved from an Agent all called themselves by that Agent's
  name,** so teammates could not write to any of them by it. A new Agent now has its own name in
  its `IDENTITY.md`; the creature, vibe, emoji and avatar still come from the template.

## Bazilion 0.92.0

Published **2026-12-13**. The third release candidate for 1.0, with what came up while using the
second: a Team's memory is kept in Bazilion's home instead of the Team's folder, Agents' tabs no
longer pile up in your Chrome, an emoji an Agent gives itself shows at once, and Bazilion runs on
Pi 1.10.0. 1.0.0 ships the code of the last candidate once it has proved itself on a real home.
The database schema stays at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.92.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.92.0`. The schema is the same as 0.91.0's, so 0.91.0 opens a home
0.92.0 has run, but it finds no memory notes there: they are in the home's `memory/` folder.

### Changed

- **A Team's memory is kept in Bazilion's home** (`~/.bazilion/memory/<team>/`), no longer in a
  `memory/` folder in the Team's folder. For a Team linked to a project, that folder was inside
  the project: its Git repository took the notes and their search index along, and backups, which
  keep a linked Team as the link, held neither. Now every backup holds every Team's notes, a
  deleted Team takes its memory with it, and **Changes** shows a project's own `memory/` folder
  like any other. The first time 0.92.0 starts, it moves each Team's `memory/` folder into the
  home; Teams linked to one project each get its notes. A folder that holds other files too stays
  where it is: its notes are copied and the search index is removed. If your project's repository
  tracked `memory/`, commit its removal. From then on a `memory/` folder in a project is the
  project's own, and Bazilion leaves it alone. In the Docker sandbox, commands read the notes at
  `/memory` instead of `/workspace/memory`.
- **Pi 1.10.0 and qmd 2.9.0.** GPT-6.3 Astra can be chosen with ChatGPT and with OpenAI; it
  always thinks, so its reasoning level Off is taken as the lowest it allows. Memory search finds
  a note whose name holds spaces or `#` (before, such a note was listed but never found), and
  finds a number such as `2026.4.10`. Qwen Token Plan models with a thinking switch (Qwen 3.8,
  DeepSeek V4, Kimi K3.1) no longer think when their reasoning level is Off.
- **Connecting a provider ticks the model Pi itself uses by default for it,** and on a first run
  that model becomes the Default template's: GPT-6.2 Sol for ChatGPT and OpenAI, Claude Opus 5.5
  for Anthropic, Gemini 4 Argon for Google, Kimi K2.7 Code for OpenRouter, and one for each of the
  other hosted providers, which suggested none, so `bazilion provider connect` no longer needs
  `--models` for them. A second, cheaper model is no longer ticked: choose more on the same screen
  or with `--models`. Providers and models already connected keep the models they have.
- **Changes says which listed files show no content, and why** ("1 file has a name that looks
  like a credential: its content is not shown"), instead of "Not shown: 3 excluded" under three
  files it lists. `bazilion team review show` prints the same notes.
- **Bazilion's other dependencies are updated.** Skills imported from a zip are read with adm-zip
  0.6.1, which fixes CVE-2026-39244: an archive that declared a huge size could make Bazilion run
  out of memory.

### Fixed

- **Agents' tabs piled up in your Chrome.** Whenever Bazilion stopped or updated, or the
  extension lost it (after the computer slept, say), the extension let go of every Agent's tab
  and left it open, and nothing closed it later. Bazilion now closes them when it stops, and the
  extension closes the ones it held when it loses Bazilion, as an Agent's tabs already closed when
  it stopped working in them for a while. **Cancel** on Chrome's debugging bar still leaves the
  tabs open, as yours. The extension's part takes effect at Chrome's next start, or after
  reloading Bazilion's extension at `chrome://extensions`.
- **An emoji or picture an Agent gave itself showed only once another Agent was opened.** It now
  shows in the list and above its conversation within a second of the Agent writing its
  `IDENTITY.md`.
- **A conversation could slide up out of its frame,** out of reach until the page was reloaded,
  when something brought a reply's hidden label into view (a screen reader moving to a reply).
  The **Show them** button of an earlier part no longer moves under the pointer either.
- **Agents of one Team that first searched or wrote memory at the same moment could fail** with
  "database is locked" or "constraint failed". Bazilion now builds a Team's search index when it
  starts, before any turn runs.

### Limits

- The limits of 0.91.0 hold.
- Tabs left open before this release stay open until you close them: closing a Bazilion tab group
  closes all of its tabs. The update to 0.92.0 is made by 0.91.0, so tabs open at that moment
  stay too.
- Tabs Chrome brings back after it quits are not closed: Bazilion cannot tell them from yours.
- Going back to 0.91.0 leaves the notes in the home's `memory/`, where 0.91.0 does not look, and
  notes its Agents write then are not moved by a later update.

## Bazilion 0.91.0

Published **2026-12-10**. The second release candidate for 1.0, with what came up while using the
first: Bazilion runs on Pi 1.9.0, a Team opens from its name, and three fixes to the conversation
and a Team's page. From here to 1.0.0 only fixes come, each as the next candidate (0.91.1, …),
and 1.0.0 ships the code of the last one once it has proved itself on a real home. The database
schema stays at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.91.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.91.0`. The schema is the same as 0.90.0's, so 0.90.0 opens a home
0.91.0 has run.

### Changed

- **Pi 1.9.0.** Code Mode's description, which the model reads at every turn, is about a third as
  long: the tools a script can call are listed in the system prompt instead, and a script looks
  up a tool's signature before it first calls it. A tool's name written in another case or
  spelling calls that tool, rather than failing. When an MCP server started by a command ends on
  its own, the helper processes it started end with it.
- **A Team opens from its name in the list,** as an Agent opens from its own, and the arrow beside
  the name folds its Agents away and back. The side panel's icon, which at the end of a Team's
  line used to open the Team, now only shows or hides the panel: above a conversation, and at the
  top right of a Team's page. Opening a Team leaves the panel as it was. The Team's menu has
  **Team settings**, which opens its tab in the side panel.
- **A Team without Agents** says what a Team is for and offers **Add an Agent**; its Connections
  and Files wait until it has Agents, and the side panel shows no Agent tab while no Agent is
  open.

### Fixed

- **A long group of steps closed and opened again while an Agent worked through it.** It now
  stays open as long as the Agent is at it, and folds to its line once the Agent writes or the
  turn ends. Shorter groups and groups with a failed step stay open, as before.
- **A press on the timeline between its marks jumped.** It now takes the conversation there
  smoothly, as a press on a mark does; from the end of a conversation it goes at once, as a mark
  does.
- **On a Team's page, the ways to Connections and Files overlapped** beside the side panel, for a
  Team whose folder is no Git repository. They now fill the row, as many to a row as fit, and a
  name too long for its card is cut short within it.

### Limits

- The limits of [0.90.0](https://github.com/rullopat/bazilion/releases/tag/v0.90.0) hold.
- Pi 1.9.0 can sign in to Google's AI Ultra plan, but Bazilion does not offer that sign-in: it
  needs a Google sign-in client of Bazilion's own, approved by Google for the plan. The Gemini 4
  models are reachable with a Gemini API key.
