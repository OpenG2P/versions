# id-generator

_Published automatically._

**Repository:** [github.com/OpenG2P/id-generator](https://github.com/OpenG2P/id-generator) · **Container images:** [Container Registry](https://hub.docker.com/r/openg2p/openg2p-id-generator)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.54`](#v-0-0-0-develop-54) | 2026-12-29 <span class="time">10:27</span> | develop |  |
| [`0.0.0-develop.53`](#v-0-0-0-develop-53) | 2026-12-28 <span class="time">02:12</span> | develop |  |
| [`1.1.3`](#v-1-1-3) | 2026-12-18 <span class="time">11:19</span> | release |  |
| [`1.1.3-rc.52`](#v-1-1-3-rc-52) | 2026-12-18 <span class="time">10:44</span> | release candidate |  |
| [`1.1.2`](#v-1-1-2) | 2026-09-01 | release |  |
| [`1.1.2-rc.48`](#v-1-1-2-rc-48) | 2026-09-01 | release candidate |  |
| [`1.1.1`](#v-1-1-1) | 2026-09-01 | release |  |
| [`1.1.1-rc.47`](#v-1-1-1-rc-47) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.47`](#v-0-0-0-develop-47) | 2026-08-28 | develop |  |
| [`1.1.0`](#v-1-1-0) | 2026-07-14 | release |  |

# Releases

<a id="v-1-1-3"></a>

## id-generator 1.1.3 — 2026-12-18 <span class="time">11:19 UTC</span>

<!-- build:1.1.3 revision:84f8ea8f8e2b54208a87dde7594b576e541133e4 ts:1797590472 -->

_commit `84f8ea8` · changes since release 1.1.2_

**Same artifact as [`1.1.3-rc.52`](#v-1-1-3-rc-52)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-id-generator 1.1.3](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.3.tgz)

### Release notes

## What's Changed
* Enhance ID issuance with batch processing and configuration updates by @tahzeer in https://github.com/OpenG2P/id-generator/pull/1

## New Contributors
* @tahzeer made their first contribution in https://github.com/OpenG2P/id-generator/pull/1

**Full Changelog**: https://github.com/OpenG2P/id-generator/compare/1.1.2...1.1.3

### Summary

- New feature: introduced a batch ID issuance endpoint and configurable maximum issue batch size, enhancing ID generation capabilities.
- Performance improvements: optimized ID insertion with multi-row statements for more efficient batch processing.
- Configuration updates: raised default values for connection pool settings to improve resource management.

### Changes

- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(api): add batch ID issuance endpoint ([`6d18736`](https://github.com/OpenG2P/id-generator/commit/6d187368afbaf21432b0527e71dd2379ced1b247))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(config): add max_issue_batch_size and raise pool defaults ([`168fe8e`](https://github.com/OpenG2P/id-generator/commit/168fe8eb1c4d5742a2c4c63e9f354e804dc5dbc2))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) perf(pool): batch ID inserts via multi-row statements ([`57acd5a`](https://github.com/OpenG2P/id-generator/commit/57acd5a94a4bba804f5192fb43725f386245c286))

<a id="v-1-1-2"></a>

## id-generator 1.1.2 — 2026-09-01

<!-- build:1.1.2 revision:ebf72eda719326b9a2be5cefbccd89deda0d9c3c ts:1788260582 -->

_commit `ebf72ed` · changes since release 1.1.1_

**Same artifact as [`1.1.2-rc.48`](#v-1-1-2-rc-48)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-id-generator 1.1.2](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.2.tgz)

### Release notes

updated docker images on the helm chart values to 1.1.2

### Summary

- Dependency update: upgraded image tag to version 1.1.2 for improved performance and security.

### Changes

- Update image tag to version 1.1.2 ([`ebf72ed`](https://github.com/OpenG2P/id-generator/commit/ebf72eda719326b9a2be5cefbccd89deda0d9c3c))

<a id="v-1-1-1"></a>

## id-generator 1.1.1 — 2026-09-01

<!-- build:1.1.1 revision:6afff1cbaabc679c371cd66b3ebd7f3211a0bd3e ts:1787883057 -->

_commit `6afff1c` · changes since release 1.1.0_

**Same artifact as [`1.1.1-rc.47`](#v-1-1-1-rc-47)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-id-generator 1.1.1](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.1.tgz)

### Summary

- **Major:** Migration to GitLab for CI/CD, with the removal of GitHub Actions for build and publish processes.
- GitHub repository is now read-only, with build and publish functionalities disabled.
- Platform service group changes applied to the id-generator project.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Add the GitHub Actions caller ([`6afff1c`](https://github.com/OpenG2P/id-generator/commit/6afff1cbaabc679c371cd66b3ebd7f3211a0bd3e))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`eb2f9f2`](https://github.com/OpenG2P/id-generator/commit/eb2f9f2adb91afaec00dab9f8f5c364ab7e7a98d))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on id-generator ([`1b69ab5`](https://github.com/OpenG2P/id-generator/commit/1b69ab5bc3a65e9dc883256c8dd0962436081a59))
- Moved to GitLab: openg2p/id-generator (read-only; build/publish disabled) ([`baa00de`](https://github.com/OpenG2P/id-generator/commit/baa00de73819bd5ed80d9867c65371f9ebd3e1c6))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`da86c41`](https://github.com/OpenG2P/id-generator/commit/da86c41d00c48db6030005548ef6c1d31d4b6e48))

<a id="v-1-1-0"></a>

## id-generator 1.1.0 — 2026-07-14

<!-- build:1.1.0 revision:e5a012a ts:1783987200 -->

_commit `e5a012a` · changes since release v1.0.0_

**Chart:** [openg2p-id-generator 1.1.0](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.0.tgz)

### Summary

- Major: Implemented a new CI system, replacing the previous workflows with a streamlined process.
- Removed the Docker build workflow from CI: `.github/workflows/docker-build.yml` is no longer in use.
- Removed the Helm publish workflow from CI: `.github/workflows/publish-helm.yml` is no longer in use.
- Added a new build and publish workflow: `.github/workflows/build-publish.yml` has been introduced to enhance CI functionality.

### Changes

- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) New CI implemented. ([`e5a012a`](https://github.com/OpenG2P/id-generator/commit/e5a012acc38a1eb2e4c3f672426564826f3dadd4))

# Release candidates

<a id="v-1-1-3-rc-52"></a>

## id-generator 1.1.3-rc.52 — 2026-12-18 <span class="time">10:44 UTC</span>

_commit `84f8ea8` · changes since 1.1.2_
<!-- build:1.1.3-rc.52 revision:84f8ea8f8e2b54208a87dde7594b576e541133e4 ts:1797590472 -->

**Chart:** [openg2p-id-generator 1.1.3-rc.52](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.3-rc.52.tgz)

### Summary

- New feature: introduced a batch ID issuance endpoint and added configuration options for `max_issue_batch_size` and raised pool defaults.
- Performance enhancement: optimized ID insertion by implementing multi-row statements for batch processing.

### Changes

- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(api): add batch ID issuance endpoint ([`6d18736`](https://github.com/OpenG2P/id-generator/commit/6d187368afbaf21432b0527e71dd2379ced1b247))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(config): add max_issue_batch_size and raise pool defaults ([`168fe8e`](https://github.com/OpenG2P/id-generator/commit/168fe8eb1c4d5742a2c4c63e9f354e804dc5dbc2))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) perf(pool): batch ID inserts via multi-row statements ([`57acd5a`](https://github.com/OpenG2P/id-generator/commit/57acd5a94a4bba804f5192fb43725f386245c286))

<a id="v-1-1-2-rc-48"></a>

## id-generator 1.1.2-rc.48 — 2026-09-01

_commit `ebf72ed` · changes since 0.0.0-develop.47_
<!-- build:1.1.2-rc.48 revision:ebf72eda719326b9a2be5cefbccd89deda0d9c3c ts:1788260582 -->

**Chart:** [openg2p-id-generator 1.1.2-rc.48](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.2-rc.48.tgz)

### Changes

- Update image tag to version 1.1.2 ([`ebf72ed`](https://github.com/OpenG2P/id-generator/commit/ebf72eda719326b9a2be5cefbccd89deda0d9c3c))

<a id="v-1-1-1-rc-47"></a>

## id-generator 1.1.1-rc.47 — 2026-09-01

_commit `6afff1c` · changes since 0.0.0-develop.47_
<!-- build:1.1.1-rc.47 revision:6afff1cbaabc679c371cd66b3ebd7f3211a0bd3e ts:1787883057 -->

**Chart:** [openg2p-id-generator 1.1.1-rc.47](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-1.1.1-rc.47.tgz)

### Changes

_No new commits since 0.0.0-develop.47._

# Develop builds

<a id="v-0-0-0-develop-54"></a>

## id-generator — develop 0.0.0-develop.54 (2026-12-29 <span class="time">10:27 UTC</span>)

_commit `e32943e` · changes since 0.0.0-develop.53_
<!-- build:0.0.0-develop.54 revision:e32943ed19dc1547be3e60c2bb051c7a6e9ee65d ts:1798539848 -->

**Chart:** [openg2p-id-generator 0.0.0-develop.54](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-0.0.0-develop.54.tgz)

### Changes

- [G2P-6087](https://openg2p.atlassian.net/browse/G2P-6087) Fix config overrides, restart on config change and test order ([`e32943e`](https://github.com/OpenG2P/id-generator/commit/e32943ed19dc1547be3e60c2bb051c7a6e9ee65d))

<a id="v-0-0-0-develop-53"></a>

## id-generator — develop 0.0.0-develop.53 (2026-12-28 <span class="time">02:12 UTC</span>)

_commit `27df3c0` · changes since 0.0.0-develop.47_
<!-- build:0.0.0-develop.53 revision:27df3c02e70208816e8e271bd1e95069cc6c7995 ts:1798423775 -->

**Chart:** [openg2p-id-generator 0.0.0-develop.53](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-0.0.0-develop.53.tgz)

### Summary

- **Major:** New feature: added batch ID issuance endpoint with configurable max issue batch size and raised pool defaults for improved performance.
- Performance enhancement: optimized ID pool operations with batch inserts using multi-row statements.
- Documentation updates: corrected ID space estimates and moved relevant documentation out of the main codebase.
- Dependency update: image tag upgraded to version 1.1.2.

### Changes

- [G2P-6087](https://openg2p.atlassian.net/browse/G2P-6087) Correct ID space estimates, fix false exhaustion, move docs out ([`27df3c0`](https://github.com/OpenG2P/id-generator/commit/27df3c02e70208816e8e271bd1e95069cc6c7995))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(api): add batch ID issuance endpoint ([`6d18736`](https://github.com/OpenG2P/id-generator/commit/6d187368afbaf21432b0527e71dd2379ced1b247))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) feat(config): add max_issue_batch_size and raise pool defaults ([`168fe8e`](https://github.com/OpenG2P/id-generator/commit/168fe8eb1c4d5742a2c4c63e9f354e804dc5dbc2))
- [G2P-6071](https://openg2p.atlassian.net/browse/G2P-6071) perf(pool): batch ID inserts via multi-row statements ([`57acd5a`](https://github.com/OpenG2P/id-generator/commit/57acd5a94a4bba804f5192fb43725f386245c286))
- Update image tag to version 1.1.2 ([`ebf72ed`](https://github.com/OpenG2P/id-generator/commit/ebf72eda719326b9a2be5cefbccd89deda0d9c3c))

<a id="v-0-0-0-develop-47"></a>

## id-generator — develop 0.0.0-develop.47 (2026-08-28)

_commit `6afff1c` · changes since 1.1.0_
<!-- build:0.0.0-develop.47 revision:6afff1cbaabc679c371cd66b3ebd7f3211a0bd3e ts:1787883057 -->

**Chart:** [openg2p-id-generator 0.0.0-develop.47](https://openg2p.github.io/openg2p-helm/openg2p-id-generator-0.0.0-develop.47.tgz)

### Summary

- **Major:** Migration to GitLab for CI/CD, including the switch from GitHub Actions to GitLab CI with the new `.gitlab-ci.yml` configuration and disabling GitHub build/publish.
- Repository restructuring: applied platform-service group changes to the id-generator project.
- GitHub Actions integration: added caller functionality and restored build/publish capabilities for GitHub.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Add the GitHub Actions caller ([`6afff1c`](https://github.com/OpenG2P/id-generator/commit/6afff1cbaabc679c371cd66b3ebd7f3211a0bd3e))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`eb2f9f2`](https://github.com/OpenG2P/id-generator/commit/eb2f9f2adb91afaec00dab9f8f5c364ab7e7a98d))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on id-generator ([`1b69ab5`](https://github.com/OpenG2P/id-generator/commit/1b69ab5bc3a65e9dc883256c8dd0962436081a59))
- Moved to GitLab: openg2p/id-generator (read-only; build/publish disabled) ([`baa00de`](https://github.com/OpenG2P/id-generator/commit/baa00de73819bd5ed80d9867c65371f9ebd3e1c6))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`da86c41`](https://github.com/OpenG2P/id-generator/commit/da86c41d00c48db6030005548ef6c1d31d4b6e48))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
