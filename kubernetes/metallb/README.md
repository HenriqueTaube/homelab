# MetalLB

Bare-metal load balancer for the Kubernetes cluster. Runs in Layer 2 mode, assigning real LAN IPs to `LoadBalancer` type services from a reserved address pool.

Installed via Helm through Flux. Manifests are managed in the [gitops](https://github.com/HenriqueTaube/gitops) repo under `infrastructure/metallb`.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `metallb-system` |
| Version | `0.15.3` |
| Mode | Layer 2 |
| IP pool | `192.168.1.189` – `192.168.1.196` (grown from `.190–.195` on 2026-12-14 for electrs) |

## Why

On bare-metal clusters there is no cloud provider to handle `LoadBalancer` services. MetalLB fills that gap by assigning real IPs from the local network to services that request them.

Cilium (the CNI) includes its own load balancer, but MetalLB was chosen to keep it as a dedicated separate component — easier to reason about and troubleshoot independently.

## IP assignments

| IP | Service |
|----|---------|
| `192.168.1.189` | free |
| `192.168.1.190` | Grafana |
| `192.168.1.191` | Forgejo |
| `192.168.1.192` | Loki |
| `192.168.1.193` | mempool frontend (also set in gitops `apps/agente-ingles`, not deployed) |
| `192.168.1.194` | site-orcamentos (also set in gitops `infrastructure/traefik`, not deployed) |
| `192.168.1.195` | WireGuard |
| `192.168.1.196` | electrs (`electrs-lan`, Electrum `50001`) |

The pool must stay outside Pi-hole's DHCP range (`.2`–`.199`, see [`infrastructure/pihole`](../../infrastructure/pihole/README.md)). **Per the repo copies it doesn't today**: `dhcp-range=192.168.1.2,192.168.1.199` in `infrastructure/pihole/config/dnsmasq.conf` covers `.189`–`.196`, so DHCP can hand one of these IPs to a device (dnsmasq pings an address before leasing it, which helps but isn't a guarantee). Either shrink the DHCP range or exclude the pool. Before deploying `agente-ingles` or `traefik`, move them to a free IP.

## Config files

| File | Description |
|------|-------------|
| `config/pool.yaml` | IP address pool (`192.168.1.189-192.168.1.196`) |
| `config/l2.yaml` | L2 advertisement — binds the pool to the network |
