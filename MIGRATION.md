# Migration Guide

This document records required consumer actions when upgrading between releases.
Breaking changes must include an entry before release.

To upgrade, apply every section after your pinned version up to the target, oldest first.
Newer sections are split into **Required** (the upgrade breaks or misbehaves without it),
**Recommended** (aligns an existing environment with the current standards) and **Verify**.

## 1.15.0

No migration is required. This release only updates dependencies.

## 1.14.0

No migration is required. This release only updates dependencies.

## 1.13.0

No migration is required. This release only updates dependencies.

## 1.12.0

No migration is required. This release only updates dependencies.

## 1.11.1

### Required

No migration required. Only the unit test charts under `tests/` change; the library chart renders as in `1.11.0`.

### Verify

- `helm dependency update tests` and `helm dependency update tests/extras` resolve the library chart whatever its version.

## 1.11.0

### Required

No migration required. Subdirectory `extras/manifests/<directory>/` Applications render as before.

### Recommended

- Root-level `extras/manifests/*.yaml` files now generate a non-recursive child `Application` (`<chart>[-<cluster>]-extras-root[-<env>]`) targeting `server` just like `extras/manifests/<directory>/` Applications.

### Verify

- `helm template` renders subdirectory `Application` resources plus a non-recursive `extras-root` `Application` when `extras/manifests/*.yaml` files exist.

## 1.10.1

### Required

No migration required. Identical to `1.10.0`.

### Recommended

- Pin `1.10.1` in consumer `Chart.yaml` files.

### Verify

- `helm template` renders identically to `1.10.0`.

## 1.10.0

### Required

No migration required. Without `path`, every Application renders as before.

### Recommended

- To keep several charts in one branch (`database/`, `operator/` next to a root chart), set `path: <folder>` in that folder's `values.yaml` and `extras/values.yaml`.

### Verify

- `helm template` without `path` renders the same Applications as before the upgrade.

## 1.9.2

### Required

No migration required for consumers at the repository root (`path: ""`): `source.path`
for the extras app-of-apps remains `extras`.

For domain-level charts that set `path` (e.g. `path: observability`, `path: operator`):
`source.path` for the extras app-of-apps now resolves to `<path>/extras` instead of
`extras`. Remove any local `_extras_override.tpl` workaround if present.

### Verify

```sh
helm template . --set extras.enabled=true --set path=observability | grep -A 3 "extras"
```

## 1.9.1

### Required

No migration required for a consumer whose root `values.yaml` sets `server` to
`in-cluster`: the extras app-of-apps' destination was already `in-cluster` and
still is.

For a consumer whose `server` is a different workload cluster: the extras
app-of-apps' destination moves from `server`'s workload cluster to `in-cluster`.
On sync, Argo CD recreates the extras app-of-apps' child Application objects at
the new destination; it does not move the workloads those child Applications
own, since their own `destination` is unaffected by this change.

### Verify

- `helm template` renders `destination.name: in-cluster` for the extras
  app-of-apps Application, regardless of `server`.

## 1.9.0

### Required

No migration required. The templates and the values contract are unchanged.

### Recommended

- Pin the latest release tag, the newest GitHub release, in both the root and the extras
  `Chart.yaml`, the same release in each. The registry can also hold versions that pull
  requests published and that were never released; pin only a version with a release tag.

### Verify

- `helm template` renders the same Applications as before the upgrade.

## 1.8.0

No migration is required. This release only updates dependencies.

## 1.7.0

### Required

Update both consumer library pins to `1.7.0` and rebuild dependencies. Before using
`plugin.skipCrds`, update the registered CMP script to consume
`ARGOCD_ENV_HELM_SKIP_CRDS` as shown in the plugin guide. The library configures the
Application environment; it does not install or update the CMP script.

### Verify

Omitted or `false` includes CRDs; `true` excludes them. Review rendered CRDs before
syncing, especially when another Application owns them. Native Helm sources remain unchanged.

## 1.6.0

### Required

No migration is required for existing Applications. Update the library pin in both
consumer `Chart.yaml` files to `1.6.0` and rebuild their dependencies.

`cluster` is optional again, as it was before `1.2.0`: omit it or leave it empty to drop the
cluster segment from generated names. A configured `cluster` renders the same names as before.

## 1.5.0

### Required

No migration is required for existing native Helm Applications. Update the library
pin in both consumer `Chart.yaml` files to `1.5.0` and rebuild their dependencies.

## 1.4.0

### Required

No migration required. The templates, values and generated Application names are unchanged;
this release documents the `apps` registry, the environment starter files and the GitOps
README convention.

### Recommended

- Record the cluster label and the Argo CD cluster name in the GitOps repository's
  default-branch README, as the root Application guide shows.
- Keep only what differs per environment in each `values/` file, as listed under what a values
  file overrides; a setting every environment needs belongs in the service chart.

### Verify

- `helm template` on the root chart and on `extras/` renders the same Application names as
  before the upgrade.

## 1.3.0

No consumer migration required. Chart CI and verification container images upgraded to `grootantech/toolkit:1.1.0` and reusable workflow callers pinned to `github-ci-library` `@1.4.0`.

## 1.2.0

### Breaking Changes

- **Mandatory `cluster` configuration:** `values.cluster` is now strictly required. Helm template generation fails if `cluster` is omitted:

  ```yaml
  # values.yaml
  cluster: "midgard" # or your cluster identifier
  ```

- **Argo CD Application Naming Convention:** Application resource names generated by the chart now include the cluster segment (`<chart>-<cluster>-<segments>-<env>` instead of `<chart>-<app>-<env>`). Because `metadata.name` changes, existing Application resources will be replaced upon upgrading. Plan application recreation or state migration accordingly.
- **Rejection of `renderExtrasManifests`:** `renderExtrasManifests: true` is no longer supported and triggers a template failure. Raw manifests must be placed in named directories under `extras/manifests/<app>/` and reconciled through generated Extras Applications.

## 1.1.0

No consumer migration required. GitHub Actions reusable workflow references pinned to `github-ci-library` 1.0.0.

## 1.0.0

No migration is required for the initial release.
