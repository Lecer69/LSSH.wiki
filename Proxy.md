# Proxy

LSSH can reach servers through a SOCKS5 or HTTP proxy, such as a local xray
or v2ray client. Save it once, then add `-x` (`--proxy`) whenever a command
should go through it:

```bash
lssh proxy set 127.0.0.1:10808       # socks5:// is assumed; http://host:port works too
lssh web -x                          # connect through the proxy
lssh -x                              # pick a server, then connect through the proxy
lssh run -x all uptime               # run, cp, copy-id, status and top take -x too
lssh status -x                       # which servers answer through the proxy
lssh proxy                           # show the saved proxy
lssh proxy unset                     # forget it
```

Without `-x` nothing changes, so servers on your LAN stay direct. The proxy is
saved as `proxy` in `config.toml`. See [Configuration](Configuration).

LSSH is its own `ProxyCommand`, the same way it is its own askpass helper: it
does what `ssh -o ProxyCommand="nc -X 5 -x 127.0.0.1:10808 %h %p"` does,
without needing netcat. Host names are resolved by the proxy, and the stats bar
shares the proxied connection. Proxies that need a username and password are
not supported.
