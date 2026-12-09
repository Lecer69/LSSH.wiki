# LSSH

Simple SSH server manager for your terminal: saved servers, a live stats bar,
an SFTP file panel, and resumable file transfers.

## Start here

- [Install and quick start](https://github.com/Lecer69/LSSH#install)
- [Commands](Commands)
- [Configuration](Configuration)
- [Session UI](Session-UI)
- [File panel](File-Panel)
- [Passwords and keys](Passwords-and-Keys)
- [Proxy](Proxy)
- [Raw mode](Raw-Mode)
- [Notes](Notes)

## What it does

- Saves servers and connects with a short name: `lssh web`.
- Shows CPU, memory, disk, network, uptime and load in a bottom bar.
- Opens an SFTP file panel inside the session with **Ctrl+N**.
- Runs one command on many servers: `lssh run all uptime`.
- Copies files with `lssh cp`, resuming interrupted uploads with rsync.
- Keeps passwords in the OS keyring and can switch servers to key login.
- Works through a SOCKS5 or HTTP proxy with `-x`.
- Records sessions to asciicast with `--record`.
- Has a `--raw` mode for scripts and AI agents.

LSSH uses your normal `ssh` and `rsync`; it does not replace them.
