---
title: Developer tools
description: See each request Bazilion sends the model, how much the provider read from its prompt cache, and where a request starts differently from the one before it.
---

**Developer tools** show you how a conversation reaches the model: each request a turn sends, with
its tools, system prompt, messages and settings, how many of its prompt tokens the provider read
from its cache, and where a request started differently from the one before it.

That start is what a provider's prompt cache reuses. A request whose tools or system prompt
changed near the top is processed whole again: at the full input price on a cloud provider, and
at full length on a local server such as llama.cpp, where a long conversation then takes a minute
or more before the first word. Developer tools make that visible at a glance.

Available in Bazilion 0.79.0.

![Dev's requests to the model: five bars, the fourth processed almost whole after Dev's SOUL.md changed, the list of requests, and request 4 in detail with "Changed at system prompt".](/screenshots/requests.webp)

## Turn them on

Under **Setup → System**, the **Developer tools** card has one switch, **Record requests to the
model**. From a terminal:

```sh
bazilion config set BAZILION_RECORD_REQUESTS true
```

They are off by default: what they keep takes about as much room again as the conversations
themselves. Turning them off stops recording and keeps what was recorded, to read and to delete.

## Read them

**Requests to the model**, in the conversation's menu at the top right of the chat (and in the
Agent tab of the side panel), opens a sheet for the conversation on screen. It is there while
Developer tools are on, or while the conversation has requests recorded.

- **The bars**: one per request, oldest first. Each splits the request's prompt tokens into those
  the provider **read from the cache** and those it **processed**. A ▾ over a bar marks a request
  whose start changed, or that went to another model: nothing after that point could come from
  the cache. A turn whose bar is processed whole lost the cache. Point at a bar, or move along them
  with the arrow keys, for its figures; a click or Enter opens it.
- **The list**: each request's time, model, prompt tokens with the share from the cache, output
  tokens, how long it took and how long to the first token, and how it started: **First
  request**, **Same start**, or **Changed at tools › schedule_add › description** with the share
  of the prompt before that point, which the cache could still reuse.
- **One request**, in three views:
  - **Contents**: its tools, system prompt, messages and settings, with their sizes, each opening
    to its value and marked the same as in the request before, added, or changed.
  - **Change**: where its start first differs from the request before, with the value then and
    now: what was there struck through, what is there now underlined.
  - **Body**: the request as sent, with **Copy** and **Download**.

**Delete these requests** removes the conversation's recorded requests; the conversation itself
stays.

## Where a start changes

A request is compared with the one before it in the order its provider reads the prompt:
Anthropic and Amazon Bedrock read the tools, then the system prompt, then the messages; other
providers and local servers (llama.cpp, vLLM, Ollama, LM Studio) read the system prompt, then the
tools, then the messages. Messages added at the end keep the start the same; anything else that
differs is where the start changed. Cache markers that move with every request (Anthropic's
`cache_control`, Bedrock's `cachePoint`) do not count. The share kept is an estimate counted in
characters, not in the provider's tokens.

Things that change the start once, and then hold: a skill or teammate added, a setting changed,
an Agent's `SOUL.md` edited. A start that changes on every turn, with nothing changed on your
side, is worth a [bug report](https://github.com/rullopat/bazilion/issues).

## From a terminal

```sh
bazilion conversation requests list <agent> <conversation-id> [--json]
bazilion conversation requests show <agent> <conversation-id> <n> [--json | --body]
bazilion conversation requests rm <agent> <conversation-id> [--yes]
```

`list` shows each request's number, time, model, prompt tokens with the share from the cache,
output, duration and start. `show` shows one: its answer, its start, its parts with their sizes,
and the value before and now where the start changed; `--body` prints the request as sent, as
JSON. `rm` deletes the conversation's recorded requests, and asks first.
`bazilion conversation list <agent>` gives the conversation ids.

## What is kept, and where

For each request: the body as sent to the provider, then the answer's tokens (processed, read
from the cache, written to it, output), how it ended, the time to the first token and the time it
took. Keys and tokens Bazilion knows (its settings' keys, the Agent's secrets, a ChatGPT sign-in)
are replaced by `[REDACTED]` before anything is written; everything else is kept as the provider
got it.

The requests are in `~/.bazilion/agents/<agent-id>/requests/<conversation-id>/`, readable by your
user alone. Each message, tool and setting is kept once, however many requests carry it.
[Backups](/docs/backup-recovery/) leave these folders out, and deleting an Agent deletes them.

Not recorded: the request that summarizes a conversation when it nears the model's window (or
with `/compact`), the review model's verdict on a command, and the requests of image, video,
speech and search tools. A [helper](/docs/tools/#helpers)'s requests are in its own conversation.
