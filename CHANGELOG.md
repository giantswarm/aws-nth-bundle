# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2beta1` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2beta1` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.

### Changed

- Use `cloudwatchevents.aws.upbound.io/v1beta2` for the EventBridge `Target`s, since the Upbound AWS providers v2 deprecate `v1beta1`.

## [2.2.0] - 2026-12-07

### Fixed

- Fix the broken upstream chart link in the README: the chart moved from `aws/eks-charts` to `aws/aws-node-termination-handler`.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

### Added

- Label the member `OCIRepository` with `bundle.giantswarm.io/member-chart: aws-node-termination-handler`, so a reservation can find it.

### Changed

- Run the E2E test suites automatically on release PRs by adding `.github/release-pr-body.md`.
- Replace `ociRepositoryUrl` with `apps.awsNodeTerminationHandler` (`chartName`, `version`), like the other bundles. The OCI URL is now derived from `chartName` (`oci://gsoci.azurecr.io/charts/giantswarm/<chartName>`), so a value that pointed to another registry or path needs another way to be set.
- The tag comes from `apps.awsNodeTerminationHandler.version`, which falls back to the chart `appVersion` when empty (the default), so releases keep moving the tag as before. The rendered `OCIRepository` is otherwise unchanged.

## [2.1.1] - 2026-07-21

### Changed

- Bump OCIRepository version to v1.
- AWS Node Termination Handler: Force resource updates on upgrade.

## [2.1.0] - 2026-06-18

### Changed

- Use `gsoci.azurecr.io/giantswarm/aws-node-termination-handler` for the container image.
- Fix the Flux HelmRelease remediation policy (always remediate).


## [2.0.1] - 2026-05-06

### Added

- Make the `aws-node-termination-handler` HelmRelease `dependsOn` list configurable via `awsNodeTerminationHandler.dependsOn`.

## [2.0.0] - 2026-05-06

### Changed

- Deploy Crossplane resources directly from the bundle instead of standalone helmrelease.
- Clean up values and helm template functions.

## [1.5.0] - 2026-05-05

### Added

- Add `cluster.x-k8s.io/cluster-name` label to the HelmReleases.
- Add Flux `dependsOn` from the `aws-node-termination-handler` HelmRelease to the `prometheus-operator-crd` HelmRelease.

### Changed

- Remove `cluster-values` ConfigMap reference from `aws-node-termination-handler` HelmRelease. Pass `clusterID` explicitly via inline values instead.

## [1.4.0] - 2026-03-24

### Changed

- Migrate sub-apps from App CRs to Flux HelmRelease CRs.
- Add `io.giantswarm.application.audience: all` annotation to publish the app to the customer Backstage catalog.
- Migrate chart metadata annotations to `io.giantswarm.application.*` format.

## [1.3.0] - 2025-10-07

### Changed

- Upgrade aws-nth-crossplane-resources to v1.3.0, fixing support for multiple OIDC providers in the NTH IAM role as required for cleanup of migrated vintage clusters, and supporting heartbeat sending
- Upgrade aws-node-termination-handler-app to v1.23.0, enabling heartbeats by default and upgrading to upstream application version v1.25.2 which fixes a resource leak bug relevant to heartbeat sending

## [1.2.3] - 2025-10-01

### Changed

- Upgrade aws-nth-crossplane-resources to v1.1.1, supporting multiple OIDC providers in the NTH IAM role as required for cleanup of migrated vintage clusters

## [1.2.2] - 2025-07-03

### Changed

- Upgrade Node Termination Handler to 1.21.0.

## [1.2.1] - 2025-01-23

### Added

- Forward proxy settings to `aws-node-termination-handler-app` as environment variables

## [1.2.0] - 2024-12-11

### Added

- Send spot instance interruption and instance state change events to SQS queue so that aws-node-termination-handler can react to them

## [1.1.1] - 2024-12-04

### Changed

- Add dependency for servicemonitors

## [1.1.0] - 2024-12-04

### Changed

- Move to default catalog

## [1.0.0] - 2024-10-30

- First release

[Unreleased]: https://github.com/giantswarm/aws-nth-bundle/compare/v2.2.0...HEAD
[2.2.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/giantswarm/aws-nth-bundle/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/giantswarm/aws-nth-bundle/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.5.0...v2.0.0
[1.5.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/aws-nth-bundle/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/aws-nth-bundle/releases/tag/v1.0.0
