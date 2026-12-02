---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.72.0 bundles Pi 1.7.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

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

## Bazilion 0.70.1

Published **2026-11-30**. Making a Team now asks whether it reads About you, and a Team template
keeps the answer. Setup pages no longer ask for what is closed during first run. The embedded Pi
engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.70.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.70.1`. The database gains one column, with a copy from before kept
in `upgrades/`. The Team templates there are go on making Teams that read About you
([upgrading](/docs/getting-started/#upgrade)).

### Changed

- **Making a Team asks whether it reads About you.** In 0.70.0 the switch could be set only
  after a Team was made, so a Team for someone else's work was told About you until you opened
  its card. **Create a Team** now has **Read About you**, on unless you turn it off, and
  `bazilion team add <team> --no-about-you` does the same from a terminal
  ([About you](/docs/concepts/#about-you-and-memory)).
- **A Team template keeps the switch.** Saved from a Team, it is as that Team is; its page has
  it; a Team made from it starts that way. The dialog that uses a template, and `bazilion
  team-template spawn <template> <team> --about-you` or `--no-about-you`, say otherwise for
  that one Team.
- The CLI does not trust an older daemon with the switch: against one from before 0.70.1, it
  turns the switch off itself after making the Team, or says that a template cannot keep it.

### Fixed

- **Setup → Tools during first run.** The card **Commands allowed without asking** said "That
  did not work." before the first-run question was answered: it asked for the list of Agents,
  which Bazilion does not answer until then. It now says **None yet**.
- Setup pages no longer fill the browser's console with refusals during first run: the page
  header waits for first run before asking for the Attention count, the live feed and the
  lists of **Jump to**. The voices of a speech model chosen under **Setup → Models** can be
  listed then.

## Bazilion 0.70.0

Published **2026-11-30**. Agents write skills for themselves: what one has worked out how to do,
it writes down, and its next turn has it. What your Agents are told about you is written once,
for every Team, with each Team's own notes beside it. The embedded Pi engine stays at 1.7.0. See
the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.70.0).

### Install or upgrade

From 0.68.0 or 0.69.0, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.70.0`. The database is upgraded when 0.70.0 first starts, with a
copy from before kept in `upgrades/`:

- **The Default Team's USER.md becomes About you**, and that Team's own notes start empty, so
  its Agents are told what they were told before. The Default Team is the one whose ID is
  `default`, whatever it is called now.
- **Every other Team keeps its text as its notes**, and is told About you beside them from now
  on. Lines that both hold are said twice until you or an Agent tidy them. Switch **Read About
  you** off for a Team that should not be told what the Default Team's USER.md said.
