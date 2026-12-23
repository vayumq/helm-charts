# VayuMQ Helm charts

Kubernetes charts for [VayuMQ](https://github.com/vayumq/vayumq).

| Chart | What it runs |
|---|---|
| [`vayumq`](vayumq/README.md) | A single node or a cluster of VayuMQ brokers (StatefulSet) |

```sh
git clone https://github.com/vayumq/helm-charts && cd helm-charts
helm install vayumq ./vayumq -n streaming --create-namespace --set replicas=3
```

The chart's history before this repo lives in `deploy/helm/` of the main repo; it was moved here with `git subtree split`.

License: [AGPL-3.0-only](LICENSE), Copyright (c) 2026 Cubiconix Technologies Private Limited.
