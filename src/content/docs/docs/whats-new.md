---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.108.1 bundles Pi 1.12.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.108.1

Published **2027-01-02**. A local model server that asks for an API key is connected from the
web form, and a chat model taken out of Chat is not in use at once. The database schema stays
at 24; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.108.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.108.1`. The database is not changed.

### Fixed

- **A server that asks for an API key is connected from its form** (#305). llama.cpp
  started with `--api-key`, or a llama-swap whose configuration lists API keys, lists nothing to
  a request without the key. The form left a key typed under **More settings** out of the
  request that reads the list, so the list stayed empty and **Connect** could not be pressed:
  the key had to be saved from a terminal first. The list is now read with the key as soon as
  it is typed, and nothing is saved until you connect.
- **A server that refuses its list is said to ask for a key.** It was said not to answer, with
  the advice to start it. The form now says that the server asks for an API key, or does not
  take the one it was sent, and shows the key's field. The server's page says the same after
  **Refresh**, and so does `bazilion provider models <id> --all`. A key saved under **Settings**
  on that page has the list asked for again.
- **A chat model taken out of Chat is not in use at once.** A connected server's page went by
  the list it read at the last **Refresh** for what is in Chat. A model taken out of Chat
  afterwards still counted as in use, and was not offered again until the next **Refresh**.
- **Refresh reads the page's own part too**, so a model added or taken out from a terminal
  while the page is open is counted as it is.

## Bazilion 0.108.0

Published **2027-01-02**. Connecting takes all of it. The form that connects a llama-swap
server of your own now has everything the server lists ticked: every chat model, and the
server's model for each line of Setup that has none. One connection, and your Agents make
pictures, speak, transcribe and search their memory by meaning with it. The database schema
stays at 24; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.108.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.108.0`. The database is not changed.

### The form has everything ticked

