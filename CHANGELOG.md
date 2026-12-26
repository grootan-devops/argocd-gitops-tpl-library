# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.15.0] - 2026-12-26

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.5.0` to `2.6.0`

## [1.14.0] - 2026-12-15

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.4.0` to `2.5.0`

## [1.13.0] - 2026-12-08

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.3.0` to `2.4.0`

## [1.12.0] - 2026-12-03

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `1.2.0` to `2.3.0`

## [1.11.1] - 2026-12-03

### Fixed

- The unit test charts (`tests/`, `tests/extras/`) depend on the library chart by range (`>=0.0.0-0`) instead of its exact version, so a release bump of `Chart.yaml`, such as one in a Renovate merge request, no longer breaks `helm dependency update` in the test jobs.

## [1.11.0] - 2026-12-02

### Added

- Generate a non-recursive child `Application` (`<chart>[-<cluster>]-extras-root[-<env>]`) for root-level `manifests/*.yaml` files in `tpl.argocd.application.extras` so they target `Values.server` just like subdirectory `manifests/<dir>/` Applications.

## [1.10.1] - 2026-12-02

### Fixed

- Re-release `1.10.0` under tag `1.10.1` so GitHub Release and tag creation succeed cleanly.

## [1.10.0] - 2026-12-02

### Added

- Optional `path`: the repo folder of a chart that shares a branch with others (`tpl.argocd.repoPath`). Both the extras parent (`<path>/extras`) and each child raw-manifest folder (`<path>/extras/manifests/<folder>`) now prepend `path` when set. Empty keeps the repo root, so existing renders are unchanged.

## [1.9.2] - 2026-12-01

### Fixed

- Prefix `.Values.path` onto the extras app-of-apps `source.path` (`<path>/extras`) when `.Values.path` is non-empty, falling back to `extras` when `.Values.path` is empty (repo root). Fixes `extras: app path does not exist` for domain-level charts such as `observability` and `operator`.

## [1.9.1] - 2026-11-27

### Fixed

- The extras app-of-apps' destination is hardcoded to `in-cluster`, instead of
  following `.Values.server`. It renders only child Application objects, which
  only ever belong on the Argo CD control-plane cluster; following `server` moved
  it onto the workload cluster for any consumer whose `server` is not `in-cluster`,
  breaking sync for the extras app-of-apps and everything beneath it.

## [1.9.0] - 2026-10-27

### Added

- `docs/environment-map.json`: how an environment adds a service (the values file path, the sync presets, the release-shape keys) and what an environment values file may override, for tools to read at the version an environment pins. It ships inside the packaged chart.
- `docs/maintainer-guide.md`: the release steps, pull request checks, versioning and deprecation policy, the documentation commands and how to keep the environment map in step with the docs.
- `kubeVersion: ">=1.27.0-0"` in `Chart.yaml`, so the requirements line is generated.

### Changed

- CI calls the github-ci-library 1.7.0 reusable workflows instead of 1.5.0.
- The README is the one documentation index; `docs/README.md` points to it. The README drops its link to the ai-skills compatibility page and its version badge, and its AI reading notes are a section that says which release to read.
- The Helm requirement is `>=3.8.0`, the first release that resolves `oci://` dependencies.
- Example dependency pins are `<version>`, and the getting-started guide pins the latest release tag instead of the highest version in the registry, which can be a candidate.
- Pull request verification publishes its candidate as `<version>-<run>.<pr>`. It published the bare release version to the release repository, where a consumer could pin it before the release.

### Fixed

- `values.yaml`: the example entries' comments give their real entry paths, rendered names and namespaces; `automated: {}` keeps automated sync on rather than disabling it; a path chart reads its values from its own directory.
- `MIGRATION.md`: the `1.2.0` raw-manifest path is `extras/manifests/<app>/`, and `1.6.0` notes that `cluster` became optional again.

## [1.8.0] - 2026-10-23

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `1.1.0` to `1.2.0`

## [1.7.0] - 2026-10-10

### Added

- Boolean `plugin.skipCrds` for Helm CMP Applications. Emits `HELM_SKIP_CRDS`, defaulting to `"false"` so CRDs are included unless explicitly skipped.
- Tests for default, explicit include/skip, and invalid string flags.

### Changed

- Update reusable GitHub CI workflows to `github-ci-library` `1.5.0`.

## [1.6.0] - 2026-10-07

### Changed

- Make `cluster` optional for Helm, CMP and Extras Applications. Omitted or empty values remove the cluster name segment; configured cluster names retain their existing output. Destination clusters, release names, namespaces and target revisions are unchanged.
- Default the example cluster label to an empty string and document naming with and without a cluster.

## [1.5.0] - 2026-10-07

### Added

- Optional `apps.<entry>.plugin.name` and `plugin.kustomize` for Helm-repository Applications, including grouped and nested entries. The CMP replaces native `source.helm` while retaining chart identity, values-file lookup, destination and sync settings.
- Inline Kustomize patches, images, labels, common annotations and replicas. The library supplies `resources: [all.yaml]` and rejects unsupported source types and file-based patches.
- A three-variable CMP contract: `HELM_RELEASE_NAME`, `HELM_VALUES` and `KUSTOMIZATION_YAML`, with literal-dollar escaping for Argo CD environment interpolation.
- Plugin contract tests and an opt-in migration guide. Existing native Helm Applications, extras manifest handling and disabled states remain unchanged.

## [1.4.0] - 2026-10-01

### Added

- Documented the `apps` registry in `docs/configuration.md`: entry and group shapes, values-file paths and lookup, Application names, release and namespace defaults, sync behaviour, and what an environment values file overrides. Linked it from both documentation indexes.
- `docs/getting-started.md`: starter files for a new environment (`.gitignore`, `.helmignore`, both `Chart.yaml` files, `extras/values.yaml`, the environment README).
- `docs/root-application.md`: how the GitOps repository README records the cluster label and the Argo CD cluster name.

### Changed

- Both documentation indexes link `MIGRATION.md` and `CHANGELOG.md` for upgrading an existing environment, and state the same-ref reading rule for AI-assisted work.

### Fixed

- `README.gotmpl` pinned the quick-start dependency at 1.2.0 while `README.md` showed 1.3.0; both pin the current release.
- The configuration and root Application examples use the example cluster name `lab`.

## [1.3.0] - 2026-09-26

### Changed

- Bumped container image in `.github/workflows/pr.yml` to `grootantech/toolkit:1.1.0`.
- Pinned repository CI reusable workflow callers to `github-ci-library` `@1.4.0`.
- Enabled candidate chart publishing in CI (`publish-candidate: true`).
- Added manual workflow dispatch and enabled push-triggered chart release on `main`.
- Bumped chart release version to `1.3.0` across Chart.yaml, tests, and documentation.

## [1.2.0] - 2026-09-24

### Changed

- Rename the root and extras mock consumer charts to `tests/`, update the PR paths, and run
  each chart's suites against only that chart.
- Include the configured cluster in generated Argo CD Application names and standardize extras naming.
- Default Git target revisions and workload namespaces from the consumer chart name and optional environment.
- Ignore root-level extras manifests; create one extras Application per named manifest directory.
- Refactor consumer contract tests to model separate root and extras charts with the same project name.
- Apply `extras.enabled` and `extras.sync` defaults in the extras chart while preserving per-directory overrides and top-level sync compatibility.
- Reject `renderExtrasManifests: true`; raw manifests are managed only through named-directory Extras Applications.
- Document the cluster-first root Application naming convention and two-chart consumer layout in focused guides.

## [1.1.0] - 2026-09-22

### Changed

- Pinned GitHub Actions reusable workflows to `github-ci-library` 1.0.0.
- Updated chart metadata, release documentation, and Helm package exclusions.

## [1.0.0] - 2026-09-19

### Added

- Initial public release.
