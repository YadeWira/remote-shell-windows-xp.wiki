# Command reference

The controller announces itself to the agent as `$XPCTL_NAME` (or `user@host`); the agent writes that name in its audit log.

Every command's first argument is `<addr:port>`, the agent to talk to
(must already be paired via `xpctl pair`, see above). Flags can appear
anywhere after the address.

**Exit codes**: `0` success. `2` bad arguments/usage; nothing was sent to
the agent. `1` the request reached the agent but failed (connection error,
remote-side error, checksum mismatch, path not found, etc); the reason is
printed to stderr as `xpctl: <message>`. The one exception is `exec`,
which exits with the **remote command's own exit code** (0-255) instead of
xpctl's usual 0/1/2.

---

### `pair` - establish trust with an agent

```
xpctl pair <addr:port> --token <token> [--fingerprint <sha256>] [--yes]
```

First-time setup for a given `addr:port`. Connects without verifying the
agent's certificate yet, authenticates with `--token` (printed by
`xpagent` on its own first run), and shows the certificate fingerprint the
agent presented.

- Without `--yes`: prompts `Trust this fingerprint and save it for future
  connections? [y/N]` on stdin. **Always pass `--yes` for scripted/AI use**
  since there's no TTY to answer it.
- On success: saves `{addr, fingerprint, token}` to a local trust store
  (`%AppData%\xpctl\known_agents.json` on Windows,
  `~/.config/xpctl/known_agents.json` on Linux/BSD,
  `~/Library/Application Support/xpctl/known_agents.json` on macOS). Every
  later command to that `addr:port` reads this automatically; the token
  never needs to be passed again.
- `--fingerprint <sha256>` (fork): the certificate fingerprint printed by `xpagent` (or by `xpagent -show-pairing`). xpctl checks it before sending the token, so an impostor at the address never learns the token. Prefer it to a bare `--yes`.
- Re-running `pair` for an address you've already paired overwrites the
  saved entry (useful if the agent was reinstalled with a new
  cert/token).

### `exec` - run one command and wait for it to finish

```
xpctl exec <addr:port> "<command>" [--cwd <dir>] [--timeout <dur>] [--desktop [--wait]] [--json]
```

