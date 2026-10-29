# Installing the agent

On Windows, `xpagent` can register itself to start at boot:

```
xpagent -install -listen 172.30.0.2:5959 -data C:\xpagentdata -firewall-from 172.17.0.0/255.255.0.0,172.30.0.0/255.255.255.0
```

Run it as Administrator from the final location of the executable (for example `C:\xpagent\xpagent.exe`).

- It creates a scheduled task named `xpagent` that starts at boot as SYSTEM and runs `xpagent -supervise` with the same `-listen` and `-data`.
- `-firewall-from` is optional: it opens the agent's TCP port for those addresses (`netsh advfirewall` on Vista and later, `netsh firewall` on XP and 2003). On XP the addresses use the `172.17.0.0/255.255.0.0` form. When the guest is behind NAT the connection arrives from the gateway address, so list the gateway's network.
- `-max-conns`, `-max-preauth`, `-max-streams`, `-audit-max-mb` and `-audit-full` given to `-install` are stored in the task and passed to the agent (see [Security](Security)).
- `-no-start` creates the task without starting it now. Without it the task is started at once; if another agent already holds the port, the new one keeps retrying until the port is free.
- `-data` defaults to `xpagent-data` next to the executable. The certificate, token, `audit.log` and `agent.log` live there. Run `xpagent -show-pairing -data <dir>` to print the fingerprint and token again.

## What `-supervise` does

The task runs the supervisor, which starts the agent as a child, restarts it when it exits (5 seconds, doubling up to a minute if it keeps dying right away) and writes its output to `agent.log`. The child runs from a copy of the executable named `<name>.run.exe`, so the file the supervisor runs from never needs to be replaced.

## Updating the agent from a controller

```
xpctl put <addr:port> xpagent-xp.exe C:\xpagent\xpagent.exe.new --overwrite
xpctl ps <addr:port>                       # find the pid of xpagent.run.exe
xpctl kill <addr:port> <pid>
```

The supervisor notices `<exe>.new`, moves it over the copy and starts it. The pairing is unchanged because the certificate and token stay in the data directory. The supervisor process itself keeps the version it was installed with.

## Removing it

```
xpagent -uninstall -listen 172.30.0.2:5959
```

Deletes the task, stops the agent started from this install (by path, so other agents on the machine are not touched) and removes the firewall rule for the port given with `-listen`. The data directory is kept, so a later `-install` keeps the same pairing. Run it from a copy of the executable if you want to delete the original file afterwards.

## Other systems

`-install` and `-uninstall` are Windows only. On Linux or BSD run `xpagent -supervise -listen <addr:port> -data <dir>` from a systemd unit or your init system, or let the init system do the restarting and run `xpagent` directly.

## Why a scheduled task

It needs no Windows service code and no dependency beyond the standard library, works on Windows XP with Go 1.10.8, and runs as SYSTEM at boot. A real service would add automatic restart in the service manager but also a service main loop that XP-era Go has to implement by hand.
