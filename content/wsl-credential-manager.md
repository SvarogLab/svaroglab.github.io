---
title: Share gh and glab logins between Windows and WSL2
description: Run a Secret Service in WSL2 that keeps secrets in the Windows Credential Manager, so gh, glab and other Linux applications use the same login as Windows. No gnome-keyring, no plaintext tokens.
image: relay.png
---

A fresh WSL has no Secret Service, so `gh` and `glab` write their tokens to plain files, and you log in separately on
Windows and on Linux. [credrelay](https://github.com/SvarogLab/credrelay) is a Secret Service for WSL that keeps every
secret in the Windows Credential Manager.

## What you get

- **One login.** `gh` and `glab` read the same credential on both sides. Log in once, on either.
- **No plaintext token** in `~/.config/gh/hosts.yml` or `~/.config/glab-cli/config.yml`.
- **No keyring to unlock.** Other Linux applications that use the Secret Service work too. Their secrets are stored
  under names of their own, which Windows applications don't read.
- **Secrets for tools without keyring support.** The `credrelay-keyring` command serves an age key to sops, a client
  certificate to `kubectl` and a token to OpenBao.

If you only need `git` over HTTPS, Git Credential Manager already does that from WSL. credrelay is for the
applications that expect a Secret Service.

## Install

systemd has to run in WSL: `systemctl --user is-system-running` answers `running` or `degraded`. If gnome-keyring or
KeePassXC serves secrets in this WSL, turn it off first, because only one Secret Service can run.

```bash
version=v0.1.5
arch=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
release=https://github.com/SvarogLab/credrelay/releases/download/$version
units=${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user
dbus=${XDG_DATA_HOME:-$HOME/.local/share}/dbus-1/services

cd "$(mktemp -d)"
curl -fsSL --remote-name-all "$release/credrelay-client-linux-$arch" "$release/credrelay-keyring-linux-$arch" \
  "$release/credrelay-server-windows-$arch.exe" "$release/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS

sudo install -m 755 "credrelay-client-linux-$arch" /usr/local/bin/credrelay-client
sudo install -m 755 "credrelay-keyring-linux-$arch" /usr/local/bin/credrelay-keyring
sudo install -m 755 "credrelay-server-windows-$arch.exe" /usr/local/bin/credrelay-server.exe

contrib=https://raw.githubusercontent.com/SvarogLab/credrelay/$version/contrib
mkdir -p "$units" "$dbus"
curl -fsSL "$contrib/credrelay.service" | sed 's|@BINDIR@|/usr/local/bin|' > "$units/credrelay.service"
curl -fsSL "$contrib/org.freedesktop.secrets.service" | sed 's|@BINDIR@|/usr/local/bin|' \
  > "$dbus/org.freedesktop.secrets.service"
```

Start it and look at its state. Later it starts by itself when an application asks for a secret:

```bash
systemctl --user daemon-reload
systemctl --user start credrelay
systemctl --user status credrelay
```

## Move gh to it

The simple way is to log in again in WSL. The new token replaces the one Windows uses, so both sides have it:

```bash
gh auth login
gh auth status
```

`gh auth status` shows `(keyring)` next to the account. An older plaintext login stays in `hosts.yml` until you log in
again. To keep the Windows login instead, or to move `glab`, follow
[the steps in the README](https://github.com/SvarogLab/credrelay#moving-gh-and-glab-onto-the-keyring).

## Know before you use it

- **Logging out on one side logs out both.** It is one credential.
- **A secret is at most 2560 bytes.** This is the limit of a Windows credential.
- **It is not a wall between applications.** Any process of your user in WSL can read these secrets. The same is true
  of an unlocked keyring on a Linux desktop.
- **If `gh` hangs without output,** the service is stopped or stuck. Read `journalctl --user -u credrelay`, and don't
  run `gh auth logout`: it removes the Windows login too.
