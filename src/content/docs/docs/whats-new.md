---
title: What's new
description: The latest ten Bazilion releases, newest first; Bazilion 0.93.0 bundles Pi 1.10.0.
---

The latest ten releases, newest first. Older releases are in
[GitHub Releases](https://github.com/rullopat/bazilion/releases). Each section describes its own
release; the rest of the documentation describes the current one.

## Bazilion 0.93.0

Published **2026-12-14**. The fourth release candidate for 1.0, with what came up while using the
third: you read and edit an Agent's `SOUL.md` and `IDENTITY.md` from its side panel, Agents that
other Agents add have an identity of their own, memory search answers a question, and an action
that was alone in a menu is a button. 1.0.0 ships the code of the last candidate once it has
proved itself on a real home. The database schema stays at 17, and Pi at 1.10.0. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.93.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.93.0`. The schema is the same as 0.92.0's, so 0.92.0 opens a home
0.93.0 has run.

### Added

- **Soul and identity.** An Agent's side panel opens its `SOUL.md` (its role, personality and
  rules) and `IDENTITY.md` (its name, creature, vibe and emoji), one at a time, to read and edit.
  The Agent reads them at the start of every turn and changes them itself as it learns, so a
  save is refused when it changed the file since you opened it: you see its version and nothing
  it wrote is lost. From the CLI: `bazilion agent file show|set|edit <agent> [SOUL.md|IDENTITY.md]`.

### Changed

- **Add an Agent no longer asks "What is it for?",** and `bazilion agent spawn` no longer takes
  `--role`. Writing a role there also skipped the Agent's first conversation, the one that asks
  its name and look and about you. Tell a new Agent what it is for in a conversation, or write it
  in its `SOUL.md` under **Soul and identity**. An Agent that adds another still gives it its role.
- **An Agent added by another Agent has an identity.** `agent_create` asks for its emoji,
  creature and vibe, and Bazilion writes them into its `IDENTITY.md` with its name. Until now such
  Agents had none: no emoji, nothing under their name.
- **An action that was alone in a menu is a button:** **Unbind…** for a Telegram topic,
  **Remove** for a command rule and for a model in Chat, **Delete…** for a memory note,
  **Delete template…** on both template pages (greyed, with the reason under it, while Agents
  spawned from it remain), and **Delete…** beside **Restore** for an archived Agent with no other
  Team to move to.

### Fixed

- **Memory search found nothing for a question.** It found only the notes that held every word,
  so an Agent that searched "what did we decide about the launch date" was told there were no
  matches, and took it that nothing had been written down. Notes that hold every word still come
  first; then come those that hold some of them, the rarer words counting more. The search tool
  also tells Agents how it works: it called itself a substring search. The same search is in a
  Team's shared memory and in `bazilion memory search`. Searching by meaning comes in 0.94.0.
- **Agents spawned from a template saved from an Agent all called themselves by that Agent's
  name,** so teammates could not write to any of them by it. A new Agent now has its own name in
  its `IDENTITY.md`; the creature, vibe, emoji and avatar still come from the template.

## Bazilion 0.92.0

Published **2026-12-13**. The third release candidate for 1.0, with what came up while using the
second: a Team's memory is kept in Bazilion's home instead of the Team's folder, Agents' tabs no
longer pile up in your Chrome, an emoji an Agent gives itself shows at once, and Bazilion runs on
Pi 1.10.0. 1.0.0 ships the code of the last candidate once it has proved itself on a real home.
The database schema stays at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.92.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.92.0`. The schema is the same as 0.91.0's, so 0.91.0 opens a home
0.92.0 has run, but it finds no memory notes there: they are in the home's `memory/` folder.

### Changed

- **A Team's memory is kept in Bazilion's home** (`~/.bazilion/memory/<team>/`), no longer in a
  `memory/` folder in the Team's folder. For a Team linked to a project, that folder was inside
  the project: its Git repository took the notes and their search index along, and backups, which
  keep a linked Team as the link, held neither. Now every backup holds every Team's notes, a
  deleted Team takes its memory with it, and **Changes** shows a project's own `memory/` folder
  like any other. The first time 0.92.0 starts, it moves each Team's `memory/` folder into the
  home; Teams linked to one project each get its notes. A folder that holds other files too stays
  where it is: its notes are copied and the search index is removed. If your project's repository
  tracked `memory/`, commit its removal. From then on a `memory/` folder in a project is the
  project's own, and Bazilion leaves it alone. In the Docker sandbox, commands read the notes at
  `/memory` instead of `/workspace/memory`.
- **Pi 1.10.0 and qmd 2.9.0.** GPT-6.3 Astra can be chosen with ChatGPT and with OpenAI; it
  always thinks, so its reasoning level Off is taken as the lowest it allows. Memory search finds
  a note whose name holds spaces or `#` (before, such a note was listed but never found), and
  finds a number such as `2026.4.10`. Qwen Token Plan models with a thinking switch (Qwen 3.8,
  DeepSeek V4, Kimi K3.1) no longer think when their reasoning level is Off.
- **Connecting a provider ticks the model Pi itself uses by default for it,** and on a first run
  that model becomes the Default template's: GPT-6.2 Sol for ChatGPT and OpenAI, Claude Opus 5.5
  for Anthropic, Gemini 4 Argon for Google, Kimi K2.7 Code for OpenRouter, and one for each of the
  other hosted providers, which suggested none, so `bazilion provider connect` no longer needs
  `--models` for them. A second, cheaper model is no longer ticked: choose more on the same screen
  or with `--models`. Providers and models already connected keep the models they have.
- **Changes says which listed files show no content, and why** ("1 file has a name that looks
  like a credential: its content is not shown"), instead of "Not shown: 3 excluded" under three
  files it lists. `bazilion team review show` prints the same notes.
- **Bazilion's other dependencies are updated.** Skills imported from a zip are read with adm-zip
  0.6.1, which fixes CVE-2026-39244: an archive that declared a huge size could make Bazilion run
  out of memory.

### Fixed

- **Agents' tabs piled up in your Chrome.** Whenever Bazilion stopped or updated, or the
  extension lost it (after the computer slept, say), the extension let go of every Agent's tab
  and left it open, and nothing closed it later. Bazilion now closes them when it stops, and the
  extension closes the ones it held when it loses Bazilion, as an Agent's tabs already closed when
  it stopped working in them for a while. **Cancel** on Chrome's debugging bar still leaves the
  tabs open, as yours. The extension's part takes effect at Chrome's next start, or after
  reloading Bazilion's extension at `chrome://extensions`.
- **An emoji or picture an Agent gave itself showed only once another Agent was opened.** It now
  shows in the list and above its conversation within a second of the Agent writing its
  `IDENTITY.md`.
- **A conversation could slide up out of its frame,** out of reach until the page was reloaded,
  when something brought a reply's hidden label into view (a screen reader moving to a reply).
  The **Show them** button of an earlier part no longer moves under the pointer either.
- **Agents of one Team that first searched or wrote memory at the same moment could fail** with
  "database is locked" or "constraint failed". Bazilion now builds a Team's search index when it
  starts, before any turn runs.

### Limits

- The limits of 0.91.0 hold.
- Tabs left open before this release stay open until you close them: closing a Bazilion tab group
  closes all of its tabs. The update to 0.92.0 is made by 0.91.0, so tabs open at that moment
  stay too.
- Tabs Chrome brings back after it quits are not closed: Bazilion cannot tell them from yours.
- Going back to 0.91.0 leaves the notes in the home's `memory/`, where 0.91.0 does not look, and
  notes its Agents write then are not moved by a later update.

## Bazilion 0.91.0

Published **2026-12-10**. The second release candidate for 1.0, with what came up while using the
first: Bazilion runs on Pi 1.9.0, a Team opens from its name, and three fixes to the conversation
and a Team's page. From here to 1.0.0 only fixes come, each as the next candidate (0.91.1, …),
and 1.0.0 ships the code of the last one once it has proved itself on a real home. The database
schema stays at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.91.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.91.0`. The schema is the same as 0.90.0's, so 0.90.0 opens a home
0.91.0 has run.

### Changed

- **Pi 1.9.0.** Code Mode's description, which the model reads at every turn, is about a third as
  long: the tools a script can call are listed in the system prompt instead, and a script looks
  up a tool's signature before it first calls it. A tool's name written in another case or
  spelling calls that tool, rather than failing. When an MCP server started by a command ends on
  its own, the helper processes it started end with it.
- **A Team opens from its name in the list,** as an Agent opens from its own, and the arrow beside
  the name folds its Agents away and back. The side panel's icon, which at the end of a Team's
  line used to open the Team, now only shows or hides the panel: above a conversation, and at the
  top right of a Team's page. Opening a Team leaves the panel as it was. The Team's menu has
  **Team settings**, which opens its tab in the side panel.
- **A Team without Agents** says what a Team is for and offers **Add an Agent**; its Connections
  and Files wait until it has Agents, and the side panel shows no Agent tab while no Agent is
  open.

### Fixed

- **A long group of steps closed and opened again while an Agent worked through it.** It now
  stays open as long as the Agent is at it, and folds to its line once the Agent writes or the
  turn ends. Shorter groups and groups with a failed step stay open, as before.
- **A press on the timeline between its marks jumped.** It now takes the conversation there
  smoothly, as a press on a mark does; from the end of a conversation it goes at once, as a mark
  does.
- **On a Team's page, the ways to Connections and Files overlapped** beside the side panel, for a
  Team whose folder is no Git repository. They now fill the row, as many to a row as fit, and a
  name too long for its card is cut short within it.

### Limits

- The limits of 0.90.0 hold.
- Pi 1.9.0 can sign in to Google's AI Ultra plan, but Bazilion does not offer that sign-in: it
  needs a Google sign-in client of Bazilion's own, approved by Google for the plan. The Gemini 4
  models are reachable with a Gemini API key.

## Bazilion 0.90.0

Published **2026-12-09**. The first release candidate for 1.0: from here to 1.0.0 only fixes
come, each as the next candidate (0.90.1, …), and 1.0.0 ships the code of the last one once it
has proved itself on a real home. An update now installs exactly the packages its release was
checked with. The embedded Pi engine stays at 1.8.0 and the database schema at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.90.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.90.0`. The schema is the same as 0.89.1's, so 0.89.1 opens a home
0.90.0 has run. The candidate has a plain version number, not `1.0.0-rc.1`, so that **Update
now** brings it: 0.89 and earlier update only to a plain release.

### Changed

- **An update installs what was checked.** The package carries `npm-shrinkwrap.json`: every
  package Bazilion depends on, at the version this release was checked with, for Linux and macOS
  alike. npm installs from it for **Update now**, the installer and `npm install -g`, an update
  carried out by an older release included. Until now every install chose its own versions of
  some 400 packages at that moment.

### Fixed

- **An update could fail because of another publisher's slip.** On 2026-12-09 an update from
  0.89.0 to 0.89.1 failed with npm's `ETARGET`: an AWS package asked for a version of another
  that was published four minutes after it. The update put 0.89.0 back, as it should, and a
  retry worked. A package published later no longer changes what a release installs.
- **The Markdown editor's toolbar named its text before the text was there,** while the editor's
  code was still loading, which assistive technology could not follow. It names it once the
  editor has made it.

### Limits

- The limits of 0.89.1 hold.
- A fix in one of Bazilion's dependencies reaches an install with the next release of Bazilion.

## Bazilion 0.89.1

Published **2026-12-09**. Saving a Team as a template makes nothing until you say so, and a
schedule on the save pages shows what it holds. The embedded Pi engine stays at 1.8.0 and the
database schema at 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.89.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.89.1`. The schema is the same as 0.89.0's, so 0.89.0 opens a home
0.89.1 has run. Agent templates a Team save made on 0.89.0 stay; delete one you do not want under
**Manage → Agent templates** once no Team template uses it.

### Changed

- **A Team is saved as a template on a page of its own**, opened by **Save as a template…** in
  its settings.
  - Each Agent keeps the Agent template it was spawned from, with its own model and reasoning.
    0.89.0 made a new Agent template of every Agent you did not untick.
  - Choose **A new template made from** an Agent to make one: it shows on the same page, as
    **Save as a template** shows one in an Agent's panel, to choose and change first.
  - Nothing is saved before **Save the Team template**; then the Team template and the new Agent
    templates are made together, or none of them.
  - `bazilion team-template save <team> <template> [--new <agent>[=<id>],…]` makes a new Agent
    template only for the Agents named. `--keep` is gone.
- **A schedule on the save pages shows what it holds**: its message, ticked or not, and who set
  it, you or the Agent itself. One the Agent set for itself still starts unticked.

### Limits

- The limits of 0.89.0 hold.

## Bazilion 0.89.0

Published **2026-12-09**. An Agent or a Team is saved as a template as it has become, with what
the template takes chosen and edited first, and templates hold a fallback model, a reasoning level
and schedules. The embedded Pi engine stays at 1.8.0; the database schema moves to 17. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.89.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.89.0`. The schema moves from 16 to 17, keeping every row (the
templates you have reason at `medium` and use Setup's fallback); 0.88.1 refuses a home 0.89.0 has
run.

### Added

- **Save an Agent as a template.** **Save as a template** in an Agent's panel shows what the
  template takes, to choose and change before **Save the template**: the name and an ID no
  template has, its model, fallback and reasoning, its skills, its SOUL.md and IDENTITY.md in the
  editor, BOOTSTRAP.md only when asked for, and its repeating schedules with their messages.
  - A skill it wrote or a schedule it set for itself starts unticked: a template that names the
    skill keeps the Agent from rewriting it, and each new Agent would get the schedule as one you
    set.
  - A role it was given keeps its words, without who added it to which Team and when.
  - The Agent stays as it is; its conversations, memory, uploads, secrets, browser logins and
    Telegram are never copied.
  - `bazilion agent-template save <agent> <template>`.
- **Templates hold a fallback model, a reasoning level and schedules**, which every Agent spawned
  from them starts with: the Settings card and a new Schedules card on the template's page, and
  `bazilion agent-template schedule add|edit|list|rm|enable|disable|notify`. A template's schedules
  repeat.
- **A Team saved as a template makes an Agent template of each of its Agents** as they are; one
  unticked in the Team's settings keeps the template it was spawned from (`--keep`).

### Fixed

- Bazilion told to stop while npm installed an update could wait for a process npm was starting
  at that moment, which missed the stop (with npm's `foreground-scripts` on). Once npm has ended
  after a stop, what is left of it is ended too.

### Limits

- A Team saved as a template places its Agents on the template's map anew.
- An Agent kept on its template in a Team save takes that template's fallback, not its own.

## Bazilion 0.88.1

Published **2026-12-09**. Typing in the chat box no longer moves the conversation above it. The
embedded Pi engine stays at 1.8.0, and the database schema at 16. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.88.1).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.88.1`. The schema is the same as 0.88.0's, so 0.88.0 opens a home
0.88.1 has run.

### Fixed

- Once the chat box held more than one line, every key moved the conversation above it up and
  back down; with three lines or more it stayed above its end. The box was measured folded to
  one line, which made the conversation taller for a moment. The form around the box now keeps
  its height while it is measured.

### Limits

- The limits of 0.88.0 hold.

## Bazilion 0.88.0

Published **2026-12-09**. A file opens in a viewer as large as the window, with full screen and
zoom, and **Previous** and **Next** (or ← and →) go to the files around it: in a conversation, the
files it shows; in Files, the gallery as it is filtered. A Markdown file's switch says which way
it is shown. The embedded Pi engine stays at 1.8.0, and the database schema at 16. See the
[GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.88.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.88.0`. The schema is the same as 0.87.0's, so 0.87.0 opens a home
0.88.0 has run.

### Added

- **A viewer that fills the screen**, with the file's name, kind and size, **Full screen** where
  the browser has one, **Download** and **Close**. Edge to edge on a phone. See
  [the viewer](/docs/results/#the-viewer).
- **From one file to the next**: **Previous** and **Next**, or ← and →, with where it is among
  them (`3 of 7`).
  - In a conversation, an earlier one too, the files it shows in order: delivered, sent, and
    named by a reply.
  - In Files, the gallery as it is filtered. **View** on the chosen file opens it, and **Close**
    leaves the choice on the file shown last.
  - A PDF keeps its own **Previous page** and **Next page**.
- **Zoom** for pictures (from fitted to the window), PDFs (from the width) and text (from its
  own size); the percentage puts it back.
- A delivered picture in the chat opens the viewer; its name leads to it under Files.
- The address names the file, so a link opens it and Back closes it. Focus comes back to the
  file shown last.

### Fixed

- A Markdown file's switch said **Source** whether it showed its preview or its source. It is
  **Preview | Source** now, with the one shown marked.

### Limits

- A delivered file that a reply also names is visited twice: once as its tile, once as the link.
- With two files side by side in Files, **View** opens one file, without Previous and Next.
- Video and sound do not zoom: their players have full screen of their own.
- The limits of 0.87.0 hold.

## Bazilion 0.87.0

Published **2026-12-09**. About you, a Team's notes, its memory notes, a skill's `SKILL.md` and an
Agent template's files are written in a Markdown editor: a toolbar, shortcuts, lists that go on,
Write, Split and Preview, and an outline of the headings. It edits the Markdown itself, so what is
saved is what you typed. The embedded Pi engine stays at 1.8.0, and the database schema at 16. See
the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.87.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.87.0`. The schema is the same as 0.86.0's, so 0.86.0 opens a home
0.87.0 has run.

### Added

- **A Markdown editor wherever Markdown is written**: About you, a Team's notes, its memory notes,
  a skill's `SKILL.md` and an Agent template's `SOUL.md`, `IDENTITY.md` and `BOOTSTRAP.md`.
  Headings, emphasis, links and code are marked as you type, and nothing is rewritten on the way.
  See [writing Markdown](/docs/web-interface/#writing-markdown).
  - A toolbar for headings, bold, italic, bulleted, numbered and check lists, links, quotes and
    code; a second press takes the marks off.
  - ⌘B, ⌘I, ⌘K for a link and ⌘F to find and replace. Enter goes on with a list; Tab puts an item
    under the one above it, Shift+Tab takes it back.
  - An address pasted over selected words links them.
  - **Write**, **Split** and **Preview**, drawn as chat messages are, and an outline of the
    headings to jump to. The editor grows with its text.
  - **Escape then Tab** leaves it; in a dialog the first Escape is the editor's.
- The editor's code is fetched only by a page that shows one.

### Fixed

- A page letting go of the live feed could put an error in the browser's console.

### Limits

- The chat's box, schedule prompts and mailbox messages stay plain boxes.
- Pictures cannot be pasted into a note.
- In the editor, ⌘K makes a link instead of opening Jump to.
- The limits of 0.86.0 hold.

## Bazilion 0.86.0

Published **2026-12-09**. Files show as what they are, in Files and in the chat: one viewer for
pictures and SVG, video and sound, PDF, Markdown, HTML and text. The files you send are tiles in
your message, and a path an Agent names in its reply opens that file. Saved results have no size
limit. The embedded Pi engine stays at 1.8.0. The database schema goes from 15 to 16, kept by the
upgrade. See the [GitHub release](https://github.com/rullopat/bazilion/releases/tag/v0.86.0).

### Install or upgrade

From 0.68.0 or later, press **Update now** under **Setup → System**, or run `bazilion update`.
From an earlier release, or on a new computer:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Or `npm install -g bazilion@0.86.0`. The first start moves every saved result out of the database
into `results/` in the home, then compacts the database once: a home with many large results takes
a moment longer to start that once. The schema changes, so 0.85.0 refuses a home 0.86.0 has run:
to go back, put back the copy of the database the upgrade made, as
[going back](/docs/compatibility/#going-back) says. What changed since is lost.

### Added

- **One viewer for every file**, the same in Files and in the chat: a tile shows the file's face,
  and choosing it opens the viewer, with **Download**. Pictures, SVG included, as pictures (an
  SVG's scripts do not run); video and sound in a player, or a word that this browser cannot play
  the format; PDF pages drawn in the page, a tile showing the first and the viewer paging and
  zooming; Markdown rendered, with **Source**, a picture it names shown by its words rather than
  fetched; HTML in the sealed frame; text read a part at a time (**Show more**); anything else by
  its kind and size. See [the viewer](/docs/results/#the-viewer).
- **The files you send are tiles in your message**, with the same faces: they open in the viewer
  and download again, and **Edit** keeps them.
- **A path an Agent names in its reply** (`out/q3.csv`, a Markdown link, `/workspace/notes.md`) is a
  link that opens the file in the viewer, when it is a file of the Agent's workspace or uploads. A
  link that leads out of them is not followed.

### Changed

- **Saved results have no size limit.** They are files in the home (`results/`) instead of rows of
  the database, and `deliver_file` copies a file of any size a piece at a time: the limits of
  25 MiB a file and 1 GiB in all are gone. Backups hold the files, and `bazilion uninstall` removes
  them.
- **Download all** (`bazilion result download --team …`) takes up to 4 GiB, as much as a zip
  holds, instead of 512 MiB, and the CLI writes a download as it arrives.
- The `canvas` tool's SVG drawing is a picture in the chat, not a page.

### Limits

- Office documents, CSV as a table and highlighted code are not shown as such: they show as text
  or by their kind, with **Download**. The viewer does not edit.
- Telegram sends files as before, up to the 50 MB a bot may send.
- Video and sound play only in the formats the browser plays.
- The limits of 0.85.0 hold.
