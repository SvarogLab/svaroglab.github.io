---
title: SvarogLab, IT consulting and open source tools
description: SvarogLab provides IT consulting services and publishes its tools as open source. The Windows ssh-agent and Credential Manager in WSL2, an offline root CA on a YubiKey, Google Cloud DNS from YAML, and KRR as one binary.
image: relay.png
---

SvarogLab provides IT consulting services. Some of the tools it builds for its own work are open source, and this site
is their guide. Each does one job and comes as prebuilt binaries for amd64 and arm64.

## Windows and WSL2

- **[The Windows ssh-agent in WSL2](/wsl-ssh-agent/)** with [sockrelay](https://github.com/SvarogLab/sockrelay).
  Linux `ssh` uses the keys the Windows agent holds, through one Windows process instead of one per connection.
- **[One login for gh and glab](/wsl-credential-manager/)** with [credrelay](https://github.com/SvarogLab/credrelay).
  Linux applications keep their secrets in the Windows Credential Manager, and share them with the Windows builds.

## Keys and certificates

- **[An offline root CA on a YubiKey](/yubikey-root-ca/)** with [yubica](https://github.com/SvarogLab/yubica). It
  signs CSRs and CRLs, and the root key never leaves the device.

## Kubernetes and DNS

- **[Google Cloud DNS from YAML](/google-cloud-dns-yaml/)** with
  [dnscontrol](https://github.com/SvarogLab/dnscontrol), as a command or as a controller in the cluster.
- **[KRR as a single binary](/krr-rust/)** with [krr](https://github.com/SvarogLab/krr), a Rust port of Robusta's
  Kubernetes Resource Recommender.

The network side has a site of its own: [slipmesh](https://slipmesh.net/) builds a Kubernetes cluster from plain
machines at different providers.
