# Building

The controller (`xpctl`) always builds with a modern Go toolchain. The agent (`xpagent`) for Windows XP / Server 2003 needs Go 1.10.8 (the last release that runs on XP) and `GOARCH=386`.

```powershell
# Windows, controller (xpctl), always the modern toolchain:
.\build\build-sender.ps1                              # -> dist\xpctl.exe

# Windows, agent (xpagent) targeting modern Windows (7/8/10/11):
.\build\build-agent.ps1 -TargetOS windows -TargetArch amd64   # -> dist\xpagent-windows-amd64.exe

# Windows, agent targeting Windows XP/Server 2003 (needs go1.10.8):
#   download go1.10.8.windows-386.zip from https://go.dev/dl/ and extract it
.\build\build-agent.ps1 -TargetOS windows -TargetArch 386 -LegacyGoRoot C:\go1.10.8

# Windows, agent targeting Linux/BSD (still built from a Windows host):
.\build\build-agent.ps1 -TargetOS linux -TargetArch amd64     # -> dist\xpagent-linux-amd64
```

```sh
# Linux/macOS, the Windows XP agent (windows/386) with the legacy toolchain, no Windows host needed:
curl -sSLO https://go.dev/dl/go1.10.8.linux-amd64.tar.gz && tar xzf go1.10.8.linux-amd64.tar.gz
XPSHELL_GO110_ROOT=$PWD/go ./build/build.sh xp        # -> dist/xpagent-xp.exe
```

```sh
# Linux/BSD/macOS, both binaries for the current OS/arch:
./build/build.sh
# ...or a specific target:
./build/build.sh linux amd64
./build/build.sh windows amd64   # produces a modern-Windows agent, not XP-compatible
```

Notes for the XP agent:

- Go 1.10.8 does not understand `%w` in `fmt.Errorf`; code shared with the agent must use `%v`.
- The agent cross-compiles fine from Linux with a GOPATH layout (`build/build.sh xp` does it for you).
- `go test ./...` runs with the modern toolchain; the XP binary is checked by running it on a real XP guest.
