# Running on Windows XP

Notes from running the agent for real on an XP SP3 guest.

## Autostart

The agent reads its data directory (certificate, token, audit log) next to the executable by default. A scheduled task running as SYSTEM at boot that calls a small batch loop works well: it restarts the agent if it dies and can swap in a newer build (`if exist C:\xpagent2.exe move /Y C:\xpagent2.exe C:\xpagent.exe`) so the agent can be updated through `xpctl put` followed by `xpctl kill`.

## Firewall

The XP firewall blocks the port by default. Open it for the networks that need it, for example `netsh firewall set portopening protocol=TCP port=5959 name=xpagent mode=ENABLE scope=CUSTOM addresses=172.17.0.0/255.255.0.0`. When the guest sits behind NAT (Docker, QEMU user networking) the connection arrives from the gateway address, so a plain SUBNET scope is not enough.

## Time zone and clock

Check the time zone. A guest installed with the wrong zone shows file dates shifted by hours.

## Commands that never end

`exec` waits for the command and for every child holding its output pipes. Use `--timeout` for anything that might not finish. A kill reaches the whole process tree.

## Windows with a user interface

Use `exec --desktop`; see [Command reference](Command-reference). A plain `exec` runs in a window station that is not visible, so a GUI program started that way shows nothing.

## Updates

XP SP3 no longer gets updates from Microsoft. Legacy Update (legacyupdate.net) provides them again; a fully updated guest is the recommended test target.

## Security

XP is unsupported and insecure. Run the guest on a local network only and never put real credentials in it. Pairing gives full control of the machine, so treat the token and `known_agents.json` like passwords.
