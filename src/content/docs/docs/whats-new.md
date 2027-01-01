---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.105.0 bundles Pi 1.12.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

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

## Bazilion 0.100.0

Published **2026-12-29**. A denser look. The list of
Agents, the conversation and the side panel are one frame, rows are lower, and corners come in one
family; nothing works differently. The database schema stays at 21; the embedded Pi engine stays
at 1.12.0. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.100.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.100.0`.

### More room for the work

- **One frame.** The list of Agents, the conversation and the side panel are one frame with a line
  between them, in place of three cards with gaps, and the workspace has no line under the top
  bar. See [the web interface](/docs/web-interface/).
- **A conversation has more room:** at 1440 × 900, 85 more pixels of height, and 66 of width
  beside the open side panel. The message box is one row, with the window meter before **Send**;
  what the keys do is the box's tooltip.
- **An idle Agent takes one line in the list.** A second line says what an Agent is doing when it
  is not idle.
- **The Overview and a Team's page** are two columns where there is room, an Agent a line each.
- **Manage and Setup** have their tabs beside the page's name, and lower rows: the first Agent on
  Manage starts 208 pixels higher, and Setup's first page fits a 1440 × 900 window.

### Corners of one family

- 12 px for the frame, a card, a dialog and a menu; 10 px for what is inside one; a pill for what
  names an Agent, a Team or a place to go to.
- Colours, type, icons and both themes are as they were.

### Upgrading

- Nothing to do: settings, Agents and conversations are untouched, and the database stays at
  schema 21, so 0.99.6 opens the home again.

### Limits

- There is one look: no setting brings the roomier one back.

## Bazilion 0.99.6

Published **2026-12-28**. An Agent's reasoning level
reaches multi-gufo's models, the menu offers the levels each model has, and a model can be left at
its own default. The database schema moves to 21; the embedded Pi engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.99.6).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.99.6`.

### Reasoning levels for multi-gufo's models

- **The level reaches the model.** An Agent's reasoning level was never sent to a multi-gufo model,
  which reasoned as its server does by default. Bazilion now reads from the server which levels
  each model has and sends the Agent's.
- **The Reasoning menu** of Agents and templates offers the model's own levels, and says which one
  is used in place of a saved level the model lacks.
- **Model's default** (`--reasoning default`), offered for local models, leaves it to the server.
  With multi-gufo 0.5.0 or later the menu names the level that is.