- 0.69.0 refuses a home that 0.70.0 has run; to go back, put the copy in place
  ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Agents write skills for themselves.** When an Agent has worked out how to do something that
  will come back (a deploy, a report, the quirks of an API), it writes that down as a skill:
  when you say "remember how to do this", or on its own. Nobody is asked first, and its next
  turn has it. This replaces the reviewed learning removed in 0.66.0
  ([skills](/docs/concepts/#skills)).
  - The conversation says **Wrote the skill** with its name.
  - The skill is its author's alone. A teammate gets it when you switch it on in that Agent's
    **Skills** sheet, and templates that take all skills leave it out.
  - An Agent rewrites only skills it wrote, and only while nobody else has them: a skill you
    gave to another Agent, or named in a template, is yours to change from then on.
  - It cannot take a name that a skill has, or that another Agent or a template still points
    at.
  - It passes the scan imported skills get. A skill with findings is not saved, and the Agent
    is told which lines.
- **Manage → Skills says who wrote what**, and opens any skill. A skill an Agent wrote is marked
  **Written by an Agent**, with the Agent, its Team and when. **Read and edit…** in a row's
  menu opens the `SKILL.md` of any skill, imported ones included; `bazilion skill show <name>`
  and `bazilion skill set <name> --file <SKILL.md>` do the same from a terminal.
- **About you, written once for every Team.** **Setup → About you**, or `bazilion about-you
  set`, holds what is true of you everywhere, and the Agents of every Team are told it on every
  turn. Each Team keeps its own notes beside it, for your role there: **About you in this
  Team** in the Team tab. What an Agent learns about you goes to About you, from whichever Team
  it is in, and reaches the others at their next turn
  ([About you](/docs/concepts/#about-you-and-memory)).
- **A Team can leave About you out.** The switch **Read About you** on its card, or `bazilion
  team about-you <team> off`, is for a Team that works for someone else: its Agents are then
  told its own notes only, and can neither read nor change About you.

### Changed

- Removing a skill detaches it from every Agent that had it. Before, their instructions went on
  naming it as unavailable.
- Templates that take all skills attach every imported skill, not the ones Agents wrote.
- The skill scan finds more characters a reader does not see (tags, fillers, soft hyphens). An
  import that holds them needs your yes, as any finding does.
- `bazilion skill show`, `about-you show` and `team user-md show` print control characters
  escaped, so that a text an Agent wrote cannot drive your terminal; `--raw` prints it as it is.
- The Team tab says **About you in this Team** where it said **About you · USER.md**.

### Limits

- What an Agent reads can end in a skill that steers its later turns. The scan reads patterns,
  not meaning; such a skill stays with its author until you attach it elsewhere, and is listed
  with who wrote it ([security](/docs/security/#what-steers-an-agent)).
- A skill an Agent writes is one `SKILL.md` of plain text. Scripts it needs stay in the Team's
  folder.
- A skill cannot be shared with every Agent at once; you attach it Agent by Agent.
- Every Agent that reads About you can rewrite all of it, and there is no history of it. A
  backup has the text of its day.
- About you and a Team's notes hold at most 12,000 bytes each.
- A Team made from a Team template reads About you, also when the Team it was saved from did
  not.

## Bazilion 0.69.0

Published **2026-11-30**. A new installation is asked where its Agents run commands, on your
computer or in a Docker container, instead of running them on your computer without asking. The
token in `auth.json` can be replaced when it has leaked. A new [Security](/docs/security/) guide
says what Bazilion protects and what it does not. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.69.0).

### Install or upgrade

From 0.68.0, press **Update now** under **Setup → System**, or run `bazilion update`. From an
earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.69.0`. The database schema does not change. A home that already
has Agents is not asked where commands run: the first time 0.69.0 starts on it, it stores what
the home lived with (your computer), and you change that on the Commands card
([upgrading](/docs/getting-started/#upgrade)).

### Added

- **First run asks where commands run.** After the provider is connected, the first-run page
  asks: **On this computer**, where commands run as you with nothing isolated, or **In a Docker
  container**, a fresh one without network for every command. It says what Docker would meet on
  your computer, and chooses neither for you. Until you answer, no Agent can be made. From a
  terminal, `bazilion config set BAZILION_BASH_SANDBOX docker` (or `off`) answers it. Once said,
  it can be changed but not removed ([host or Docker](/docs/coding-environment/#host-or-docker)).
- **The bootstrap token can be replaced.** **Replace** on its row under **Setup → Access**, or
  `bazilion token replace`, writes a new token to `auth.json`. The old one stops signing in at
  once, the browsers signed in with it are signed out (other than the one that asked), and every
  saved secret is encrypted again with the new one. The file and the database change together or
  not at all, also across a power cut, and a backup always holds the `auth.json` its database
  goes with ([access tokens](/docs/configuration/#access-tokens)).
- **A Security guide:** who can reach Bazilion, what the home holds, what an Agent can reach on
  your computer and in Docker, and what to do after a leak ([security](/docs/security/)).

### Changed

- The **Commands** card under **Setup → Tools** says **Not chosen yet** on a new installation,
  with neither place chosen.
- `bazilion config rm BAZILION_BASH_SANDBOX` is refused: set it to `off` or `docker`.
- Telegram's `/spawn` and `/spawn_team` refuse until it has been said where commands run.

### Fixed

- **The Bazilion home is closed to the other users of the computer.** It was meant to be yours
  alone, but a new home got the mode of any new folder, so other users of the same computer
  could list it and read Agent documents, Team workspaces and skills. `auth.json`, the database
  and the conversations were closed already. A new home is now made closed. An existing one is
  closed once, the first time 0.69.0 starts on it; a home you open again on purpose afterwards
  is left as you made it.

### Limits

- The question is about commands. MCP servers and the browser run on your computer in both
  modes, and an Agent in Docker can still send what it has read to the internet.
- A backup made before the token was replaced brings the old token back when it is restored.
- Whoever had the old token and a copy of the database could read the secrets in that copy:
  replace those keys where they come from too.
- Other users of the same computer can reach, without a token, the debugging port and the proxy
  of an Agent's browser. That was so before this release; the Security guide now says it.

## Bazilion 0.68.0

Published **2026-11-29**. Bazilion says when a newer release is out, and updates itself when you
say so: **Update** shows at the top of every page, and **Update now** under **Setup → System**,
or `bazilion update` in a terminal, installs the release and starts Bazilion again. A release
that does not start is replaced by the one before. On Linux, Bazilion can run in the background
from login on, as the Bazilion app does on a Mac. The embedded Pi engine stays at 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.68.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.68.0`. The database schema does not change. Releases before this
one cannot update themselves, so this upgrade is still made by hand; from 0.68.0 on, Bazilion
offers the next release itself ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **A notice when a release is out.** When it starts and once a day, Bazilion asks the npm
  registry for the latest release. When one is newer, **Update** shows at the top of every page,
  and the Version card under **Setup → System** names it, with a link to this page. **Look for
  new releases** on the card (`BAZILION_UPDATE_CHECK`) switches that off; **Look now** asks at
  once. Nothing is installed by itself.
- **Update now.** After you confirm, Bazilion waits for the turns that are running, installs the
  release beside the one that runs and starts it. Open pages say **Updating Bazilion** and come
  back by themselves, in about a minute. **Do not update** gives it up while it still waits.
- **A release that does not start is put back.** The release before is started again, and when
  the new one had already upgraded the database, the copy from before that upgrade is put back
  too; the upgraded one is kept in `upgrades/`. Every page says that the update failed, and the
  Version card keeps what the release said. Stopping Bazilion while the new release is still
  starting puts nothing back: the next start goes on with the update. A stop while the release
  is still being downloaded gives the update up; it can be asked for again.
- **`bazilion update`** does the same from a terminal; `--check` only asks whether a release is
  out, `--cancel` gives up an update that is waiting.
- **Bazilion in the background on Linux.** `bazilion service install` makes a systemd service of
  yours that runs Bazilion from login on, and again ten seconds after it fails; `bazilion service
  status` and `bazilion service remove` say how it is and take it away, and `bazilion open` starts
  it when it is stopped ([install on Linux](/docs/getting-started/#install-on-linux)).

### Changed

- **The one-line installer on Linux** sets that service up where systemd runs services for your
  user, and opens the browser signed in, or prints the sign-in link on a computer without a
  desktop. Elsewhere (most containers) it says how to start Bazilion, as before.
- Where Bazilion cannot replace itself (a source checkout, an install that needs `sudo`, a daemon
  started alone with `bazilion serve`, a release that needs a newer Node.js), the card and
  `bazilion update` say why, and give the command to run where there is one.
- The Bazilion app's service gives Bazilion a minute to stop, as the Linux service does.

### Fixed

- `bazilion dashboard` waits for a daemon that is still starting, and says at once when it has
  ended. It used to give up after twenty seconds either way: too long for a daemon that had
  already failed, too short for one upgrading a large database.
- When the daemon ends by itself, `bazilion dashboard` stops the web UI and ends too, so the
  Bazilion app's service, or the Linux service, starts both again. It used to leave the web UI
  running with nothing behind its pages.

### Limits

- Bazilion is away while the release downloads and starts, about a minute. Background jobs
  still running are stopped and their Agents told, as at any restart; turns are waited for.
- There are no automatic updates, and Bazilion cannot be updated from Telegram or by an Agent.
- What a release that failed to start had changed in the home, other than the database, stays;
  what it wrote to the database it had upgraded is in the copy kept in `upgrades/`.
- The updates were checked against a stand-in registry, on macOS under the Bazilion app's
  service and on Linux with and without systemd: 0.68.0 is the first release that can update, so
  its first real update is to the release after it.

## Bazilion 0.67.0

Published **2026-11-28**. Each Agent has one file for who it is and how it works, `SOUL.md`:
`AGENTS.md` and `TOOLS.md` are gone, and the upgrade moves what they held into it. Background job
logs no longer keep secrets, Agents can search posts on X through xAI, and an Agent can change one
passage of its `SOUL.md`. The embedded Pi engine moves to 1.7.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.67.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.67.0`. The database schema does not change. At the first start each
Agent's and template's `AGENTS.md` and `TOOLS.md` move into its `SOUL.md`: the role to the top,
approved lessons to the end, and what an Agent or you added under **How you work** or **Tools**;
the files as they were are kept in `upgrades/agent-files-<time>/`
([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Search posts on X.** With an xAI key saved under **Setup → Models**, Agents get `x_search`:
  xAI searches X, reads the posts and answers from them, with the links of the posts it cites and
  how many it read (what xAI bills). It narrows by accounts and days; **Posts on X** on the
  **Web search** card turns it off ([posts on X](/docs/tools/#posts-on-x)).
- **`home_edit`.** An Agent changes one passage of its `SOUL.md` or `IDENTITY.md`, or adds to the
  end. A rule you give it that should hold from now on goes under **How you work**.

### Changed

- **One file for who an Agent is.** Agent homes and templates have `SOUL.md` and `IDENTITY.md`
  (and `BOOTSTRAP.md` until the first conversation). `AGENTS.md` and `TOOLS.md`, in every Agent's
  instructions on every turn, mostly repeated `SOUL.md` and Bazilion's own instructions. A role
  you give an Agent goes at the top of its `SOUL.md`. `bazilion profile create` no longer takes
  `--agents-file`, `--skip-agents`, `--tools-file` or `--skip-tools`. A project's own `AGENTS.md`
  in the Team workspace is read as before ([Agents](/docs/concepts/#agents)).
- How replies read on Telegram is part of the instructions only for turns whose replies go to the
  Agent's topic.
- A command's output, cleaned of secrets as it comes, holds back only an ending that could start
  one, so a prompt waiting for an answer shows at once.
- Pi 1.7.0: Kimi K3.1 and GLM 5.3 on Amazon Bedrock follow the chosen thinking level, GitHub
  Copilot keeps its prompt cache when the thinking level changes, and Qwen Token Plan Individual
  offers `qwen4-max` in place of the retired `qwen4-max-preview`.

### Fixed

- **No secrets in background job logs.** A job's output reaches its log through the daemon with
  the saved API keys and the Agent's own secrets replaced by `[REDACTED]`, even when a value is
  printed in two pieces. A job printing fast no longer slows Bazilion
  ([background jobs](/docs/coding-environment/#background-jobs)).

### Limits

- An `AGENTS.md` or `TOOLS.md` changed inside its default text moves whole. A home where one of
  those files is a link is left as it is until the link is replaced with the file.
- Going back to 0.66.0, Agents work with `SOUL.md` alone until the kept files are copied back.
- `x_search` was checked against xAI's documentation, not against xAI itself.
- Job logs written before 0.67.0 keep what they hold.

## Bazilion 0.66.0

Published **2026-11-28**. Agents find their tools when they need them and run one script for
several calls, each message shows when it was sent, and you tell an Agent in the conversation which
browser to use. Reviewed learning is removed; the lessons you approved are kept. The embedded Pi
engine stays at 1.6.1, whose own `tool_search` and `codemode` Bazilion now uses. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.66.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.66.0`. The database schema changes (reviewed learning's tables and
settings go). The daemon copies the database to `upgrades/` in the home when it first starts, then
migrates it in one transaction; the lessons you approved for one Agent are then added to its
`AGENTS.md` ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Tool search.** Agents no longer get every MCP tool up front: the prompt lists each connection
  with how many tools it has, and the Agent loads the ones a task needs with `tool_search`; they
  stay for the rest of the conversation. Many connections no longer fill the model's window
  ([tools found when needed](/docs/tools/#tools-found-when-needed)).
- **Code Mode.** With `codemode` the Agent writes one short script that calls several of its tools,
  MCP tools included, and hands back only what matters. Scripts run in a sandbox with no network or
  files; the conversation shows **Ran a script** with the calls it made, and a dangerous command or
  a tool that asks first still waits for you ([scripts](/docs/tools/#scripts)).
- **When each message was sent.** Every message shows its time under it, as in a messaging app, and
  a line before each day's first message says **Today**, **Yesterday**, the weekday or the date,
  in your browser's language and time zone; earlier conversations too
  ([the conversation](/docs/web-interface/#the-conversation)).
- **Which browser, chosen in the conversation.** Tell an Agent "use my Chrome" or "use your own
  browser": it switches with `browser_use` for the rest of that conversation. Moving to your Chrome
  asks you first, in the chat and on Telegram, and is refused where nobody can answer
  ([its own or yours](/docs/tools/#its-own-or-yours-per-conversation)).

### Removed

- **Reviewed learning.** It was off unless switched on, and saw only the selected conversation and
  each tool call as its name. The **Learning** sheet, the `bazilion agent review-config`, `review`,
  `reviews`, `lessons` and `lesson` commands, its two kinds of Attention item and Google Vertex's
  credentials JSON for reviews are gone. Approved lessons for one Agent move into its `AGENTS.md`; Team lessons stay notes in
  its memory. Skills Agents write for themselves are planned to replace it.

### Changed

- The **Browser** card's choice is now **Which browser, unless you say otherwise**, and the Agent's
  **Browser** panel names the browser it is using.
- `/context` counts `codemode` and `tool_search`; MCP tools waiting to be found cost nothing.

### Fixed

- A long command output's full text, which Pi writes to a file in the system's temporary folder,
  kept any credential the command printed. Output now loses the turn's credentials as it arrives,
  and a script's long output file is cleaned when it returns.
- **Add an Agent** picked in Jump to before its lists arrived opened with no Team to choose.

### Limits

- Code Mode adds about 840 tokens to every request. A script's long output file is out of reach of
  a Docker turn.
- An Agent works in one browser at a time. Approval to use your Chrome is asked once per
  conversation; a helper cannot move there itself.
- Lessons waiting for a decision, rejected ones and the history of reviews are dropped; the copy in
  `upgrades/` keeps them.
- Times use the browser's clock; a conversation left open past midnight keeps its day labels until
  it changes or is reloaded.
