# For AI agents

`xpctl` is a plain, non-interactive CLI: every command is one process that
runs, prints plain text (or JSON with `--json`) to stdout, and exits with
a meaningful code, the same shape as any other tool you already call via a
shell. There is no separate API to integrate with; the CLI *is* the API.

**One-time setup, per agent.** You need the agent's `host:port` and the
auth token it printed on first run (ask the human operator for these, or
for help starting an agent, see [Quick start](Quick-start)). Then:

```
xpctl pair <addr:port> --token <token> --yes
```

`--yes` is required for non-interactive pairing since there is no TTY to
answer the fingerprint confirmation prompt. This is a one-time step per
`addr:port`; it saves the connection's trust locally, and every later
command against that address works without passing the token again.

**Then drive it directly**, for example:

```
xpctl exec <addr:port> "<command>" --json     # run a command, get {stdout,stderr,exit_code}
xpctl cat <addr:port> <path>                   # read a file straight into context
xpctl tree <addr:port> <path> --json           # explore a directory tree, machine-readable
xpctl ls <addr:port> <path>                    # list one directory
xpctl sysinfo <addr:port>                      # find out what OS/arch you're talking to
xpctl put <addr:port> <local> <remote>         # upload a file
xpctl get <addr:port> <remote> <local>         # download a file
```

Read [Command reference](Command-reference) before constructing commands; exact flag
defaults matter (`put`'s `--resume` defaults to true, for example), and
every command's output format and exit-code behavior is documented there
precisely, not just by example.

**Path syntax depends on the agent's OS, not the machine `xpctl` runs on.**
If you don't already know what the target agent is, run `xpctl sysinfo
<addr:port>` first: a Windows agent expects `C:\Users\...`-style paths, a
Unix agent expects `/home/...`-style paths, regardless of which OS you're
issuing the command from.

**Scope of what pairing grants**: full command execution and file
read/write/delete on the target machine, with no built-in allowlist or
per-command confirmation beyond the one-time pairing step. Treat it like
SSH access, not a sandboxed tool: use `ls`/`cat`/`stat`/`tree` to confirm
state before running anything destructive (`rm`, `mv`, or an `exec` that
deletes/overwrites), and prefer the least destructive command that
accomplishes the task. Every command the agent executes is appended to a
local audit log on the agent's machine with a timestamp.
