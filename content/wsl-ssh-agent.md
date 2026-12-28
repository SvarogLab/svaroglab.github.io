---
title: Use the Windows ssh-agent in WSL2 without npiperelay
description: Give Linux ssh in WSL2 the keys held by the Windows OpenSSH agent, through a systemd user service. Fixes "communication with agent failed" under parallel SSH.
image: relay.png
---

The Windows OpenSSH agent listens on a named pipe, and Linux `ssh` expects a unix socket.
[sockrelay](https://github.com/SvarogLab/sockrelay) connects the two, so your keys stay in one place, on the Windows
side.

![A socat and npiperelay bridge starts a Windows process for every connection; sockrelay starts one and carries every connection over it](/relay.svg)

## Do you need it?

The usual bridge is `socat` with `npiperelay.exe`. If you open one SSH connection at a time and it works, keep it.

It breaks when many connections start at once, as with Ansible or a parallel `git fetch`. `socat` starts a new
`npiperelay.exe` for each connection, and each one tries to open the pipe once. When all instances of the pipe are
busy, that connection fails. `ssh` reports it as `communication with agent failed`, and the bridge logs:

```text
open //./pipe/openssh-ssh-agent: All pipe instances are busy.
```

sockrelay starts its Windows process once, carries every connection over it, and waits for a free pipe instance.
With 32 clients at once for 15 seconds, on one machine and against the same agent:

| | sockrelay | socat + npiperelay |
| --- | --- | --- |
| Requests completed | 4,812 | 856 |
| Failed connections and requests | 0 | 1,672 |
| Median request | 67 ms | 347 ms |

The [full benchmark](https://github.com/SvarogLab/sockrelay/blob/main/BENCHMARKS.md) has the commands and raw output.

## Before you start

- The Windows agent runs and holds your key. In an elevated PowerShell:

  ```powershell
  Set-Service ssh-agent -StartupType Automatic
  Start-Service ssh-agent
  ssh-add $env:USERPROFILE\.ssh\id_ed25519
  ```

- systemd runs in WSL: `systemctl --user is-system-running` answers `running` or `degraded`. If it doesn't, put
  `systemd=true` under `[boot]` in `/etc/wsl.conf` and run `wsl --shutdown` from Windows.

## Install

```bash
version=v0.1.3
arch=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
release=https://github.com/SvarogLab/sockrelay/releases/download/$version
units=${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user

cd "$(mktemp -d)"
curl -fsSL --remote-name-all "$release/sockrelay-client-linux-$arch" \
  "$release/sockrelay-server-windows-$arch.exe" "$release/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS

sudo install -m 755 "sockrelay-client-linux-$arch" /usr/local/bin/sockrelay-client
sudo install -m 755 "sockrelay-server-windows-$arch.exe" /usr/local/bin/sockrelay-server.exe

contrib=https://raw.githubusercontent.com/SvarogLab/sockrelay/$version/contrib
mkdir -p "$units"
curl -fsSL "$contrib/sockrelay.socket" -o "$units/sockrelay.socket"
curl -fsSL "$contrib/sockrelay.service" | sed 's|@BINDIR@|/usr/local/bin|' > "$units/sockrelay.service"
```

If an old bridge listens on `~/.ssh/agent.sock`, stop it and remove it from your shell profile first. Then start the
socket:

```bash
systemctl --user daemon-reload
systemctl --user enable --now sockrelay.socket
```

Add this to `~/.profile`, and open a new shell:

```bash
export SSH_AUTH_SOCK=~/.ssh/agent.sock
```

`ssh-add -l` now lists the keys of the Windows agent.

## When it doesn't work

- **`ssh-add` can't connect.** Read `journalctl --user -u sockrelay`. The usual reason is that the Windows agent
  isn't running.
- **`The agent has no identities.`** The relay works, and the Windows agent holds no key. Run `ssh-add` on the Windows
  side.
- **Another agent.** sockrelay relays any pipe named with `--pipe-path` and reads nothing that passes through it. It
  has been tested against the OpenSSH agent only.
