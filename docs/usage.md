# Omni Mail (`mail`)

# About

`mail` is an IMAP/SMTP email client for the [Omni Shell Framework](https://github.com/omnishell/omni). It manages accounts, remote folders, emails, attachments, local drafts, and contacts from the command line, with interactive `fzf` pickers, MIME rendering, UID-based disk caching, and optional systemd user units for background cache synchronization.

The client is written in Bash and `awk` and uses `curl` for IMAPS/SMTPS operations. Providers live in `mods/providers.d/`; the bundled `generic` provider works with any RFC-compliant IMAPS/SMTPS server.

## Key Features

- **Multi-Account Management (`mail account`)**: Register, inspect, modify, and delete accounts with a default account and default folder. Supports password authentication and OAuth2 bearer tokens.
- **Remote Folder Management (`mail folder`)**: List, create, set the default, and delete IMAP folders. Folder lists are cached locally.
- **Full Email Workflow (`mail email`)**: List with filters, read, inspect/download attachments, compose/send (with attachments), reply with quoted body, move, copy, permanently delete, sync, and watch.
- **Interactive `fzf` UI**: Hotkeys for reading, reply, deleting, moving, switching folders, downloading attachments, syncing, and multi-selecting messages.
- **Local Drafts (`mail drafts`)**: Save, list, inspect, edit in `$EDITOR`, send, and delete drafts locally when you are offline or not ready to send.
- **Contacts (`mail contact`)**: Store contacts (`TSV`) with email, phone, organization, and notes; resolve contact IDs/emails/names in recipients and complete them with Tab while composing.
- **UID-Based Cache Engine**: Incremental IMAP synchronization keyed by UID and UIDVALIDITY, with cached folder lists, message summaries, raw `.eml`, and rendered HTML/text bodies. Listing/syncing does not mark messages read.
- **Background Watcher**: Keep the local cache warm manually, detached, or as a persistent `systemd --user` service per account/folder.
- **Shell Integration**: Provides `mail` with alias `m`, plus context-aware tab completion for commands, accounts, folders, providers, contacts, drafts, and files.

## Prerequisites

- `bash`
- `curl` (required for IMAPS/SMTPS; TLS is enforced with `--ssl-reqd`)
- `awk` and standard POSIX tools (`base64`, `sed`, `date`, `mktemp`, `flock` optional for sync locking)
- `fzf` — optional, enables interactive pickers and menus
- `w3m`, `lynx`, or `elinks` — optional, renders HTML email in the terminal
- `$EDITOR` (defaults to `vim`) — used to edit email and drafts
- `$PAGER` — optional, used for paging text output
- `systemctl` (`systemd --user`) — optional, required only for `mail email watch -e`

---

# Install

## Via the Official `omni` Provider

```bash
omni providers install omni
omni tools use mail --provider omni
```

## From a Local Directory

```bash
omni tools use -p /path/to/omni/mail
```

## Directly from GitHub

```bash
omni tools use -u https://github.com/omnishell/mail.git
```

---

# Usage

```bash
mail [--help|-h]
mail <account|folder|email|drafts|contact> <command> [arguments] [options]
```

`mail` with no arguments (or `-h`/`--help`) prints the full help text and the list of registered providers. The short alias `m` is registered for `mail`.

Command aliases are also accepted:

| Area | Aliases |
| :--- | :--- |
| account | `acc`, `a`, `conf`, `config` |
| folder | `fld`, `f`, `mailbox`, `mb` |
| email | `e` |
| drafts | `draft`, `d` |
| contact | `cnt`, `c` |

## Configuration & Paths

Account configuration is stored in `$OMNIRC` (falling back to `$HOME/.omnirc` or `${OMNI:-$HOME/.omni}/omnirc`) in an auto-managed `MAIL_CONF` block:

```bash
MAIL_CONF["work"]="provider=generic;email=alice@example.com;user=alice@example.com;pass=app-password;token=;name=Alice;imap=imaps://imap.example.com:993;smtp=smtps://smtp.example.com:465;folder=INBOX;default=true"
```

Other files and directories:

| Purpose | Path |
| :--- | :--- |
| Account configuration | `${OMNIRC:-$HOME/.omnirc}` (or `${OMNI:-$HOME/.omni}/omnirc`) |
| Contacts store | `${XDG_DATA_HOME:-$HOME/.local/share}/omni/mail/contacts.tsv` |
| Drafts index / draft bodies | `${XDG_DATA_HOME:-$HOME/.local/share}/omni/mail/drafts.tsv` and `drafts/<id>.eml` |
| Cache root | `${XDG_CACHE_HOME:-$HOME/.cache}/omni/mail` (created with mode `700` if absent) |
| Message cache | `cache/<account>_<folder>.tsv` plus `.uidvalidity` |
| Body/raw cache | `cache/bodies/` and `cache/raw/` |
| Folder cache | `cache/<account>_folders.tsv` |
| Systemd units | `${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/omni-mail-watch-*.service` and `.sh` |

> **Security note:** credentials (`pass`/`token`) are stored in plain text in the Omni configuration file. Restrict its permissions (for example, `chmod 600 "$OMNIRC"`), prefer app-specific passwords, and use OAuth2 tokens where possible.

## 1. Managing Accounts (`mail account`)

```bash
mail account ls
mail account get <account>
mail account new <account> [options]
mail account set <account> [options]
mail account rm <account>
```

Options for `new`/`set`:

| Option | Description |
| :--- | :--- |
| `-p`, `--provider <provider>` | Provider name (default `generic`) |
| `-e`, `--email <address>` | Email address |
| `-u`, `--user <username>` | IMAP/SMTP username (defaults to email) |
| `-P`, `--pass <password>` | Password or app password |
| `-t`, `--token <token>` | OAuth2 bearer token (takes precedence over password) |
| `-n`, `--name <name>` | Display name (defaults to email) |
| `--imap <url|host>` | IMAP endpoint; defaults to `imaps://<host>:993` |
| `--smtp <url|host>` | SMTP endpoint; defaults to `smtps://<host>:465` |
| `-F`, `--folder <folder>` | Default folder (default `INBOX`) |
| `-d`, `--default [true|false]` | Mark this account as the default account |

Running `new` or `set` interactively (with a TTY and no flags) prompts for each field. `mail account get` masks passwords and tokens, showing only their lengths.

**Example:**

```bash
mail account new work \
  -p generic \
  -e alice@example.com \
  -u alice@example.com \
  -P 'my-app-password' \
  --imap imap.example.com \
  --smtp smtp.example.com \
  -F INBOX \
  -d
```

## 2. Managing Folders (`mail folder`)

```bash
mail folder ls  [-a <account>] [-U|--refresh] [--no-fzf]
mail folder new <folder> [-a <account>]
mail folder rm  [<folder>] [-a <account>] [-y|--yes]
mail folder set [<folder>] [-a <account>]
```

- `folder ls` caches the folder list and marks the default folder with `*`. In `fzf`: `Enter` opens emails in the selected folder, `Ctrl-S` sets it as default, `Ctrl-R` refreshes, `Ctrl-D` deletes it.
- `folder new` issues IMAP `CREATE`; `folder rm` issues IMAP `DELETE` after confirmation and cleans up its cache/watcher.
- `folder set` updates the account's default folder.

## 3. Managing Emails (`mail email`)

```bash
mail email ls     [-a <account>] [-F <folder>] [-r|--read] [-u|--unread]
                  [-t|--title <text>] [-f|--from <text>] [-n|--max <N>]
                  [-R|--reverse] [-U|--refresh] [--force] [--no-fzf]
mail email get    [<id>] [-a <account>] [-F <folder>] [-D|--download] [-o|--output <dir>]
mail email attach [<id>] [-a <account>] [-F <folder>] [-D|--download] [-o|--output <dir>]
mail email send   [<file>] [-a <account>] [-T|--to <rcpt>] [-c|--cc <cc>]
                  [-B|--bcc <bcc>] [-t|--title <title>] [-s|--subject <subj>]
                  [-b|--body <text>] [-A|--attach <file>...] [-d|--draft] [-y|--yes]
mail email reply  [<id>] [-a <account>] [-F <folder>] [-y|--yes] [-A|--attach <file>]
mail email mv     [<id>...] -t <folder> [-a <account>] [-F <folder>]
mail email cp     [<id>...] -t <folder> [-a <account>] [-F <folder>]
mail email rm     [<id>...] [-a <account>] [-F <folder>] [-y|--yes]
mail email sync   [-a <account>] [-F <folder>] [--force]
mail email watch  [-a <account>] [-F <folder>] [-i <sec>] [-n <max>] [--idle <sec>] [-d|--detach]
mail email watch  -e|--enable [-a <account>] [-F <folder>] [-i <sec>] [-n <max>] [--idle <sec>]
mail email watch  -D|--disable | -s|--start | -S|--stop | -k|--kill
```

### Listing & Interactive Actions

`mail email ls` displays `[ID] (Date) [S] Subject From`, where `[S]` is `R` (read) or `U` (unread). Filters (`-r`, `-u`, `-t`, `-f`) apply to the cached summary. `--refresh` re-syncs; `--force` bypasses watcher cache freshness.

In `fzf` mode:

| Key | Action |
| :--- | :--- |
| `Enter` | Read selected email (returns to list after closing) |
| `Tab` | Multi-select messages |
| `Ctrl-A` | Inspect/download attachments |
| `Ctrl-F` | Switch folder |
| `Ctrl-O` | Move selected messages |
| `Ctrl-D` | Delete selected messages |
| `Ctrl-R` | Reply to first selected email |
| `Ctrl-S` | Sync current folder |

### Reading, Replying & Attachments

- `mail email get <id>` fetches the raw message (cached), marks it read in the local cache, and renders HTML via `w3m` when available or plain text via `$PAGER`/stdout. `-D` also downloads attachments.
- `mail email attach <id>` lists MIME attachments; with `fzf`, `Enter` opens an attachment by MIME type and `Ctrl-D` downloads it. `-D` downloads all attachments to `-o <dir>`.
- `mail email reply <id>` fills recipient, `Re: <subject>`, attribution, and quoted body, then opens the compose editor.
- `mail email rm` permanently deletes messages via IMAP `UID STORE +Flags (\Deleted)` and `UID EXPUNGE`/`EXPUNGE`, after a confirmation prompt unless `-y` is passed.

### Composing & Sending

`mail email send` opens a compose template in `$EDITOR` when run interactively. The template has headers followed by a blank line and the message body:

```text
Account: work
To: alice@example.com
Cc:
Bcc:
Subject: Hello
Attach: /path/to/file.pdf

Message body goes here.
```

Recipient fields accept contact IDs, names, or email addresses. While editing, press `Tab` in recipient fields to complete contacts. On confirmation, the mail is sent through the provider's SMTP endpoint; a copy is appended to the detected `Sent` folder. If sending fails, the message is saved as a local draft. Use `-d` to save directly as a draft and `-y` to skip the confirmation prompt.

## 4. Local Drafts (`mail drafts`)

```bash
mail drafts ls [--no-fzf]
mail drafts get  [<draft_id>]
mail drafts new  [options]
mail drafts edit [<draft_id>]
mail drafts send [<draft_id>] [-a <account>] [-y|--yes]
mail drafts rm   [<draft_id>...] [-y|--yes]
```

Drafts are stored locally under `${XDG_DATA_HOME:-$HOME/.local/share}/omni/mail`. `drafts ls` supports `Enter` (view), `Ctrl-E` (edit), `Ctrl-S` (send), and `Ctrl-D` (delete). `drafts new` is an alias for `mail email send --draft`, and `drafts send` sends the draft and removes it on success.

## 5. Contacts (`mail contact`)

```bash
mail contact ls [--no-fzf]
mail contact get [<contact>]
mail contact new <contact> -n <name> -e <email> [-p <phone>] [-o <org>] [-N <notes>]
mail contact set <contact> [same options]
mail contact rm  [<contact>]
```

Contacts are stored as a TSV file and can be referenced by ID (or matching name/email) in `-T`, `-c`, and `-B` recipient fields. `contact ls` in `fzf` supports `Enter` (details), `Ctrl-S` (compose email), and `Ctrl-D` (delete).

## 6. Sync & Background Watching

`mail email sync` is a shorthand for `mail email ls --refresh` (UID-based resync; does not mark messages read).

`mail email watch` keeps the folder cache warm:

- Foreground: `mail email watch -a work -F INBOX -i 30 -n 50`
- Detached: add `-d/--detach` (logs to `<cache>/<account>_<folder>.tsv.watch_log`)
- Idle auto-stop: `--idle <seconds>` (default `1800` for manual watches; `0` disables timeout for systemd units)
- Systemd user unit: `mail email watch -a work -F INBOX -e` installs, enables, and starts the service now and on boot; `-D` disables/removes it, `-s`/`-S` start/stop it, `-k` kills any running watcher.
- If `loginctl` is available, enabling attempts `loginctl enable-linger "$USER"`; run it manually if prompted so the unit starts before login.

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `OMNIRC` | `$HOME/.omnirc` or `${OMNI:-$HOME/.omni}/omnirc` | Omni configuration file containing `MAIL_CONF` |
| `XDG_DATA_HOME` | `$HOME/.local/share` | Base for contacts and drafts |
| `XDG_CACHE_HOME` | `$HOME/.cache` | Base for the mail cache |
| `XDG_CONFIG_HOME` | `$HOME/.config` | Base for generated systemd user units |
| `MAIL_WATCH_INTERVAL` | `30` | Default watch interval in seconds |
| `MAIL_WATCH_IDLE` | `1800` | Default manual watcher idle timeout in seconds |
| `MAIL_SYNC_PARALLEL` | `8` | Parallel `curl` fetches during sync |
| `MAIL_SYNC_MAX_AGE` | watcher interval + 10s | Maximum age of a watcher-synced cache before resyncing |
| `MAIL_SYNC_FORCE` | unset | When non-empty, ignore watcher freshness and force a sync |
| `EDITOR` | `vim` | Editor used for composing and editing drafts |
| `PAGER` | unset | Pager used for text output (forces `-R` for `less`) |

---

# Providers

Providers are sourced from `mods/providers.d/*` and register themselves through `_mail_register_provider`:

```bash
__generic__() {
    _mail_register_provider "generic" \
        --aliases "custom,imap,smtp" \
        --imap "" \
        --smtp "" \
        --desc "Custom RFC-compliant IMAPS / SMTPS server"
}
```

To add a provider, create `mods/providers.d/<name>` defining a function named `__<name>__()` that calls `_mail_register_provider`. Optional provider-specific hooks use the naming convention `_mail_provider_<name>_<method>` for methods such as `list`, `get`, `send`, and `rm`; missing methods fall back to the built-in IMAP implementation (`_mail_imap_<method>`).

---

# Notes & Limitations

- Only IMAPS and SMTPS endpoints are supported; host-only values are normalized to `imaps://<host>:993` and `smtps://<host>:465`.
- Full email operations are IMAP-centric and use `curl`; an IMAP server must support the UID commands used by the client (`UID SEARCH`, `UID FETCH`, `UID COPY`, `UID STORE`, `UID EXPUNGE` or `EXPUNGE`).
- Attachments are decoded from MIME messages with `awk`; large messages are cached under `$XDG_CACHE_HOME/omni/mail` and can be removed by deleting that directory.
- Temporary compose files are created in `${TMPDIR:-/tmp}` and removed after use.
- Synchronization preserves read state: only opening a message with `mail email get` (or replying) updates its local cache flag to read.
