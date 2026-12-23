# pbms-connectors

_Published automatically._

**Repository:** [github.com/OpenG2P/pbms-connectors](https://github.com/OpenG2P/pbms-connectors) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.37`](#v-0-0-0-develop-37) | 2026-12-23 <span class="time">06:41</span> | develop |  |
| [`0.0.0-develop.35`](#v-0-0-0-develop-35) | 2026-12-23 <span class="time">04:04</span> | develop |  |
| [`0.0.0-develop.30`](#v-0-0-0-develop-30) | 2026-11-10 | develop |  |
| [`0.0.0-develop.28`](#v-0-0-0-develop-28) | 2026-11-02 | develop |  |
| [`0.0.0-develop.18`](#v-0-0-0-develop-18) | 2026-11-02 | develop |  |

# Develop builds

<a id="v-0-0-0-develop-37"></a>

## pbms-connectors — develop 0.0.0-develop.37 (2026-12-23 <span class="time">06:41 UTC</span>)

_commit `fc31d49` · changes since 0.0.0-develop.35_
<!-- build:0.0.0-develop.37 revision:fc31d49ca903ac20dbf759f6d8da031491c4b43e ts:1798007886 -->

**Chart:** [openg2p-pbms 0.0.0-develop.37](https://openg2p.github.io/openg2p-helm/openg2p-pbms-0.0.0-develop.37.tgz)

### Changes

- chore: pin openg2p-pbms-platform to 0.0.0-develop.33 ([`a6b05b2`](https://github.com/OpenG2P/pbms-connectors/commit/a6b05b262baf49eb984e789d4bf761b2569da8fc))

<a id="v-0-0-0-develop-35"></a>

## pbms-connectors — develop 0.0.0-develop.35 (2026-12-23 <span class="time">04:04 UTC</span>)

_commit `90e51eb` · changes since 0.0.0-develop.30_
<!-- build:0.0.0-develop.35 revision:90e51eb7ce613ef3ed222e09d0fb17d3d4868265 ts:1797998458 -->

**Chart:** [openg2p-pbms 0.0.0-develop.35](https://openg2p.github.io/openg2p-helm/openg2p-pbms-0.0.0-develop.35.tgz)

### Summary

- **Major:** Implemented signing and verification for DCI registry calls to enhance security and integrity.
- Dependency updates: Bumped PBMS version to 0.0.0-develop.31 and upgraded pyupgrade to v3.21.2, including code formatting.
- Refactoring: Removed `openg2p-fastapi-auth` from registry-adapters dependencies to streamline the codebase.

### Changes

- chore: bump PBMS version to 0.0.0-develop.31 in Dockerfiles and Helm chart ([`ea1f01c`](https://github.com/OpenG2P/pbms-connectors/commit/ea1f01c24c51d6fe84138b0fe08008e9c6dce96d))
- chore: bump pyupgrade version to v3.21.2 and format code ([`6ed06d3`](https://github.com/OpenG2P/pbms-connectors/commit/6ed06d3c3e3de92ea9196facd705dc147f636990))
- [G2P-6079](https://openg2p.atlassian.net/browse/G2P-6079) feat: sign and verify DCI registry calls ([`ec5481f`](https://github.com/OpenG2P/pbms-connectors/commit/ec5481f91872a43125e36adc30dbafde7fcd0f2a))
- refactor(extensions): remove openg2p-fastapi-auth from registry-adapters dependencies ([`e8110b5`](https://github.com/OpenG2P/pbms-connectors/commit/e8110b55befb204a8f09006620d0c2e82ad03581))

<a id="v-0-0-0-develop-30"></a>

## pbms-connectors — develop 0.0.0-develop.30 (2026-11-10)

_commit `7449cbf` · changes since 0.0.0-develop.28_
<!-- build:0.0.0-develop.30 revision:7449cbfac3239083c7f6e285cbc9e7b8b2c9bba5 ts:1794293999 -->

**Chart:** [openg2p-pbms 0.0.0-develop.30](https://openg2p.github.io/openg2p-helm/openg2p-pbms-0.0.0-develop.30.tgz)

### Changes

- docs: update DCI connection string references in README and examples ([`80aef4e`](https://github.com/OpenG2P/pbms-connectors/commit/80aef4ede571a0e905ee4931a5779adb952b0b88))

<a id="v-0-0-0-develop-28"></a>

## pbms-connectors — develop 0.0.0-develop.28 (2026-11-02)

_commit `99396d3` · changes since 0.0.0-develop.18_
<!-- build:0.0.0-develop.28 revision:99396d3f7e2f4104d8dba7da65c7cd50d1a49c42 ts:1793620039 -->

**Chart:** [openg2p-pbms 0.0.0-develop.28](https://openg2p.github.io/openg2p-helm/openg2p-pbms-0.0.0-develop.28.tgz)

### Summary

- **Major:** Refactor of connection handling: register connections are now set as URLs and per-register connection strings are decoded, enhancing configuration clarity.
- New features: added a disability registry to the registry addon and introduced a disability registry adapter in extensions, expanding functionality.
- Build updates: incremented PBMS_VERSION to 0.0.0-develop.22 and 0.0.0-develop.20 in Dockerfiles and Chart.yaml, ensuring version consistency.
- Testing improvements: maintained register chart configuration in lockstep to ensure stability across deployments.

### Changes

- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) docs: document per-register setup ([`cd3ac5c`](https://github.com/OpenG2P/pbms-connectors/commit/cd3ac5c47c3ede85f0b1ea0ae220fe4ceaa7dc5e))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) test: keep register chart config in lockstep ([`fdcdba0`](https://github.com/OpenG2P/pbms-connectors/commit/fdcdba02951a2ecfdb79e333b80970481ecf0e82))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) refactor(helm)!: set register connections as URLs ([`ff7390e`](https://github.com/OpenG2P/pbms-connectors/commit/ff7390e8ed8a97f288190571fdafd02f5de13e75))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) refactor(extensions)!: decode per-register connection strings ([`8e1b8be`](https://github.com/OpenG2P/pbms-connectors/commit/8e1b8bedaa157e346b38a74164ad93c02dd9c487))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build: bump PBMS_VERSION to 0.0.0-develop.22 in Dockerfiles and Chart.yaml ([`8583a0e`](https://github.com/OpenG2P/pbms-connectors/commit/8583a0e971d584299532fe5aaf892923f3617827))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build: bump PBMS_VERSION to 0.0.0-develop.20 in Dockerfiles and Chart.yaml ([`03f5214`](https://github.com/OpenG2P/pbms-connectors/commit/03f521425e1d4a299a5fcbc6e0177fb63cee472e))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) refactor(helm): own registry adapter env in connector chart ([`a01bdbd`](https://github.com/OpenG2P/pbms-connectors/commit/a01bdbd0bcd2907cc0e6dfcb12c21dd9ac2c6ba3))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) feat(odoo): add disability registry to registry addon ([`b6a8ec3`](https://github.com/OpenG2P/pbms-connectors/commit/b6a8ec358b6376c3ba2b2adcc69c8019a5e9ff21))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) feat(extensions): add disability registry adapter ([`c3ae418`](https://github.com/OpenG2P/pbms-connectors/commit/c3ae4189c0f5de30269878b48cb01e6519f96803))

<a id="v-0-0-0-develop-18"></a>

## pbms-connectors — develop 0.0.0-develop.18 (2026-11-02)

_commit `7995766` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.18 revision:799576649a36c09e04bed6598ce75a805cf4364f ts:1793599766 -->

**Chart:** [openg2p-pbms 0.0.0-develop.18](https://openg2p.github.io/openg2p-helm/openg2p-pbms-0.0.0-develop.18.tgz)

### Summary

- **Major:** Refactor of core models, including renaming the farmer model and household registry type, and changing the search count to beneficiary_count.
- New features: Added PBMS theme extension and registry type addons in Odoo, along with a new registry-adapters package.
- Build improvements: Dockerfiles for Odoo, Celery, and staff-portal added; base image name parameterized; and enforced pin lockstep for pbms.
- CI enhancements: Introduced pre-commit, ruff, and packaging workflows; dependency questions now passed to chart packaging.
- Documentation: Added .env.example for registry-adapters to assist with configuration.
- Code quality: Applied ruff formatting and linting across Odoo and extensions, ensuring consistent code style.

### Changes

- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build: pin pbms to 0.0.0-develop.18 ([`9e4886a`](https://github.com/OpenG2P/pbms-connectors/commit/9e4886ac1572da7b7b1412e50ff32b89ba89e330))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build: enforce pbms pin lockstep ([`953b87b`](https://github.com/OpenG2P/pbms-connectors/commit/953b87b614465cfcd53ec3b57ba22372efde6d77))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) fix(docker): raise pip timeout to 300s ([`0fa7d93`](https://github.com/OpenG2P/pbms-connectors/commit/0fa7d930eeceb1aad0c2aae649c1baf21895ca7a))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) refactor(extensions): rename search count to beneficiary_count ([`dfd04a2`](https://github.com/OpenG2P/pbms-connectors/commit/dfd04a2f71826af2c0cc3db90d7d2aff9fc824e6))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) fix(odoo): disable isort that breaks parent model import ([`9c07dcc`](https://github.com/OpenG2P/pbms-connectors/commit/9c07dccebc2ac772a0b4c102409f328c0b5976f8))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) refactor!: rename farmer model and household registry type ([`1e4cdc7`](https://github.com/OpenG2P/pbms-connectors/commit/1e4cdc7b02a75497b55f1e3e3afadf5ca6f0cdbf))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build(docker): parameterize base image name as build arg ([`73a6999`](https://github.com/OpenG2P/pbms-connectors/commit/73a6999ec89681ca00d8cd939f87ffe85f2625af))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) docs(extensions): add registry-adapters .env.example ([`1a7310d`](https://github.com/OpenG2P/pbms-connectors/commit/1a7310d032f2d7eafa710727d8148654d280795c))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) ci: pass dependency questions to chart packaging ([`126967b`](https://github.com/OpenG2P/pbms-connectors/commit/126967bd18a00938e39c8a4bc27289720054c354))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) style: apply ruff format and lint across odoo and extensions ([`a174082`](https://github.com/OpenG2P/pbms-connectors/commit/a174082223e670f4e17665bb4c6671b50e55531e))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) chore(helm): add openg2p-pbms umbrella chart ([`ef66fe4`](https://github.com/OpenG2P/pbms-connectors/commit/ef66fe4079d5513e05a04214896d1b50963ac81a))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) build(docker): add odoo, celery and staff-portal Dockerfiles ([`05060aa`](https://github.com/OpenG2P/pbms-connectors/commit/05060aab8f5c043751976788e8bd6a8340dce0da))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) feat(odoo): add PBMS theme extension ([`1227837`](https://github.com/OpenG2P/pbms-connectors/commit/1227837da58d42029c0eef161e1e39a9e7cb6702))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) feat(odoo): add PBMS registry and registry type addons ([`8608dc0`](https://github.com/OpenG2P/pbms-connectors/commit/8608dc0dce05e830573580ab2093ae0169c85c84))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) feat(extensions): add registry-adapters package ([`c5c1c41`](https://github.com/OpenG2P/pbms-connectors/commit/c5c1c41105cdbc6cbf3bf4bc0a7fe236c447cda8))
- [G2P-5803](https://openg2p.atlassian.net/browse/G2P-5803) chore(ci): add pre-commit, ruff and packaging workflows ([`4bee005`](https://github.com/OpenG2P/pbms-connectors/commit/4bee0053b3b32a979be7e5c210e1041248bf2bd6))
- Initial commit ([`faa001e`](https://github.com/OpenG2P/pbms-connectors/commit/faa001ea9d5c2b63d6c4c5eb0043e9121a4f4115))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