- **`max`** is a new level above `xhigh`, for the models that have it. See
  [reasoning levels](/docs/configuration/#reasoning-levels).

### Upgrading

- Agents, Agent templates and Team templates' places that run on multi-gufo move to **Model's
  default**, so they reason as they did, also where a level was chosen: it had no effect until now.
  What runs on other providers keeps its level.
- An earlier release refuses the upgraded database, which is copied before the upgrade.

### Limits

- LM Studio, Ollama and llama.cpp are still sent no level, and reason as they do by default.
- On a hosted model, **Model's default** means `medium`.

## Bazilion 0.99.5

Published **2026-12-28**. Models on your own computer
or server get the pictures you send them, and a conversation says when its model reads text only.
The database schema stays at 20 and the embedded Pi engine at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.99.5).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.99.5`.

### Local models see pictures

- **Pictures reach the model.** A model of multi-gufo, llama.cpp, LM Studio or Ollama was taken to
  read text only, so the pictures you attached and the screenshots its tools took were left out.
  Bazilion now asks the server which models read pictures, at each turn, and sends them.
- **Setup, the model menus and `bazilion provider models`** say **sees images** or **text only**
  for each model the server tells about.
- **A model that reads text only** gets the message without its pictures, and the conversation says
  so under the message, also when you open it later. The terminal and Telegram say it too. See
  [pictures](/docs/configuration/#pictures).

### Limits

- A model is taken to read text only when its server does not say what it reads, as older servers
  may not, and when it is one Pi's catalog does not know on a hosted provider's own endpoint.
- Chat models get text and pictures, no sound or video. Audio you send is turned into words when a
  [transcription model](/docs/tools/#speech) is chosen.

## Bazilion 0.99.4

Published **2026-12-28**. Setup is rebuilt with one
line per thing, every ability has a default model and a fallback, and an app that lost its sign-in
says so and is signed in again from Bazilion. The database schema moves to 20; the embedded Pi
engine stays at 1.12.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.99.4).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.99.4`. The first start copies the database into `upgrades/` and moves
it to schema 20; every setting, Agent, template and app stays as it was. An earlier release refuses
a home 0.99.4 has run ([going back](/docs/getting-started/#upgrade)).

### Setup, one line per thing

![Setup, What Agents can do: one line per ability, from Chat and Web search to Images and Speech, each with what does it and whether it is on.](/screenshots/abilities.webp)

- **Four pages:** **What Agents can do**, **Accounts and apps**, **You and your devices** and
  **System**. A line opens everything about that thing on one page, **Delete** or **Disconnect**
  included, and one **Add** finds every provider, app and web service.
- The old pages (Models, Tools, MCP, Telegram, Access, About you) are parts of these four. Settings
  and CLI commands keep their names. See [Setup](/docs/web-interface/#setup-config).

### A model and a fallback for each ability

- Images, video, music and sound, transcription and speech each have a default model and a
  fallback, and a template or an Agent can choose its own, or none: on the ability's page, in the
  template's settings, in the **Agent** tab, or with `--ability images=<provider:model>` and
  `--ability-fallback`.
- The fallback steps in when a provider cannot take the request (a usage limit, no credit, an
  expired sign-in, an outage), not when it refuses what was asked for, and never once something was
  started. See [a model and a fallback for each
  ability](/docs/configuration/#a-model-and-a-fallback-for-each-ability).
- Web search takes a second backend the same way, for every Agent
  (`BAZILION_WEB_SEARCH_FALLBACK`).

### Apps say how they are

- **An app that lost its sign-in**, such as Microsoft 365, is named in Setup and in Attention.
  **Sign in** on its page, or `bazilion mcp sign-in`, gives the page to open and the code.
- **An app can be changed:** its name, command, arguments and address, on its page or with
  `bazilion mcp set`.
- **Tools left out are listed.** A tool's name with the app's name in front may have 64 characters
  at most; the app's page says how many are longer, and a shorter name for the app brings them
  back. See [apps](/docs/tools/#mcp-servers).

### Limits

- A fallback for images, video or sound does not stand in when a gateway lost the answer to a
  request that had reached the provider: it may have been made, and billed.
- Google Workspace's server cannot say whether it is signed in: Bazilion goes by your word, and by
  what its calls answer.

## Bazilion 0.99.3

Published **2026-12-26**. Support for multi-gufo
0.4.1, Pi 1.12.0, and **Try again** for a failed turn for an update. The embedded Pi engine moves
to 1.12.0; the database schema stays at 19. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.99.3).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.99.3`. The schema is the same as 0.99.0's, so 0.99.0 to 0.99.2
open a home 0.99.3 has run.

### multi-gufo 0.4.1

- **A turn knows the model's context window before the model is loaded.** Bazilion reads it from
  multi-gufo's model list, which states it for every model, loaded or not. A turn on a model that
  was not loaded yet, such as a schedule run right after Bazilion started, could fail with
  "multi-gufo did not say the context window it was started with".
- **Two sizes of one model are told apart.** Each chat model shows its window where it is chosen:
  `qwen4-35b` with 524,288 tokens and `qwen4-35b-1m` with 1,048,576. Bazilion never moves a
  conversation from one to the other; choose the `-1m` model for one you expect to be very long.
  See [multi-gufo](/docs/configuration/#llama-swap).
- **A model's other names can be chosen.** From 0.4.1 a model has its own name, and what it is
  for (`chat`, `chat-1m`, `image`, `video`) is another name the server gives it. Both are offered,
  in Chat and in every media chooser, and the other name says which model it is now: `chat`
  follows the stack's default chat model. A chat model saved as `chat` is no longer shown as
  "No longer listed by the server", nor offered twice.
- **Video goes to llama-swap's own `/v1/videos`**, which keeps the video model loaded until the
  video is downloaded, so another request can no longer unload it mid-render and lose the video.
  Video needs multi-gufo 0.3.0 or later.

### Pi 1.12.0

- Claude Opus 5.6 and Sonnet 5.6 on Amazon Bedrock (by region), Cloudflare AI Gateway, GitHub
  Copilot and Radius; Kimi K3.2 Flash on Kimi Coding, OpenRouter and Vercel AI Gateway; Qwen4
  35B-A3B on the Qwen token plans.
- An update of `semver` against a slow-down in reading version ranges (GHSA-rfgr-cjwv-66j6), and
  a bash command that ended at once is no longer said to have ended "after 0 seconds".
- **Models Pi no longer lists:** on Amazon Bedrock the ids without a region
  (`anthropic.claude-fable-5-2`, `anthropic.claude-sonnet-4-5-20250929-v1:0` and others; the
  `us.`, `eu.` and `global.` ones stay), and a few on Hugging Face, OpenRouter, Vercel AI Gateway
  and OpenCode. A turn on one of those is refused because its context window is no longer known:
  choose another model under **Setup → Models**, or set its window there
  (`bazilion provider window`).

### Fixed

- **A failed turn for an update can be tried again.** A job that ended, a picture or video that
  is ready, an answer: when the turn that tells the Agent fails, **Try again** in
  [Attention](/docs/attention-notifications/) or `bazilion attention retry` gives it the same
  updates once more, in their conversation.

### Limits

- Music and sound from multi-gufo still go straight to the model's server, where a swap to
  another model can lose the job.
- A failed turn for an update is kept in the daemon's memory: after a restart its item has no
  **Try again**.
