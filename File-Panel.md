# File panel

Press **Ctrl+N** in a session to open a file browser for the server on the
left side of the terminal; the shell keeps running next to it. It talks SFTP
over the session's own connection, so there is no second login, and it goes
through the same proxy.

```
 SFTP  laptop                  ?  ✕ │[lecer@laptop lssh-test]$ ls
 /tmp/lssh-test                     │a.txt  folder  sub  with space.bin
 ..                                 │[lecer@laptop lssh-test]$
 folder/                          — │
 sub/                          293K │
 a.txt                           6B │
 with space.bin                1.4M │
                                    │
 ↑ Uploading big.iso                │
 █████████▍░░░░░░░░░░░  45% 11M/s  ✕│
 -rw-r--r--  1.4M  2026-10-31 15:23 │
 +File   +Dir   ↑Up   ↓Get   ✕Del   │
```

Everything works with the keyboard and the mouse:

| Key | Mouse | |
| --- | --- | --- |
| `↑` `↓` / `j` `k`, `PgUp` `PgDn`, `g` `G` | click, wheel | move |
| `Enter` / `→` | double-click | open a folder (on a file: download it) |
| `←` / `Backspace` | click a folder in the path | go up |
| `Space`, `a` | right-click (or Ctrl+click) | mark entries (all of them) |
| `n` / `m` | `+File` / `+Dir` | new file / new folder |
| `u` | `↑Up`, or drop files on the terminal | upload files or folders |
| `d` | `↓Get` | download (to `~/Downloads` by default) |
| `Delete` / `x` | `✕Del` | delete, after two confirmations |
| `R` / `F2` | | rename |
| `s` | | measure a folder's size |
| `.` | | show hidden files |
| `r` / `F5`, `/`, `~` | | refresh, go to a path, go home |
| `c` | `✕` on the progress bar | cancel the running transfer |
| `<` `>` | drag the border | narrower / wider |
| `Tab` | click the shell | type in the shell (Ctrl+N comes back) |
| `Esc`, `q`, `Ctrl+N` | `✕` in the corner | close the panel |
| `?` | `?` in the corner | list the keys |

## Details

- Sizes are shown for every file; `s` measures a folder (all its contents).
- Deleting always asks twice: first what would be removed (for folders, how
  many files and how much data, counted on the server), then you type the
  name (or `delete` for several items). `Cancel` is the default, and nothing
  is removed until both are confirmed. Links are removed, never followed.
- Dropping files from a file manager onto the terminal pastes their paths;
  while the panel has focus that uploads them to the folder it shows.
  Existing files are only replaced after you confirm.
- Uploads and downloads run in the background, one after another, so you
  can keep browsing (or close the panel) meanwhile. Folders are copied with
  everything in them; a cancelled transfer leaves no half-written file.
- If the remote shell reports its directory (OSC 7, e.g. fish or bash with
  `vte.sh`), the panel opens there; otherwise in your home folder.
- While the panel is open, the mouse wheel scrolls the shell's history, and
  full-screen apps get mouse events and the arrow keys as usual.

Ctrl+N is taken from the remote while the panel is enabled; set
`sftp = false` in the config to give it back (to nano or vim, for example).
See [Configuration](Configuration).

The panel needs the server's SFTP subsystem; OpenSSH has it on by default.
