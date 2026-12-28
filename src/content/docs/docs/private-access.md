---
title: Private access
description: Reach the web UI from a laptop, phone or tablet over Tailscale Serve, with one device token per device; put it on a home screen and be notified while it is closed.
---

For the steps with pictures, from installing Tailscale to the first notification, see
[On your phone](/docs/phone/). This page is the reference.

To use Bazilion from a laptop or phone elsewhere, publish the web UI over Tailscale Serve:
tailnet-only HTTPS in front of the loopback web listener. The daemon and the web UI both stay on
loopback. A public reverse proxy and exposing the daemon directly are not supported, and
Tailscale Funnel, which opens the same address to the whole internet, is refused: Bazilion
answers nothing that came in through it.

## Set up

Install Tailscale on the host and on your devices. Serve needs HTTPS certificates on your
tailnet: in the Tailscale admin console, on the **DNS** page, turn on MagicDNS, then
**Enable HTTPS** under **HTTPS Certificates**. The host's name and the tailnet's name are then
published in the public certificate logs.

On a Mac, the Tailscale app keeps its command inside the app, and a shell has no `tailscale`
(the standalone app adds one with **Settings → CLI integration → Install Now**). Name it first,
and add the line to `~/.zshrc` to keep it:

```sh
alias tailscale=/Applications/Tailscale.app/Contents/MacOS/Tailscale
```

Then, on the host:

1. Put Tailscale Serve in front of the web UI. It prints the address it serves:

   ```sh
   tailscale serve --bg --https=443 http://127.0.0.1:22945
   tailscale serve status --json       # must show Serve on the web port, never Funnel
   ```

2. Give Bazilion that address: **Setup → You and your devices**, **From other devices**, or

   ```sh
   bazilion config set BAZILION_PUBLIC_ORIGIN https://your-host.your-tailnet.ts.net
   ```

The address holds from the next request, with nothing restarted, and however Bazilion is started:
from a terminal, as the Bazilion app or as a service. `bazilion config rm BAZILION_PUBLIC_ORIGIN`
takes it away. It must be exact: `https://`, the name (and a port, when Serve uses another than
443), and nothing after it.

Bazilion then has two addresses:

- **The host itself** keeps `http://127.0.0.1:22945`, with sessions of its own.
- **Other devices** use the HTTPS address. Their cookies are `__Host-` cookies, sent over TLS
  only, and a session of one address is not read at the other.

A request that names any other host is refused, with a line that says how to set the address.
What Serve passed on is never taken for the host itself, whatever name it asks for: Serve, set up
as above, marks everything it forwards (`X-Forwarded-Host` and the like), and Bazilion answers at
`127.0.0.1` only what carries no such mark. A forwarder that adds no mark, such as Serve's TCP
forwarding, is not supported.

`BAZILION_PUBLIC_ORIGIN` in the daemon's environment does the same and wins over the saved
address; the daemon then does not start on a `BAZILION_DAEMON_HOST` other than loopback. A saved
address is left aside by a daemon or a web server that listens beyond loopback. When the two run
as separate services (`bazilion serve` with `BAZILION_DAEMON_HOST`/`BAZILION_DAEMON_PORT`, the
web server with `BAZILION_HOST`/`BAZILION_PORT`), only the daemon needs it.

