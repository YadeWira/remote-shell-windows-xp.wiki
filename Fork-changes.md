# What this fork changes

This is a maintained fork of [BaseMax/remote-shell-windows-xp](https://github.com/BaseMax/remote-shell-windows-xp) (commit `16a7539`). It keeps the upstream design and protocol, so a fork `xpctl` talks to an upstream `xpagent` and the other way round, and adds fixes found by running the agent on a real Windows XP SP3 x86 guest (QEMU/KVM) driven by AI agents. The issues behind most of these fixes are filed upstream (BaseMax/remote-shell-windows-xp#1 to #17); this fork does not wait for them to be merged.

What changed with respect to upstream:

- **`exec` on Windows**: the command line is passed to `cmd.exe` verbatim, so quotes work as typed (`dir "C:\Program Files"`); `cmd.exe` is called by absolute path, which also fixes `exec` when the agent runs as SYSTEM; `cd /d X:\dir` works; `cd X && prog` (or `&`, `|`, `<`, `>` outside quotes) runs through the shell instead of being read as a bare `cd`.
- **Killing**: `MsgExecKill` and a client disconnect now kill the running command and its children (`taskkill /F /T`) right away; before, they were ignored until the command ended.
- **`xpctl exec --timeout DUR`**: kills the command after `DUR` (`30s`, `5m`) and exits with code `124`. Use it for anything that might not finish.
- **Output that is not UTF-8** (the OEM code page of `cmd.exe`): `exec --json` adds `stdout_b64` / `stderr_b64` with the exact bytes and a note, instead of silently replacing characters.
- **Errors are reported**: a failure to start the command goes to stderr, malformed requests return an error frame instead of running with zero values, and `get` no longer reports success after a read error.
- **File operations**: `cp` refuses to copy a file onto itself (it used to truncate it to 0 bytes) or a directory into itself, `mv` falls back to copy and delete across drives, and a failed `put` no longer leaves a stale `.xpupload.tmp` that `--resume` would reuse.
- **Pairing and startup**: the default data directory is next to the executable (not the current directory, which is `system32` for a service or a scheduled task), `xpagent -show-pairing` prints the fingerprint and token again, and `xpctl pair --fingerprint <sha256>` verifies the agent's certificate before the token is sent.
- **Building the XP agent from Linux**: `build/build.sh xp` (see [Building](Building)), plus Go 1.10.8 compatibility fixes (`%w` in shared code printed garbage on that toolchain).

Not fixed yet (upstream issues #12, #13 and #14): file permissions are not enforced on Windows (the private key, token and audit log are readable by local users), there is no per-client identity or connection limit, and a late frame can reopen a closed stream. Pairing grants full control of the machine, like SSH: use it on trusted networks only.

Tested on: Windows XP Professional SP3 (x86, build 2600, fully updated with Legacy Update), driven from Debian 13 with the fork `xpctl`. Windows 7 and newer, Linux and the other targets are built from the same code but were not retested on real machines by this fork.

License and credit: the code is BaseMax's, under the GNU GPL v3 (see `LICENSE`); the changes in this fork are released under the same license.

## Install and supervise (Windows)

`xpagent -install` registers a boot-time scheduled task that runs as SYSTEM and restarts the agent (`-supervise`), `-uninstall` removes it, and an agent can be updated through `xpctl put <exe>.new` plus `xpctl kill`. See [Installing the agent](Installing-the-agent).

## Process control (Windows)

Every `exec` command starts suspended, is put in a Job Object and then resumed. A kill (the `MsgExecKill` frame, a client disconnect or `xpctl exec --timeout`) terminates the job: the shell and every process it started, including children detached with `start`, which `taskkill /T` does not reach. The job has no kill-on-close limit, so programs left running on purpose after a normal exit are not touched. If the job cannot be created the agent falls back to `taskkill /F /T`.

## Visible windows

`xpctl exec --desktop` runs the command on `WinSta0\Default`. The agent normally runs as SYSTEM from a scheduled task, and that window station is not the one the user sees, so a plain `exec` shows nothing on screen. See [Command reference](Command-reference) for the flags.

## Tested with

Windows XP Professional SP3 x86 (build 2600) fully updated with Legacy Update, on QEMU/KVM, driven from Debian 13: exec quoting and exit codes, compound `cd`, kill on timeout and on disconnect, Job Object tree kill, `--desktop` with and without `--wait`, file operations, pairing with `--fingerprint`. Other targets are built from the same code and were not retested on real machines by this fork.

## Ideas and open work

- Upstream issues #12 (file permissions and secrets on Windows), #13 (per-client identity and limits) and #14 (late frames reopening closed streams).
- CI that builds with Go 1.10.8 and runs `go test`, plus published release binaries.
- `--env` for `exec`, `get` of whole directories, `xpctl wait`.
