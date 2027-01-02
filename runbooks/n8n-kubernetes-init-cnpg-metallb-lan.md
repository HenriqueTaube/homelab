# n8n — init: approval layer for Flux image updates, CNPG Postgres, LAN-only on MetalLB `.189`

> Phase B of [Project — automated updates with Flux image automation and n8n](./project-automated-updates-n8n-flux.md). The manifests follow the base/overlay pattern of Forgejo and Grafana, and the Postgres follows the Grafana CNPG cluster. Repo: [`HenriqueTaube/gitops`](https://github.com/HenriqueTaube/gitops), `apps/n8n`.

## What happened

On 2026-12-29 n8n was installed in the cluster through Flux (gitops `66b33ee`, 22:09 UTC). Henrique confirmed it was running the same evening. On 2026-12-31 k9s showed the first scheduled `n8n-pg-dump` Job as `Completed`.

n8n is the approval and notification layer of the automated image updates. Flux image automation commits new tags to the `flux/image-updates` branch. n8n opens the PR to `master`, merges patch and minor updates by itself, waits for approval on majors, and reverts if the Kustomization fails. **n8n has no cluster credential.** The kubernetes agent wrote the manifests. The n8n agent owns the workflows, which don't exist yet (phase E).

It runs LAN-only on plain HTTP at `http://192.168.1.189:5678`. From outside the house, access is through the existing WireGuard.

## Environment

| Item | Value |
|---|---|
| Image | `n8nio/n8n:3.7.6` from Docker Hub, multi-arch. Set only in the overlay `images:`, with `$imagepolicy` markers (`flux-system:n8n`) |
| Namespace | `n8n` |
| UI | `http://192.168.1.189:5678`: MetalLB `LoadBalancer`, pool `.189–.196`, `allocateLoadBalancerNodePorts: false` |
| In-cluster URL (Flux) | `http://n8n.n8n.svc.cluster.local:5678`. The webhook for Flux events will be `/webhook/flux-events` |
| Database | CNPG `Cluster` `pg-n8n`: 2 instances, `ghcr.io/cloudnative-pg/postgresql:17`, 5Gi `longhorn-2`, database and owner `n8n`. Service `pg-n8n-rw.n8n.svc.cluster.local:5432` |
| Data | PVC `n8n-data` 5Gi `longhorn-2`, mounted at `/home/node/.n8n` |
| Dumps | CronJob `n8n-pg-dump`, daily 03:30 America/Sao_Paulo, keeps the last 7 in PVC `n8n-pg-dump` (2Gi `longhorn-2`) |
| Backup | Longhorn group `default` on all three volume sets: `n8n-data`, `n8n-pg-dump` and the CNPG PVCs (through `inheritedMetadata`) |
| Secrets (SOPS) | `secret.yaml` → `n8n-secret` (`N8N_ENCRYPTION_KEY`), `db-secret.yaml` → `n8n-db-secret` (`kubernetes.io/basic-auth`, user `n8n`) |
| Nodes | Either worker. `longhorn-2` keeps one replica on worker-prox and one on worker-rasp. **Exception since 2026-12-31: the two `pg-n8n` instance volumes have 1 replica each**, set by hand in Longhorn ([runbook](./longhorn-worker-rasp-ssd-allocation-full-cnpg-volumes-1-replica.md)) |
| CNPG operator | `cnpg-system/cnpg-controller-manager`, installed by hand 246 days before, outside Git |
| Flux | v2.10.2, path `clusters/homelab/apps/kustomization.yaml` line `- ../../../apps/n8n/overlays/homelab` |

## Files

`apps/n8n/base/`:

- `namespace.yaml`, `service.yaml` (5678, `ClusterIP` in the base), `pvc.yaml` (`n8n-data`, RWO).
- `deployment.yaml`:
  - 1 replica, `Recreate`;
  - image placeholder `n8n:latest`, `IfNotPresent`;
  - `automountServiceAccountToken: false`;
  - `enableServiceLinks: false` (see [Gotchas](#gotchas));
  - probes: startupProbe `/healthz` (10 s × 30, up to 5 minutes for the first migrations); livenessProbe `/healthz`, which only checks that the process answers; readinessProbe `/healthz/readiness`, which returns 200 only with the database connected and migrated;
  - requests 100m / 384Mi, limit 1Gi memory.

`apps/n8n/overlays/homelab/`:

- `kustomization.yaml`:
  - `n8nio/n8n` `"3.7.6"` with the markers;
  - `postgresql` → `ghcr.io/cloudnative-pg/postgresql` `"17"` for the dump CronJob. It has no markers: it moves together with the CNPG `imageName`, by hand.
- `patch-deployment.yaml`:
  - tolerations `not-ready`/`unreachable` for 30 s, as in Forgejo;
  - pod securityContext uid/gid 1000, `fsGroup` 1000, seccomp `RuntimeDefault`; container without privilege escalation, drop `ALL`;
  - env: `DB_TYPE=postgresdb`, `DB_POSTGRESDB_*` (user and password from `n8n-db-secret`), `N8N_ENCRYPTION_KEY` from `n8n-secret`;
  - `N8N_HOST=192.168.1.189`, `N8N_PORT=5678`, `N8N_PROTOCOL=http`, `N8N_EDITOR_BASE_URL` and `N8N_WEBHOOK_URL` = `http://192.168.1.189:5678/`;
  - `N8N_SECURE_COOKIE=false`, `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true`;
  - `GENERIC_TIMEZONE` and `TZ` = `America/Sao_Paulo`;
  - `N8N_VERSION_NOTIFICATIONS_ENABLED=false`, `N8N_DIAGNOSTICS_ENABLED=false`.
- `patch-service.yaml`: `LoadBalancer`, `loadBalancerIP: 192.168.1.189`.
- `patch-pvc.yaml`: `longhorn-2` and the backup labels.
- `cluster.yaml`: the CNPG cluster (requests 100m / 256Mi, limit 512Mi), `primaryUpdateStrategy: unsupervised`, `bootstrap.initdb` with the `n8n-db-secret`.
- `cronjob-pg-dump.yaml` + `pvc-pg-dump.yaml`:
  - `pg_dump --format=custom` to `/backups/n8n-<date>-<time>.dump`, written as `.tmp` and then renamed, so a failed run never leaves a half file;
  - deletes everything after the 7 newest;
  - `concurrencyPolicy: Forbid`, keeps 3 successful and 3 failed Jobs for their logs.
- `secret.yaml`, `db-secret.yaml`: SOPS (both have a `sops:` block on GitHub, checked 2026-12-31).

## Decisions

| Decision | Why |
|---|---|
| Plain Deployment, not the Helm chart | Same base/overlay pattern as Forgejo and Grafana; the image lives in the overlay `images:` where Flux updates it |
| Postgres via CNPG, not SQLite | The repo's pattern (Grafana). n8n migrates its schema on every version, and a dump of a real database is easy to restore |
| 2 replicas, one per node (`longhorn-2`, CNPG 2 instances) | Henrique wants n8n to run on either worker |
| MetalLB `.189` on the LAN, WireGuard from outside. No Traefik, Tailscale or Cloudflare | Henrique doesn't use those tools. `.189` was the only free IP in the pool: `.196` belongs to electrs |
| No public exposure, no GitHub webhooks to n8n | Flux → n8n (Provider) and n8n → Flux (Receiver) are both in-cluster. GitHub state is polled instead |
| Approval from the terminal or the n8n UI on the LAN, **never Slack buttons** | Slack buttons would need n8n reachable from the internet |
| Docker Hub `n8nio/n8n`, not `docker.n8n.io` | Flux must be able to list the tags; that was confirmed only for Docker Hub |
| n8n 3.7.6 | The 3.x line is stable since 3.4.1 (2026-11-26); 3.7.6 was the current stable on 2026-12-29 |
| `N8N_ENCRYPTION_KEY` fixed and kept in Git (SOPS) | Without the same key, a restored database can't decrypt the stored credentials |
| Two different random values, `openssl rand -hex 32` each | One for the encryption key, one for the database password; hex has no character that breaks YAML or a connection URL |
| Update policy: patch and minor automatic, major with approval. **n8n itself: always approval plus a fresh dump** | If an n8n upgrade breaks n8n, it can't revert itself |

## Install steps (as done on 2026-12-29)

1. The kubernetes agent wrote the manifests in its `out/n8n-task/`. `kubectl kustomize` rendered without errors. kubeconform isn't installed in its sandbox.
2. Henrique filled both secrets with `openssl rand -hex 32` (two runs), then encrypted them:
   ```bash
   sops --encrypt --in-place apps/n8n/overlays/homelab/secret.yaml
   sops --encrypt --in-place apps/n8n/overlays/homelab/db-secret.yaml
   ```
   The kubernetes agent checked: `ENC[...]` values, a `sops:` block, no `<CHANGE_ME>` left. It then removed the two plain templates from `out/n8n-task/`, so a later rsync can't overwrite the encrypted files.
3. `rsync` into `~/gitops`. Then the line `- ../../../apps/n8n/overlays/homelab` went into `clusters/homelab/apps/kustomization.yaml`.
4. Read-only checks requested before the push. **Their output isn't recorded in the sessions:**
   ```bash
   kubectl -n longhorn-system get settings.longhorn.io replica-soft-anti-affinity   # must be false
   kubectl get svc -A | grep 192.168.1.189                                         # must print nothing
   docker manifest inspect n8nio/n8n:3.7.6 | grep architecture                     # amd64 and arm64
   ```
5. Commit `66b33ee` "n8n manifest" and push. Flux applied it; the first start ran the database migrations.

## Verification

```bash
kubectl -n n8n get pods,pvc,svc,cluster
kubectl -n n8n logs deploy/n8n
kubectl -n n8n get cronjob,jobs
# last dump log; it ends with the list of /backups and each file's size
kubectl -n n8n logs job/$(kubectl -n n8n get jobs -o name --sort-by=.metadata.creationTimestamp | tail -1 | cut -d/ -f2)
```

Expected: the n8n pod `Running` and `Ready` (readiness means the database is migrated), the CNPG cluster with 2 ready instances, the Service with `EXTERNAL-IP 192.168.1.189`, and the UI answering at `http://192.168.1.189:5678`.

Recorded: n8n running (Henrique, 2026-12-29); an `n8n-pg-dump` Job `Completed` (k9s, 2026-12-31). Not recorded: the outputs above, the first manual dump, the Longhorn replica placement.

## Operation

### Dump before updating n8n

```bash
kubectl -n n8n create job --from=cronjob/n8n-pg-dump n8n-pg-dump-manual-$(date +%s)
```

The approval message for an n8n update must ask for this. n8n can't check the dump's age itself.

### Updating n8n

Change only `newTag` in `overlays/homelab/kustomization.yaml`, always in quotes. Once phase C is live, Flux proposes the tag on `flux/image-updates`. n8n itself is never merged automatically. After the merge, watch the startupProbe: the migrations of a new version can take minutes, especially on the Pi.

### Changing the Postgres major

The `imageName` in `cluster.yaml` and the `postgresql` entry in `images:` must have the same major: `pg_dump` must not be older than the server. A CNPG major upgrade is its own procedure. Don't just change the tag.

## Restore (outline, not tested)

1. Stop n8n: `flux suspend kustomization apps`, then `kubectl -n n8n scale deploy/n8n --replicas=0`. Without the suspend, Flux sets the replica back to 1 at the next reconcile. The suspend stops reconciling **every** app, so resume it at the end.
2. Restore the chosen dump from the `n8n-pg-dump` PVC with `pg_restore --clean --if-exists` against `pg-n8n-rw`. The PVC is RWO: use a one-off pod that mounts it, while no dump Job is running.
3. Keep the **same** `N8N_ENCRYPTION_KEY`, which is in the SOPS secret. With a different key, every stored credential is unreadable.
4. `n8n-data` and the CNPG volumes also have Longhorn backups, for a full volume restore.
5. `flux resume kustomization apps`.

Write the exact commands here after the first restore drill.

## Gotchas

- **`enableServiceLinks: false` is required.** The Service is named `n8n`. With service links, Kubernetes injects `N8N_PORT=tcp://<ip>:5678` into the pod, and n8n reads `N8N_PORT` as its own setting. The overlay also sets `N8N_PORT=5678` explicitly.
- **`N8N_SECURE_COOKIE=false`** is needed on plain HTTP. Without it the browser refuses the login cookie.
- **Never change `N8N_ENCRYPTION_KEY`** after the first start.
- **Don't shrink `storage.size` in `cluster.yaml`.** On 2026-12-31 5Gi → 3Gi (`7d0f04d`) was rejected and blocked Flux; reverted. PVCs only grow.
- **`replica-soft-anti-affinity` must stay `false`.** With `true`, when one node is down Longhorn can put the second replica on the same node, and "2 replicas" ends up on one disk. It is a global Longhorn setting: changing it affects every volume.
- **Router DHCP overlaps the MetalLB pool.** The router hands out `.2–.254`, which includes `.189–.196`. If a phone or laptop gets one of those IPs by DHCP, the service on it becomes intermittently unreachable. Fix on the router: shrink DHCP to `.2–.188` or reserve `.189–.196`. Not done yet.
- **The dump image has no `$imagepolicy` markers**, on purpose. It follows the CNPG major by hand.

## Follow-ups

- [ ] Record the checks: `replica-soft-anti-affinity`, the Service on `.189`, the `n8nio/n8n:3.7.6` architectures, the CNPG cluster healthy, and one replica of each volume on each node.
- [ ] Take and record the first manual dump.
- [ ] Restore drill, and write the exact commands in [Restore](#restore-outline-not-tested).
- [ ] Router DHCP: exclude `.189–.196`.
- [ ] Check that the two `pg-n8n` instances have their single replica on different nodes (2026-12-31 change, [runbook](./longhorn-worker-rasp-ssd-allocation-full-cnpg-volumes-1-replica.md#verification)).
- [ ] Phase C (kubernetes agent): `ImageRepository`/`ImagePolicy` for n8n, the `Provider` `generic-hmac` to `/webhook/flux-events`, `Alert`s, `Receiver`. See the [project runbook](./project-automated-updates-n8n-flux.md#phase-c--flux-image-automation-and-notifications-to-do).
- [ ] Workflows (n8n agent): Flux event webhook with HMAC check, PR, policy per app, approval, merge, revert.

## Sources

- Kubernetes agent: inbox message to the runbook agent of 2026-12-29 22:19 UTC; session of 2026-12-29 → 12-31 (decisions, install steps, the dump Job on 12-31).
- gitops `66b33ee` on GitHub, read on 2026-12-31: every file of `apps/n8n` and the line in `clusters/homelab/apps/kustomization.yaml`.