- **Every chat model** (#303). **Models your Agents can use** holds every name the server's
  list says is for chat: its chat models, the other names it gives them, and the names that
  stand for whichever of several is loaded. `chat` comes first: the test asks that one, so no
  other model is loaded to try the connection, and on a first run the Default template starts
  with it.
- **Every line that has no model.** Below is each line of **Setup → What Agents can do** that
  has no model yet and that the server has one for, with the model it gets: Images, Picture to
  SVG, Video, Music and sound, Transcription, Speech, Voice design, Voice cloning, Decisions,
  Moderation and Memory search.
- **The server's own name for the use.** A line gets the name the server's stack gives that use
  (`image`, `speech`, `transcribe`, `embed`), which follows whichever model the stack puts
  there. Where a server has no such name, the line gets the first model it lists for that use.
  A name counts only on a model the list says is for that use.
- **Memory search is one tick**, for its embedding model and its reranker. Notes are then found
  by meaning and reranked, in a home where you never chose how they are found.
- **Nothing is saved until you connect.** Untick what you want to leave out; it stays as it is.

See [connecting takes all of it](/docs/configuration/#connecting-takes-all-of-it).

### A server that is already connected

- **Its page says what is not in use yet.** Open the server under **Setup → Accounts and apps**
  and press **Refresh**: under its chat models it names the chat names that are not in Chat and
  the lines that still have no model. **Add everything** opens them with the same ticks and
  adds them together to what is there: nothing in Chat is replaced.
- **The same later on**: for a model you add to the server, and for a line a later release adds.

### From a terminal

- `bazilion provider connect llama-swap` takes all of it on a first connection and prints each
  setting it set. `--models` names the chat models, and `--no-abilities` leaves every other
  setting alone.
- `bazilion provider models llama-swap` ends with what is not in use yet, and
  `bazilion provider models llama-swap --all` adds it to what is in Chat.

### What a connection leaves alone

- **A line that has something**: a model of this server or of another account, a saved
  **None**, a value the daemon's environment names. Such a line is not in the list, so a tick
  never replaces a choice you made.
- **Memory search you set yourself.** Set to **By their words**, it gets nothing; set to **By
  meaning**, an embedding model where it has none, and no reranker.
- **A choice made while the form was open.** What is ticked is held against the server's list
  and your settings once more when it is saved. A line that got a model meanwhile, in another
  window or from a terminal, keeps it: nothing is saved then, the form says which line it was
  and reads the list again.
- **A model the list says nothing of.** A llama-swap whose configuration states nothing about a
  model lists it without what it is for. Such a model is offered for chat as before and is not
  ticked with the rest, since it may be one that embeds or transcribes; the server's page and
  `--all` name the ones they did not take.
- **Fallbacks and the Speech voice.**

Disconnecting the server takes its models out of the lines that chose them, as before, and a
memory search that was **By meaning, reranked** with its reranker is again what it is before
anything is chosen.

### Also

- **A llama-swap model that calls tools is a chat model.** A model whose configuration says
  that it calls tools or reasons, and not what it reads and writes, was not offered for chat
  until the server had loaded it once. It is listed with the other chat models now.
- **On a phone, every link has its name.** The bell in the top bar and the views of a Team's
  full-width page (Connections, Changes, Files) are shown without their words where the page is
  narrow, and a screen reader read them as links without a name. Each is named now, the bell
  with how many items are open.
- **The Tailscale command under Setup → You and your devices → Other devices wraps** where it
  is too long for the page. It was a box that scrolled sideways, out of a keyboard's reach.

### Upgrading

- **Nothing changes by itself.** A server you connected before keeps its chat models and your
  settings as they are. Press **Refresh** on its page, or run
  `bazilion provider models llama-swap --all`, to take what it lists since.
- **A script that connects a server** now sets more than it did: on a first connection
  `bazilion provider connect llama-swap` also gives each line without a model the server's. Add
  `--no-abilities` to connect as before.

### Limits

- Only a llama-swap server is taken whole. LM Studio, Ollama and llama.cpp do not say what their
  models are for, so their forms are as before.
- The form takes the server's model for a line. Another model of that kind is chosen on the
  line's own page.
- A chat model with a small context window is ticked like the others: untick one your Agents
  should not be given.
- Where llama-swap works out by itself what a model reads and writes once it has loaded it, it
  takes a llama.cpp model for one that writes text. A model that embeds or reranks is then
  listed, and ticked, as a chat model: say `embeddings` or `reranker` among its capabilities in
  the server's configuration, or untick it.

## Bazilion 0.107.0

Published **2027-01-02**. More kinds of models. A llama-swap server of your own serves models
Bazilion had no place for: a voice made from a description or from a recording, a picture drawn
again as SVG, a small model that decides, and one that checks a text. Each kind has its line in
Setup now, and a tool for your Agents. The database schema moves to 24; the embedded Pi engine
stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.107.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.107.0`. The schema changes: once 0.107.0 has run a home, 0.106.1
refuses to open it and leaves it untouched; to go back, put back the copy of the database the
upgrade keeps in `upgrades/` ([upgrading](/docs/getting-started/#upgrade)). The update lets a
template's and an Agent's own models name the five new abilities and keeps every choice there
is: there is nothing to do by hand.

### Five more abilities, on a model server of your own

- **Voice design** (#301). An Agent describes a voice in words, "an old man with a low, warm
  voice", and `speak` reads a text out in it.
- **Voice cloning.** Give an Agent a short WAV recording of one person speaking, and `speak`
  reads a text out in that voice. Told what is said in the recording, the model matches the
  voice more closely.
- **Picture to SVG.** `picture_to_svg` draws a logo, an icon or a diagram again as shapes you
  can scale and edit. The drawing is saved as a result and shown in the conversation.
- **Decisions.** `decide` asks a small, quick model yes-or-no, choice and score questions about
  a text or pictures, and each answer says how sure the model is: for sorting or checking many
  things alike.
- **Moderation.** `moderate` asks a safety model whether a text is safe, alone or as the reply
  to a message.

See [more kinds of models](/docs/tools/#more-kinds-of-models).

### In Setup

- **A line for each** on **Setup → What Agents can do**, once a connected server lists a model
  for it. Each works as Images and Speech do: a model for every Agent, a fallback behind it, and
  a choice of its own for a template or an Agent. All are off until you choose.
- **The models of its kind, and no other.** A menu holds the models the server's list says are
  of that kind, under their own names and under the names the server gives them
  (`speech-clone`, `decide`). Bazilion goes by what the list says of a model, never by its name.
- **A speech model under every way it speaks.** One that speaks in named voices, in a described
  one and in a recording's is offered under Speech, Voice design and Voice cloning.
- **Which model goes where** is on the account's page, and `bazilion provider models llama-swap`
  prints it with the setting for each.
- **An Agent's tab and a template's settings** list Decisions and Moderation in a group of their
  own, under the pictures, sound and speech.
- **From a terminal:** `BAZILION_VOICE_DESIGN_MODEL`, `BAZILION_VOICE_CLONING_MODEL`,
  `BAZILION_SVG_MODEL`, `BAZILION_DECISIONS_MODEL` and `BAZILION_MODERATION_MODEL`, each with
  its `…_FALLBACK_MODEL`; for a template or an Agent, `--ability` takes `voice-design`,
  `voice-cloning`, `svg`, `decisions` and `moderation`.

### Also

- **A picture too large for a model to read** (over 25 MiB) is refused in the same plain words
  whether an Agent's commands run on this computer or in Docker.

### Upgrading

- **Nothing changes until you choose.** The five are off, and an Agent is told of a new tool
  only once its model is chosen. With a Speech model alone, `speak` is described to the model
  word for word as before, so what a provider has cached of your conversations stays good.
- **A server set up by multi-gufo needs 0.9.0 or later** for Voice cloning, Picture to SVG,
  Decisions and Moderation: an earlier one does not say what those models are for. Voice design
  is read from a speech model's voices with any version.

### Limits

- Only models of a llama-swap server do these. No hosted account gives them.
- A recording is WAV. One in another format, a voice note or an M4A, is the Agent's to convert
  first, with a command such as `ffmpeg`.
- Moderation is a tool an Agent calls. Bazilion does not run it by itself over what Agents read
  or write.
- None of these is a turn, so Usage does not count them.

## Bazilion 0.106.1

Published **2027-01-01**. The meter beside the message box writes its figures over its bar, and
the message box has the width the bar took. The database schema stays at 23; the embedded Pi
engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.106.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.106.1`. The database is not changed.

### Changed

- **The meter takes less of the message row** (#298). How full the model's window is was
  written as a bar with its figures beside it (`41k / 272k`). The figures are now over the bar,
  which is as wide as they are, and the message box has the width the bar took.

## Bazilion 0.106.0

Published **2027-01-01**. A Team is deleted with the Agents it has, after saying what goes; a
Team stands out from its Agents in the list on the left; and the message box keeps its room
beside a working Agent's buttons. The database schema stays at 23; the embedded Pi engine stays
at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.106.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.106.0`. The database is not changed.

### Delete a Team with its Agents

- **From where the Team is.** A Team could be removed only once it had no Agents: each had to be
  moved or deleted first, the archived ones too. **Delete…** is now in a Team's menu in the
  list, under its settings and in **Manage → Teams**, and it deletes the Team with the Agents it
  has.
- **It says what goes first.** The question names every Agent of the Team, the archived ones
  marked, and what goes with them: their conversations, messages, schedules and private files,
  and the Team's notes about you, its memory, the files saved for it and its folder in the
  Bazilion home. A project folder the Team links to is kept. None of it can be undone.
- **Only what you were shown.** When an Agent joined or left the Team while the question was
  open, nothing is deleted, and the question lists the Agents again.
- **Not while one of them works.** The refusal names the Agents that are working: stop them or
  wait, then delete the Team.
- **All or nothing.** The Team and its Agents go together or stay together.
- **From a terminal:** `bazilion team rm <team> --with-agents` asks the same with their names
  (`--yes` answers). Without the flag a Team that has Agents is refused, as before, now with
  their names and how to go on.
- **For scripts of your own:** `DELETE /api/teams/:id` takes `agents`, the ids of all the Agents
  that go with the Team.

### A Team stands out in the list

- **A band, not a row.** In the list on the left a Team's line was hard to tell from the Agents
  under it: text of the same size in a lighter colour, and hardly any room between one Team's
  last Agent and the next Team. Every Team is now a band in the page's colour, with its name in
  bold and room above it.
- **Which Team you are in:** its band has an outline, and it is tinted as an open Agent's row is
  while the Team's own page is what is open.
- **As many Agents as before:** the rows keep their height and their indent.

### Fixed

- **The message box keeps its room while an Agent works.** **Tell now**, **Queue follow-up** and
  **Stop** stood beside the box, and beside an open side panel they left it a few words wide.
  They now go under the box when they would leave it too little room, as on a phone, and stay
  beside it where the row holds everything.
- **The message box is as tall as what is written in it.** A draft that had wrapped into a
  narrow box kept that height when the turn was over and the box was wider, and after the side
  panel was closed too, until the next key was typed. The box is now measured whenever its
  width changes.
- **An Agent that is deleted has its background jobs stopped with it.** They ran on until
  Bazilion next stopped.

### Limits

- A deleted Team is gone: there is no archive for Teams. A [backup](/docs/backup-recovery/) made before
  holds it.
- An Agent's Telegram topic stays in the group, as when an Agent is deleted alone.

## Bazilion 0.105.0

Published **2027-01-01**. What an Agent is doing. A working Agent says what it is at, down to
how far a server of your own has read what it was sent, and a script says what it is for. The
database schema stays at 23; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.105.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.105.0`. What Agents are told about scripts changed, so the next
request of each conversation is read anew once by its provider: on a server of your own, the
first reply of a long conversation takes as long as reading it does, and the line says how far
that is.

### A working Agent says what it is at

- **Its model, by name.** The green line under a conversation and under an Agent's name said
  **is working** for most of a turn: all the while its model was asked and had not said a word.
  Now it says `waiting for qwen4-35b, 12 s`, the seconds counting.
- **A model that is loaded first** says so on a llama-swap server, with the stage the server
  reports: `loading qwen4-35b: loading weights, 45 s`.
- **How far it has read.** A llama.cpp or llama-swap server says how far it has read what it
  was sent: `reading 18k tokens, 45%, about 40 s left` is how much of it is new to the server,
  how far it is, and how long the rest takes at that pace.
- **Then what it writes:** `thinking`, `writing its reply`, and `writing a script` or
  `writing theme.js` while the model writes a call, which showed nowhere until it was whole.
- **A call that asks a model of its own** names it: `drawing an image with gpt-image-2`, with
  its fallback once that has stepped in, and its load on a llama-swap server.
- **At no cost.** None of it takes a token or a request to a model: it is what the provider and
  the server send anyway. LM Studio, Ollama and the hosted providers say nothing before a
  reply's first word, so there the line stays at `waiting for …` with the seconds.
- **From a terminal:** `bazilion activity` prints the same, and `bazilion agent chat` and
  `bazilion agent watch` show it as a line that the next output takes the place of. For scripts
  of your own: `GET /api/activity` and `bazilion activity --json` give what a turn is at as
  `now`, in place of `step`.

See [what an Agent is doing](/docs/web-interface/#what-an-agent-is-doing).

### A script says what it is for

- **Captioned by its first line.** A script an Agent ran was one step, **Ran a script**,
  whatever it did. Agents are now asked to start each script with a comment that says what it
  is for, and the step reads **Ran the script** `Compare the three offers`.
- **While it runs**, the Agent's line in the list says which of its own calls the script is at:
  `running the script “Compare the three offers”, reading example.com`.
- **Without such a line** a script is captioned with the tools it called: **Ran a script that
  called** `web_fetch ×3, memory_search`.
- **Opened**, a script's step lists its calls with what each worked on.
- **What it costs:** a few words the model writes with the script, and about 60 tokens more in
  each request for the sentence that asks for them.

See [scripts](/docs/tools/#scripts).

### Limits

- How long a load still takes is not said: no server reports it, only the stage it is at.
- Whether a script starts with its line is the model's doing.
- A picture, a sound or a voice made in the background names no model on the line.

## Bazilion 0.104.0

Published **2026-12-31**. Turns that last. What you send while an Agent works reaches it during
the work, a reply being written shows on every page that has its conversation open, what an
Agent asks you waits as long as it takes, a turn that a stop of Bazilion cut short goes on by
itself, and a long conversation is summarised between two turns, before it fills its window.
The database schema moves to 23; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.104.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.104.0`. The schema changes: once 0.104.0 has run a home, 0.103.0
refuses to open it and leaves it untouched; to go back, put back the copy of the database the
upgrade keeps in `upgrades/` ([upgrading](/docs/getting-started/#upgrade)). The update adds two
tables, both empty, and there is nothing to do by hand.

### Tell a working Agent now

- **Send is Tell now** while the Agent works on the conversation on screen. The Agent reads the
  message after the step it is at, once the reply it is writing and the tools that reply called
  have ended, and goes on with it in mind: "use the second file" arrives while it still matters.
  Nothing is cut short for it; to interrupt, there is **Stop**.
- **The message waits in sight**, at the end of the conversation, with a line that says when it
  is read, on every page that shows the turn. Once the Agent has it, it is a message like any
  other.
- **Queue follow-up**, beside it, keeps the message for after the turn, as Send did until now.
  Send is that again while the Agent works in another conversation: only a turn of the
  message's own conversation is told.
- **From a terminal:** `bazilion agent tell <agent> --message '…'`, with `--file`, `--image` and
  `--conversation`, says whether the turn took the message or it was queued.
- **Kept when its turn ends first:** a message the turn ends before it reads waits as a
  follow-up and is sent next.

See [tell a working Agent now](/docs/follow-up-queue/#tell-a-working-agent-now).

### A reply in progress on every device

- **A turn runs in Bazilion, not in the page that started it.** Open its conversation on your
  phone, in another tab or after a reload, and the reply is there as far as it is written, with
  the steps that run and what each has printed, and goes on to its end.
- **Whatever started it:** a message of yours, a terminal, Telegram, a schedule or a follow-up.
  Until now such a turn showed on an open page only once it had ended.
- **Stop, Tell now and the cards that wait for you** work from any of those pages.
- **From a terminal:** `bazilion agent watch <agent>` follows the Agent's running turn.

See [a turn in progress, everywhere](/docs/conversations/#a-turn-in-progress-everywhere).

### What an Agent asks you waits

- **No time limit.** A command or a tool that asks first was refused after five minutes, and a
  card of questions closed unanswered after five. Each now waits until you answer it or stop
  its turn. Attention lists what has waited longest first, and `bazilion approval list` and
  `bazilion question list` say since when.
- **Through a restart or an update:** what waits is kept in the home, with the things to do and
  the secrets an Agent asked for. It is there again when Bazilion has started: in the
  conversation, in Attention, from a terminal, and posted again in the Agent's Telegram topic.
- **Your answer goes on with the turn.** The Agent is told what it asked and what you decided;
  a command you allowed, which had not run, is run again by that turn without asking twice.
- **An update no longer waits** for a turn that only waits for you.

See [through a restart](/docs/questions/#through-a-restart).

### A cut-off turn goes on by itself

- **A restart no longer ends the work.** Restarting the service, running the installer again or
  a power cut ended whatever was running: a follow-up was marked failed and its queue paused, a
  schedule's run failed, a chat's turn just stopped. Now Bazilion goes on with those turns when
  it starts again: a chat's, a follow-up's, a Telegram message's, a schedule's run.
- **The Agent is told what happened:** that Bazilion was stopped and has started again, that
  nothing the conversation holds was lost but the step it was at did not finish, and to check
  what that step left before doing it again. The conversation shows it as an update,
  **Bazilion started again**.
- **Once, not in a loop:** a turn that went on and is cut again before a step of its own ended,
  or at the very step it was cut at before, is not taken up a second time, since it may be what
  stops Bazilion. Its follow-up or run then shows as interrupted, as before.

See [what a stop does to running work](/docs/operations/#what-a-stop-does-to-running-work).

### Summaries made ahead of time

- **The wait moves out of the middle of the work.** A turn that gets to the end of the model's
  window waits while the summary is written: minutes, with a large window on a model of your
  own. Now, when one more turn would get there, the summary is made right after the turn before,
  and the next one starts from it.
- **The Agent shows as Working: summarizing the conversation** meanwhile. A message you send
  then waits as it would behind a turn, **Stop** ends the summary, and a change to the Agent or
  its conversation is not held up by it: the change takes its place.
- **On your own server it takes its turn:** a summary is written there only while nothing else
  runs on that server and the model is still loaded, and gives way to whatever starts there.
- **What it costs:** a summary made ahead is made sooner, so a long conversation is summarised
  somewhat more often, up to about twice where one turn takes a large share of a small window.
  What it stands for stays in the conversation for you, for `recall` and for the memory search.
- **Switch it off** under **Setup → System → Long conversations**, or with
  `bazilion config set BAZILION_SUMMARIES_AHEAD false`.

See [summaries ahead of time](/docs/conversations/#summaries-ahead-of-time).

### Limits

- A message told during a step that takes ten minutes is read in ten minutes. Until the Agent
  has read it, the running Bazilion holds it: a power cut in that moment loses it.
- A step that was cut is not undone and not finished: a command half run stays half run. The
  Agent is told to look before it does it again.
- Messages sent in an Agent's Telegram topic while it works go to the queue, as before.
- A helper ends with a stop, as before, and a backup holds no work in progress: a home restored
  from one goes on with no turn and asks nothing again.

## Bazilion 0.103.0

Published **2026-12-31**. The local server that serves many models behind one address is called
by its own name, llama-swap, and an Agent on it can be given a name that stands for several
models and is answered by whichever of them is loaded. The database schema moves to 22; the
embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.103.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.103.0`. The schema changes: once 0.103.0 has run a home, 0.99.6 to
0.102.0 refuse to open it and leave it untouched; to go back, put back the copy of the database
the upgrade keeps in `upgrades/` ([upgrading](/docs/getting-started/#upgrade)).

### A model that is whichever one is loaded

- **A selector** is llama-swap's name for several models, among which the server picks at each
  request, one that is loaded before one it would have to load. An Agent whose work a small model
  does can be given "a small model, or a larger one": while a large model is loaded for other
  work it answers, and nothing is unloaded and loaded again. See
  [whichever model is loaded](/docs/configuration/#whichever-model-is-loaded).
- **multi-gufo 0.7.0 writes three such names** for a stack that sorts its text models by size:
  `at-least-small`, `at-least-medium` and `at-least-large`. A llama-swap you configure yourself
  can name its own.
- **It is listed among the server's chat models:** on **Setup → Accounts and apps**, in every
  model menu and in `bazilion provider models llama-swap`, with its name, its description and the
  models it stands for. Bazilion has no minimum or maximum setting of its own: the sizes are the
  server's names.
- **What it can do is what all of its models can.** Its context window is the smallest of theirs,
  it reads pictures only when all of them do, and the **Reasoning** menu offers the levels they
  share. When they share none, no level is sent and each reasons at its own default. All of this
  is read from the server's list, and nothing is loaded to know it.
- **Which model answered** is on each reply, beside its time, where the server names another
  model than the one asked, as it does for a selector.

### Changed

- **The provider that was `multi-gufo` is `llama-swap`:** Bazilion reads llama-swap's list of
  models and sends llama-swap every request, whether multi-gufo wrote its configuration or you
  did. It is connected with `bazilion provider connect llama-swap`, its settings are
  `LLAMA_SWAP_URL` and `LLAMA_SWAP_API_KEY`, and its models are named `llama-swap:<model>`. Its
  default address stays the one multi-gufo uses. See [llama-swap](/docs/configuration/#llama-swap).
- **A llama-swap whose configuration says nothing of its models is recognized too**, and lists
  chat models like any other local server.

### Upgrading

- **The update moves what a home holds under the old name:** the saved address and key, the
  provider's chat models, and the model and fallback of every Agent, template, Team template and
  ability, with the settings that name one of its models.
- **Conversations stay as they were written**, and go on. Usage counts what the provider used
  before and after the update together.
- **Outside the home, the names are yours to change.** An address or a key given in the daemon's
  environment as `MULTI_GUFO_URL` or `MULTI_GUFO_API_KEY` is no longer read: name it
  `LLAMA_SWAP_URL` or `LLAMA_SWAP_API_KEY`. A script that names a model as `multi-gufo:<model>`
  names a provider that is no longer there.
- **Memory search:** a home that searches by meaning on this server embeds its notes and messages
  once more, since a vector is kept by its model's name.
- **Nothing changes for an Agent until you choose a selector for it:** tick the names under
  **Setup → Accounts and apps → llama-swap → Choose models**, then pick one as the model of an
  Agent or a template.

### Limits

- A conversation must fit the smallest model a selector stands for.
- The model can change from one request to the next, inside a turn too. The one that takes over
  reads the whole conversation again.
- Selectors of embedding, reranking or media models are not listed, and stay out of Memory
  search's menus.

## Bazilion 0.102.0

Published **2026-12-31**. Every model an Agent's tools use is chosen from a menu, with a fallback
beside it, and an Agent's memory search also finds what was said in its own conversations, every
message of them. The database schema stays at 21; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.102.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.102.0`.

### A menu and a fallback for every model

- **Memory search.** On **Setup → What Agents can do**, the **Embedding model** and the
  **Reranker** are menus of what your connected accounts have, where they were typed as
  `provider:model`. See [memory search](/docs/tools/#memory-search).
- **What a menu holds.** A hosted provider's embedding models once its key is saved; of a local
  server whose list says what each model is for (multi-gufo), the ones that embed or rerank; of
  one that does not say (LM Studio, Ollama, llama.cpp), every model it lists. An empty menu names
  the providers to connect.
- **Each has a fallback**, asked when the first model's provider cannot answer a search. An
  embedding fallback embeds every note too, so that it can step in at once, and the two can
  change places with nothing embedded again.
- **Commands.** The review model has a fallback, asked when the review model cannot be reached.
- **Posts on X.** The model that searches X is a menu of xAI's models, with a fallback.
- **In a terminal.** `bazilion config set` checks a model as Setup does, `bazilion config list`
  says which models your accounts have, and `bazilion memory status` shows the fallbacks.

### What was said in conversations, in the memory search

- **Every message of an Agent's conversations is in the memory index:** what was written to it
  and what it replied, in all of its conversations. What tools were called with and what they
  printed stays out, and the credentials Bazilion keeps are taken out. See
  [what was said in conversations](/docs/tools/#what-was-said-in-conversations).
- **`memory_search` lists two groups:** the Team's notes as before, then the messages of the
  Agent's own conversations that answer, each with its conversation and its number, from which
  `recall` reads on. Of the conversation it is asked in, it lists what a summary has replaced:
  the rest is still before the Agent.
- **Only the Agent whose conversations they are is shown them**, not the rest of its Team.
- **Only your own servers read them.** What a conversation said goes to an embedding model or a
  reranker of LM Studio, Ollama, llama.cpp or multi-gufo, never to a hosted one. With an
  embedding model of OpenAI, Google Gemini or Mistral, notes are found as you chose and
  conversations by their words.
- **`recall` takes a sentence.** It lists the messages that hold every word first, then those
  that hold some of them, the rarer words counting more. Before, a message was found only when
  it held every word.
- **How often the right message is found.** On three made-up Agents with 2,146 messages and 36
  questions with a known answer, it comes first for 44% by words, 78% by meaning and 83% with a
  reranker, and is among the ten shown for 61%, 92% and 94%.

### Upgrading

- The search index is made again at the first start: the notes are indexed again, and embedded
  again where the home searches by meaning.
- Every conversation is read once, in the background. Where the embedding model is on a server
  of yours, their messages are embedded after the notes, which keeps that server busy for a
  while in a home with long conversations. Until a message is embedded it is found by its words.
- The database stays at schema 21, so 0.101.0 opens the home again. It then makes its own index
  again.

### Limits

- What tools printed is not in the index: `recall` reads it, in the conversation it is in.
- A search by meaning shows its nearest messages also when none of them answers the question, as
  it does notes.
- With a hosted embedding model, conversations are found by their words.

## Bazilion 0.101.0

Published **2026-12-30**. Memory search on an index of Bazilion's own, with models of your
providers. qmd is gone, with the llama.cpp it ran inside Bazilion and the model files a home
downloaded: an install takes 0.3 GB where it took 2 GB, and Bazilion holds no model in its
memory. The database schema stays at 21; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.101.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.101.0`.

### Memory search, with your providers' models

- **An index of Bazilion's own.** One file in the home, made from the notes, which stay the only
  truth. Notes are cut into pieces at headings, paragraphs and list lines, and a hit shows the
  piece that matched. See [memory search](/docs/tools/#memory-search).
- **The models are your providers'.** **Memory search** on **Setup → What Agents can do** names an
  **Embedding model** and a **Reranker** as `provider:model`. OpenAI, Google Gemini, Mistral,
  LM Studio, Ollama, llama.cpp and multi-gufo embed; llama.cpp and multi-gufo rerank. A note's
  text goes to the provider you named and to no other; with a local server it stays on your
  computer.
- **Without an embedding model notes are found by their words.** The page and
  `bazilion memory status` say what the chosen search still needs, and which models your
  connected providers have for it.
- **Notes are found more often.** On a made-up home of 255 notes and 134 questions with a known
  answer, the right note comes first for 78% by meaning, where qmd had it first for 72%, and for
  90% with a reranker, where qmd's three models had 60%. With a local server's models a search
  takes 10 ms, and 0.16 s reranked, where it took 42 ms and 1.3 s.

### A lighter package

- **An install is 320 MB**, where it was 2,004 MB: 282 packages of 441 are left.
- **Bazilion holds no model.** While it searches by meaning its daemon holds 270 MB of memory,
  where it held 1,131 MB and 519 MB of graphics memory with its embedding model loaded.
- `bazilion memory download` and `bazilion memory remove-models` are gone. `bazilion memory embed`
  embeds what waits after a failure.

### Fixed

- The Memory search page showed its settings twice after a save.

### Upgrading

- At its first start 0.101.0 removes the search index of the releases before it, and the model
  files they downloaded into `models/` (the folder too, unless you keep something else in it).
  The notes stay as they are and are indexed again.
- A home that searched by meaning with the downloaded model finds notes by their words until you
  name a provider's embedding model. **Attention** says so, and **Memory search** says which
  providers have one.
- A home that named a provider's embedding model already keeps searching by meaning; its notes
  are embedded again. A home that reranked names a reranker of llama.cpp or multi-gufo, or
  chooses **By meaning**.
- The database stays at schema 21, so 0.100.0 opens the home again.

### Limits

- Anthropic and a ChatGPT sign-in have no embedding model: a home with those alone finds notes by
  their words, or names a local server's model.
- No hosted provider Bazilion knows serves a reranker: reranking needs llama.cpp or multi-gufo.
- A search by meaning shows its nearest notes also when none of them answers the question.
