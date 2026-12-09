# Raw mode

`--raw` (or `LSSH_RAW=1`) makes LSSH easy to drive from scripts and AI agents:
plain text with no colours, symbols, hints, stats bar, file panel or progress
bar, and LSSH never waits for input. A server without a saved password or key
fails instead of prompting, and ssh offers no password at all, so no empty
attempts are sent.

`list` and `status` print tab-separated columns:

```bash
$ lssh --raw ls          # name, address, last used (Unix time), key
web	root@11.12.13.14	1795184947	
$ lssh --raw status      # name, up/down, latency in ms, version or reason
web	up	43	OpenSSH_9.6p1
db	down		connection refused
```

`--raw` is global and can go anywhere on the command line:

```bash
lssh --raw ls
lssh ls --raw
lssh --raw run all uptime
```
