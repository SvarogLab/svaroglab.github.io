---
title: "KRR as a single binary: Kubernetes requests and limits from Prometheus"
description: A Rust port of Robusta's Kubernetes Resource Recommender. One static binary without Python reads usage from Prometheus and suggests CPU and memory requests and limits.
---

[krr](https://github.com/SvarogLab/krr) reads the CPU and memory your workloads really used from Prometheus, and tells
you which requests and limits they need. It only reads and changes nothing in the cluster.

It is a port of [robusta-dev/krr](https://github.com/robusta-dev/krr) to Rust, and is not made by Robusta. The flags,
the strategies and the JSON and YAML reports follow the original.

## Run it

```bash
arch=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -fsSL -o krr "https://github.com/SvarogLab/krr/releases/latest/download/krr-linux-$arch"
chmod +x krr

./krr simple
```

It uses your current kube context and finds Prometheus, Thanos, Mimir or VictoriaMetrics in the cluster by labels. If
it can't, give the address:

```bash
kubectl -n monitoring port-forward svc/prometheus 9090 &
./krr simple -p http://localhost:9090
```

Narrow the scan, or write the report to a file:

```bash
./krr simple -n prod -n 'staging-.*' -r Deployment -r StatefulSet
./krr simple -f json --fileoutput report.json
```

## What it recommends

| Strategy | CPU request | CPU limit | Memory request and limit |
| --- | --- | --- | --- |
| `simple` | 95th percentile | none | peak plus 15% |
| `simple_limit` | 66th percentile | 96th percentile | peak plus 15% |

Both look at the last 14 days. A workload with too little data, or one that an HPA scales, gets `?` instead of a
number.

## Which one to use

- **The original,** if you want reports in Slack or Teams, AWS-signed access to Amazon Managed Prometheus, Coralogix,
  or the component that applies recommendations in the cluster. The port leaves these out.
- **The port,** if you want one file to copy to a machine or a CI job, with no Python to install.

[The porting notes](https://github.com/SvarogLab/krr/blob/main/docs/PORTING.md) list every difference and the upstream
commit it was last compared with.
