# Session UI

When you connect from a real terminal, LSSH runs `ssh` inside a pseudo-terminal
and reserves a few lines at the bottom of the screen for a live status bar:

```
 1GBServer root@87.107.83.119  ·  up 3d 16h  ·  load 0.61 0.61 0.43  ·  1 cores
CPU   ▂▂▂▁▂▁ ▉░░░░░░░░░░░   7%  MEM ███▉░░░░░░░░  33%  DSK █▌░░░░░░░░░░  13%  NET   ▇█▇▇█▅ ↓ 4.9K/s  ↑ 6.1K/s
```

The bar shows the saved server name, CPU, memory, disk and network throughput
(refreshed on an interval), plus uptime, load average and core count. The
metres stretch to fill the terminal width, use fractional block glyphs and a
left-to-right colour gradient, like btop. Sparklines next to CPU and NET show
the recent history, and a metre turns red once it passes its alert threshold.

Stats are collected over the same authenticated connection using SSH
multiplexing (`ControlMaster`), so no second password is ever requested.

With `bar_height = 3` the bar is framed like btop:

```
╭─ laptop ──────────────────────────────────────────────────────────╮
CPU █░░░░░░░░░   2%  MEM █░░░░░░░░░  13%  DSK █░░░░░░░░░  12%  NET ↓ 5.6K/s  ↑ 29.9K/s
╰─ up 6m  ·  load 0.33 0.40 0.22  ·  8 cores ──────────────────────╯
```

## All servers

`lssh top` puts the bars of all servers on one screen. It only uses saved
passwords and keys, so connect to a server once before watching it there.

## Recording

`lssh connect <name> --record` (or `record = true` in the config) saves the
session to `~/.local/share/lssh/recordings/<name>-<date>-<time>.cast`, in the
asciicast format. Play it back with:

```bash
asciinema play <file>
```

Recordings contain everything the remote printed, so they are only readable by
you.

## Disabling the bar

Set `bar_height = 0` in the config. With `sftp = false` too, sessions are plain
`ssh`. See [Configuration](Configuration).
