---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.70.0 bundles Pi 1.7.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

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

## Bazilion 0.65.1

Published **2026-11-27**. A tab left open across an upgrade now says so, and the list's handles
for resizing and dragging show. The embedded Pi engine stays at 1.6.1. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.65.1).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.65.1`. The database schema is unchanged from 0.65.0, so a 0.65 home
opens as it is, and an older one is migrated as with 0.65.0
([upgrading](/docs/getting-started/#upgrade)). Then reload the Bazilion tabs you had open, once,
with the browser: a tab still running 0.65.0 cannot tell you yet.

### Fixed

- **A tab open across an upgrade says so.** A tab left open showed the old interface until a full
  browser reload, and **Retry** on **Could not load this page**, which shows while Bazilion
  restarts, kept the old page. Now a tab running an older version shows **Bazilion was updated**
  with **Reload**, and **Retry** reloads the whole page. What you typed and had not sent stays in
  the message field.
- **The list's handles show.** The edge that resizes the list is a faint line with a grip at its
  middle, and a Team or Agent row you point at shows a grip, to drag it into place.

## Bazilion 0.65.0

Published **2026-11-27**. Agents make videos, music and sound, speak and hear, and work in the
workspace with you; the list on the left takes your order and width, and what arrives from
elsewhere shows at once. The embedded Pi engine stays at 1.6.1. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.65.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.65.0`. The database schema changes (Teams and Agents get a place in
the list, numbered in the order they had). The daemon copies the database to `upgrades/` in the
home when it first starts, then migrates it in one transaction. To go back to 0.64.0, put that
copy back first ([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Videos, music and sound.** Choose a model on the new **Video** and **Music and sound** cards
  (Grok Imagine Video, Gemini Omni Flash, MiniMax H3; ElevenLabs, Lyria) and Agents make short
  clips from a prompt or a picture, songs, jingles and sound effects. They play in the chat and
  under Files, and go to Telegram. ElevenLabs is a new account for media only
  ([video and sound](/docs/tools/#video-and-sound)).
- **Speech, both ways.** A **Speech** card with the provider's voices and a sample; `speak`;
  **Read aloud** on every Agent message; voice notes on Telegram answered by voice. With a
  Transcription model, dictation in the composer and `transcribe` for recordings, now through
  Gemini, xAI, Groq, Mistral and ElevenLabs besides OpenAI ([speech](/docs/tools/#speech)).
- **The Agent in the workspace.** It opens the Changes or Files tab, a view or its schedules for
  you, switches the theme when asked, keeps one progress card per long task (one edited message
  on Telegram), and shows small HTML pages and SVG drawings in the chat in a sealed frame
  ([web interface](/docs/web-interface/#the-conversation)).
- **The list in your order and width.** Drag Teams and Agents, or Move up and Move down; the order
  is kept for every browser and the CLI (`bazilion team order`, `agent order`). Drag the list's
  edge to resize it ([the list](/docs/web-interface/#the-list)).

### Changed

- What a teammate, Telegram, a schedule or a follow-up adds to the open conversation shows at
  once and flashes for a moment, instead of waiting behind **Show it**. A teammate's message shows
  open, with who wrote it.

### Limits

- Not offered because their providers shut them down: OpenAI's Sora and speech endpoint, and Veo
  on the Gemini API.
- What is made is saved like any result, at most 25 MiB a file; making, speaking and transcribing
  are not counted in Usage.
- A canvas has no network, so it cannot load libraries from a CDN.

## Bazilion 0.64.0

Published **2026-11-27**. Agents set their own schedules, ask for secrets without seeing them,
read pictures, PDFs and voice notes, and split work among helpers. The embedded Pi engine stays at
1.6.1. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.64.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.64.0`. The database schema changes (schedules gain a one-time kind,
the conversation they run in and who set them). As with 0.63.0, the daemon copies the database to
`upgrades/` in the home when it first starts, then migrates it in one transaction; every schedule
and its runs are kept. To go back to 0.63.0, put that copy back first
([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Schedules an Agent sets.** Ask "remind me on Friday at nine" or "check the deploy again in two
  hours", in chat or on Telegram, and the Agent sets the schedule itself: once, every few minutes
  or a cron expression. It runs in the conversation it was set in. Schedules can now run
  **once**, and you can **change** any schedule; the ones an Agent set are marked with its name
  ([schedules](/docs/operations/#schedules)).
- **Secrets an Agent asks for.** When an Agent needs a token, it asks for it by name and you type
  it into a masked field (on Telegram, a link to it; in a terminal,
  `bazilion agent secret set`). The Agent never sees the value: its commands get it as an
  environment variable, and `web_fetch` sends it only to the hosts you allowed. Each Agent has a
  **Secrets** sheet ([questions](/docs/questions/#secrets-an-agent-asks-for)).
- **Pictures, PDFs and voice notes.** `view_image` shows the Agent several pictures at once, from
  files, the web or its saved results; `pdf_read` reads a PDF page by page. With a model chosen
  under **Transcription** on **Setup → Models**, voice notes and audio you send are turned into
  words before the turn ([files in and out](/docs/tools/#files-in-and-out)).
- **Helpers.** An Agent can run copies of itself on separate tasks at once and wait for their
  answers, which keeps each task's pages out of its own context. Each helper works in a
  conversation of its own, listed on the Agent's **Helpers** sheet with **Stop**
  ([tools](/docs/tools/#helpers)).

### Changed

- Tool output reaches the model and the transcript with secrets and Bazilion's own credentials
  taken out, not only what the chat shows.
- `web_fetch` takes request headers, for APIs that need a key.

### Limits

- A secret is kept out of the conversation, not sandboxed: a command can still send it elsewhere,
  and only its exact value is taken out of output.
- Scanned PDFs have no text, and there is no OCR. A transcription is not counted in Usage.
- Helpers and waiting secret requests live in the daemon's memory: a restart stops them.

## Bazilion 0.63.0

Published **2026-11-27**. Upgrades keep your home: the daemon migrates the database when it starts,
so a 0.62 home moves to 0.63 without a reset. Agents get better tools: commands that keep running,
approvals that remember, search filters, a browser for checking web apps, questions in one card,
recall across conversations and pictures from pictures. The embedded Pi engine moves to 1.6.1.
See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.63.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.63.0`. The database schema changes (one new table, for remembered
command rules). When it first starts, the daemon copies the database to `upgrades/` in the home,
migrates it in one transaction and checks the result before it commits; a failed upgrade changes
nothing. Homes from 0.26 on are upgraded. To go back to 0.62.0, put that copy back first
([upgrading](/docs/getting-started/#upgrade)).

### Added

- **Commands that keep running.** An Agent can start a dev server, a watcher or a long build in
  the background. The daemon keeps it past the turn, the Agent reads its output, types into it or
  stops it, and is woken when it ends. **Background jobs** in the Agent's panel and
  `bazilion job list|show|stop` show them, with Stop.
- **Approvals that remember.** **Always for this Agent** keeps a rule for the start of a dangerous
  command, such as `git push`: on the card, in a terminal chat or on Telegram. The rules are on
  the Tools page and in `bazilion approval rules`. **A review model first** lets a model you
  choose allow or refuse each dangerous command, or pass it to you.
- **File tools in Docker mode**, and `apply_patch`, which changes several files in one step.
- **Search filters**: how recent, which sites, a country and a language. **Tavily** and **Exa**
  join the search backends. A page longer than what `web_fetch` returns is saved whole for the
  Agent to read on.
- **A browser for checking web apps**: page errors, failed requests, the page's text, waiting,
  a phone, dark mode, a locale or a time zone, screenshots of one element and PDFs. Files a page
  downloads in an Agent's own browser are saved with its uploads.
- **Questions in one card.** An Agent can ask several questions at once, a question can take
  several choices, and it can ask you to do something only you can do, such as signing in: your
  **Done** or **Can't** starts its next turn ([questions](/docs/questions/)).
- **Quiet messages** between Agents, which wait in the inbox without starting a turn.
- **Recall across conversations**: the Agent searches and reads its own earlier conversations.
- **Pictures from pictures**: `image_generate` starts from pictures in the workspace or uploads,
  and can make one in the background, waking the Agent to show it.
- **Files in MCP tool results** reach the Agent: text as text, others saved with its uploads.

### Changed and fixed

- **Dangerous commands** on the Commands card is a choice: off, ask you, or a review model first.
- With Pi 1.6.1, more temporary provider failures are retried, ChatGPT GPT-6 turns use the
  Agent's reasoning level instead of medium, very long conversations load again, and MCP servers
  that send request ids back as strings no longer time out.

### Limits

- A remembered rule covers one simple command: no chains, pipes or redirections.
- A job still running at a restart wakes its Agent when the daemon comes back; an unanswered
  request to do something, and a picture still being made, are lost on a restart.
- SearXNG takes no dates or country, and the model's own search no dates or exclusions.
- A sign-in in the Agent's own headless browser needs a visible window or your running Chrome.

## Bazilion 0.62.0

Published **2026-11-26**. Bazilion stops assuming two numbers: how many tokens a model reads, and
how long Agents may talk to each other. A local model's context window comes from its server or
from you, and an exchange between Agents lasts as long as the work needs. **Setup → System** shows
the version Bazilion runs. The embedded Pi engine stays at 1.6.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.62.0).

### Install or upgrade

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.62.0`. The database schema is unchanged, so a 0.26, 0.27 or 0.50 to
0.61 home opens as it is. A local model on LM Studio or Ollama has its window once the server
has loaded it: before a first turn on a model that is not loaded, set its window on
**Setup → Models**, or load the model first.

### Added

- **Context windows from the server, or from you.** Each turn asks the local server the window
  it loaded the model with: llama.cpp, LM Studio 0.4 or later and Ollama say it. When the server
  does not, set it on the model's row on **Setup → Models**, or with
  `bazilion provider window <provider:model> <tokens>`. A turn on a model whose window nothing says
  is refused at once, saying where to set it ([context windows](/docs/configuration/#context-windows)).
- **Exchanges between Agents without a length limit.** An exchange stops when its Agents go round
  in circles (one sends another the same message again: it is not delivered, and the Agent tells
  you where the work stands) or when you stop it. A woken Agent reads the exchange so far and ends
  it when it no longer moves the first request forward. While one goes on, **Connections** shows
  it under **Going on now**, with how many messages, what it used and **Stop**
  ([mailbox](/docs/concepts/#mailbox)).
- **The version in Setup → System**, first on the page; `bazilion doctor` prints it too.

### Changed and fixed

- A local model on a 32k llama.cpp server stopped answering a few seconds into a reply: every
  local model was taken to read 32,768 tokens, and its conversation was summarized again on every
  turn, so the prompt cache never held and the reply had almost no room. Summaries are now sized
  to the window, and a reply may use what the window leaves.
- The **Messages between Agents** setting (`BAZILION_AGENT_LOOP_MAX_HOPS`) is gone, and
  `bazilion inbox loop-breaks` is now `bazilion inbox stopped`.

### Limits

- LM Studio and Ollama say nothing about a model before it is loaded.
- A window too small for Bazilion's instructions and tools (about 9,500 tokens) is not refused up
  front: replies are cut.
- Two Agents that keep asking each other new, different things are not stopped by Bazilion: they
  judge it, and you can stop it. A reworded repeat is not caught.
