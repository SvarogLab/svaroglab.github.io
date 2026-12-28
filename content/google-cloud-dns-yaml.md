---
title: Google Cloud DNS from YAML, as a command or a Kubernetes controller
description: Keep Google Cloud DNS zones in Git as YAML. Preview the diff, apply it from the command line, or let a controller in Kubernetes converge the zones when a ConfigMap changes.
---

[SvarogLab dnscontrol](https://github.com/SvarogLab/dnscontrol) makes Google Cloud DNS match a directory of YAML
files. Run it by hand or in CI, or leave it in a cluster, where it applies every change of a ConfigMap.

It is not [StackExchange's DNSControl](https://dnscontrol.org/), which has the same name, a JavaScript config and
dozens of providers.

## Which tool fits

- **Several DNS providers:** use StackExchange's DNSControl or [octoDNS](https://github.com/octodns/octodns).
- **Records that follow Services and Ingresses:** use [ExternalDNS](https://github.com/kubernetes-sigs/external-dns).
- **Whole zones in Google Cloud DNS, written by hand and applied by Argo CD or Flux:** use this one.

## A zone

```yaml
kind: snippets
snippets:
  no-mail:
    - {type: txt, target: ['"v=spf1 -all"']}
---
kind: zone
zone: example.com
records:
  - use: no-mail
  - name: www
    type: a
    target: [192.0.2.10]
```

A snippet is a group of records that several zones can share. Names are relative to the zone, and a record without a
name belongs to the zone itself.

## Preview, then apply

> **It deletes what you don't list.** Inside a declared zone, any record that is not in the files is removed. Always
> look at the diff before the first run.

```bash
arch=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -fsSL -o dnscontrol "https://github.com/SvarogLab/dnscontrol/releases/latest/download/dnscontrol-linux-$arch"
chmod +x dnscontrol

gcloud auth application-default login
./dnscontrol --project my-project --config-dir ./zones --check --diff
./dnscontrol --project my-project --config-dir ./zones --diff
```

The files are checked before anything goes over the network, so a mistake such as a full domain in `name` fails at
once and needs no credentials.

Some things are left alone:

- zones you didn't declare;
- `_acme-challenge` TXT records, which belong to your certificate issuer;
- records with a routing policy;
- anything that matches an `ignore` rule in the zone.

## In a cluster

The Helm chart is at `oci://ghcr.io/svaroglab/dnscontrol/dnscontrol`. You give it a ConfigMap with the zone files and,
outside GKE, a Secret with a service account key. The
[README](https://github.com/SvarogLab/dnscontrol#kubernetes) has the steps, starting with a run that only prints the
diff.

The controller acts when the ConfigMap changes and at no other time. It does not revert edits made in the Google Cloud
console until the next change.
