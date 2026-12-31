---
title: Daily operations
description: Diagnose an Agent that does not answer, inspect schedules and work through Attention.
---

## Diagnose an Agent that is not answering

```sh
bazilion doctor
bazilion agent list
bazilion attention list
```

1. `bazilion doctor` checks the home, the database, skills, providers, web search and the Docker
   image. Make sure the CLI talks to the daemon you mean (`BAZILION_SERVER`, `BAZILION_HOME`).
2. Check the Agent's provider. **Setup → Accounts and apps** and `bazilion provider list` say what its last
   test found; `bazilion provider test <provider:model>` asks the Agent's own model now.
3. Open the Agent's chat and read the error or the failed tool result. For Telegram, also run
   `bazilion telegram health`.
4. If a message to another Agent failed, check the Team's [policy](/docs/concepts/#team-policy):
   a denied message is an error returned to the sender.
5. If a turn is stuck, cancel it:

   ```sh
   bazilion agent cancel <agent>
   ```

Cancelling does not undo files the Agent wrote or messages it sent. Look at the workspace and the
conversation before asking again.

## A reply the provider refused

When the model's provider refuses a reply, the conversation says which provider and model did not
reply and what the provider said, for example
`ChatGPT (gpt-6.2-sol) did not reply: You have hit your ChatGPT usage limit. Try again in ~N min.`
The terminal, Telegram and the notification on your devices say the same in one line. A refusal
the Agent got past by asking again is not shown.

A [fallback model](/docs/configuration/#the-fallback-model) answers such a turn instead, once, and
the conversation says so: choose one on **Setup → What Agents can do**, **Chat**, on another account
than the one that runs out, and a plan that runs out no longer stops your Agents. Without one, or
when the fallback refuses too, move the Agents that use the plan to another provider until it is
back:

1. Connect another provider on **Setup → Accounts and apps**, if none is there yet. An API key of the same
   vendor (OpenAI beside ChatGPT, for example) is billed apart from the plan.
2. Choose another model for the Agent: the link in the failed reply opens its **Agent** tab, or
   run `bazilion agent edit <agent> --model <provider:model>`. For every Agent of a template that
   uses the template's model: `bazilion agent-template edit <template> --model <provider:model>`.
3. Send your message again. The conversation goes on where it was, with the new model.
4. Once the limit has reset, `bazilion agent edit <agent> --model ""` puts the Agent back on its
   template's model.

Schedules and messages between Agents that run meanwhile fail the same way, and each failure is
in **Attention**.

## Schedules

```sh
bazilion schedule add <agent> --every 300 --message 'Summarise project status' --disabled
bazilion schedule add <agent> --at '2026-12-04 09:00' --message 'Renew the domain'
bazilion schedule list <agent>
bazilion schedule edit <schedule-id> --cron '0 9 * * 1-5' --message 'Weekday check'
bazilion schedule enable <schedule-id>
bazilion schedule history <schedule-id>
bazilion schedule disable <schedule-id>
bazilion schedule notify <schedule-id> off       # quiet: its runs notify no device
```

On the web, open **Schedules** in the Agent's side panel; it and `bazilion schedule list` say when
each schedule runs next. A schedule runs every few minutes, at times a cron expression gives, or
**once**, and then shows as done. **Change…** edits its timing or message. When a run ends, your
[phone and other devices](/docs/private-access/#notifications) are told what the Agent said,
unless the schedule is quiet: **Stop notifying me** in its menu, or `--no-notify` on
`schedule add`.

An Agent sets schedules itself when you ask ("remind me on Friday at nine", "check the deploy
again in two hours"): they run in the conversation they were set in, are marked with the Agent's
name, and you change or remove them like your own. The Agent removes only the ones it set. Times
are this computer's clock. Each occurrence runs at most once and
is never retried: a busy Agent leaves it pending, then it ends succeeded, failed or cancelled. The
history shows each run with its real error, and a failure also shows in Attention. Disabling a
schedule stops future runs, not a turn that is already running.

## Attention

**Attention** lists what needs you. First what an Agent is waiting on right now: a
[question](/docs/questions/) it asked and a command waiting for your approval, the one that has
waited longest first, since each waits until you answer. Then failed schedules, stopped exchanges between Agents,
Agent queues paused after a daemon restart, and background turns that failed (a follow-up or a turn for new mail, one item per Agent
and cause). Open the **Attention** page (the count in the top bar stays current, and the browser tab
counts what waits for you) or:

```sh
bazilion attention summary
bazilion attention list
bazilion attention acknowledge <key>
bazilion attention acknowledge-all          # asks first; --yes to skip
bazilion attention retry <key>              # try again what failed (list --json: retry)
```

Acknowledging a failure, or Agents that went round in circles, records that you saw it; it repairs nothing. A failed
background turn opens again when another fails for the same cause. **Try again** on a failed
follow-up, turn for new mail or schedule run gives it once more, once what failed is set right
([Attention notifications](/docs/attention-notifications/#failed-background-turns)). Questions,
commands and paused queues leave the list when you act on them; a question or a command
also leaves it when its turn is stopped. A restart or an update loses none of them. Attention items can also go to Telegram; see
[Attention notifications](/docs/attention-notifications/).

## What a stop does to running work

An update waits for the turns that run, all but one that only waits for you. A restart of the
service, the installer run again or a power cut wait for nothing. Since 0.104.0 that costs
little:

- **A turn that was running** goes on by itself when Bazilion has started again: a chat's, a
  follow-up's, a Telegram message's, a schedule's run, and one an Agent's own background work
  started. The Agent is told that Bazilion was stopped and has started again, that the step it
  was at did not finish, and to check what it left before carrying on; the conversation shows
  that as an update, **Bazilion started again**. A page that shows the conversation follows it
  again.
- **What waited for you** (a command or a tool to allow, a question, something to do, a
  secret) is kept and waits again ([through a restart](/docs/questions/#through-a-restart)).
- **Once, not in a loop.** A turn that already went on once and is cut again before one of its
  own steps ended, or at the very step it was cut at before, is not taken up a second time,
  since it may be what stops Bazilion: its follow-up or schedule run then shows as interrupted.
  One that waits for you is kept all the same.
- A turn cut before its message was saved in the conversation has nothing to go on with, and
  ends as it did before.
- A step that was cut is not undone and not finished: a command half run stays half run. The
  Agent is told to look before it does it again.
- A helper ends with the stop, and so does a summary being made ahead of time; a teammate's
  message that was being read is given to its Agent again.

## Around a running Agent

- [Conversations](/docs/conversations/): read earlier ones or start a new one.
- [Follow-up queue](/docs/follow-up-queue/): messages sent while the Agent is busy.
- [Agent questions](/docs/questions/): questions the Agent asks you during a turn.
- [Saved results](/docs/results/): files the Agent delivered.

Before an upgrade, read [Upgrade](/docs/getting-started/#upgrade) and
[Backup and recovery](/docs/backup-recovery/).
