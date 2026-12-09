# Notes

- Targets can be `user@host`, `user@host:2222`, `user@[2001:db8::1]:2222`,
  or `host@user` when the host is an IP address.
- `lssh import` reads `HostName`, `User`, `Port` and `IdentityFile`; other
  options such as `ProxyJump` are not imported.
- The stats bar is Linux-oriented (`/proc`). On other remotes the fields it
  cannot read show `n/a`; the shell itself works normally.
- The bar is redrawn immediately when the remote clears the screen or switches
  to/from a full-screen app (vim, htop, ...). Set `bar_height = 0` to disable it.
- The file panel needs the server's SFTP subsystem (OpenSSH has it on by
  default). Ending the shell while a transfer runs lets the transfer finish
  first; Ctrl+C stops it.
- Uploads need `rsync` on both machines. Downloads use SFTP.
- Piping output, running without a TTY, or a terminal shorter than 4 rows falls
  back to a plain `ssh` session.
- Output has no colours when piped. Usage errors exit with status 2; other
  failures with status 1.
- Passwords live in the OS keyring, never on disk. See
  [Passwords and keys](Passwords-and-Keys).
