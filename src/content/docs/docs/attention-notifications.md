---
title: Attention notifications
description: Send new Attention items to the Telegram bot's service topic, by kind and with quiet hours, from the web or the CLI.
---

**Attention** lists what needs you: an Agent's questions and commands waiting for approval,
failed schedules, stopped exchanges between Agents, Agent queues paused after a daemon
restart, and failed background turns (see
[Daily operations](/docs/operations/#attention)). Bazilion can post new items to the
[Telegram](/docs/telegram/) bot's service topic, so they reach your phone. This is off by default.
Questions and commands waiting for approval are not posted here: they go to the Agent's own topic
(see [Telegram](/docs/telegram/)), and your devices are
[notified](/docs/private-access/#notifications) of them while no Bazilion page has the focus,
also while Bazilion is closed.

Each new open item of a selected kind is sent once, with its title, Agent and Team. When Bazilion
has an address for other devices ([private access](/docs/private-access/)) the notice links to the
item; otherwise open **Attention** in the web UI. A notice resolves nothing.

## Failed background turns

A turn nobody was watching can fail where you would not see it: a follow-up sent from the web, a
terminal or Telegram, or a turn an Agent ran for new mail. Attention lists them as one item per
Agent and cause, so an expired key or a rate limit is one line however many turns it stopped,
with what the provider said. **Acknowledge** sets it aside; a later failure of the same cause opens
it again. Once what failed is set right (another model, a key, a server back up), **Try again**
(**Try all 3 again** for an item of several) gives a failed follow-up its place in the queue again,
with its text and attachments, the messages a turn for new mail was given back to their Agent, and
a turn for an update (a job that ended, a picture that is ready) its updates again;
`bazilion attention retry <key>` does the same. Trying again or removing the failed follow-ups
takes them off. Turns for new mail and for an update are kept in the daemon's memory, so a restart
forgets them; their messages stay failed in the Mailbox, where **Try again** still works, and a
turn for an update that failed before the restart has no **Try again**.

A failed schedule run has **Try again** too, which runs the schedule once more now, in the
conversation it ran in; a queue paused by a restart has **Resume queue**.

They can be sent to Telegram like the other kinds: tick **Failed background turns**. A choice of
kinds saved before 0.56.0 does not include them.

## Configure

On the web: **Attention notifications** on **Setup → You and your devices**, **Telegram**. Switch
it on, pick the kinds, optionally set quiet hours, and save. From the CLI:

```sh
bazilion telegram notices show
bazilion telegram notices set --enable
bazilion telegram notices set --kinds turn_failure,schedule_failure
bazilion telegram notices set --quiet-start 22:00 --quiet-end 07:00 --timezone Europe/Warsaw
bazilion telegram notices set --clear-quiet-hours
bazilion telegram notices set --disable
```

The kinds are `schedule_failure`, `exchange_stopped` (an exchange between Agents stopped),
`queue_interrupted` and `turn_failure`.

## How sending works

- Items that were already open when you switch notifications on are not sent; only items that
  open or change afterwards are.
- During quiet hours (start inclusive, end exclusive, in the given IANA timezone; overnight
  ranges work) nothing is sent; waiting notices go out when quiet hours end.
- The daemon checks every 30 seconds and sends at most 10 notices per check. Nothing is sent while
  the bot is stopped. A notice that fails to send is tried again on the next check.
- An item that is resolved and later opens again is sent again. A notice cut off by a daemon
  restart can arrive twice, and restoring a backup repeats notices sent after the backup was taken
  for items that are still open.