Check from another machine that ports 22945 and 22946 are not reachable and that the HTTPS name does
not resolve off the tailnet. See the
[Tailscale Serve reference](https://tailscale.com/docs/reference/tailscale-cli/serve) for setup on
your tailnet.

## Sign in

Open the HTTPS origin on a tailnet device and log in with a token: the bootstrap token
(`bazilion token show-local` on the host) or a device token. The daemon turns it into a session
cookie; the browser does not keep the token. A session ends after 30 days without use.

Give each browser, phone or remote CLI its own device token, on **Setup → You and your devices**,
**Signed in**, or with the CLI. The plaintext is shown once. Every token has full access (with
`BAZILION_BASH_SANDBOX=off` that includes running host commands through an Agent) and expires only
when you ask:

```sh
bazilion token create personal-laptop               # --expires-days 90 for one that expires
bazilion token list
bazilion session list
```

## Phones and tablets

On a phone or tablet with Tailscale connected, open the same HTTPS origin in the browser and sign
in with its own device token. There is no native app: Bazilion is its web UI, which works at
phone widths, goes on the home screen and notifies you there while it is closed.

Add it to the home screen:

- **iPhone and iPad:** in Safari, **Share**, then **Add to Home Screen**.
- **Android:** in Chrome, the menu, then **Install app** (or **Add to Home screen**).

Opened from there, it has its own window, without the browser's bars, and stays signed in as any
browser does: a session ends after 30 days without use.

### Notifications

They are off until you turn them on, on each device, from that device: the person menu, **Notify
me on this device**, or **Setup → You and your devices**, **Notifications**. The browser asks
you once. On an iPhone or iPad this works for the installed app only, not in a Safari tab. A
browser that never did this before first signs on to its push service, which can take half a
minute: the device is listed once that is done, and an open page notifies meanwhile.

A device is notified when:

- **an Agent starts waiting for you:** a question, a secret or something it asks you to do, a
  command or a tool call to approve. Tapping it opens the conversation, where you answer;
- **an Agent ends a turn of a conversation with you:** your own message or follow-up from the web
  or a terminal, and what the Agent goes on with by itself afterwards for that work: a
  background job, a helper or a picture that ended, your answer to something it asked you to
  do, a teammate's reply to what it asked;
- **a schedule's run ends:** every schedule, whoever set it, unless it is made quiet: **Stop
  notifying me** in its menu under Schedules, the switch when adding or changing it, or
  `bazilion schedule notify <id> off`. What the run starts in the background tells you too.

The notification starts with what the Agent said, or says why it stopped. Not: a turn you
stopped, a Telegram turn (its reply is in Telegram), a quiet schedule, a request from another
Agent, nor what any of those start in the background. Failed schedules and background turns are
in **Attention** too, and [Telegram can send those](/docs/attention-notifications/).

**Nothing is sent while a Bazilion page has the focus, on any device.** What a page in front of
you shows needs no notification. It is held back instead:

- an Agent that still waits when you stop looking is announced then;
- a turn that ended while a page was in front of you is not announced at all.

A page that is behind another window, a locked phone or a closed laptop does not count as
looking: a page says it has the focus every 30 seconds and is believed for 75, so a phone
locked without a word delays what follows by up to that long. A turn that ends in the second
or two between your looking away and the page's word reaching Bazilion counts as seen. A
Bazilion window left in front on a computer you walked away from does count, until its screen
locks.

### The devices that are notified

That page lists them, with when each last was, and has **Send a test** and **Remove**
for each. From a terminal:

```sh
bazilion notification device list
bazilion notification test                  # to every device; --device <id> for one
bazilion notification device rm <id>
```

A device belongs to the browser session that turned it on. Logging out there, revoking that
session or its token, or 30 days without opening Bazilion on it ends its notifications. A
device removed from elsewhere asks again the next time Bazilion is opened on it with
notifications still on: turn them off on the device, or end its session, to stop it for good.

### What leaves your computer

A notification that arrives while Bazilion is closed travels through the push service of the
device's browser: Google's for Chrome and Android, Apple's for Safari, iPhone and iPad,
Mozilla's for Firefox. This is the one part of Bazilion that uses a service you did not choose,
and it is off until you turn it on.

- Bazilion encrypts each notification for the one browser that asked. The push service carries
  it and can read none of it: not the Agent's name, not the question.
- The push service does see that a message goes to that browser, when, and how large it is.
- It names no contact of yours: the sender is identified by a key made for this home, kept
  encrypted with the other secrets, and by the project's address.
- What a notification shows is on the device's lock screen, as its settings allow.

A browser without a push service (some Chromium builds, Brave unless you allow it) is notified
by an open Bazilion tab instead: for what waits for you, while that tab is open and Bazilion is
in the background. So is a browser that had notifications on before 0.71.0: nothing of it goes
through a push service until you press **Also while Bazilion is closed** on the card.

Not there: a notification for a quiet schedule's failed run, a failed background turn or a new
release; quiet hours of Bazilion's own (use the device's Focus or Do Not Disturb); taking a
notification back when you answer elsewhere; working offline. Notifications were tried through
Google's push service with Chrome on a Mac and through Apple's with an iPhone; an iPad and an
Android phone have not received one yet.

## A remote CLI

A remote CLI talks to the same HTTPS origin. Set `BAZILION_SERVER=https://your-host.your-tailnet.ts.net`
and `BAZILION_TOKEN=<device token>` in its environment, or save the pair:

```sh
bazilion login --server https://your-host.your-tailnet.ts.net   # asks for the device token
bazilion logout                     # back to the local daemon
```

`login` checks the token against the server first (`--skip-verify` skips that) and stores the
remote in the local `auth.json`, so it needs a machine that has run `bazilion serve` once;
elsewhere use the two environment variables.

## Lost device

Revoke its token with `bazilion token revoke <id>` or under **Setup → You and your devices**, **Signed in**; every browser session
opened with it ends at once. A single session can be revoked with `bazilion session revoke <id>`.
The bootstrap token cannot be revoked, but it can be replaced: **Replace** on its row there, or `bazilion token replace` on the server. The old one stops signing in at
once, and `bazilion token show-local` prints the new one on the server. A remote CLI that used
the old one signs in again ([security](/docs/security/#when-something-leaked)).

## Troubleshooting

- **"Bazilion is not set to answer at this address":** give Bazilion the address the device used,
  exactly as Tailscale Serve prints it, under **Setup → You and your devices** on the host. If the card there
  reads **Not in use**, Bazilion was told to listen beyond the host (`BAZILION_DAEMON_HOST` or `BAZILION_HOST`): have
  it listen on `127.0.0.1` again.
- **"Its daemon does not answer":** Bazilion is restarting; try again in a moment.
- **Origin or CSRF error:** use the exact HTTPS address Bazilion was given. When the address is
  in the environment instead, restart Bazilion after changing it.
- **Phone cannot connect:** check that both devices are on the tailnet and its access rules allow
  the connection, then `tailscale serve status`.