Runs `<command>` through the target's native shell (`cmd.exe /C` on a
Windows agent, `/bin/sh -c` on a Unix agent) in the agent's tracked
working directory (default `C:\` or `/`), or in `--cwd` if given. Quote
`<command>` exactly as you would typing it directly into that shell.

- Without `--json`: streams stdout/stderr live as the command runs, then
  xpctl exits with the same exit code the remote command returned.
- With `--json`: buffers everything, then prints one line to stdout:
  `{"stdout":"...","stderr":"...","exit_code":N}`, and still exits with
  that same `N`. **Recommended for AI/scripted use.**
- `--timeout <dur>` (fork): if the command is still running after `<dur>` (Go duration: `30s`, `5m`), the agent is asked to kill it and its children, and xpctl exits with `124` after adding `xpctl: timed out after <dur>, command killed` to stderr. If the agent does not confirm within 10 seconds xpctl gives up anyway. A command that detaches a child holding the pipes (for example `start "x" cmd /k ...`) cannot always be killed this way.
- `--desktop` (fork, Windows agents only): start the command on the interactive desktop (`WinSta0\Default`) so its windows are visible to whoever is logged in on the console. Use it for GUI programs and installers. Output is not captured. Without `--wait` the call returns at once and prints `started pid N on WinSta0\Default`; with `--wait` it waits for the process to exit and xpctl exits with its exit code, and `--timeout` kills it (code `124`). The command still goes through `cmd.exe /C`, so a console window stays open while a program runs; it is closed when the program ends. The environment is the agent's (SYSTEM), not the logged-in user's.
- A command line with `&`, `|`, `<` or `>` outside quotes, such as `cd /d C:\x && prog.exe`, is run by the shell as a whole; only a bare `cd`/`chdir` is handled by the agent.
- `cd`/`chdir` as the command is special-cased server-side (no subprocess
  spawned) and updates the agent's tracked working directory for that
  connection, but a single `exec` call is a new connection each time, so
  `cd` alone in one `exec` call has no effect on a later one; use `--cwd`,
  or chain with `&&` (`cmd.exe`) / `;` (`/bin/sh`), or use `shell` (below)
  if you need a working directory that persists across multiple commands.

### `shell` - interactive session with persistent working directory

```
xpctl shell <addr:port>
```

Opens a `path> ` prompt reading commands from stdin, one per line; `cd`
persists across commands within the session (unlike separate `exec`
calls); type `exit` or `quit` to leave. Built for a human at a terminal.
It can be driven non-interactively by piping newline-separated commands
into stdin followed by `exit`, but output isn't structured (prompts and
command output interleave as plain text); prefer `exec` with `--cwd` for
scripted/AI use unless you specifically need `cd` to persist across
several commands in one session.

### `ls` - list a directory

```
xpctl ls <addr:port> <path>
```

One line per entry: `F` or `D`, size in bytes, modification time (UTC,
ISO 8601), name. Example:

```
D             0  2026-07-10T14:50:07Z  testdir
F            21  2026-07-10T14:50:07Z  uploaded.txt
```

### `tree` - recursive directory listing

```
xpctl tree <addr:port> <path> [--depth N] [--json]
```

Walks the directory tree entirely server-side (one round trip regardless
of depth).

- `--depth N`: stop descending after N levels (default `0` = unlimited).
- Default output: ASCII tree art, plus a trailing `N directories, M files`
  summary line.
- `--json`: prints `{"entries":[{"path":"...","is_dir":bool,"size":N},
  ...],"truncated":bool}` instead of ASCII art. **Recommended for
  AI/scripted use.** `path` is always relative to `<path>` and `/`-
  separated regardless of the agent's OS.
- Capped at 50,000 entries for safety; `"truncated":true` (and a
  `note: output truncated...` line in non-JSON mode) means there was more
  than that under `<path>`.

### `stat` - metadata for one path

```
xpctl stat <addr:port> <path>
```

Prints `does not exist`, or `file, N bytes, modified TIME` /
`directory, N bytes, modified TIME`.

### `cat` - print remote file contents

```
xpctl cat <addr:port> <path> [<path>...]
```

Streams the remote file's raw bytes straight to stdout; no local file is
created. Multiple paths are concatenated in order, like Unix `cat`. Useful
for reading a config file, log, or source file straight into context.

### `mkdir` - create a directory

```
xpctl mkdir <addr:port> <path>
```

Creates `path`, including any missing parent directories (like
`mkdir -p`). No output on success.

### `rm` - delete a file or directory

```
xpctl rm <addr:port> <path> [--recursive]
```

Deletes a single file, or (with `--recursive`) a directory and everything
under it. **Irreversible, no trash/undo.** No output on success.

### `mv` - rename or move

```
xpctl mv <addr:port> <src> <dst>
```

Renames/moves `src` to `dst` on the agent's filesystem (no bytes cross the
network). No output on success.

### `cp` - copy

```
xpctl cp <addr:port> <src> <dst>
```

Copies a file, or recursively a directory tree, entirely on the agent's
filesystem (no bytes cross the network). No output on success.

### `get` - download a file

```
xpctl get <addr:port> <remote-path> <local-path>
```

Downloads from the agent to the controller's local filesystem, verifying
a SHA-256 checksum after transfer. Prints `downloaded N bytes to
<local-path>` on success.

### `put` - upload a file

```
xpctl put <addr:port> <local-path> <remote-path> [--overwrite] [--resume]
```

Uploads from the controller to the agent, verifying a SHA-256 checksum
after transfer.

- `--overwrite` (default **false**): required to replace an existing
  remote file; otherwise the upload fails if `<remote-path>` already
  exists.
- `--resume` (default **true**): resumes from a `<name>.xpupload.tmp`
  partial file the agent kept after a previously interrupted upload to
  the same path, instead of re-sending from byte 0. Pass `--resume=false`
  to force a full re-upload.
- Prints `uploaded N bytes to <remote-path>` on success.

### `ps` - list processes

```
xpctl ps <addr:port>
```

Header row `PID PPID NAME` then one row per running process. `NAME` is
the full command line with arguments on a Unix agent, the executable name
only on a Windows agent.

### `kill` - terminate a process

```
xpctl kill <addr:port> <pid>
```

Force-terminates the process by PID (`TerminateProcess` on a Windows
agent, `SIGKILL` on a Unix agent). No output on success.

### `sysinfo` - system information

```
xpctl sysinfo <addr:port>
```

Prints hostname, OS version string, CPU architecture, uptime, free/total
memory in MB, and free/total space for the root drive/filesystem. Useful
as the first command against an unfamiliar agent, since every other
command's path syntax depends on the target OS this reports.
