---
title: Follow-up queue
description: Tell a working Agent something now, or let a message wait in its queue and run as its own turn, oldest first; edit, remove, pause and resume follow-ups from the web, the CLI or Telegram.
---

A message sent while an Agent is busy is not lost. It is either told to the Agent now, which
reads it during the work, or it waits in the Agent's follow-up queue and runs as its own turn
when the Agent is free, oldest first, in the conversation it was sent to.
Follow-ups queued from the web or the CLI cannot ask questions, since nobody streams their turn. A
command or [MCP tool](/docs/tools/#tools-that-ask-first) that needs your approval waits for you, as
in a chat: on its card in the open conversation, in Attention and on your devices, with
`bazilion approval` in a terminal, and in the Agent's Telegram topic after half a minute. It
waits as long as it takes. Telegram
follow-ups ask their questions, and the commands and tools that need approval, in their topic.

## Tell a working Agent now

A turn can take a while, and what you think of meanwhile need not wait for its end: "use the
second file, not the first", "skip the tests for now".

- **Web:** while the Agent works on the conversation on screen, **Send** is **Tell now**, and
  Enter tells. The message shows at the end of the conversation, on every page that shows the
  turn, with a line under it: the Agent reads it after the step it is at. Once the Agent has it,
  it is a message of yours like any other, at the place where the Agent read it. **Queue
  follow-up**, beside **Tell now**, keeps what you typed for after the turn instead.
- **CLI:**

  ```sh
  bazilion agent tell <agent> --message 'Use the second file' [--file ./notes.txt] [--image ./chart.png]
  bazilion agent tell <agent> --message 'Skip the tests' --conversation <conversation-id>
  ```

  It answers `told: the Agent reads it after its current step`, or `no turn took it: queued as
  follow-up <id>`.

The step the Agent is at ends first: the reply it is writing, and every tool call that reply
made, a long command included. Nothing is cut short; to interrupt, press **Stop**. Files and
pictures come with the message as with any other.

Only a turn of the message's own conversation is told. While the Agent works in another
conversation (a schedule set in an earlier one, a request from another Agent), **Send** is
**Queue follow-up**, and so it is while the Agent is held without a turn that runs: one that
waits for your answer after a restart, a compaction, a
[summary made ahead of time](/docs/conversations/#summaries-ahead-of-time). A message the turn
ends before it reads (it was writing its last words, or you stopped it) waits as a follow-up in
that conversation, however full the queue is. **Stop** ends the step the Agent is at too: what
you told it while that step ran is not read by the stopped turn. A helper is not told, and
messages sent in a Telegram topic go to the queue.

## Web

While the Agent runs a turn of another conversation, **Send** is **Queue follow-up**; in the
conversation the turn is of, **Queue follow-up** is the second button, beside **Tell now**.
**Stop** appears while the Agent runs a turn, whichever started it, and cancels that turn. If
follow-ups are waiting, Stop also pauses the queue, so they do not start right away; resume it
when you want them to run. While the Agent's conversation is being summarised ahead of time,
**Stop** ends the summary and pauses nothing.

The **Follow-ups** panel above the composer appears while follow-ups wait, run or have failed, and
while the queue is paused:

- **Edit** changes the text of a waiting follow-up (its attachments stay); **Remove** deletes one
  that is not running.
- **Pause queue** keeps waiting follow-ups from starting; **Resume queue** starts them again.
- When a follow-up finishes, the chat reloads to show its reply. **View conversation** opens the
  conversation it ran in.

## CLI

```sh
bazilion queue list <agent>                     # waiting, running and failed, and turnActive
bazilion queue add <agent> --message 'Review the next section' [--file ./report.txt] [--image ./chart.png]
bazilion queue edit <agent> <item> --message 'Revised request'   # text only; attachments stay
bazilion queue rm <agent> <item>
bazilion queue pause <agent>
bazilion queue resume <agent>
bazilion agent cancel <agent>                   # Stop: pauses the queue when follow-ups wait
```

## Telegram

Messages in a bound Agent topic go through the same queue; a message Telegram delivers twice is
queued once. `/queue` lists waiting messages, `/queue drop <n|all>` removes them, `/stop` cancels
the running turn (and pauses the queue when messages wait) and `/resume` resumes it. A queued
message that fails, is cancelled or is removed gets a short reply in the topic.

## Restarts and limits

- A follow-up whose turn was running when Bazilion stopped goes on by itself at the next start:
  the Agent is told that Bazilion was stopped and has started again, and to check what its
  unfinished step left before it carries on
  ([what a stop does to running work](/docs/operations/#what-a-stop-does-to-running-work)).
- A turn that already went on that way and is cut again before one of its own steps ended is
  not taken up a second time: its follow-up is marked failed and not run again, and the Agent's
  queue is paused; **Attention** shows it until you resume (**Resume queue** on its item).
- A follow-up that fails for any other reason (a refused key, a rate limit) is a failed turn in
  **Attention**, where **Try again** puts it back in the queue with its text and attachments
  (`bazilion attention retry <key>`).
- Restoring a backup behaves like a restart at the moment the backup was taken: follow-ups still
  waiting in the backup run again, even if they already ran after the backup was made. A turn
  that was running then is not gone on with: a backup holds no work in progress.
- Up to 20 waiting or running follow-ups per Agent, 64 KiB of text and 16 attachments (25 MiB) each,
  and 256 MiB of follow-up attachments in total. Finished follow-ups count towards that total until
  they are deleted, seven days after they ended.
