```python
                         /00 /00
                        |__/| 00
 /000000/0000   /000000  /00| 00
| 00_  00_  00 |____  00| 00| 00
| 00 \ 00 \ 00  /0000000| 00| 00
| 00 | 00 | 00 /00__  00| 00| 00
| 00 | 00 | 00|  0000000| 00| 00
|__/ |__/ |__/ \_______/|__/|__/
```

# About

`mail` is an IMAP/SMTP email client for the [Omni framework](https://github.com/omnishell/omni). It manages accounts, folders, emails, attachments, local drafts, and contacts from the command line, with optional `fzf` pickers, caching, and background watching.

# Install

## Dependencies

- `bash`, `awk`, `curl`, `base64`, `sed`, `date`, `mktemp`
- Optional: `fzf`, `w3m`/`lynx`/`elinks`, `flock`, `systemctl` (systemd user units)

## Installation

```bash
omni providers install omni
omni tools use mail --provider omni
```

# Basic Usage

```bash
# Register an account
mail account new work -e alice@example.com -u alice@example.com -P 'app-password' \
  --imap imap.example.com --smtp smtp.example.com -d

# List, read, and send emails
mail email ls
mail email get <id>
mail email send -T bob@example.com -s "Hello" -b "Hi!"

# Manage drafts and contacts
mail drafts ls
mail contact ls
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc mail`.
