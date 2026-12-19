# Loki Roadmap

## Kubernetes + Talos OS log ingestion

Pod logs: **done** (2026-08-04). Grafana Alloy runs as a DaemonSet and ships every pod's logs and the Kubernetes events to Loki. See [`kubernetes/alloy`](../alloy/README.md) and the [Prometheus + Alloy init runbook](../../runbooks/prometheus-alloy-kubernetes-init.md). Talos OS (node) logs are still not collected.

## Known limitations

### Loki pod is distroless — no shell

`grafana/loki:3.7.0` is a distroless image. `kubectl exec` into the pod does not work:

```
exec: "sh": executable file not found in $PATH
```

To debug Loki, use logs instead:

```bash
kubectl logs -n loki deployment/loki
kubectl logs -n loki deployment/loki --previous
```

Or use an ephemeral debug container:

```bash
kubectl debug -it -n loki deployment/loki --image=busybox --target=loki
```

## TODO

- [x] Install Alloy as DaemonSet to collect Kubernetes pod logs (2026-08-04)
- [ ] Configure Talos OS log forwarding to Alloy (via syslog UDP)
- [x] Configure Pi-hole Alloy to ship logs to Loki (2026-12-19, `auth.log` only, see [`infrastructure/pihole/alloy`](../../infrastructure/pihole/alloy/README.md))
- [ ] Set up log retention policy (currently no limit configured)
- [ ] Add Loki alerting rules for ingestion errors
