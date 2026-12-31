# Flux CD

GitOps controller for the Kubernetes cluster. Flux watches the [gitops](https://github.com/HenriqueTaube/gitops) repository and automatically reconciles the cluster state with what is declared there.

## Stack

| Component | Version |
|-----------|---------|
| Flux | `v2.10.2` (since 2026-12-29; was `v2.8.6`) |
| helm-controller | `v1.7.3` |
| kustomize-controller | `v1.10.3` |
| source-controller | `v1.10.3` |
| notification-controller | `v1.10.2` |
| image-reflector-controller | `v1.3.1` |
| image-automation-controller | `v1.3.1` |
| Namespace | `flux-system` |

The two image controllers are for the automated image updates with n8n: see the [project runbook](../../runbooks/project-automated-updates-n8n-flux.md).

## How it works

Flux watches the `gitops` repo on GitHub at `clusters/homelab`. Any manifest pushed there is automatically applied to the cluster. HelmReleases are also reconciled by the helm-controller.

```
gitops repo (GitHub)
       ↓  every 10 min (or flux reconcile ks flux-system --with-source)
  source-controller        ← pulls the repo
       ↓
  kustomize-controller     ← applies manifests
  helm-controller          ← installs Helm charts
```

Flux also applies its own folder, `clusters/homelab/flux-system/` (`gotk-components.yaml`, `gotk-sync.yaml`), because `clusters/homelab/kustomization.yaml` lists `- flux-system` since gitops `9756f99` (2026-12-29). Before that it was never applied: `flux check` showed `bootstrapped: false`, and the GitRepository interval had been set to 1 min by hand in the cluster. **Never remove that line**: with `prune: true`, Flux would delete its own controllers and CRDs, and every app with them.

## Upgrading Flux

Through Git, no bootstrap and no token:

```bash
cd ~/gitops
flux install --components-extra image-reflector-controller,image-automation-controller --export \
  > clusters/homelab/flux-system/gotk-components.yaml
git diff --stat && git commit -am "flux vX.Y.Z" && git push
git status -sb                                   # must not say "ahead"
flux reconcile ks flux-system --with-source
flux check                                       # new distribution, bootstrapped: true, all controllers ready
```

Before skipping a minor, check the stored CRD versions: `kubectl get crd -o custom-columns=NAME:.metadata.name,STORED:.status.storedVersions | grep fluxcd`. Details of the 2.8.6 → 2.10.2 upgrade: [project runbook, phase A](../../runbooks/project-automated-updates-n8n-flux.md#phase-a--flux-2102-with-the-image-controllers-done).

## Bootstrap

To bootstrap Flux on a fresh cluster, fill in the token in `config/bootstrap-flux.sh` and run it:

```bash
sh config/bootstrap-flux.sh
```

The script:
1. Creates the `flux-system` namespace
2. Creates the `sops-age` secret for secrets decryption
3. Bootstraps Flux pointing to the `gitops` repo

The `config/gotk-sync.yaml` copy here still has the old 1 min interval; the live file is in gitops. The bootstrap script (here and in gitops `bootstrap/kubernetes/`) has no `--components-extra` yet, so a bootstrap of a fresh cluster would commit a `gotk-components.yaml` without the image controllers. Add `--components-extra=image-reflector-controller,image-automation-controller` before using it.
