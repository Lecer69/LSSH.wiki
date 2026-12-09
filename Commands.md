# Commands

Run `lssh help <command>` for the options and examples of any command.

## Servers

| Command | |
|---|---|
| `add <name> <user@host[:port]> [--key <file>]` | save a new server |
| `import [file]` | import hosts from `~/.ssh/config` |
| `list`, `ls` `[--names]` | list saved servers, most recent first |
| `rename`, `mv <old> <new>` | rename a server (its password moves along) |
| `remove`, `rm <name>` | remove a server and its saved password |
| `passwd <name>` | change a server's saved password |
| `copy-id <name> [--key <file>] [--keep-password]` | switch a server from password to key login |

```bash
lssh add web root@11.12.13.14
lssh add db root@10.0.0.5:2222 --key ~/.ssh/id_db
lssh import
lssh list
lssh rename web prod
lssh rm old-box
```

## Remote

| Command | |
|---|---|
| `connect`, `c <name> [--record]` | connect; `<name>` can be `-` for the last server |
| `run <servers> <command>...` | run a command on one or more servers |
| `cp [-r] <from> <to>` | copy files; one side is `<server>:<path>` |
| `status [servers]` | check which servers are reachable |
| `top [servers]` | live stats of all servers on one screen |

```bash
lssh web                         # same as: lssh connect web
lssh -                           # reconnect to the last server
lssh run all uptime              # every line is prefixed with the server name
lssh run web,db -- df -h /       # comma-separated list
lssh run web -- df -h /          # one server: its exit status becomes lssh's
lssh cp web:/var/log/syslog .    # download, with a progress bar
lssh cp -r ./site web:/srv/www   # upload a directory
lssh cp backup.tar.gz web:       # upload into the home folder
lssh status                      # exit status 1 if any server is down
```

`<servers>` is a name, a comma-separated list (`web,db`) or `all`.
The Remote commands take `-x` (`--proxy`) to go through the saved proxy.

A remote path is relative to the home folder. `<server>:` alone is the home
folder. When the destination is an existing folder (or ends with `/`), the copy
goes inside it.

Uploads use `rsync` and resume interrupted transfers. It must be installed on
both machines. Downloads use SFTP with a progress bar.

## Setup

| Command | |
|---|---|
| `config [edit\|path]` | show, edit or locate the settings file |
| `proxy [set <address>\|unset]` | show, save or remove the proxy used with `-x` |
| `completions <shell>` | print bash, zsh or fish completions |
| `help [command]` | help, overall or for one command |
| `version` | print the version |

```bash
lssh config edit
lssh config path
lssh proxy set 127.0.0.1:10808
lssh proxy unset
lssh completions bash
```

## Shell completions

Completions cover commands, options and your saved server names. The AUR
package installs them; otherwise:

```bash
lssh completions bash > ~/.local/share/bash-completion/completions/lssh
lssh completions zsh > ~/.zfunc/_lssh        # with ~/.zfunc in $fpath
lssh completions fish > ~/.config/fish/completions/lssh.fish
```

## Output and exit status

- Output has no colours when piped.
- Usage errors exit with status 2; other failures exit with status 1.
- `--raw` changes the output for scripts; see [Raw mode](Raw-Mode).
