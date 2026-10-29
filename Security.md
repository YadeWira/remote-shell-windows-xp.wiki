# Security

Pairing gives full control of the machine, like SSH: command execution and file access, with no per-command confirmation. This page says what protects that access, what this fork added and what it does not do.

## What protects it

- TLS 1.2 with AES-GCM only and a self-signed ECDSA P-256 certificate; the controller pins the certificate fingerprint when you pair, like SSH's `known_hosts`.
- A 256-bit token compared in constant time; authentication happens before any request is accepted.
- The agent refuses to bind to all interfaces unless you pass `-insecure-bind-all`.
- Every request is written to `audit.log`.

Pair with `xpctl pair <addr:port> --token <token> --fingerprint <sha256>` so the certificate is verified before the token is sent.

## Secrets on disk (Windows)

Go's `0600` file mode does nothing on Windows: a file inherits the folder's ACL, and on Windows XP the `Users` group could read the token and the private key. The agent now sets a protected ACL (SYSTEM, Administrators and the account it runs as, nothing else) on its data directory and on `agent.key`, `agent.crt`, `token.txt`, `audit.log` and `agent.log`, and `xpctl` does the same for `known_agents.json`. On other systems it uses `chmod 0700/0600`. If setting the ACL fails the agent logs a warning and keeps running.

Anyone who is an administrator on the target (or reads the controller's `known_agents.json`) can still use the agent: treat the token and `known_agents.json` like passwords.

## Audit log

- Each entry has the time, the client, the stream, the verb and the detail. The client is `name@address:port`; `xpctl` announces `$XPCTL_NAME`, or `user@host` when it is not set. The name is only a label the controller chooses, not proof of identity: all controllers still share one token.
- `exec` command lines are written with password-like values hidden (`password=***`, `--password ***`, `net user NAME ***`, `user:***@host`). It is a best-effort filter for the common shapes, not a guarantee: do not rely on it to keep secrets out of a command line. `-audit-full` turns it off.
- `audit.log` rotates when it passes `-audit-max-mb` (10 by default; `0` = never) and keeps three old files (`audit.log.1` to `.3`).

## Limits

| flag | default | what it limits |
| --- | --- | --- |
| `-max-conns` | 32 | open connections |
| `-max-preauth` | 8 | connections that have not authenticated yet |
| `-max-streams` | 64 | concurrent requests on one connection |

Over the connection limits the agent closes the connection at once and writes a `rejected` line to the audit log at most once every 10 seconds. Over the request limit the request gets an error. `0` means unlimited. The installed task passes these flags to the supervised agent (see [Installing the agent](Installing-the-agent)).

## Multiplexer

A late frame for a stream that already ended is dropped instead of opening a new stream, and a stream whose queue stays full for 10 seconds is dropped with an error instead of stalling the whole connection. A slow upload still gets TCP back-pressure for a while before that happens.

## Not covered

- There is no per-controller credential or revocation: rotate the token (delete `token.txt` and restart the agent, then pair again) to cut everyone off.
- The agent runs commands as the account it runs as (SYSTEM when installed with `-install`).
- XP and old systems have no current security updates. Keep the guest on a local network.
