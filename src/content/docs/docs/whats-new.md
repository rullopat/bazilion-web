---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.77.0 bundles Pi 1.7.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.77.0

Published **2026-12-04**. Bazilion settles the names 1.0 will keep: every command, flag, setting and
value that meant two things, or kept an old name, now says one thing, and the CLI refuses a flag a
command does not take. Your scripts need changing once; your home moves by itself. An update no
longer waits forever while Bazilion's extension is connected. The embedded Pi engine stays at
1.7.0; the database moves to schema 13. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.77.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.77.0`. The update from 0.76.0 still runs that release's code: if
**Updating…** stays for more than a few minutes while Bazilion's extension is connected, reload the
extension at `chrome://extensions`, and the update goes on. The database is upgraded when 0.77.0
first starts, with a copy from before kept in `upgrades/`; 0.76.0 refuses a home that 0.77.0 has
run, so going back means putting that copy in place
([upgrading](/docs/getting-started/#upgrade)). Then change your scripts and your environment
once:

| Before | Now |
| --- | --- |
| `bazilion agent delete <id>` | `bazilion agent rm <id>` |
| `bazilion agent-template delete <id>` | `bazilion agent-template rm <id>` |
| `bazilion agent-template update <id> …` | `bazilion agent-template edit <id> …` |
| `bazilion agent-template edit <id> --file IDENTITY.md` | `bazilion agent-template file edit <id> IDENTITY.md` |
| `bazilion agent chat-compact <id> --force` | `bazilion agent chat-compact <id> --yes` |
| `bazilion agent skill add <id> <skill> --allow-warnings` | `bazilion agent skill add <id> <skill> --force` |
| `bazilion agent secret set <id> <NAME> --from-file <path>` | `… --file <path>` |
| `bazilion team-template spawn … --user-md-file <path>` | `… --about-you-file <path>` |
| `bazilion serve --port <n> --host <h>` | `bazilion serve --daemon-port <n> --daemon-host <h>` |
| `bazilion mcp add … --args "-y server"` | `bazilion mcp add … --arg -y --arg server` |
| `bazilion result archive --team <t> --output f.zip` | `bazilion result download --team <t> --output f.zip` |
| `bazilion inbox read <id>` | `bazilion inbox mark-read <id>` |
| `bazilion inbox exchanges <team>`, `inbox stop <id>` | `bazilion team exchange list <team>`, `team exchange stop <id>` |
| `bazilion memory read <team> <note>` | `bazilion memory show <team> <note>` |
| `bazilion queue remove <agent> <id>` | `bazilion queue rm <agent> <id>` |
| `bazilion provider models-set <name> <list>` | `bazilion provider models <name> <list>` |
| `bazilion notification settings`, `notification configure …` | `bazilion telegram notices show`, `telegram notices set …` |
| `bazilion notification devices`, `notification remove-device <id>` | `bazilion notification device list`, `notification device rm <id>` |
| `bazilion approval rules`, `approval rm <id>` | `bazilion approval rule list`, `approval rule rm <id>` |
| `bazilion login --clear` | `bazilion logout` |
| `BAZILION_BROWSER_ATTACH=true` / `false` | `BAZILION_BROWSER=chrome` / `own` |
| `BAZILION_WEB_SEARCH_ROUTE` | `BAZILION_WEB_SEARCH` |
| `BAZILION_BASH_APPROVAL=dangerous` | `BAZILION_BASH_APPROVAL=ask` |
| Attention kinds `trigger_failure`, `agent_loop_break` | `schedule_failure`, `exchange_stopped` |

The settings your home stores (Setup, `bazilion config set`), the Attention items you
acknowledged and the kinds Telegram notifies you of move to the new names by themselves. A
setting in the daemon's own environment does not: change it where you set it.

### Changed

- **A flag a command does not take is refused**, with exit status 2, as are a flag left without
  its value, words beyond a command's arguments, an unknown command and a missing argument.
  Before, `agent list --json` printed a table, a typo such as `--no-notfy` was dropped without a
  word, and `memory write t k We launch` stored "We" ([compatibility](/docs/compatibility/)).
- **A command that deletes for good asks first** on a terminal, and `--yes` skips the question.
  Without a terminal it is refused unless `--yes` is given, so a script says so and nothing waits
  for an answer. `--force` now only
  overrides a safety check, such as a skill's scan findings. `attention acknowledge` needs no
  `--yes` any more.
- **Keys stay off the command line:** `bazilion login` asks for the token, `mcp add|set --env
  NAME` for the variable's value and `mcp add --ask-token` for the bearer token, without
  showing them.
- MCP commands take a server's name; `--agent` takes an id, a prefix or a name everywhere;
  `mcp show` and `result show` print text, JSON with `--json`; `update --json` goes with
  `--check` only; a piped `agent chat` exits non-zero when one of its lines failed.
- A Team template file (`team-template export` and `import`) says `aboutYou`, and each slot's
  `agentTemplate`; a file exported before 0.77.0 is refused with what to rename in it.
- In the HTTP API and `--json`, a saved result's `sessionId` is `conversationId`, and its
  `imageModel` is `model`.

### Fixed

- **An update could wait forever** while Bazilion's extension was connected to your Chrome: the
  extension connected again while Bazilion was stopping, and held it open. A stopping Bazilion
  now ends every connection, and takes none from the extension.

## Bazilion 0.76.0

Published **2026-12-03**. A new guide, [Compatibility](/docs/compatibility/), says what every 1.x
release will keep working, from 1.0: your home, the CLI's commands and flags, setting names and
values, the files Agents read and write, backups, Linux and macOS. And the fixes a review of the
whole application before 1.0 found: long conversations full of pictures, backups that could not
be restored, a start refused after a crash, replies between Agents in the wrong conversation. The
embedded Pi engine stays at 1.7.0; the database moves to schema 12. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.76.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.76.0`. The database gains one column, with a copy from before kept
in `upgrades/`; 0.75.1 refuses a home that 0.76.0 has run, so going back means putting that copy
in place ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **[Compatibility](/docs/compatibility/).** From 1.0, a change that would break your home, a
  command or flag, a setting, the files Agents read and write, or a backup waits for 2.0. The
  HTTP API and the `--json` output of commands may change in any release.
- **One topic, many conversations** in the Telegram guide: the topic follows the Agent's active
  conversation, and shows its replies from every conversation
  ([Telegram](/docs/telegram/#one-topic-many-conversations)).

### Fixed

- **Long conversations with pictures.** Each turn's last message carried every picture of the
  whole conversation: past 40 MB every turn of it was reported as failed, and past 64 MB it
  could not be opened. A conversation now says where each picture is, and the page loads each
  one when it comes into view, whatever the conversation's size.
- **Backups that could not be restored.** Restore refused a symbolic link pointing outside the
  home, such as the one in any Python environment an Agent made, and hard links. It now keeps
  both as they were, and still never writes through a link. `backup restore --force` refuses a
  folder that is not a Bazilion home instead of deleting it
  ([restore](/docs/backup-recovery/#restore)).
- **Bazilion refusing to start after a crash** whose `daemon.pid` named a process number another
  program had taken since. Closing the terminal that runs `bazilion dashboard` or
  `bazilion serve` now stops Bazilion cleanly.
- **A reply between Agents is handled in the conversation that asked**, also when you have moved
  to another one since ([conversations](/docs/conversations/)). Messages an Agent was handling
  when Bazilion stopped are delivered again at the next start instead of being lost.
- **The CLI sends your token only to the Bazilion of its home**, on the port that Bazilion says
  it listens on, never to whatever answers on its usual port while it is stopped.
- **An Agent's tabs never open Bazilion's own pages**, even with private addresses allowed: in
  your Chrome they are signed in as you ([security](/docs/security/)).
- Archiving, deleting or moving a busy Agent is refused before its helpers are stopped; a
  helper's conversation cannot be continued while the helper still works in it; an archived
  Agent runs no turn, also through `bazilion agent chat`; a schedule whose conversation can no
  longer be read runs in the active one instead of never.
- An unreadable `update.json` keeps the release from before an update, and the file is written
  so that a power cut leaves it whole. The message for a database Bazilion does not know no
  longer suggests a reset.

### Changed

- `bazilion config set NAME` and `bazilion telegram config set --chat <id>` ask for a value left
  out without showing it, so that a key need not be on the command line
  ([settings](/docs/configuration/#settings-and-secrets)).
- An Agent's secret cannot be named after a trust, proxy or Docker setting
  (`NODE_TLS_REJECT_UNAUTHORIZED`, `HTTP_PROXY`, `DOCKER_HOST` and their kind): one stored that
  way before stays listed, to be removed, and reaches no command
  ([secrets](/docs/questions/#secrets-an-agent-asks-for)).
- A browser that signs in again (each start of `bazilion dashboard`, `bazilion open`, the
  Bazilion app) ends the session it had, so **Browser sessions** on **Setup → Access** lists one
  per browser; the times there are in your time zone.

### Limits

- The one-time code of a sign-in link is on the command line of the program that opens your
  browser, which other users of the computer can read. It works once, for two minutes, and your
  browser uses it at once; a later release keeps it off the command line.
- Your browser sends Bazilion's session cookie to any page on 127.0.0.1, whatever its port: on a
  computer you share, open no page there you do not know ([security](/docs/security/)).

## Bazilion 0.75.1

Published **2026-12-03**. Bazilion's extension for Chrome is suggested where you need it: at the
end of first run, and in the conversation when an Agent is asked to use your Chrome before it is
added. It has Baziu for its icon. The embedded Pi engine stays at 1.7.0, and the database at
schema 11. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.75.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.75.1`. Going back to 0.75.0 needs nothing.

### Added

- **At the end of first run,** below **Start chatting**, the extension's card as on
  **Setup → Tools**: the folder with a button to copy it, the three steps, and whether Chrome is
  connected. It is optional ([your Chrome](/docs/getting-started/#your-chrome-if-you-like)).
  `bazilion provider connect` mentions `bazilion chrome-extension` on a new installation.
- **Baziu for its icon,** at `chrome://extensions` and in Chrome's extensions menu, instead of a
  grey "B".

### Changed

- An Agent asked to use your Chrome while the extension is not connected no longer asks you to
  allow a move that cannot work: it tells you the steps in the conversation, with the folder.
- The steps say to leave **Developer mode** on: with it off, Chrome's Safety check lists the
  extension as one it cannot verify and suggests removing it.

### Limits

- Chrome takes the new icon at its next start, or at once with a reload of the extension at
  `chrome://extensions`.

## Bazilion 0.75.0

Published **2026-12-03**. Agents work in your Chrome through an extension of Bazilion's own: Chrome
asks you once, when you add it, and never again, not after Bazilion updates or restarts, nor after
Chrome or the computer does. Agents' tabs go into a tab group of their own. The embedded Pi engine
stays at 1.7.0, and the database at schema 11. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.75.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.75.0`. If Agents work in your Chrome, add the extension once (below):
until you do, an Agent asked to use your Chrome says the extension is not connected. Going back to
0.74.0 needs nothing.

### Added

- **Bazilion's extension for Chrome.** Chrome asked to allow every new connection made through its
  remote-debugging switch, and kept no answer. Bazilion now writes an extension into its home, in
  `chrome-extension/`: in Chrome, open `chrome://extensions`, turn on **Developer mode**, choose
  **Load unpacked** and pick that folder. It connects by itself whenever Bazilion and Chrome both
  run ([your running browser](/docs/tools/#your-running-browser)).
- **Where it stands:** a new card under **Browser** on **Setup → Tools** shows the folder with a
  button to copy it, the steps, and whether Chrome is connected; so do `bazilion chrome-extension`
  and `bazilion doctor`.
- **To your Bazilion only.** Beside the extension Bazilion writes a key that only your home holds,
  and each side proves it holds that key before anything else is said: no other program on the
  computer can drive your Chrome through it. Chrome's remote-debugging switch is no longer needed.
- **Only the Agents' tabs.** An Agent sees and drives only the tabs it opens and the tabs those
  open, and Bazilion no longer even sees yours. When Bazilion stops, the Agents' tabs stay open,
  as yours.
- **In a tab group,** "Bazilion", or one per Team with **A group per Team**
  (`BAZILION_BROWSER_TAB_GROUPS=team`), each in a colour of its own.

### Changed

- Bazilion no longer finds your Chrome through its remote-debugging switch: it is reached through
  the extension. A browser you start with a debugging port of its own is still reached through
  `BAZILION_BROWSER_ATTACH_URL`.

### Limits

- Chrome lets no extension open a `data:` address as a page, so an Agent cannot open one in your
  Chrome.
- Chrome does not say which tab started a download: a download of yours from the same address,
  started within moments of an Agent's, is taken for the Agent's and refused.
- A release that changes the extension writes it into the folder, and Chrome takes it at its next
  start; until then the card asks you to reload it at `chrome://extensions`. One Chrome is
  connected at a time.

## Bazilion 0.74.0

Published **2026-12-02**. Bazilion settles its names before 1.0: commands, flags, environment
variables and settings now say what the web UI says. The dark theme is lighter, and scrollbars
take Bazilion's colours. A menu no longer takes the focus from Jump to. The embedded Pi engine
stays at 1.7.0; the database moves to schema 11, which renames the settings it stores. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.74.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.74.0`. Then change your scripts and your environment once:

| Before | Now |
| --- | --- |
| `bazilion profile …` | `bazilion agent-template …` |
| `bazilion agent spawn --profile <id>` | `bazilion agent spawn --template <id>` |
| `bazilion trigger …` | `bazilion schedule …` |
| `bazilion team user-md show\|set\|clear <team>` | `bazilion team about-you show\|set\|clear <team>` |
| `bazilion team about-you <team> [on\|off]` | `bazilion team about-you read <team> [on\|off]` |
| `bazilion auth openai login\|logout\|status` | `bazilion provider chatgpt login\|logout\|status` |
| `HOST`, `PORT` (the daemon) | `BAZILION_DAEMON_HOST`, `BAZILION_DAEMON_PORT` |
| `WEB_HOST`, `WEB_PORT` (the web server) | `BAZILION_HOST`, `BAZILION_PORT` |
| `BROWSER_*` | `BAZILION_BROWSER_*` |
| `BACKUP_DIR`, `BACKUP_SCHEDULE`, `BACKUP_KEEP`, `BACKUP_RECIPIENT` | `BAZILION_BACKUP_…` |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | `BAZILION_TELEGRAM_BOT_TOKEN`, `BAZILION_TELEGRAM_CHAT_ID` |

The settings your home stores (Setup, `bazilion config set`) move to their new names by
themselves, with their values. `bazilion dashboard`, the Bazilion app and the Linux service set
the port variables from their flags, so they need nothing. A setting you put in the environment
under an old name is no longer read: give it its new name.

### Changed

- **Names, once, before 1.0.** A `PORT` or `HOST` exported in your shell for another project
  moved `bazilion serve` there, and a `TELEGRAM_BOT_TOKEN` set for another bot replaced
  Bazilion's. The CLI's words now follow the web UI's: **Agent templates**, **Schedules**,
  **About you in this Team** with its **Read About you** switch, and ChatGPT under the providers.
  A Telegram bot token left under its old name is still kept from the Agents' commands.
- **A lighter dark theme.** The dark theme was nearly black: the page, the cards and the lists
  are now a lighter, warm dark grey-brown that sets them apart from each other, and every text
  keeps the contrast WCAG AA asks for ([web interface](/docs/web-interface/)).
- **Scrollbars in Bazilion's colours,** in both themes (in Chrome, Edge and Firefox), instead of
  the browser's grey, which was light in the dark theme. The browser also draws its own controls
  dark in the dark theme, Safari's scrollbars among them.

### Fixed

- **A menu took the focus from Jump to.** Picking from a menu (the person menu, a row's
  **More**, the conversations, **New**, an Agent's or a Team's) and pressing ⌘K at once could
  leave Jump to open without the focus. The menu now leaves it with a dialog that has it, as the
  lists already did.
- **A change from the CLI or another tab could go unseen.** Bazilion looked for such changes once
  a second, so a Team moved and moved back within that second left an open page showing the order
  in between. Every change made through Bazilion now tells the open pages straight away.

### Limits

- Old names give no hint: `bazilion trigger` is an unknown command, and a variable under an old
  name is quietly not read.
- Only the CLI and the environment changed. The HTTP API keeps its paths (`/api/profiles`,
  `/api/triggers`), and Agents keep their tools (`schedule_add`, `user_md_write`).
- The database moves to schema 11, with a copy from before in `upgrades/`. 0.73.0 refuses the
  upgraded home untouched; to go back, put that copy back.

## Bazilion 0.73.0

Published **2026-12-02**. Bazilion moves to ports of its own: the web UI to `127.0.0.1:22945` and
the daemon to `127.0.0.1:22946`. Tapping a schedule's notification now opens the conversation the
run wrote in. The embedded Pi engine stays at 1.7.0, and the database is unchanged. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.73.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.73.0`. Then move to the new ports:

- **`bazilion dashboard` in a terminal:** stop it and start it again. Until then the new release
  goes on running on 4322 and 4321.
- **The Bazilion app on a Mac:** `bazilion app install`, or the installer again. **The Linux
  service:** `bazilion service install`.
- Open Bazilion at `http://127.0.0.1:22945`; bookmarks of `:4322` stop working.
- **Tailscale Serve still points at 4322:** run its command again with the new port, as
  **Setup → Access** shows it ([private access](/docs/private-access/#set-up)). Your phone keeps
  its address and its notifications.
- **Notifications in this computer's browser** were turned on at the old address, and tapping one
  opens it: turn them on again at the new one under **Setup → Access**, which replaces the old.

### Changed

- **Ports of its own.** Bazilion used 4322 and 4321, which Astro's dev server takes by itself, so
  working on a website could collide with it. The new ports are away from what developer tools
  and local AI tools take. Ports you chose with `--port` and `--daemon-port` are kept, and an app
  or a service on the defaults follows them from now on
  ([install with npm](/docs/getting-started/#install-with-npm)).
- **The CLI finds Bazilion on whatever port it runs,** without `BAZILION_SERVER`: the daemon
  writes its port in `daemon.port`, beside its pidfile.

### Fixed

- **Tapping a schedule's notification opened the wrong conversation.** A schedule runs in the
  conversation it was set in; when the Agent had moved on to another one since, the notification
  opened that other one, without the run's reply. It now opens the conversation the run wrote in:
  as the chat when the Agent is in it, to read when it is not.

### Limits

- Updating does not move the app or the Linux service by itself: installing them again does, and
  says so.
- A notification names the conversation the Agent was in when the run ended: start another one
  before tapping it, and it opens the new one.
- `bazilion open` without an app or a service looks at the default port, so until a terminal
  dashboard has been started again it says Bazilion is not running there.
- Installing the app or the service while a `bazilion dashboard` of the same home runs on the old
  ports waits two minutes and says Bazilion did not start: stop that one first.

## Bazilion 0.72.0

Published **2026-12-02**. A schedule's run tells your phone and your other devices when it ends,
unless you make that schedule quiet. A run that the provider refused once and then answered is no
longer listed as failed, and on a Mac, **Setup → Access** shows the Tailscale command that works
there. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.72.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.72.0`. The database gains one column, with a copy from before kept
in `upgrades/`. **Every schedule you have notifies after the upgrade**, so make the ones you do
not want to hear from quiet ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **A schedule's run notifies your devices when it ends**, as a turn of a conversation with you
  does: with what the Agent said, or why it stopped. That covers every schedule, the ones you set
  and the ones Agents set themselves, and what a run starts in the background. Nothing is sent
  while a Bazilion page is in front of you ([notifications](/docs/private-access/#notifications)).
- **Quiet schedules.** **Stop notifying me** in a schedule's menu under **Schedules**, the
  **Notify my devices when it ends** switch when adding or changing one, or from a terminal
  `bazilion trigger notify <id> off` (and `--no-notify` on `bazilion trigger add`). A quiet
  schedule reads **No notification**. An Agent asked for a quiet schedule sets it so.
- **[On your phone](/docs/phone/)**, a new guide: from installing Tailscale to the first
  notification, step by step, with pictures.

### Fixed

- **A background turn that recovered was listed as failed.** When a provider refused a request
  and Bazilion's retry was answered, a scheduled run, a turn for new mail, a background update, a
  helper or a queued follow-up was recorded as failed with the first error, and **Attention** listed it. The reply
  that followed now decides; a turn that did fail gives the last thing that went wrong.
- **On a Mac, the Tailscale command on Setup → Access failed with "command not found".**
  Tailscale's app keeps its command inside the app, so a shell has no `tailscale`. On a Mac with
  the app, the **From other devices** card now shows
  `/Applications/Tailscale.app/Contents/MacOS/Tailscale serve …`, and the guide says that Serve
  needs MagicDNS and HTTPS certificates turned on for your tailnet first
  ([private access](/docs/private-access/#set-up)).
- **⌘K right after picking from a dropdown** could send what you typed next to the dropdown
  instead of **Jump to**.

### Changed

- The unit and browser tests now run on macOS as well as Linux for every change, as the
  installer's check already did. The Docker sandbox is tested on Linux only.

### Limits

- Tapping a schedule's notification opens the Agent's conversation that is selected, which is
  not always the one the schedule's run wrote in.
- A schedule that runs often notifies as often: quiet it, or turn it off, if that is too much.

## Bazilion 0.71.2

Published **2026-12-01**. Your running Chrome asks you to allow Bazilion once, not every time an
Agent starts browsing again. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.71.2).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.71.2`. The database does not change
([upgrading](/docs/getting-started/#upgrade)).

### Fixed

- **Chrome asked again each time an Agent started browsing after a pause.** Chrome asks you to
  allow every new connection to your running Chrome and keeps no answer, and Bazilion let go of
  its connection whenever no Agent had used the browser for a while (15 minutes by default).
  Bazilion now keeps the connection you allowed until Chrome quits, Bazilion stops (an update
  restarts it) or another browser is set, so Chrome asks once after each start of either
  ([your running browser](/docs/tools/#your-running-browser)).

### Changed

- Chrome's "controlled by automated test software" banner stays while the connection is open,
  which is now as long as Chrome and Bazilion both run after you allowed it.
- After that first **Allow**, Agents work in your Chrome without Chrome asking again. Bazilion
  still asks you before a conversation moves to your Chrome, unless your Chrome is the default.

### Limits

- **Not tried with Chrome's own dialog.** The tests count the connections that reach a browser
  started with a debugging port, which never asks. Chrome's dialog on your own profile has not
  been tried by us yet.
- A connection that stops answering is kept until Chrome or Bazilion restarts.

## Bazilion 0.71.1

Published **2026-12-01**. Bazilion can be opened on a phone however it was installed: the address
other devices use is now a setting, and the computer Bazilion runs on keeps its own address beside
it. The "Bazilion was updated" notice no longer comes back after the reload, and what comes in
through Tailscale Funnel is refused. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.71.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.71.1`. The database does not change
([upgrading](/docs/getting-started/#upgrade)).

### Fixed

- **The address other devices open Bazilion at is a setting.** Reaching Bazilion from a phone
  through Tailscale Serve needed `BAZILION_PUBLIC_ORIGIN` in the environment Bazilion was started
  in, which the Bazilion app on macOS and the Linux service cannot be given: after the installer
  there was no way to open Bazilion on a phone. The address is now saved under **Setup →
  Access**, **From other devices**, or with `bazilion config set BAZILION_PUBLIC_ORIGIN
  https://<name>.ts.net`, and holds from the next request, with nothing restarted. The variable
  still works, and wins ([private access](/docs/private-access/#set-up)).
- **This computer keeps its own address.** Once the address for other devices was set,
  `http://127.0.0.1:4322` answered "not found", so `bazilion open` and the Bazilion app stopped
  working on the computer Bazilion runs on. Both addresses now answer, each with sessions of its
  own.
- **"Bazilion was updated. Reload" came back after the reload.** After an update, a page that had
  been reloaded, and so ran the new release, was told to reload again whenever it showed a saved
  file it had shown before the update, for up to an hour, and reloading changed nothing. The
  browser keeps the start of a saved file for an hour, and the page read in that kept answer
  which release had sent it.
- `bazilion login --server http://127.0.0.1:4321` was refused on a home that has an address for
  other devices.
- Under **Setup → Access**, a device whose push service answered while the page was refreshing
  its list stayed off the list until the page was loaded again.

### Changed

- A device that reaches Bazilion at a name it does not answer at is told so, and where to set the
  address, where it read "loopback development only" or "not found".
- **Nothing that came in through Tailscale Funnel is answered.** Funnel opens the address Serve
  gives Bazilion to the whole internet, which this guide always said not to use. Bazilion now
  refuses it at every address, signed in or not.
- **What a proxy passed on is not answered at `127.0.0.1`.** A request that names this computer
  and carries a proxy's headers (`X-Forwarded-For`, `-Host`, `-Proto`, `Forwarded`) is refused:
  Tailscale Serve puts them on everything it forwards, and that is how Bazilion tells another
  device from its own computer. A tunnel that rewrites the host to `127.0.0.1` and adds those
  headers no longer reaches Bazilion; give Bazilion the tunnel's HTTPS address instead.

### Limits

- **Not tried through Tailscale itself.** The two addresses were tried in a browser through a
  stand-in that forwards as Tailscale Serve does (the same headers, HTTPS under another name).
  A real tailnet, and a real phone, have not been tried by us yet.

## Bazilion 0.71.0

Published **2026-12-01**. Bazilion goes on a phone's or tablet's home screen and notifies you
there while it is closed, and makes backups by itself on a schedule. An Agent's browser no longer
opens a debugging port that anyone on the computer can use, and there is a private way to report
a vulnerability. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.71.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.71.0`. The database gains one table, with a copy from before kept
in `upgrades/`. Nothing is notified and nothing is backed up until you switch it on
([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Bazilion on a phone or tablet.** Opened through
  [private access](/docs/private-access/#phones-and-tablets), it is added to the home screen
  (Safari: **Share**, **Add to Home Screen**; Chrome on Android: **Install app**) and runs in
  its own window.
- **Notifications that arrive while Bazilion is closed.** **Notify me on this device**, in the
  person menu, turns them on for that device. It is told when an Agent starts waiting for you (a
  question, a secret or an action it asks for, a command or a tool call to approve), and when an
  Agent ends a turn of a conversation with you, with the start of its reply or why it stopped.
  That covers what the Agent goes on with by itself for that work: a background job, a helper
  or a picture that ended, a teammate's reply to what it asked. A schedule, a Telegram turn and
  a request from another Agent notify no device.
- **Nothing is sent while a Bazilion page has the focus, on any device.** An Agent that still
  waits when you stop looking is announced then; a turn that ended in front of you is not.
- **Setup → Access** lists the devices that are notified, with **Send a test** and **Remove**
  for each; `bazilion notification devices`, `test` and `remove-device` do the same
  ([notifications](/docs/private-access/#notifications)).
- **Backups on a schedule.** The **Backup** card under **Setup → System** has **Off**, **Every
  day** and **Every week**, a folder, how many archives are kept (7 unless you say) and an age
  recipient to encrypt them to; from a terminal, `bazilion config set BACKUP_DIR <folder>`, then
  `BACKUP_SCHEDULE daily`. The first backup is made the moment the schedule is on, and a
  computer that was asleep catches up when it wakes. `bazilion backup restore` restores one,
  and `bazilion backup status` says what is there and why one failed
  ([backup](/docs/backup-recovery/#on-a-schedule)).
- **A private way to report a vulnerability:** the repository's **Security** tab, **Report a
  vulnerability** ([security](/docs/security/#reporting-a-vulnerability)).

### Changed

- **An Agent's browser no longer opens a debugging port.** Before, each Agent's Chrome listened
  on a port of this computer that answered anyone: another user of the same computer could
  attach to it and use its pages and logins. The daemon now drives the browser over a pipe, and
  the one address it opens for that answers only to a secret that never leaves its memory
  ([security](/docs/security/#who-can-reach-bazilion)).
- The person menu says **Notify me on this device** where it said **Notify me on this
  computer**. A browser that had desktop notifications on keeps them as they were: nothing of
  it goes through a push service until you press **Also while Bazilion is closed** on the card
  under **Setup → Access**.
- `bazilion doctor` exits 1 when a scheduled backup failed.

### Fixed

- A backup that met a file it could not read (one in a Team folder that its owner may not read,
  a folder removed while the archive was being made) could end the daemon. The backup now fails
  and names the file; an archive that leaves a file out is never handed over as whole.

### Limits

- Notifications travel through the push service of the device's browser (Google, Apple or
  Mozilla), encrypted for that one browser: the service sees that a message goes to it, when
  and how large, and none of what it says
  ([what leaves your computer](/docs/private-access/#what-leaves-your-computer)).
- Not tried on a real phone or tablet: a notification was sent for real through Google's push
  service to Chrome on a Mac. An iPhone, an iPad and an Android phone have not received one
  yet, and neither Apple's nor Mozilla's push service was tried.
- A browser that never used its push service before takes about half a minute to sign on to
  it. A phone locked without a word is believed to be looking for up to 75 seconds: what is due
  in that time arrives that much later.
- No notification for failed schedules and background turns or for a new release, and no quiet
  hours of Bazilion's own.
- A scheduled archive holds the Team folders, so it can be large, and is plain unless you name
  an age recipient. One file that cannot be read fails the backup. Two Bazilion homes must not
  share one backup folder.
