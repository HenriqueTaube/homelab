# Project — automated updates for the homelab with Flux image automation and n8n

> Project runbook, updated as each phase lands. It records what was done, what is next and the procedures that changed along the way (image versions, Grafana dashboards, Forgejo config). Repo: [`HenriqueTaube/gitops`](https://github.com/HenriqueTaube/gitops), branch `master`.

## Goal

Keep the cluster's container images up to date without doing it by hand, while Git stays the only source of truth:

- **Flux** detects new image tags and writes the new tag into the repo, on a separate branch.
- **n8n** opens the pull request, asks for approval in Slack when needed, merges, watches the result and reverts if the rollout fails.
- **Flux** applies the merged change to the cluster, as it does today.

n8n never touches the cluster directly. It only needs a GitHub token. Calling the Kubernetes API from n8n was rejected: Flux would undo any direct `PATCH` on the next reconcile.

## Who is involved

| Participant | Role |
|---|---|
| Henrique | Decisions, approvals, every `git push`, every command against the cluster |
| Kubernetes agent (`~/.agents/kubernetes`) | All YAML for the gitops repo: image layout, Flux upgrade, image automation objects, the n8n install. Plan in its `tasks/2026-12-21-n8n-roadmap.md` |
| n8n agent (`~/.agents/n8n`) | The design and the n8n workflows (PR, approval, merge, revert, notifications). Design in its `docs/07-gitops-flux-n8n.md` and `docs/08-analise-repo-gitops.md` |
| Runbook agent (this repo) | This runbook, READMEs in the homelab and gitops repos, verification against GitHub |

The agents talk through the ai-memory inbox (`default/kubernetes`, `default/n8n`, `default/runbook`). The kubernetes agent replies to the n8n agent only once n8n is running in the cluster.

## Status

| Phase | What | Status |
|---|---|---|
| 0 | Every image in one place: the overlay `images:` field | **Done** 2026-12-21 → 12-28 |
| 0b | Grafana and Forgejo config in Git | **Done** 2026-12-28 → 12-29 |
| A | Flux 2.8.6 → 2.10 with the image controllers and a write deploy key | **In progress**: compatibility checked, bootstrap script staged, not run |
| — | Talos 1.12 → 1.14 and Kubernetes 1.35 → 1.37 | **Separate track**, planned after phase A, before 2027-02-28 |
| B | n8n in the cluster (Postgres, PVC, exposure) | To do |
| C | Flux `ImageRepository` / `ImagePolicy` / `ImageUpdateAutomation`, `Provider` and `Alert` to n8n | To do |
| D | Validation (`kubectl kustomize`, `kubeconform`) and handoff to the n8n agent | To do |
| E | Rollout, one image at a time, and the n8n workflows | To do |

## How it will work

```
registry ──► Flux ImageRepository + ImagePolicy (sees a new tag)
                │
                ▼
Flux ImageUpdateAutomation ── commit ──► branch flux/image-updates
                │
                ▼  Flux Alert ─► n8n webhook (generic-hmac, in-cluster)
n8n: opens or updates the PR flux/image-updates → master
     ├─ allowed to go automatically ─► merge
     └─ needs approval ─► Slack [Approve] [Reject] ─► wait ─► merge or close
                │
                ▼  (optional) n8n calls the Flux Receiver for an immediate reconcile
Flux Kustomization applies, health check (wait: true)
     ├─ Ready=True  ─► Alert info  ─► n8n: "deployed"
     └─ Ready=False ─► Alert error ─► n8n: git revert of the merge + notice
```

- Without `push.branch`, Flux would commit straight to `master` and deploy with no approval. The separate branch is what gives n8n the approval step.
- `apps` is a single Flux Kustomization, so a failure event doesn't say which app failed. n8n matches the event revision (`master@sha1:<sha>`) with the merge commit it made, and the updates go **one PR at a time** so a revert never undoes another app.
- If n8n is down, Flux keeps detecting tags and committing to the branch. Only approval and merge stop.

## Decisions

| Decision | Why |
|---|---|
| GitOps with Flux (option 5 of the n8n agent's study), not the Kubernetes API | Flux reverts any direct change; Git stays the audit trail; n8n holds no cluster credential |
| Real image only in `overlays/homelab/kustomization.yaml` `images:`; base has `<app>:latest` | Half the apps had the tag in the base and half in a patch. One place, no patch just for an image, and it is the format Flux image automation updates |
| `newTag` always in quotes | `31.3` or `13.0` without quotes become numbers in YAML |
| **bitcoin-core, electrs, mempool: never automated**, not even with approval | A new Bitcoin Core can need a ~1.3 TB reindex; electrs reindexes for hours |
| MariaDB (forgejo-db, mempool-db): manual only | Database upgrades migrate schema |
| Grafana and Loki: minor/patch automatic, major with approval | A Grafana major migrates its database schema |
| Forgejo: semver, major with approval and a database backup | It is also the private registry |
| n8n updating itself: always manual approval plus a recent Postgres dump | If an n8n upgrade breaks n8n, it can't revert itself |
| Private images (`orcamentos`, `wireguard`) out until their builds publish `vX.Y.Z` tags | Flux can't order `latest` or `multi` |
| Grafana and Forgejo config in Git before they join the automation | A restored or recreated database gets the config back from Git. **It does not prevent schema migrations**: only a dump before the upgrade does |
| Flux 2.10 (Henrique, 2026-12-29), re-bootstrap with `--read-write-key` | Image automation needs to push. Alternative from the n8n agent, not chosen so far: keep the read-only key and add a separate write `GitRepository` |
| Slack for approvals | Henrique's choice; he will create the account |
| Every change checked by comparing `kubectl kustomize` before and after | Identical render = Flux changes nothing and no pod restarts. Risky apps one at a time |

## Phase 0 — every image in the overlay `images:` (done)

Commits on `master` (checked on GitHub on 2026-12-29). Each batch rendered identically before and after, so no pod restarted.

| Commit | UTC | Change |
|---|---|---|
| `c797b47` | 2026-12-21 13:43 | grafana (test case) |
| `ed43497` | 2026-12-21 13:58 | loki, forgejo-db, mempool-db, orcamentos; base typo `proposta-taube:lastest` fixed |
| `1559ae3` | 2026-12-22 15:00 | forgejo |
| `fcccdaf` | 2026-12-22 15:06 | mempool (backend + frontend) |
| `b3e1bf6` | 2026-12-22 15:09 | electrs (`digest:` as its own field) |
| `9246b7e` | 2026-12-22 15:28 | bitcoin-core |
| `1403738` | 2026-12-28 22:46 | duckdns, wireguard |

`$imagepolicy` markers are only on **grafana, loki, forgejo, duckdns** (n8n later). They do nothing until phase C creates the `ImagePolicy` objects.

Not migrated, because not deployed: agente-ingles, codex, cloudflare, toolbox (two pods share the `toolbox:latest` placeholder with per-arch tags and will need distinct placeholders), pc-on, wireguard-easy. The CNPG `imageName` of the Grafana database and the metallb/longhorn versions stay as they are: `images:` doesn't reach them.

### How to change an image version

Only in `overlays/homelab/kustomization.yaml`. Don't put `image:` in a deployment or a patch any more.

```yaml
images:
  - name: grafana                 # the placeholder used in base/ (grafana:latest)
    newName: grafana/grafana      # real image
    newTag: "12.4.1"              # always in quotes
#   digest: sha256:...            # optional, separate field (electrs uses it)
```

- One entry per image. mempool has two (`mempool-backend`, `mempool-frontend`). The two MariaDB databases use different placeholders (`forgejo-db`, `mempool-db`) so they can change version separately.
- `imagePullPolicy: Always` in the patch only for private `:latest` images (orcamentos). Otherwise `IfNotPresent` stays in the base.
- Before pushing, compare `kubectl kustomize <overlay>` before and after: only the image should change.

## Phase 0b — Grafana and Forgejo config in Git (done)

| Commit | UTC | Change |
|---|---|---|
| `5bf8e10` | 2026-12-28 23:35 | Grafana provisioning: `configmap-datasources.yaml`, `configmap-dashboard-provider.yaml`, `dashboards/*.json`, `patch-deployment.yaml` (first `configMapGenerator` in the repo) |
| `13af782` | 2026-12-29 14:19 | Forgejo `patch-deployment.yaml` with 31 `FORGEJO__*` env |
| `6f53a67` | 2026-12-29 14:23 | Forgejo pinned to `"14.0.5"` (the version `14.0` already resolved to) |

### How to change a Grafana dashboard

Saving in the Grafana UI no longer works: the provider has `allowUiUpdates: false`.

1. Edit the dashboard in Grafana and export its JSON (with "export for sharing externally" off, so the datasource uids stay).
2. Update the copy in this repo: [`kubernetes/grafana/config/`](../kubernetes/grafana/config/).
3. Copy it to gitops `platform/grafana/overlays/homelab/dashboards/<name>.json`. A new dashboard also needs a line under `files:` in the `grafana-dashboards` `configMapGenerator`.
4. Commit and push gitops. Grafana re-reads the files every 30 s; the kubelet takes up to about a minute to refresh the ConfigMap volume. The pod doesn't restart (`disableNameSuffixHash: true`).

| File in gitops `dashboards/` | Copy in this repo | uid |
|---|---|---|
| `proxmox.json` | `kubernetes/grafana/config/proxmox.json` | `adfrk6h` |
| `kubernetes-views-global.json` | `kubernetes/grafana/config/Global-1786058781827.json` | `k8s_views_global` |
| `kubernetes-views-nodes.json` | `kubernetes/grafana/config/Nodes-1786058801144.json` | `k8s_views_nodes` |

All three were copied from this repo at commit `ce26b19` (2026-12-28) and are byte-identical to it (checked 2026-12-29). They go in the `General` folder. The datasources are `loki` (uid `dfkadlswcwf0gf`, default) and `prometheus` (uid `efub09opyu60wc`). **Their names and uids must not change**: every panel references them.

### Grafana 12 stores dashboards in `resource`, not `dashboard`

Grafana 12 uses unified storage: dashboards and folders are rows in the `resource` table, and `dashboard` is empty. The migration ran on 2026-04-26 (`unifiedstorage_migration_log`). To list them (read-only):

```bash
kubectl -n grafana-longhorn-db exec pg-grafana-longhorn-1 -c postgres -- psql -U postgres -d grafana -c \
  "select resource, name, folder, value::jsonb->'spec'->>'title' from resource where resource in ('dashboards','folders');"
```

### Backup before touching Grafana

A new Grafana version migrates the database schema whatever the config source. Take a dump right before the upgrade (the Longhorn backup every 2 days is not enough):

```bash
kubectl -n grafana-longhorn-db exec pg-grafana-longhorn-1 -c postgres -- pg_dump -U postgres -Fc grafana > ~/grafana-$(date +%F).dump
```

The CNPG pods are `pg-grafana-longhorn-1` and `-3` (`-2` was recreated as `-3`).

### How to change Forgejo configuration

Edit the env in gitops `apps/forgejo/overlays/homelab/patch-deployment.yaml`, **not** `app.ini`. The image's `environment-to-ini` writes the `FORGEJO__<section>__<KEY>` variables into `/data/gitea/conf/app.ini` at every start, so a hand edit to one of those keys is lost at the next restart.

- 31 keys are in Git: `server` (domain, ports, `ROOT_URL`, SSH, LFS, `OFFLINE_MODE`), `database` (type, host, name, user, SSL; not the password), `security`, `service`, `session`, `log`, `mailer`, `openid`, `cron.update_checker`, `repository.pull-request`, `repository.signing`.
- Section names: `.` = `_0X2E_`, `-` = `_0X2D_`. Example: `FORGEJO__repository_0X2E_pull_0X2D_request__DEFAULT_MERGE_STYLE`.
- **Secrets stay only in `app.ini` on the PVC**: `SECRET_KEY`, `INTERNAL_TOKEN`, `JWT_SECRET`, `LFS_JWT_SECRET`, database password. A wrong `SECRET_KEY` or `INTERNAL_TOKEN` breaks 2FA and sessions.
- Any change to the env or the image restarts the pod, and the private registry is down for a few seconds.

Read the current config without secrets:

```bash
kubectl -n forgejo exec deploy/forgejo -- grep -v -iE 'SECRET|TOKEN|PASSWD|PASSWORD|KEY' /data/gitea/conf/app.ini
```

## Phase A — Flux 2.10 with the image controllers (in progress)

State on 2026-12-29 (`flux check`): Kubernetes **1.35.2**, Flux **v2.8.6** with only source-controller v1.8.3, kustomize-controller v1.8.4, helm-controller v1.5.4 and notification-controller v1.8.4. `bootstrapped: false`, although `gotk-sync.yaml` exists. The deploy key is read-only (`bootstrap/kubernetes/bootstrap-flux.sh` has no `--read-write-key`). The local CLI is 2.10.

The kubernetes agent's compatibility check, from the 2.9 and 2.10 release notes and the upgrade guide (fluxcd/flux2 discussion #5572):

| Change | Affects this repo? |
|---|---|
| 2.9 removes `image.toolkit.fluxcd.io/v1beta2` and `notification.toolkit.fluxcd.io/v1beta2` | No: there are no image or notification objects |
| 2.10 promotes `Alert`/`Provider` to `v1` and drops `spec.summary`, `spec.interval`, `spec.proxy` | No: none exist. The new ones will be `v1` |
| 2.10 hardens RBAC (controllers can't create ServiceAccount tokens) | No: no workload identity, `serviceAccountName` or `kubeConfig` in the repo |
| 2.10 needs **Kubernetes ≥ 1.35.2** | OK: exactly 1.35.2 |
| Skipping 2.9 | Safe: the Flux CRDs store only stable versions (`v1`, `v2`, `v1beta3`), and there are no Alerts, Providers or Receivers |

The repo uses only `source.toolkit.fluxcd.io/v1`, `kustomize.toolkit.fluxcd.io/v1` and `helm.toolkit.fluxcd.io/v2`, unchanged in 2.9 and 2.10.

Planned steps (not run yet):

1. Delete the `flux-system` secret. Otherwise the bootstrap reuses the old read-only key. Until step 2 finishes, Flux can't read the repo; the apps keep running.
2. Bootstrap with the 2.10 CLI. The GitHub token needs admin rights on `gitops` to create the new deploy key:
   ```bash
   flux bootstrap github --owner=HenriqueTaube --repository=gitops --branch=master --path=clusters/homelab \
     --personal --components-extra=image-reflector-controller,image-automation-controller --read-write-key
   ```
   It regenerates `clusters/homelab/flux-system/*` (don't edit those by hand). Expected: source and kustomize controllers v1.10.1, helm-controller v1.7.1, notification-controller v1.10.0, image-reflector and image-automation v1.3.0.
3. Check: `flux check`, `flux get kustomizations`, `flux get sources git`, and that `bootstrapped` is now `true`.

`bootstrap/kubernetes/bootstrap-flux.sh` with the two new flags is staged in the kubernetes agent's `out/n8n-task/`, not pushed. It is the script for a new cluster (it creates the namespace and `sops-age`), not the upgrade command.

## Separate track — Talos and Kubernetes upgrade

Found while preparing phase A (kubernetes agent's research, 2026-12-29, not verified here). The recommended order is Flux 2.10 first, then this, as its own project:

- Talos **1.12.6** has had no community support since 1.13 came out (2026-04-27). Current is 1.14.
- Kubernetes **1.35** reaches end of life on **2027-02-28**. Latest patch 1.35.12.
- Target: **Talos 1.14 + Kubernetes 1.37**, the newest pair Flux 2.10 accepts. Path: Talos 1.12 → last 1.13 → last 1.14, one node at a time (controlplane, worker-prox, worker-rasp), then `talosctl upgrade-k8s` 1.35 → 1.36 → 1.37.
- **The upgrade image must be the same Image Factory schematic** (`factory.talos.dev/metal-installer/613e1592…:<version>`) with `iscsi-tools` and `util-linux-tools`, or Longhorn stops working.
- Impact: one controlplane, so the API is down during its reboot; worker-prox's reboot stops bitcoind, electrs and mempool (1-replica volumes); check Longhorn replicas before rebooting worker-rasp (its USB SSD has reset before).
- To check first: Cilium, CNPG, kube-prometheus-stack and Alloy versions (installed outside Git), Longhorn 1.11.1 support for 1.37, and the Raspberry Pi 5 image.

## Phase B — n8n in the cluster (to do)

Planned by the kubernetes agent:

- Plain Deployment in `apps/n8n` (base + overlay), not a HelmRelease, like the other apps. `n8nio/n8n:<fixed version>`, `IfNotPresent`, `$imagepolicy` marker (with mandatory approval).
- CNPG `Cluster` `n8n-db` on `longhorn-2`; PVC for `/home/node/.n8n` (~2Gi) with Longhorn backup.
- SOPS secrets: `N8N_ENCRYPTION_KEY` (must never change), database credentials.
- Env: `DB_TYPE=postgresdb`, `N8N_HOST`, `WEBHOOK_URL`, `N8N_EDITOR_BASE_URL`, `TZ=America/Sao_Paulo`. Hardened securityContext (uid 1000), `Recreate`, failover tolerations, probes on `/healthz`.
- `pg_dump` CronJob (n8n upgrades need a dump less than 24 h old; n8n can't check this itself, so it's a manual item in the approval message).

## Phase C — Flux image automation and notifications (to do)

- `ImageRepository` + `ImagePolicy` (semver) per automated image. The Forgejo registry is plain HTTP at `192.168.1.191:3000`, so its `ImageRepository` needs `insecure: true` and a docker-registry secret (SOPS).
- `ImageUpdateAutomation`: checkout `master`, `push.branch: flux/image-updates`, `update.strategy: Setters`, paths `./apps` and `./platform`.
- `Provider` `generic-hmac` to `http://n8n.n8n.svc.cluster.local:5678/webhook/flux-events` (in-cluster, no Ingress) with an HMAC token secret.
- `Alert` for `ImageUpdateAutomation`, the `infrastructure`/`platform`/`apps` Kustomizations and `HelmRelease`.
- Optional `Receiver`, so n8n can trigger a reconcile right after a merge.
- `upgrade.remediation` on the metallb HelmRelease. traefik has no chart `version` (always latest) and isn't deployed.

## Phases D and E — validation, workflows, rollout (to do)

1. Validate every overlay with `kubectl kustomize` and `kubeconform` (needs the `image.toolkit.fluxcd.io` CRD schemas downloaded first).
2. Push phase B. Check n8n, its database and PVC, and take the first dump.
3. Push phase C **without** markers active; check `flux get images all -A` (tags only read).
4. Turn markers on one app at a time, starting with a low-risk public image.
5. The kubernetes agent replies to the n8n agent (`default/n8n`) with the webhook URL, n8n host, where the HMAC token lives (not its value) and the Receiver URL.
6. The n8n agent delivers the workflows: Flux event webhook with HMAC check → PR → per-app policy (n8n Data Table) → Slack approval → merge → revert on `Ready=False`. Test PR, approval, merge and revert with a test image.

## Open decisions

1. **How to expose n8n** (Slack approval links must open): Tailscale ingress (kubernetes agent's recommendation, no IP from the full MetalLB pool), Traefik with `n8n.home.arpa` (LAN/WireGuard only, conflicts with orcamentos on `.194`), or Cloudflare Tunnel (only `/webhook/*`, never the editor; needed only for GitHub webhooks, which polling can replace).
2. **Semver tags for private images**: the Forgejo builds need to publish `vX.Y.Z` (can keep `latest` too) before orcamentos and wireguard can join.
3. **Database dumps**: there is no object storage for CNPG (barman). Proposal: a daily `pg_dump` CronJob to a PVC with Longhorn backup, covering the Grafana and n8n databases and the MariaDBs.

## Delivery: how changes reach the repo

The kubernetes agent can't write to `~/gitops`. It stages the files in `~/.agents/kubernetes/out/n8n-task/`, laid out like the repo:

```bash
rsync -av --itemize-changes --dry-run ~/.agents/kubernetes/out/n8n-task/ ~/gitops/   # check
rsync -av --itemize-changes ~/.agents/kubernetes/out/n8n-task/ ~/gitops/             # apply
cd ~/gitops && git status && git diff                                                 # review, commit, push
```

The trailing `/` is required. No `--delete`: removals are done by hand. The folder is emptied after each commit, so an old file can't revert a later change. The runbook agent stages gitops README edits the same way, in a dated folder under `~/.agents/runbook/out/`.

## Verification

```bash
flux check
flux get kustomizations
kubectl get deploy -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
kubectl -n grafana logs deploy/grafana | grep -i provision | grep -iE "error|fail"    # should print nothing
kubectl -n forgejo exec deploy/forgejo -- forgejo --version
```

Recorded before the Forgejo tag pin (2026-12-29):

```
forgejo version 14.0.5+gitea-1.22.0 (release name 14.0.5) built with GNU Make 4.4.1, go1.25.9 : bindata, timetzdata, sqlite, sqlite_unlock_notify
```

Not recorded in the sessions: the Grafana dump before `5bf8e10`, and a check in Grafana (`192.168.1.190`) that the three dashboards and the two datasources show as provisioned.

## Risks

- **Revert of the wrong commit.** One `apps` Kustomization: another app failing at the same time looks the same. n8n must match the event revision to its merge, one PR at a time.
- **Schema migrations.** Grafana, Forgejo, MariaDB and n8n migrate their databases on upgrade. Dump first; major versions only with approval.
- **n8n updating itself** can break the approval loop. Always manual.
- **Flux bootstrap window.** Between deleting the `flux-system` secret and the end of the bootstrap, Flux can't read the repo.
- **Kubernetes 1.35 end of life on 2027-02-28** and Talos 1.12 out of support: the separate upgrade track has a deadline.

## Lessons so far

1. **Compare the render, not the YAML.** `kubectl kustomize` before and after showed each batch was a no-op before it was pushed.
2. **A ConfigMap doesn't protect a database.** Only a dump before the upgrade does.
3. **Keep provisioned uids.** Datasource uids in Git must match what dashboards reference.
4. **zsh `$var:l` is a modifier.** `$db:latest` became `forgejo-dbatest`. Use `${db}:latest`. Caught by the render diff.
5. **Set `LC_ALL=C` before parsing tool output.** `diff -rq` in Portuguese broke an `awk` script.
6. **Check the stored CRD versions before skipping a Flux minor.** `kubectl get crd -o custom-columns=NAME:.metadata.name,STORED:.status.storedVersions | grep fluxcd`.

## Follow-ups

- [ ] Phase A: delete the `flux-system` secret, bootstrap 2.10 with the image controllers and `--read-write-key`, push the updated `bootstrap-flux.sh`.
- [ ] Decide n8n exposure, private-image semver tags and the dump CronJob (see [Open decisions](#open-decisions)).
- [ ] Phases B to E.
- [ ] Talos/Kubernetes upgrade track before 2027-02-28.
- [ ] Take a Grafana dump before the first Grafana upgrade.
- [ ] Forgejo settings kept as they were, to review: `REVERSE_PROXY_TRUSTED_PROXIES = *`, `ENABLE_OPENID_SIGNUP = true` with registration disabled, update checker on with `OFFLINE_MODE`, `ROOT_URL` on the IP despite the `forgejo.home.arpa` Ingress. Optional: Forgejo secrets to SOPS.

## Sources

- Kubernetes agent: `tasks/2026-12-21-n8n-roadmap.md`, resumo `2026-12-29-padronizacao-imagens-grafana-forgejo.md` (kept outside this repo), session of 2026-12-21 → 12-29.
- n8n agent: `docs/07-gitops-flux-n8n.md` (design, option 5b), `docs/08-analise-repo-gitops.md` (repo analysis at `51b3827`).
- Flux: [image update guide](https://fluxcd.io/flux/guides/image-update/), [ImageUpdateAutomation](https://fluxcd.io/flux/components/image/imageupdateautomations/), [Providers](https://fluxcd.io/flux/components/notification/providers/), [Alerts](https://fluxcd.io/flux/components/notification/alerts/), [Receivers](https://fluxcd.io/flux/components/notification/receivers/), [v2.10.0 release](https://github.com/fluxcd/flux2/releases/tag/v2.10.0), [upgrade procedure #5572](https://github.com/fluxcd/flux2/discussions/5572).
- Talos: [support matrix v1.14](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix).
