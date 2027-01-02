---
title: Configuration
description: Providers and models, settings and secrets, environment variables, access tokens, the schema rule and the ~/.bazilion layout.
---

The daemon owns `~/.bazilion`: the database, settings, secrets, scheduler and Agent turns. The
CLI and the web UI are clients of its HTTP API.

## Providers and models

Models are written `provider:model`, for example `anthropic:claude-fable-5-2`,
`openai-codex:gpt-6.2-sol` or `lmstudio:my-loaded-model`. Model ids come from Pi's bundled
catalog; Bazilion 0.108.1 bundles Pi 1.12.0. An id that is not in the catalog is refused as
"Unknown model" unless the provider has an endpoint you configured, so a typo never sends a key to
another vendor.

Setup keeps two things apart:

- **What Agents can do** (`/config`): one line per ability (Chat, Web search, Images, Speech and the
  others) with what does it. A line opens the ability's page: the default model and its fallback,
  the models you can choose from, and what each Agent template and Agent has.
- **Accounts and apps** (`/config/accounts`): what Bazilion is connected to, and whether it works:
  the [apps your Agents work in](/docs/tools/#mcp-servers), the accounts and local servers that
  give models, and the web services. A line opens everything about that one: its state, its key,
  its models, and **Disconnect** or **Delete**.

![Setup, What Agents can do: one line per ability, from Chat and Web search to Images and Speech, each with what does it and whether it is on.](/screenshots/abilities.webp)

![Setup, Accounts and apps: a line per account that gives models, with its key or address, its chat models and what its last test found, then the web services.](/screenshots/accounts.webp)

### Connect a provider

A provider is connected in one step. Press **Add** on **Accounts and apps**, choose one, paste its key (or sign
in with ChatGPT, or give a local server's address), keep the suggested model or choose others,
and press **Connect and test**. The suggested model is the one Pi itself uses by default for that
provider (a local server's is the first it lists), and on a first run it becomes the Default
template's model. From a terminal:

```sh
bazilion provider connect anthropic       # asks for the key, without echo
bazilion provider connect openai --key sk-… --models gpt-6.2-sol,gpt-6-luna
bazilion provider connect lmstudio --url http://127.0.0.1:1234/v1
# A ChatGPT plan: sign in, then connect.
bazilion provider chatgpt login && bazilion provider connect openai-codex
```

Connecting asks the cheapest chosen model for a short reply first. Only when it answers are the
key and the models saved and the provider switched on, so a key that does not work is never
stored. A model the provider refuses for your account is left out and the next one is asked. A
local server that is switched off is reported as such, and nothing is saved. **Save without
testing** (`--no-test`) skips the request and leaves the provider "Not tested yet".

![The connect form on a first run: the API key, the suggested Claude model with its size and price, and the Connect and test button.](/screenshots/connect.webp)

| Provider | Id | Connects with |
| --- | --- | --- |
| ChatGPT (a Plus, Pro or Team plan) | `openai-codex` | **Sign in**, or `bazilion provider chatgpt login` (`--device-code` when headless) |
| OpenAI | `openai` | `OPENAI_API_KEY` |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` |
| Google Gemini | `google` | `GEMINI_API_KEY` |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` |
| LM Studio | `lmstudio` | `LMSTUDIO_URL` (default `http://127.0.0.1:1234/v1`), optional `LMSTUDIO_API_KEY` |
| Ollama | `ollama` | `OLLAMA_URL` (default `http://127.0.0.1:11434/v1`) |
| llama.cpp | `llamacpp` | `LLAMACPP_URL` (default `http://127.0.0.1:9931/v1`, llama-server's own default) |
| llama-swap | `llama-swap` | `LLAMA_SWAP_URL` (default `http://127.0.0.1:9931/v1`, where multi-gufo puts it), optional `LLAMA_SWAP_API_KEY`; chat and media models ([llama-swap](#llama-swap)) |

Many more are behind **Add a provider** (`bazilion provider list --all`): Azure OpenAI, Amazon
Bedrock, Google Vertex AI, GitHub Copilot, DeepSeek, Mistral, xAI, Groq, Cerebras, Fireworks,
Together, Baseten, Moonshot, Kimi, MiniMax, Qwen Token Plan (Team and Individual, each with its
own key), Xiaomi MiMo, NVIDIA, zAI, Meta,
Radius, Hugging Face, Cloudflare, Vercel AI Gateway and OpenCode. `--set NAME=value` sets a
provider's other fields; `bazilion provider models <id>` lists their names.

A local server that asks for an API key (llama.cpp started with `--api-key`, a llama-swap whose
configuration lists API keys) lists nothing to a request without it. Its form says that it asks
for one and shows the key's field under **More settings**: the list is read with the key once it
is typed there, and nothing is saved until you connect. From a terminal, `--key` gives it. A
server given another key later says on its page that it does not list its models: save the new
key under **Settings** there, and the page asks for the list again.

Claude (through Anthropic, Bedrock, OpenRouter, Vercel, Cloudflare or Radius) and Kimi K3 (through
Moonshot) keep a conversation cached for five minutes after each use, or for an hour when asked.
Bazilion asks for an hour in the turns you start and in others within an hour of the model's last
answer. The hour costs twice the price of input to write instead of 1.25 times, which the first
answer after a longer pause pays back; for Kimi K3, twice instead of once, paid back by the second.
Other providers keep a conversation as long as they decide.

The ChatGPT sign-in is stored encrypted and refreshed by the daemon; a worker only ever gets a
short-lived access token.

### What a provider's state means

| State | |
| --- | --- |
| Working | Its last test got a reply; the page says when |
| Key rejected, Not answering, Model unavailable, Limit reached | Its last test failed; the provider's sheet says what to do and shows the provider's own message |
| Not tested yet | Saved without a test, or its key or models changed since |
| Needs a key | Switched on, but its credentials are gone |
| Turned off | Paused; what is saved stays saved |
| Saved, not in use | A key was saved but no model chosen, as 0.50 allowed; **Connect** chooses its models and tests it |

Nothing tests a provider on its own. A state is the outcome of connecting, of **Test again**
(`bazilion provider test <id>`) or of `bazilion provider test <provider:model>`, and changing a
provider's key or address makes it "Not tested yet" again.

```sh
bazilion provider list                   # the providers in use, with their state
bazilion provider test anthropic         # ask its cheapest chat model
bazilion provider disable anthropic      # pause it; enable switches it back on
bazilion provider disconnect anthropic   # remove its key, its models and its test
```

A provider cannot be switched on without credentials. Disconnecting removes the stored key or
sign-in; a key two providers share stays while the other one is on.

### Chat models

**Add chat models**, on the page of **Chat**, lists every model of the connected providers with its name, how much it can read,
whether it takes images, whether it reasons and its list price per million tokens. These facts
come from Pi's catalog; a model the catalog does not know is listed by its id, and a local server
lists what it has loaded, asked when the list opens. **Refresh** on its part of the list, and in
its own page beside **Choose models**, asks it again, the ticks kept. Its page then says what it
lists that is not in Chat, and marks a model in Chat it no longer lists (it stays there until you
take it out); `bazilion provider models <id>` asks it each time and marks such a model too. What
is in Chat is what the page shows there: a model you take out is among those not in Chat at once,
and **Refresh** also reads what a terminal changed since the page was opened.

```sh
bazilion provider models anthropic       # in use, and offered
bazilion provider models anthropic claude-fable-5-2,claude-haiku-5-5
```

#### Context windows

How many tokens a model reads in one request sizes when a conversation is summarised and how long
each reply may be, so Bazilion never assumes it. Pi's catalog says it for the models it knows. A
local server says the window it loaded the model with, asked at each turn: llama.cpp (the window
one request gets, also on a server of several models), LM Studio (0.4 or later) and Ollama. A
model the server has not loaded yet is loaded first, the way the turn's first request would have
it, with the server's own settings, and the window it got is read then: the first turn waits for
the load, as it would anyway, and **Stop** ends the wait. Looking at its page loads
nothing: such a model's row says **Context window from the server, once a turn loads the model**.
A fallback model is not loaded for this, so that it does not take the memory of the one in use:
one its server has not loaded is used with a window set by hand.

Otherwise set it by hand: the model's row on its account's page says **Context window not known**,
and **Set** takes the number of tokens; or run `bazilion provider window ollama:qwen3 32768`
(`--clear` forgets it). What a server says wins over it, so it matters only while the server does
not say, such as one that does not load a model when a request names it. A turn on a model whose
window nothing says is refused at once, saying where to set it.

Wherever a model is chosen (an Agent's **Agent** tab, **Add an Agent**, an Agent template) the
menu shows these names by provider, with how much each model reads and whether it sees images.
The CLI and the API keep the `provider:model` id.

Each row on the page says who uses the model. New Agents use their Agent template's default model unless
you pick another. Saving a provider's list without a model that a template defaults to moves the
template to the provider's first remaining model (or to the first available model of another
provider when none remains), and the save reports each move. A template on a model that was never
listed and an Agent's own model override are not rewritten; change them with
`bazilion agent-template edit <id> --model …`, under **Agent** in the side panel or with
`bazilion agent edit <id> --model …`.

#### Pictures

A model that reads pictures gets the ones you attach and those its tools return, such as a browser
screenshot. Pi's catalog says which models do; a local server (llama-swap, llama.cpp, LM Studio,
Ollama) says it for its own, asked at each turn. A model reads text only when its server says so or
does not say, and so does one the catalog does not know on a hosted provider's endpoint.

A model that reads text only gets the message without its pictures, and the conversation says so
under the message, as the terminal and Telegram do. Chat models get no sound or video: audio you
send is [turned into words](/docs/tools/#speech) when a transcription model is chosen.

#### Reasoning levels

An Agent's reasoning level (its **Agent** tab, its template, `--reasoning`) is `off`, `minimal`,
`low`, `medium`, `high`, `xhigh` or `max`. llama-swap says which of them each of its models has,
where its configuration states them (multi-gufo's does): the **Reasoning** menu then offers those
only, and `bazilion provider models llama-swap` lists them. An Agent set to a level its model
lacks runs at the next one up the model has, else the next one down; the menu says which.

**Model's default** (`--reasoning default`), offered for local models, sends no level: the server
decides. A stack made by multi-gufo 0.5.0 or later says which level that is, and the menu names
it. On a hosted model it means `medium`. LM Studio, Ollama and llama.cpp are sent no level,
whatever the Agent is set to.

### llama-swap

[llama-swap](https://github.com/mostlygeek/llama-swap) puts many local models behind one address
and loads each when it is asked. [multi-gufo](https://github.com/rullopat/multi-gufo) sets one up
with Gufo's models of every kind: chat, pictures, speech, transcription, video, music, embeddings
and reranking. Connect it with **Add** on **Accounts and apps**, at the address multi-gufo gives
it or at the one you give (`LLAMA_SWAP_URL`): one you start yourself listens on port 8080 unless
told otherwise. It needs a key only when its configuration asks for one. To have a model of every
kind, set it up with `multi-gufo pull extended && multi-gufo gen`.

Up to 0.102.0 this provider was called `multi-gufo`. The
[update](/docs/getting-started/#upgrade) moves what a home holds under that name.

Its list says what each model makes where its configuration says it, as multi-gufo's does, and
Bazilion goes by that, never by a model's name. **Chat** offers its chat models, each with its
context window and whether it reads pictures, and a new connection
[takes all of them](#connecting-takes-all-of-it), `chat` first.
**Images**, **Video**, **Music and sound**, **Speech** and **Transcription** each offer the models
it lists for them, as `llama-swap:<model>`, asked when the chooser opens; a speech model is
offered when it names its voices. Five abilities are done by its models alone, and their lines
show once it lists a model for them: **Voice design**, **Voice cloning**, **Picture to SVG**,
**Decisions** and **Moderation** ([more kinds of models](/docs/tools/#more-kinds-of-models)).
[Memory search](/docs/tools/#memory-search) runs on its
embedding model (`llama-swap:embed`) and its reranker (`llama-swap:rerank`). Its page, after
**Refresh**, and `bazilion provider models llama-swap` say which setting takes each of its other
models. A model its configuration says nothing of is a chat model, as on any other local server,
and so is one its list says calls tools or reasons, and nothing of what it writes. Where
llama-swap works out by itself what a model reads and writes once it has loaded it, it takes a
llama.cpp model for one that writes text: say `embeddings` or `reranker` among the capabilities
of a model that embeds or reranks, in the server's configuration, or it is listed, and offered,
as a chat model.

#### Connecting takes all of it

The form that connects a llama-swap server has everything it lists ticked, and saves nothing
until you connect:

- **Models your Agents can use**: every name its list says is for chat, which is each chat
  model, the other names the server gives them and its
  [selectors](#whichever-model-is-loaded). `chat` comes first: the test asks that one, so no
  other model is loaded to try the connection, and on a first run the Default template starts
  with it. A model the list says nothing of (a llama-swap whose configuration states nothing
  about it) is not ticked with them, since it may be one that embeds or transcribes: it is
  offered as on any other server of your own.
- **What else your Agents can do with it**: each line of **What Agents can do** that has no
  model yet and that the server has a model for, with the model it gets. That is the name the
  stack gives the use (`image`, `svg`, `video`, `music`, `transcribe`, `speech`,
  `speech-design`, `speech-clone`, `decide`, `moderation`), which follows whichever model the
  stack puts there, or the first model listed for it where the server has no such name.
  **Memory search** is one line for its embedding model (`embed`) and its reranker (`rerank`),
  and turns on **By meaning, reranked** in a home where how notes are found was never chosen.

![The form that connects a llama-swap server: its chat names ticked, chat first, and a ticked line for each of Images, Picture to SVG, Video, Music and sound, Transcription, Speech, Voice design, Voice cloning, Decisions, Moderation and Memory search, each with the model it gets.](/screenshots/connect-llama-swap.webp)

Untick what you want to leave out. A line that has something is not offered and stays as it
is: a model of this server or of another account, a saved **None**, a value in the daemon's
environment. A memory search you set to **By their words** is given nothing, and one set to
**By meaning** no reranker. Fallbacks and the Speech voice are not set. Every line can be
changed on its own page later.

What is ticked is held against the server's list and your settings once more when it is saved.
A line that got a model meanwhile, in another window or from a terminal, keeps it: nothing is
saved then, the form says which line it was and reads the list again.

A server that was connected before, or that lists more since, is taken from its page: after
**Refresh** it says what is not in use yet, its chat names that are not in Chat and the lines
that still have no model, and **Add everything** opens them with the same ticks and adds them
together to what is there, replacing nothing. Models its list says nothing of are named apart:
**Choose models** adds the ones that are chat models.

```sh
bazilion provider connect llama-swap                 # all of it; prints what it set
bazilion provider connect llama-swap --models chat --no-abilities   # one chat model, nothing else
bazilion provider models llama-swap                  # in use, offered, and what is not in use yet
bazilion provider models llama-swap --all            # add what is not in use yet
bazilion provider models llama-swap chat,chat-1m     # exactly these in Chat
bazilion config set BAZILION_IMAGE_MODEL llama-swap:image
```

`provider connect` takes all of it on a first connection, and fills nothing when it connects a
server again; `--models` names the chat models, and `--no-abilities` leaves the other settings
alone. `provider models --all` adds to what is in Chat, and names the models it did not take
because the list says nothing of them. Disconnecting the server takes its models out of the
lines that chose them, and a memory search that was **By meaning, reranked** with its
reranker is again what it is before anything is chosen.

#### Its names and its windows

From multi-gufo 0.4.1 each model has its own name (`qwen4-35b`), and what it is for is another
name the server gives it (`chat`, `image`, `video`). Both can be chosen, and the choosers say
which is which: a model's own name stays on that model, while `chat` follows whichever model the
stack makes its default chat model. In the chat-model picker, **Show other names** lists them.

Each chat model with a context of a million tokens is listed twice: the plain name with 524,288
tokens, and `<name>-1m` with 1,048,576 (`chat` and `chat-1m`). The smaller one fits beside the
video model, so an Agent can go on chatting while a video renders. Bazilion never moves a
conversation from one to the other: each name has its own prompt cache and the two are not loaded
together, so a conversation that moves is read again from its start. Choose the `-1m` model for a
conversation you expect to be very long; the plain one is compacted near its window like any
other. A turn reads the window from the listing, so it knows it before the model is loaded.

A model loads when it is first asked, from seconds to a few minutes. The Agent's line says so
meanwhile, with the stage the server reports (`loading qwen4-35b: loading weights, 45 s`), for
its chat model and for the model of a picture, a voice or a transcription alike, and then how
far the model has read what it was sent
([what an Agent is doing](/docs/web-interface/#what-an-agent-is-doing)).
Bazilion sets no time limit on a llama-swap request; stopping the turn ends it. What the server
refuses reaches the Agent in its words. Video needs a stack made by multi-gufo 0.3.0 or later: it
goes to llama-swap's own `/v1/videos`, which keeps the video model loaded until the video is
downloaded. A music or sound job still ends if llama-swap swaps its model out for another request
meanwhile, and sound effects need a music model that makes them.

#### Whichever model is loaded

Loading a model takes time, and a large one often has to make room first. llama-swap can give
several models one more name, a selector: asked by it, the server answers with one of them,
chosen at each request, one already loaded before one it would have to load. An Agent whose work a
small model does can so be given "a small model, or a larger one": while a large model is loaded
for other work, that one answers, and nothing is unloaded and loaded again for the Agent.

multi-gufo 0.7.0 or later writes three of them for a stack that sorts its text models by size:
`at-least-small`, `at-least-medium` and `at-least-large`. In a configuration of your own:

```yaml
selectors:
  small-or-larger:
    strategy: warm
    targets: [small-model, large-model]
```

Bazilion lists a selector among the server's chat models when every model it names is a chat
model the server lists. Its page and `bazilion provider models llama-swap` say which models it
stands for, and it is chosen like any other model: for an Agent, a template, a fallback. Since any
of its models may answer the next request:

- its context window is the smallest of theirs, and a conversation is summarized by that one: a
  single model with a small window makes the whole name that small;
- it reads pictures only when all of them do;
- the **Reasoning** menu offers the levels all of them have. When they share none, no level is
  sent, and each model reasons at its own default.

A reply says which model answered, beside its time, where the server names another model than the
one asked, as it does for a selector. Which model answers is the server's choice at every request:
Bazilion does not keep a conversation on the model that began it, and a model that takes one over
reads it from its start. Selectors of embedding, reranking and media models are not offered.

### The fallback model

When a provider refuses a reply for good (a usage limit, an outage, an expired sign-in, once Pi
will not ask again), the **fallback model** answers that turn instead, once. The next turn starts
on the Agent's own model again. It never steps in for a turn you stop, for a conversation too large
for any summary, or in place of itself.

- **For every Agent**: **Setup → What Agents can do**, **Chat**, or
  `bazilion config set BAZILION_FALLBACK_MODEL anthropic:claude-sonnet-5-5`. None until you choose
  one.
- **Per Agent**: **Fallback** under **Model** in the **Agent** tab, or
  `bazilion agent edit <agent> --fallback-model <provider:model>`; `off` gives that Agent none,
  `""` Setup's again.

The chooser warns when a model is on the same account as the model it stands in for, since a usage
limit stops both; when it reads text only while the Agent's model reads pictures (the pictures are
left out of the turn it answers); and when its window is not known, since it cannot answer then.
The conversation says who did not reply, who answered instead, and marks each reply the fallback
wrote ([conversations](/docs/conversations/)).

### A model and a fallback for each ability

[Images](/docs/tools/#image-generation), [video, music and sound](/docs/tools/#video-and-sound), and
[speech and transcription](/docs/tools/#speech) work as chat models do: a default for every Agent, a
fallback behind it, and a choice of its own for any Agent template or Agent.

![Setup, Images: the default model and its fallback for every Agent, the models you can choose from with the accounts that would add more, then each template and Agent with Change.](/screenshots/ability.webp)

| | Web | CLI |
| --- | --- | --- |
| Every Agent | the ability's page, **For every Agent** | `bazilion config set BAZILION_IMAGE_MODEL …`, `BAZILION_IMAGE_FALLBACK_MODEL …` |
| A template | the same page, **Templates and Agents**, or the template's settings | `bazilion agent-template edit writer --ability images=…` |
| One Agent | the same page, or **Pictures, sound and speech** in its **Agent** tab | `bazilion agent edit mira --ability images=… --ability-fallback images=…` |

The abilities are `images`, `video`, `audio`, `transcription` and `speech`; the settings are
`BAZILION_<IMAGE|VIDEO|AUDIO|TRANSCRIPTION|SPEECH>_MODEL` and `…_FALLBACK_MODEL`. The five that
only a llama-swap server's models do are `voice-design`, `voice-cloning`, `svg`, `decisions` and
`moderation`, with `BAZILION_<VOICE_DESIGN|VOICE_CLONING|SVG|DECISIONS|MODERATION>_MODEL` and
`…_FALLBACK_MODEL` ([more kinds of models](/docs/tools/#more-kinds-of-models)); in an Agent's
tab and a template's settings the last two are in a group of their own, **Decisions and
moderation**.

- An Agent follows its template, and a template follows Setup, each for the model and for the
  fallback apart, until you choose. **None** (`off`) is a choice too: that Agent does not have the
  ability, or has no fallback. `--ability images=` follows again.
- The fallback steps in when the provider cannot take the request: a usage limit, no credit, a
  sign-in that ran out, an outage, a server that is not running. It does not when the provider
  refuses what was asked for, nor once a video or a picture has been started, since both would be
  paid for. The Agent is told which model answered.
- An account you disconnect leaves these choices as they are: the fallback does the work, or the
  ability stops, until you choose again.

## Settings and secrets

Settings are environment-variable-shaped keys. Set them under **Setup** ([the tools](/docs/tools/#setting-the-tools) on **What Agents can do**), or:

```sh
bazilion config list                              # every setting, and what is in effect
bazilion config set BAZILION_BASH_SANDBOX docker
bazilion config set BAZILION_BROWSER=chrome BAZILION_BROWSER_ATTACH_URL=http://127.0.0.1:9222
bazilion config rm BAZILION_BROWSER                        # back to its default
```

A value is checked before it is stored, on the page and by `config set`: a choice must be one of
its values, a switch `true` or `false`, a number whole and in range, an address `http://` or
`https://`. With `NAME=value` pairs, either all are stored or none.
`bazilion config set NAME` with the value left out asks for it without showing what you type,
so that a key is neither in your shell's history nor in the list of processes; it can be piped
in too.

Secrets (API keys, tokens) are stored as AES-256-GCM envelopes in the `secrets` table, with a key
derived from the bootstrap token in `auth.json`; other values are plain text in `config`. Anyone
who can read both `bazilion.db` and `auth.json` can decrypt the secrets. The daemon's own
environment wins over stored secrets, which win over stored config.

The settings you are most likely to change:

| Key | Default | |
| --- | --- | --- |
| `BAZILION_BASH_SANDBOX` | asked at first run | `docker` runs each `bash` command in a fresh network-less container, `off` on your computer as you ([coding](/docs/coding-environment/#host-or-docker)) |
| `BAZILION_BASH_SANDBOX_IMAGE` | `debian:bookworm-slim` | the local Docker image |
| `BAZILION_BASH_APPROVAL` | `off` | `ask` pauses flagged shell commands until you allow them; `review` asks a review model first |
| `BAZILION_MEMORY_SEARCH` | `meaning` | `keywords` or `reranked`: how Agents find their Team's notes ([memory search](/docs/tools/#memory-search)) |
| `BAZILION_MEMORY_EMBEDDINGS` | none | the embedding model a search by meaning runs on, as `provider:model`; without one notes are found by their words ([memory search](/docs/tools/#memory-search)) |
| `BAZILION_MEMORY_EMBEDDINGS_FALLBACK` | none | the embedding model asked when the first one's provider cannot answer; it embeds every note too |
| `BAZILION_MEMORY_RERANKER` | none | the reranker a reranked search runs on, as `provider:model`, of llama.cpp or llama-swap |
| `BAZILION_MEMORY_RERANKER_FALLBACK` | none | the reranker asked when the first one's provider cannot answer |
| `BAZILION_WEB_SEARCH` | `auto` | `brave`, `searxng`, `tavily`, `exa`, `native` or `off` ([web research](/docs/tools/#web-research)) |
| `BAZILION_IMAGE_MODEL` | `off` | the image model and account ([image generation](/docs/tools/#image-generation)) |
| `BAZILION_VIDEO_MODEL` | `off` | the video model and account ([video and sound](/docs/tools/#video-and-sound)) |
| `BAZILION_AUDIO_MODEL` | `off` | the music and sound model and account ([video and sound](/docs/tools/#video-and-sound)) |
| `BAZILION_SPEECH_MODEL` | `off` | the speech model and account ([speech](/docs/tools/#speech)) |
| `BAZILION_SPEECH_VOICE` | the model's first voice | the speech model's voice id (`bazilion speech voices` lists them; changing the model forgets it) |
| `BAZILION_TRANSCRIPTION_MODEL` | `off` | what turns speech into words: voice notes and audio you send, dictation, `transcribe` ([speech](/docs/tools/#speech)) |
| `BAZILION_VOICE_DESIGN_MODEL`, `BAZILION_VOICE_CLONING_MODEL` | `off` | the llama-swap speech models that make a voice from a description and from a recording ([more kinds of models](/docs/tools/#more-kinds-of-models)) |
| `BAZILION_SVG_MODEL` | `off` | the llama-swap model that draws a picture again as SVG |
| `BAZILION_DECISIONS_MODEL`, `BAZILION_MODERATION_MODEL` | `off` | the small llama-swap models that answer questions with how sure they are, and that say whether a text is safe |
| `BAZILION_BROWSER_ENABLED` | `true` | the managed browser ([browser](/docs/tools/#managed-browser)) |
| `BAZILION_BROWSER` | `own` | `chrome` makes Agents work in [your running browser](/docs/tools/#your-running-browser) |
| `BAZILION_BROWSER_TAB_GROUPS` | `bazilion` | `team` puts each Team's tabs in your Chrome into a tab group of its own ([your running browser](/docs/tools/#your-running-browser)) |
| `BAZILION_UPDATE_CHECK` | `true` | `false` stops the daily look for a newer release ([upgrade](/docs/getting-started/#upgrade)) |
| `BAZILION_BACKUP_SCHEDULE` | `off` | `daily` or `weekly`: Bazilion backs itself up into `BAZILION_BACKUP_DIR`, keeps `BAZILION_BACKUP_KEEP` archives (7) and encrypts them to `BAZILION_BACKUP_RECIPIENT` when one is named ([backup](/docs/backup-recovery/#on-a-schedule)) |
| `BAZILION_SUMMARIES_AHEAD` | `true` | `false`: a long conversation is summarised only when a turn gets to the end of its model's window, and that turn waits meanwhile ([summaries ahead of time](/docs/conversations/#summaries-ahead-of-time)) |
| `BAZILION_PUBLIC_ORIGIN` | none | the HTTPS address other devices open Bazilion at, through Tailscale Serve ([private access](/docs/private-access/#set-up)) |
| `BAZILION_RECORD_REQUESTS` | `false` | Developer tools: each request sent to the model is kept with its conversation ([developer tools](/docs/developer-tools/)) |

Read only from the process environment:

| Variable | |
| --- | --- |
| `BAZILION_HOME` | the home directory (default `~/.bazilion`) |
| `BAZILION_DAEMON_HOST`, `BAZILION_DAEMON_PORT` | the daemon listener (default `127.0.0.1:22946`) |
| `BAZILION_HOST`, `BAZILION_PORT` | the web UI listener when run as its own service (default `127.0.0.1:22945`) |
| `BAZILION_SCHEDULER=off` | no schedules or inbox wakes |
| `BAZILION_SCHEDULER_TICK_MS` | the scheduler tick (default 5000) |
| `BAZILION_SERVER`, `BAZILION_TOKEN` | point the CLI at another daemon |

## Access tokens

The bootstrap token in `auth.json` is created on first start. The CLI uses it by itself, and the
web login accepts it. It cannot be revoked, but it can be replaced when it has leaked: **Replace**
on its row under **Setup → You and your devices**, **Signed in**, or `bazilion token replace`. The old one stops signing in at
once, the browsers signed in with it are signed out (other than the one that asked), and the
saved secrets are encrypted again with the new one ([security](/docs/security/#when-something-leaked)).
Give every other browser, phone or remote CLI its own device token, on the same page or:

```sh
bazilion token create personal-laptop          # --expires-days 90 for one that expires
bazilion token list
bazilion token revoke <id>
bazilion token replace                         # a new bootstrap token in auth.json
bazilion session list
bazilion session revoke <id>
```

The plaintext is shown once. Every token has full access, and a device token expires only when
created with `--expires-days`. The browser exchanges a token for a session cookie, which ends
after 30 days without use or when its token is revoked.

## Schema

Since 0.63.0 the daemon migrates the database when it starts: it copies it to `upgrades/` first,
applies the release's migrations in one transaction and commits only when the result matches the
schema the release ships. A home that a later release has already upgraded is refused untouched.
`bazilion.db` and `auth.json` are a pair: when only one of them exists, or they do not match, the
daemon refuses too. See [Upgrade](/docs/getting-started/#upgrade) and
[Reset a home](/docs/getting-started/#reset-a-home).

## On-disk layout

```text
~/.bazilion/                  # or $BAZILION_HOME
  bazilion.db                 # every record, settings, encrypted secrets, tokens, saved results
  auth.json                   # bootstrap token; the CLI's remote target after `bazilion login`
  daemon.pid                  # PID of the running daemon
  agents/<id>/                # SOUL.md ROLE.md IDENTITY.md [BOOTSTRAP.md], sessions/, uploads/, [requests/]
  teams/<slug>/               # Team workspace (a directory, or a symlink to a project)
  memory/<team>/              # a Team's memory notes
  memory/.search.sqlite       # the search index of notes and conversations, made again from them
  profiles/<id>/              # Agent templates
  skills/<name>/              # SKILL.md and helper files
  browsers/<agent-id>/        # managed browser profile (cookies, logins)
```

A Team registered with `--link` is a symlink under `teams/`; reset and uninstall remove the link,
never the project it points to.
