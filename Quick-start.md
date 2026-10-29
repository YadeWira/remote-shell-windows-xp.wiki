# Quick start

Build first (see [Building](Building)). To start the agent at boot as a restarting scheduled task, see [Installing the agent](Installing-the-agent).

**2. Run the agent** on the target machine, bound to an address reachable
from the controller (never `0.0.0.0` by default; pass `-insecure-bind-all`
to override that safety check):

```
xpagent -listen 192.168.56.101:5959          # Windows
./xpagent -listen 192.168.1.50:5959          # Linux/BSD/macOS
```

On first run it generates a certificate and auth token and prints the
`xpctl pair` command to run on the controller, for example:

```
==================================================================
 xpagent: first-run setup complete
==================================================================
 Certificate fingerprint (sha256): <64 hex chars>
 Auth token:                       <64 hex chars>

 On the controller machine, run:
   xpctl pair 192.168.56.101:5959 --token <64 hex chars>
==================================================================
```

**3. Pair and go, from the controller:**

```
xpctl pair <agent-addr:port> --token <token-from-xpagent> --yes
xpctl exec <agent-addr:port> "whoami"
xpctl shell <agent-addr:port>
xpctl cat <agent-addr:port> /remote/path/file.txt
xpctl tree <agent-addr:port> /remote/path
xpctl put <agent-addr:port> ./local.txt /remote/path/local.txt
xpctl get <agent-addr:port> /remote/path/file.txt ./file.txt
xpctl sysinfo <agent-addr:port>
```

Run `xpctl help` for a one-line-per-command summary; see [Command reference](Command-reference) for full detail.
