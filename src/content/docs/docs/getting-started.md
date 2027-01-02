---
title: Getting started
description: Install Bazilion, open the dashboard, connect a provider and spawn your first Agent.
---

Bazilion ships as one npm package, `bazilion`, with the CLI, the daemon and the web UI. The daemon
creates its home on first start; there is no separate `init` step.

## What you need

- **Nothing to install first** with the one-line installer: it brings its own Node.js. With npm,
  **Node.js `^26.12.1`** (26.12.1 or a later 26.x); the CLI refuses any other Node version.
- **A model provider**: a ChatGPT account, an API key (OpenAI, Anthropic, Google and many others)
  or a local server (LM Studio, Ollama, llama.cpp, llama-swap).
- **macOS or Linux**, both tested; the Docker sandbox is tested on Linux only. Or **Windows**,
  in [beta](#install-on-windows-beta).

## Install on a Mac

1. Open **Terminal**: press ⌘ Space, type `Terminal` and press Return.
2. Paste this line and press Return:

   ```sh
   curl -fsSL https://bazilion.com/install.sh | bash
   ```

3. Wait a minute or two. Bazilion opens in your browser, already signed in, on its first-run
   screen.

That is the only time you need Terminal. Bazilion keeps running in the background and starts by
itself when you log in. Next time, open the **Bazilion** app from Applications, Launchpad or
Spotlight. Bazilion says when a newer release is out, and [updates itself](#upgrade) when you say
so.

![The Bazilion app's icon: the Bazilion cat on a cream rounded square.](/screenshots/bazilion-app-icon.webp)

The installer asks for no password and changes no settings. It puts its own Node.js and
Bazilion in `~/.local/share/bazilion`, a `bazilion` command in `~/.local/bin`, the app in
Applications, and your data in `~/.bazilion`. macOS may say that `node` added an item that can
run in the background: that is Bazilion, listed under **System Settings → General → Login
Items**. To remove the app and stop it running, `~/.local/bin/bazilion app remove`;
`bazilion uninstall` then deletes your data.

## Install on Linux

The same line installs its own Node.js and Bazilion, and asks for no password:

```sh
curl -fsSL https://bazilion.com/install.sh | bash
```

Where systemd runs services for your user, as on most desktops and servers, Bazilion then runs in
the background, from login on and again ten seconds after it fails. Your browser opens signed in;
on a computer without a desktop the installer prints the sign-in link. Next time, open it with
`~/.local/bin/bazilion open`.

- The service is `bazilion.service` in `~/.config/systemd/user`. What it prints is in the journal:
  `journalctl --user -u bazilion`.
- `bazilion service status` says whether it runs; `bazilion service remove` stops and removes it,
  and keeps your data. `bazilion service install` makes it for an install made with npm.
- Services of a user stop when their last session ends, as when you log out of a server reached
  over SSH. `loginctl enable-linger` keeps yours running.

Elsewhere, as in most containers, the installer says how to start Bazilion yourself:
`~/.local/bin/bazilion dashboard`, which opens your browser signed in.

## Install on Windows (beta)

Since 0.95.0 Bazilion runs on Windows, in beta. Agents run their commands in Git for Windows'
bash, which the installer does not bring: install [Git for Windows](https://git-scm.com/download/win)
first. Then open **PowerShell** (type `PowerShell` in the Start menu), paste this line and press
Enter:

```powershell
powershell -c "irm https://bazilion.com/install.ps1 | iex"
```

It needs nothing else installed first, and asks for no administrator rights. It puts its own
Node.js and Bazilion in `%LOCALAPPDATA%\Bazilion`, adds a `bazilion` command to your `PATH` (new
terminal windows find it), and adds **Bazilion** to the Start menu, which starts Bazilion in a
window of its own and opens it in your browser, signed in. The installer starts it once. Your
data is in `%USERPROFILE%\.bazilion`.

What the beta does not do yet:

- **Run in the background.** Bazilion runs while its window is open, and closing the window stops
  it, with whatever its Agents were doing. It does not start by itself when you log in.
- **Update itself.** Setup → System says when a release is out: close Bazilion's window, run the
  line again, and start it from the Start menu.
- **Keep the sign-in link out of sight.** The browser is handed the link as the argument of a
  command, which other users of the computer could read in the two minutes it works. On a
  computer you share, sign in with the token instead (`bazilion token show-local`).
- **Interrupt a background job.** A command an Agent left running can be stopped, but not sent
  Ctrl-C.
- **Review changes.** The Changes view says that it does not review them on Windows yet.
- **Run commands in Docker.** Commands run on the computer, as you: the first run and Setup →
  Tools offer no Docker container there.

The beta is checked on GitHub's Windows runners, and is outside the promise of
[compatibility](/docs/compatibility/).

## Install with npm

With a supported Node already installed (or run each command as `npx bazilion …`):

```sh
npm install -g bazilion
bazilion dashboard
```

`bazilion dashboard` starts the daemon on `127.0.0.1:22946` and the web UI on `127.0.0.1:22945`,
and opens your browser, signed in (`--no-open` skips that). On a Mac, `bazilion app install`
gives this install the Bazilion app and runs it in the background; on Linux,
`bazilion service install` runs it in the background. On first start the daemon
creates `~/.bazilion` (or `$BAZILION_HOME`) with its database and a bootstrap token in
`auth.json`. `bazilion serve` starts only the daemon.

Bazilion listens on this computer only, on ports that developer tools leave alone: 22945 for the
web UI and 22946 for the daemon (4322 and 4321 before 0.73.0). `--port` and `--daemon-port` choose
others, and the app and the service keep the ones you chose. An app or a service installed before
0.73.0 moves to the new ports when it is installed again: `bazilion app install`,
`bazilion service install`, or the installer.

## Sign in and connect a provider

The installer, the Bazilion app, `bazilion dashboard` and `bazilion open` open the browser
signed in, with a link that works once. Another browser or device signs in with a token:
`bazilion token show-local` prints the bootstrap token, and the CLI reads it by itself.

The link is not in the command line of any program, where another user of the computer could
read it and sign in first. On Linux the browser is started with a local address that leads to it
(`http://127.0.0.1:<a port>/`), so `bazilion open` ends once your browser has asked for it, and
says so when none did: `bazilion open --print` then prints the link to open by hand. A browser
set with `BROWSER` is started the same way.

Until first run is done, every page leads to its screen (`/welcome`). Choose a provider, paste
its API key (or sign in with ChatGPT, or use a model server found **On this computer**), keep the
suggested model (Pi's own default for that provider) and press **Connect and test**. The test asks
the cheapest chosen model for a short reply, which the provider may bill, and nothing is saved
unless it answers. Bazilion then creates a `default` Agent template and a `default` Team.

The screen then asks where your Agents run commands, and chooses neither for you:

- **On this computer:** commands run as you, with nothing isolated. An Agent can read, change
  and delete what you can, and use the network.
- **In a Docker container:** every command gets a fresh container without network that sees the
  Team's folder and nothing else of your computer. It needs Docker and an image; the screen says
  whether they are there.

You can change it later on **Setup → What Agents can do**, **Commands**.
[Security](/docs/security/) says what each choice leaves an Agent able to reach.

![The first-run screen: its four steps, then tiles for a ChatGPT account, OpenAI, Anthropic, Google Gemini, a model server on this computer and another provider.](/screenshots/first-run.webp)

### Your Chrome, if you like

The last screen, below **Start chatting**, suggests Bazilion's extension for Chrome. It is
optional: each Agent has a browser of its own. With the extension, Agents can also work in your
Chrome, signed in as you, after asking you first, and Chrome never asks you to allow them again.
Add it once:

1. In Chrome, open `chrome://extensions`.
2. Turn on **Developer mode**, at the top right, and leave it on.
3. Choose **Load unpacked** and pick the folder the screen shows, `~/.bazilion/chrome-extension`
   (in that dialog, ⌘⇧G on a Mac or Ctrl+L on Linux lets you paste the path; the screen has a
   button to copy it).

The card says **Connected** as soon as Chrome is, and Bazilion shows in Chrome's extensions menu
with Baziu for its icon. It can wait: the same card is on **Setup → What Agents can do**, **Browser**, and an Agent you ask to use your Chrome before then tells you these steps in the
conversation. [Your running browser](/docs/tools/#your-running-browser) has the rest.

![The end of first run: LM Studio connected and Start chatting, then, marked optional, the card of Bazilion's extension for Chrome, not connected yet, with its folder, a button to copy it and the three steps.](/screenshots/first-run-done.webp)

The same from a terminal:

```sh
bazilion provider connect anthropic     # asks for the key, without echo
bazilion provider connect lmstudio      # a model server at its usual address
# A ChatGPT plan: sign in, then connect.
bazilion provider chatgpt login && bazilion provider connect openai-codex
# Where commands run: docker, or off for your computer.
bazilion config set BAZILION_BASH_SANDBOX docker
# Optional: where Bazilion's extension for Chrome is, how to add it, whether Chrome is connected.
bazilion chrome-extension
```

`bazilion provider chatgpt login` opens a browser and waits for the callback on `localhost:1455`; use
`--device-code` on a remote or headless machine. `provider connect` also takes `--key`, but a key
on the command line can land in your shell history; its prompt and the web page avoid that.
[Providers and models](/docs/configuration/#providers-and-models) has the other providers, how
to choose models and what a provider's state means.

## First Agent

**Start chatting** on the first-run screen spawns an Agent from the `default` template and opens
its conversation. From the workspace, use **Add the first Agent** or **New**; its first
conversation asks its name and look, and you tell it what it is for. Or:

```sh
bazilion agent spawn --template default --name first
bazilion agent chat <agent-id> --message "say hi"
```

`agent chat` runs one turn and streams it; the web chat is the conversational client. Next, read
[Core concepts](/docs/concepts/) and the [web interface tour](/docs/web-interface/).

## Upgrade

What an upgrade keeps working through 1.x is in [compatibility](/docs/compatibility/).

Since 0.68.0 Bazilion says when a newer release is out. When it starts and once a day it asks the
npm registry for the latest release; when one is newer, **Update** shows at the top of every
page, and the version line on **Setup → System** names it, with a link to
[what's new](/docs/whats-new/). **Update now** on that card, or `bazilion update` in a terminal,
installs it:

1. After you confirm, Bazilion waits for the turns that are running, and for the videos and
   sounds being made, which the provider bills either way; **Do not update**, or
   `bazilion update --cancel`, gives it up meanwhile. It does not wait for a turn that only
   waits for you (a command to allow, a question): what it asked is kept, and the turn goes on
   with your answer after the update
   ([what a stop does to running work](/docs/operations/#what-a-stop-does-to-running-work)).
   Background jobs are stopped and their Agents told, as at any restart.
2. It installs the release beside the one that runs and starts it. Open pages say **Updating
   Bazilion** and come back by themselves, in about a minute.
3. If the new release does not start, the one before is put back and started, with the database
   as it was before the update, and every page says so.

On Windows, in beta, the card says so too but does not install it while Bazilion runs: close
Bazilion's window, run the [installer's line](#install-on-windows-beta) again, and start
Bazilion from the Start menu.

Each release installs the packages it depends on at the versions it was checked with, so what
was published since does not change an update (from 0.90.0 on).

Stopping Bazilion while the release is still being downloaded gives the update up; it can be
asked for again. From then on, stopping it before the new release has answered puts nothing back:
the next start goes on with the update, with the release before still kept. Nothing is installed
by itself. **Look for new releases** on the card (`BAZILION_UPDATE_CHECK`)
switches the daily look off; **Look now** and `bazilion update --check` ask at once.

Bazilion can update itself when it was started by `bazilion dashboard`, as the Bazilion app and
the Linux service start it, and was installed by the one-line installer or by `npm install -g`
into a folder you may write. Otherwise the card and `bazilion update` say why and give the
command: a source checkout, an install that needs `sudo`, a daemon started alone with
`bazilion serve`, or a release that needs a newer Node.js than this install has.

**By hand,** and from any release before 0.68.0: run the one-line installer again, which updates
Bazilion and restarts it where it runs in the background; or stop the daemon, run
`npm install -g bazilion@0.107.0` and start Bazilion again. If you installed with npm first and
then ran the installer, the installer's copy runs: remove the old one with
`npm uninstall -g bazilion`.

A Bazilion tab left open across an upgrade shows **Bazilion was updated** once Bazilion is back:
choose **Reload** to use the new version. What you typed and had not sent is kept. Tabs opened
before 0.65.1 cannot say so: reload them once with the browser.

Since 0.63.0 an upgrade keeps your home. When it starts, the daemon brings the database up to the
new release:

1. It copies the database to `upgrades/bazilion-schema-<version>-<time>.db` in the home.
2. It applies the release's migrations in one transaction and checks the result against the
   schema the release ships; only then does it commit.

When a migration fails, nothing it did is kept: the daemon refuses to start, says why and leaves
the home as it was. Report the message; do not reset the home. A refusal caused by the Node
version means upgrading Node, never resetting the home. Homes from 0.26.0 to 0.62.0 are
recognised and upgraded from there. Copies in `upgrades/` stay until you delete them; backups
leave them out.

0.66.0 removed reviewed learning. Upgrading from an earlier release adds each Agent's approved
private lessons to its `SOUL.md` (its `AGENTS.md` in 0.66.0), so it keeps following them; lessons
for the whole Team stay notes in its memory. Lessons waiting for a decision and the history of reviews are dropped, and
the copy in `upgrades/` keeps them.

0.67.0 removed `AGENTS.md` and `TOOLS.md` from Agents and templates. At its first start the daemon
moves what they say into `SOUL.md`: the role at the top, approved lessons at the end, and what an
Agent or you added under **How you work** or **Tools**; the built-in default text is dropped. The
files as they were, `SOUL.md` included, are kept in `upgrades/agent-files-<time>/`. A home where
one of them is a link is left as it is until the link is replaced with the file.

0.70.0 made [About you](/docs/concepts/#about-you-and-memory) the installation's. At its first
start the USER.md of the Default Team (the one whose ID is `default`, whatever it is called now)
becomes About you, which every Team reads from then on, and that Team's own notes start empty, so
its Agents are told what they were told before. Every other Team keeps its text as its notes. A
line that both then hold is said twice to those Agents until you or an Agent tidy it; a Team
that should not be told About you has a switch for that.

0.99.0 moved what an Agent does out of `SOUL.md` into `ROLE.md`, which its teammates read as its
card. At its first start the daemon moves, for each Agent and template, the role at the top of
`SOUL.md` (**Your role**) and each **How you work** section into `ROLE.md`; the rest stays,
lessons and tool notes included, and a `SOUL.md` that is still the built-in one becomes today's.
Each `SOUL.md` as it was is kept in `upgrades/role-files-<time>/`; one that is a link is left as
it is until the link is replaced with the file. The same start gives every message between
Agents the state its record shows ([Mailbox](/docs/concepts/#mailbox)), and every conversation
from before stays one with you.

0.101.0 searches memory in an index of its own, with models of your providers
([memory search](/docs/tools/#memory-search)). At its first start the daemon removes the search
index of the releases before it, and the model files 0.94.0 to 0.100.0 downloaded into `models/`;
the notes stay as they are and are indexed again. A home that searched by meaning with the
downloaded model finds notes by their words until you name a provider's embedding model:
**Attention** says so, and **Memory search** on **Setup → What Agents can do** says which
providers have one.

0.102.0 keeps what each Agent's conversations said in the same index
([what was said in conversations](/docs/tools/#what-was-said-in-conversations)). The index of
0.101.0 is made again at the first start, from the notes and from every conversation, read once in
the background. A home that searches by meaning embeds every note once more, and then every
message of the conversations where the embedding model is on a server of yours, which keeps that
server busy for a while in a home with long conversations: until a message is embedded it is
found by its words.

0.103.0 calls the local server that serves many models behind one address by its own name: the
provider that was `multi-gufo` is [`llama-swap`](/docs/configuration/#llama-swap). The update
moves what the home holds under the old name: the saved address and key, the provider's chat
models, and the model and fallback of every Agent, template and ability. Conversations stay as
they were written and go on. Outside the home the names are yours to change: an address or a key
given in the daemon's environment as `MULTI_GUFO_URL` or `MULTI_GUFO_API_KEY` is no longer read
(`LLAMA_SWAP_URL`, `LLAMA_SWAP_API_KEY`), and a script that names a model as `multi-gufo:<model>`
names a provider that is no longer there. A home that searches memory by meaning on this server
embeds its notes and messages once more.

0.104.0 adds two tables to the database, both empty: one for the turns that run, one for what
waits for your answer. There is nothing to do by hand. A turn that was running when the update
stopped the release before it ended with that release, as turns did until then; from 0.104.0 on
a stop no longer ends them
([what a stop does to running work](/docs/operations/#what-a-stop-does-to-running-work)).

**Going back to an earlier release.** A release refuses a home that a later one has already
upgraded. Releases up to 0.62.0 call it incompatible and suggest a reset: do not reset it. Stop
the daemon, copy the file from `upgrades/` over `bazilion.db`, delete `bazilion.db-wal` and
`bazilion.db-shm`, and install the earlier release. What changed in the database since the upgrade
is lost; conversations, memory and Team workspaces are files and are not touched. Going back
before 0.102.0, the earlier release makes its memory index again and embeds the notes again.
Going back before 0.101.0, it also downloads its model again (about 330 MB) when it searches by
meaning.

Coming from 0.26 or 0.27, the web UI is laid out anew: see the
[tour of the web interface](/docs/web-interface/). Coming from 0.50 or earlier, providers you had
switched on keep working and read "Not tested yet" on **Setup → Accounts and apps** until their first test.

## Reset a home

```sh
bazilion uninstall                # asks once, then resets the home
bazilion uninstall --yes          # reset without asking
bazilion uninstall --yes --all    # also delete installed skills, then the emptied home
```

The reset deletes `bazilion.db`, `auth.json`, `profiles/`, `agents/`, `teams/`, `browsers/` and
`chrome-extension/` (remove the extension from Chrome too, at `chrome://extensions`), and keeps
`skills/`. It refuses while the daemon runs. Linked Team slots are unlinked; the
projects they point to are not touched. Provider keys and the Telegram setup must be entered
again afterwards.

## Work on the source

```sh
git clone https://github.com/rullopat/bazilion && cd bazilion
mise install                                  # Node 26.12.1 and pnpm 12.15.0 from mise.toml
pnpm install
pnpm tsx apps/cli/src/index.ts serve          # the daemon from source, no build step
cd apps/web && pnpm dev                       # the web UI on http://127.0.0.1:22945
```

From a checkout every `bazilion <cmd>` is `pnpm tsx apps/cli/src/index.ts <cmd>`.

## Where to next

- [Core concepts](/docs/concepts/): Agent templates, Agents, Teams, policy, memory and the mailbox.
- [The web interface](/docs/web-interface/): a tour of every page.
- [Tools & integrations](/docs/tools/): web research, the browser, MCP and files.
- [Coding with Agents](/docs/coding-environment/): host or Docker, and repository instructions.
- [Connecting Telegram](/docs/telegram/): one topic per Agent.
- [Configuration](/docs/configuration/): providers, settings, tokens and the on-disk layout.
- [How Bazilion is different](/docs/why-bazilion/): if you are coming from OpenClaw.
