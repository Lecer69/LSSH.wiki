# Configuration

The first connection creates `~/.config/lssh/config.toml`.
`lssh config edit` opens it in `$EDITOR` and checks it afterwards.
`lssh config path` prints its location.

```toml
# How often remote stats are refreshed, in milliseconds (200-60000).
update_interval_ms = 1000

# Lines reserved at the bottom for the stats bar (0 disables it).
bar_height = 2

# Blank lines between the shell and the stats bar (0-3).
bar_spacing = 1

# Colour theme: "btop", "neon" or "mono".
theme = "btop"

# Meter style: "smooth" (partial blocks, btop-like), "block" or "line".
bar_style = "smooth"

# Which segments appear in the bar.
show_name = true
show_os = false
show_cpu = true
show_memory = true
show_disk = true
show_network = true
show_load = true
show_uptime = true

# Small history graphs next to the CPU and network meters.
show_sparklines = true

# A meter turns red once it reaches this percentage (0 = never).
alert_cpu = 85
alert_memory = 85
alert_disk = 90

# Record every session (see Recording in Session UI).
record = false

# Ctrl+N opens an SFTP file panel on the left of the session (see
# `lssh help connect`). Set sftp = false to pass Ctrl+N to the remote
# instead. With bar_height = 0 and sftp = false, sessions are plain ssh.
sftp = true

# Width of the file panel in columns (20-200; it always leaves room for
# the shell). Drag its border or press < and > in it to change it.
sftp_width = 36

# Show hidden (dot) files in the panel from the start (toggle with .).
sftp_hidden = false

# Where the panel downloads to. Empty means ~/Downloads, or the folder
# lssh was started in when there is none.
download_dir = ""

# Proxy for commands run with -x (lssh <name> -x), e.g. a local xray or
# v2ray client: "socks5://host:port" (or just "host:port") or
# "http://host:port". Set it with `lssh proxy set <address>`.
# proxy = "socks5://127.0.0.1:10808"

# Override theme colours with "#rrggbb" values. Keys: label, name, cpu,
# mem, disk, net_down, net_up, warn, crit, frame.
[colors]
# cpu = "#5eebc4"
# crit = "#ff5555"
```

Unknown keys and invalid colours are rejected with a warning and the defaults
are used, so a typo can never stop a session from starting.

## Related pages

- [Session UI](Session-UI)
- [File panel](File-Panel)
- [Proxy](Proxy)
