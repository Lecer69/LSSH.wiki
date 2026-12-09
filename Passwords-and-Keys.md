# Passwords and keys

LSSH asks for a server's password the first time ssh needs it and keeps it in
your OS keyring (never on disk). If the server later rejects it, LSSH asks
again and remembers the new one; `lssh passwd <name>` changes it by hand.

To stop using passwords for a server, run `lssh copy-id <name>`: it installs
your public key with `ssh-copy-id`, checks that the key login works, and only
then deletes the saved password. Use `--keep-password` to keep it anyway.

Servers can also use a specific key from the start:

```bash
lssh add web root@11.12.13.14 --key ~/.ssh/id_web
```

## How the prompts work

Under the hood LSSH is ssh's own `SSH_ASKPASS` helper (OpenSSH 8.4+): ssh asks
LSSH whenever it needs input. Passwords are answered from the keyring, and
everything else (new host keys, key passphrases, one-time codes) is shown on
the terminal just like plain ssh would. No `sshpass` is needed.

In `--raw` mode LSSH never prompts: a server without a saved password or key
fails instead. See [Raw mode](Raw-Mode).
