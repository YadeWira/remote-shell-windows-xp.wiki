# remote-shell-windows-xp (maintained fork)

An SSH-like remote control for Windows XP and newer: `xpctl` drives `xpagent` over TLS with a pinned certificate. This wiki holds the details so the README stays short.

- [Quick start](Quick-start): run the agent, pair, first commands.
- [Building](Building): modern targets and the Windows XP agent (Go 1.10.8, also from Linux).
- [Installing the agent](Installing-the-agent): `-install`, `-uninstall`, supervisor and updates.
- [Security](Security): what protects the agent, ACLs, audit log, limits.
- [Command reference](Command-reference): every `xpctl` command and flag, with exit codes.
- [For AI agents](For-AI-agents): how to drive the CLI from an agent.
- [What this fork changes](Fork-changes): fixes with respect to upstream, process control, tests, open work.
- [Running on Windows XP](Windows-XP-notes): autostart, firewall, clock, visible windows, security.

Upstream: https://github.com/BaseMax/remote-shell-windows-xp. Fork: https://github.com/YadeWira/remote-shell-windows-xp.
