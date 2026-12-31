---
title: Backup and recovery
description: Back up the Bazilion home while it runs, by hand or on a schedule, encrypted to an age key, restore it with the daemon stopped, and reset a home.
---

## Back up

```sh
bazilion backup create                                # bazilion-backup-<date>.tar.gz
bazilion backup create ~/backups/home.tar.gz
bazilion backup create --recipient age1…              # encrypted to an age recipient (.age)
```

On the web, **Download backup** on **Setup → System**, **Backup** saves the same
archive. Once an age recipient is saved in **Encrypt to** on that card (the
`BAZILION_BACKUP_RECIPIENT` setting, which scheduled backups use too), the button reads
**Download encrypted backup** and the archive is encrypted to it on the way out
(`.tar.gz.age`); without one the download is plaintext, and the card says so.

The backup works while the daemon runs: the archive is a tar.gz of the home around an online,
integrity-checked SQLite snapshot. The database snapshot is consistent; files Agents are writing
at that moment may not be, so prefer a moment when no turn runs.

| Included | Left out |
| --- | --- |
| `bazilion.db` and `auth.json`, Agent documents and conversations, uploads, Agent templates, skills, Team workspaces and memory notes | Browser profiles (they hold site logins), the memory search index (rebuilt from the notes and the conversations), the requests to the model [Developer tools](/docs/developer-tools/) recorded, and the pidfile |

Every Team's memory notes are in the archive (`memory/`), a linked Team's too. A Team registered
with `--link` is archived as the link only, not the project it points to: back that project up
yourself.

Without `--recipient` the archive is plaintext and holds every stored credential, together with
the `auth.json` that decrypts them. Keep the age identity (private key) outside the home and away
from the archive. The CLI refuses to overwrite a file or to write inside the home.

## On a schedule

Bazilion can make the same archive by itself, every day or every week, into a folder you name.
It is off until you switch it on: on **Setup → System**, **Backup**, or from a
terminal:

```sh
bazilion config set BAZILION_BACKUP_DIR /mnt/backups/bazilion   # a folder outside the Bazilion home
bazilion config set BAZILION_BACKUP_SCHEDULE daily               # or weekly; off stops it
bazilion config set BAZILION_BACKUP_KEEP 14                      # how many are kept (7 unless you say)
bazilion config set BAZILION_BACKUP_RECIPIENT age1…              # encrypt them (plain unless you say)
bazilion backup status                                  # the schedule, the last archive, the next
```

- **Where.** The folder must be outside the home, where a backup would be lost with what it
  backs up; another disk is best. It must also be outside every project a Team links to: that
  is the Team's workspace, and its Agents would read the archives. Bazilion makes the folder
  when it is not there. Give each Bazilion home a folder of its own: two homes that share one
  remove each other's archives.
- **When.** A backup is due when the folder holds no scheduled archive, or its newest one is a
  day (a week) old. So the first one is made the moment the schedule is on, which also shows that
  the folder works, and a computer that was asleep catches up when it wakes. The daemon looks
  every ten minutes, and at once when one of these settings is saved.
- **The files** are called `bazilion-scheduled-<UTC time>.tar.gz`, plus `.age` when encrypted,
  and only you can read them. After a new one is written, the oldest beyond `BAZILION_BACKUP_KEEP` are
  removed. Nothing else in the folder is touched, the archives you made by hand included.
- **Restoring** one is the same `bazilion backup restore <file>`, with `--identity` for an
  encrypted one.
- **Without `BAZILION_BACKUP_RECIPIENT` the archives are not encrypted:** each holds every stored
  credential, with the `auth.json` that decrypts them.
- **Size.** Each archive holds the Team folders too (not a project a Team links to), so it can
  be large, and the folder holds `BAZILION_BACKUP_KEEP` of them.
- **When a backup fails** (the folder is gone, the disk is full), the Backup card and the Health
  line of **Setup → System** say why, as do `bazilion backup status` and `bazilion doctor`.
  Bazilion tries again at its next look. A run that fails removes no older archive.
- **One file that cannot be read fails the run:** an archive that leaves a file out is not kept
  as a backup. A file in a Team folder that its owner may not read, or a folder removed while
  it is being archived, does that; the failure names the file. The same holds for a download.

## Restore

```sh
bazilion backup restore bazilion-backup-2026-11-13.tar.gz
bazilion backup restore home.tar.gz.age --identity ~/.config/age/key.txt
bazilion backup restore home.tar.gz --home /srv/bazilion --force
```

Stop the daemon first: restore refuses while a daemon runs on the target home. It decrypts the
archive if needed, refuses paths that leave the home, special files, a path twice, anything
below a symbolic link and a hard link to a file the archive does not hold, checks the database
(integrity, a schema this release can open, the `auth.json` pair) and only then swaps the
restored home in. Symbolic links come back as the links they were, wherever they point (a Python
environment's interpreter, a linked Team), and hard links as hard links: restore never writes
through a link. A non-empty target needs `--force`, which deletes its current data, and is
refused when it is not a Bazilion home (your home directory, or a folder with no `bazilion.db`
that holds other files).

Since 0.63.0 a backup from an earlier release, back to 0.26.0, is restored as it is, and the daemon
upgrades it when it next starts ([upgrading](/docs/getting-started/#upgrade)). A backup from a
later release is refused: restore it with that release. A 0.25 or older archive cannot be restored
by 0.26 or later; keep the release that wrote it if you need its data.

To try a restore without touching your home, restore into an empty directory and start it with
the scheduler off, so no schedule or inbox turn runs:

```sh
bazilion backup restore home.tar.gz.age --identity key.txt --home /tmp/bazilion-check
BAZILION_HOME=/tmp/bazilion-check BAZILION_SCHEDULER=off bazilion serve --daemon-port 4331
```

Do not run two copies of a home against the same Telegram bot.

## After a restore

A restored home is the home as it was when the backup was taken, access included: tokens and
browser sessions revoked after the backup are valid again, so revoke them again
(`bazilion token revoke`, `bazilion session revoke`). A bootstrap token replaced after the
backup is the old one again: replace it again (`bazilion token replace`). Follow-ups still waiting in the backup run
again, and Attention notices sent after the backup may be sent again. Work in progress is not in
a backup: a turn that was running when it was taken is not gone on with, and what an Agent had
asked you then (a command to allow, a question, something to do, a secret) is not asked again.
What that turn had written until then is in its conversation. Restore only archives you
trust: the configuration it brings (MCP server commands, skills, Agent documents) runs as you.

## Reset and uninstall

```sh
bazilion uninstall                # asks once, then resets the home
bazilion uninstall --yes          # reset without asking
bazilion uninstall --yes --all    # also delete installed skills, then the emptied home
```

The reset deletes `bazilion.db` (and its journals), `auth.json`, `profiles/`, `agents/`, `teams/`,
`browsers/` and `chrome-extension/`, and keeps `skills/`; the next `bazilion serve` bootstraps a fresh home. `--all`
also deletes `skills/` and then the home directory, unless it holds files Bazilion does not
manage (they are listed and kept).

Uninstall refuses while the daemon runs, refuses your home directory itself, and refuses a
directory without `bazilion.db` that holds other files. Linked Team slots are unlinked; the
projects they point to are not touched. `--home <dir>` acts on another home.
