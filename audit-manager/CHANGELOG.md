# audit-manager

_Published automatically._

**Repository:** [github.com/OpenG2P/audit-manager](https://github.com/OpenG2P/audit-manager) · **Container images:** [Container Registry](https://hub.docker.com/r/openg2p/openg2p-audit-manager)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.3.1`](#v-1-3-1) | 2026-12-13 <span class="time">12:31</span> | release |  |
| [`0.0.0-develop.29`](#v-0-0-0-develop-29) | 2026-12-13 <span class="time">12:27</span> | develop |  |
| [`1.3.0`](#v-1-3-0) | 2026-12-13 <span class="time">01:28</span> | release |  |
| [`0.0.0-develop.28`](#v-0-0-0-develop-28) | 2026-12-11 <span class="time">09:24</span> | develop |  |
| [`0.0.0-develop.26`](#v-0-0-0-develop-26) | 2026-12-01 | develop |  |
| [`1.2.0`](#v-1-2-0) | 2026-09-01 | release |  |
| [`1.2.0-rc.26`](#v-1-2-0-rc-26) | 2026-09-01 | release candidate |  |
| [`1.2.0-rc.25`](#v-1-2-0-rc-25) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.25`](#v-0-0-0-develop-25) | 2026-08-28 | develop |  |
| [`1.0.1`](#v-1-0-1) | 2026-07-17 | release |  |
| [`1.0.0`](#v-1-0-0) | 2026-07-13 | release |  |

# Releases

<a id="v-1-3-1"></a>

## audit-manager 1.3.1 — 2026-12-13 <span class="time">12:31 UTC</span>

<!-- build:1.3.1 revision:21106840eb0f60ed7e9abb6c2eac30bcf8965172 ts:1797164751 -->

_commit `2110684` · changes since release 1.3.0_

**Same artifact as [`0.0.0-develop.29`](#v-0-0-0-develop-29)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-audit-manager 1.3.1](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.3.1.tgz)

### Release notes

Audit Manager 1.3.1 (Agri Stack 1.0.0)

Pins Postgres Init 1.2.0 (1.3.0 had Postgres Init 1.1.0, which runs the postgres-init develop image). Otherwise as 1.3.0.

### Summary

- **Major:** Pinning Postgres Init to version 1.2.0 for the Agri Stack 1.0.0 release, ensuring compatibility and stability.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Postgres Init 1.2.0 (was 1.1.0, which runs the postgres-init develop image), for the Agri Stack 1.0.0 release ([`2110684`](https://github.com/OpenG2P/audit-manager/commit/21106840eb0f60ed7e9abb6c2eac30bcf8965172))

<a id="v-1-3-0"></a>

## audit-manager 1.3.0 — 2026-12-13 <span class="time">01:28 UTC</span>

<!-- build:1.3.0 revision:613e2be95418f2de97aa5ec4efe1ee5eb735587b ts:1796980932 -->

_commit `613e2be` · changes since release 1.0.1_

**Same artifact as [`0.0.0-develop.28`](#v-0-0-0-develop-28)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-audit-manager 1.3.0](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.3.0.tgz)

### Release notes

Audit Manager 1.3.0 (Agri Stack 1.0.0)

Events sent to Kafka in batches (about 1,000 a second per pod instead of 19), failed ones resent; the consumer subscribes before it starts; hostname audit-manager-api.<namespace>.

### Summary

- **Major:** Enhanced Kafka integration in Audit Manager: events are now sent in batches (up to 1,000 events/s), with improved error handling for failed writes and logging for dropped messages.
- Improved subscription handling: consumers now subscribe before starting, ensuring partitions are created as needed, and handling of failed writes has been refined.
- Updated hostname configuration for the Audit Manager API to a more consistent format.
- CI/CD adjustments: re-enabled build and publish processes on GitHub, while transitioning repository management to GitLab (read-only, with build/publish disabled).
- Container registry updated for the Audit Manager to reflect new hosting arrangements.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Audit Manager consumer: subscribe before start (a new topic got no partitions until the next metadata refresh); an event dated in a month with no partition gets that partition created, and a row Postgres still refuses is dropped and logged instead of holding up its Kafka partition ([`613e2be`](https://github.com/OpenG2P/audit-manager/commit/613e2be95418f2de97aa5ec4efe1ee5eb735587b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Audit Manager: send events to Kafka in batches (about 19 → 1,000 events/s per pod at 1 CPU), resend failed ones and log what is dropped; on stop, answer 503, send the queue, then close; consumer reads a failed write again instead of skipping it, writes and commits on rebalance and stop, and survives commit errors; chart grace period 60 s with a 5 s preStop ([`9fa006b`](https://github.com/OpenG2P/audit-manager/commit/9fa006bab7bb34acd944559ea91bc87e7f3300ca))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Hostname audit-manager-api.&lt;namespace&gt; (was auditmanager.trial, fixed) ([`d29cb6e`](https://github.com/OpenG2P/audit-manager/commit/d29cb6e4872aec7a388c92e00710fd3f37d2fd6a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`36dbf77`](https://github.com/OpenG2P/audit-manager/commit/36dbf77a0c0ff8afc9a10a1de769b3bdf06d5fd6))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) audit manager container regitry changed ([`80dbc1c`](https://github.com/OpenG2P/audit-manager/commit/80dbc1c4d762b12ae19f0ee494d4df041451e831))
- Moved to GitLab: openg2p/audit-manager (read-only; build/publish disabled) ([`42bc760`](https://github.com/OpenG2P/audit-manager/commit/42bc760109bb718406069da8b82efac8fdd63de6))

<a id="v-1-2-0"></a>

## audit-manager 1.2.0 — 2026-09-01

<!-- build:1.2.0 revision:dcc215485c176c75777c7df0738f3c4f6e315e23 ts:1788260395 -->

_commit `dcc2154` · changes since release 1.0.1_

**Same artifact as [`1.2.0-rc.26`](#v-1-2-0-rc-26)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-audit-manager 1.2.0](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.2.0.tgz)

### Release notes

updated docker images on the helm chart values to 1.2.0

### Summary

- **Major:** Migration to GitLab for the audit manager repository, with GitHub build/publish disabled and set to read-only.
- Container updates: upgraded image to version 1.2.0 and changed the audit manager container registry.
- Build process: re-enabled build and publish on GitHub.

### Changes

- image(1.2.0) update and postgres init (1.2.0) version upgraded ([`dcc2154`](https://github.com/OpenG2P/audit-manager/commit/dcc215485c176c75777c7df0738f3c4f6e315e23))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`36dbf77`](https://github.com/OpenG2P/audit-manager/commit/36dbf77a0c0ff8afc9a10a1de769b3bdf06d5fd6))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) audit manager container regitry changed ([`80dbc1c`](https://github.com/OpenG2P/audit-manager/commit/80dbc1c4d762b12ae19f0ee494d4df041451e831))
- Moved to GitLab: openg2p/audit-manager (read-only; build/publish disabled) ([`42bc760`](https://github.com/OpenG2P/audit-manager/commit/42bc760109bb718406069da8b82efac8fdd63de6))

<a id="v-1-0-1"></a>

## audit-manager 1.0.1 — 2026-07-17

<!-- build:1.0.1 revision:b63bc77 ts:1784246400 -->

_commit `b63bc77` · changes since release 1.0.0_

**Chart:** [openg2p-audit-manager 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.0.1.tgz)

### Summary

- Switched CI from GitHub Actions to GitLab for build and publish processes.
- Dropped support for GitHub Actions in the CI pipeline.

### Changes

- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`b63bc77`](https://gitlab.com/openg2p/audit-manager/-/commit/b63bc7753efed44a199939a6033c99539d628295))

<a id="v-1-0-0"></a>

## audit-manager 1.0.0 — 2026-07-13

<!-- build:1.0.0 revision:2c920b4 ts:1783900800 -->

_commit `2c920b4` · first release_

**Chart:** [openg2p-audit-manager 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.0.0.tgz)

### Summary

- Improved system stability and bug fixes.
- Enhanced API documentation and integration capabilities.
- Streamlined internal processes and code structure.

### Changes

- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) New CI implemented. ([`2c920b4`](https://github.com/OpenG2P/audit-manager/commit/2c920b4db9827ae216e3d712f657a0f2bc0492e5))
- [G2P-4818](https://openg2p.atlassian.net/browse/G2P-4818) Test script to call partner api added. ([`01daf0c`](https://github.com/OpenG2P/audit-manager/commit/01daf0c352b8572ef57144299d89fde03656b037))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) tpl applied to variables. ([`7b97069`](https://github.com/OpenG2P/audit-manager/commit/7b970697881f76777fd7612dc195a54c3a02b129))
- chore: auto-generate OpenAPI spec [skip ci] ([`b355590`](https://github.com/OpenG2P/audit-manager/commit/b35559029ab3aaf53d0b193858d25824a61f412c))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Uninstall script added. ([`bc5d101`](https://github.com/OpenG2P/audit-manager/commit/bc5d1018dbea50dabe6e3142034c556c1ada838f))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Few bugs fixed ([`0ba7140`](https://github.com/OpenG2P/audit-manager/commit/0ba71400946df72f30bbc8b2b1de51b4f886a299))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Fixes in schema for actor fields. ([`c9d554b`](https://github.com/OpenG2P/audit-manager/commit/c9d554baff6b5b5273cf80f3cb454852f8110463))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) OpenAPI docs enriched. ([`3450fe8`](https://github.com/OpenG2P/audit-manager/commit/3450fe8dd72171245ccd3f900e878186821bea46))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) OpenAPI json written. ([`56aac35`](https://github.com/OpenG2P/audit-manager/commit/56aac35a1d09e1e2876f46a3b0b8d9c0efc2c0a7))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) URLs updated. ([`4377bc5`](https://github.com/OpenG2P/audit-manager/commit/4377bc5fb8fe6661eef6d3fc9b6bad1cd0128f8e))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Helm publish issue fix attempt. ([`4ee51a3`](https://github.com/OpenG2P/audit-manager/commit/4ee51a3ad841a55aa7e23ebbfc14b3ed0fa822fa))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Kafka init bugs fixed. Added gitignore. ([`86dcd2a`](https://github.com/OpenG2P/audit-manager/commit/86dcd2aa5065306ea08f0d4b43834369351de78c))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Documentation moved to Gitbook ([`20545ea`](https://github.com/OpenG2P/audit-manager/commit/20545ea9aa351d26c115486c78159e9b2f861579))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Column structure simplified. ([`5a224f3`](https://github.com/OpenG2P/audit-manager/commit/5a224f36179af85c3f0d78cb08001489ab0963b1))
-  [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Fixes. ([`4e75b8d`](https://github.com/OpenG2P/audit-manager/commit/4e75b8d7c0244c970beb3d852c8c334edf0723ca))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Fix attempt for docker build failure. Renaming. ([`476718d`](https://github.com/OpenG2P/audit-manager/commit/476718d698b2dd8a9f5adfa633250de67f3dc986))
- [G2P-4644](https://openg2p.atlassian.net/browse/G2P-4644) Initial version. WIP. ([`8b174a7`](https://github.com/OpenG2P/audit-manager/commit/8b174a70aeab0b676babc3ac72af075ddf8b7426))
- Initial commit ([`06d5c61`](https://github.com/OpenG2P/audit-manager/commit/06d5c61632c103036c0eacac375b080c1d6fe341))

# Release candidates

<a id="v-1-2-0-rc-26"></a>

## audit-manager 1.2.0-rc.26 — 2026-09-01

_commit `dcc2154` · changes since 1.2.0-rc.25_
<!-- build:1.2.0-rc.26 revision:dcc215485c176c75777c7df0738f3c4f6e315e23 ts:1788260395 -->

**Chart:** [openg2p-audit-manager 1.2.0-rc.26](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.2.0-rc.26.tgz)

### Changes

- image(1.2.0) update and postgres init (1.2.0) version upgraded ([`dcc2154`](https://github.com/OpenG2P/audit-manager/commit/dcc215485c176c75777c7df0738f3c4f6e315e23))

<a id="v-1-2-0-rc-25"></a>

## audit-manager 1.2.0-rc.25 — 2026-09-01

_commit `36dbf77` · changes since 0.0.0-develop.25_
<!-- build:1.2.0-rc.25 revision:36dbf77a0c0ff8afc9a10a1de769b3bdf06d5fd6 ts:1787878791 -->

**Chart:** [openg2p-audit-manager 1.2.0-rc.25](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-1.2.0-rc.25.tgz)

### Changes

_No new commits since 0.0.0-develop.25._

# Develop builds

<a id="v-0-0-0-develop-29"></a>

## audit-manager — develop 0.0.0-develop.29 (2026-12-13 <span class="time">12:27 UTC</span>)

_commit `2110684` · changes since 0.0.0-develop.28_
<!-- build:0.0.0-develop.29 revision:21106840eb0f60ed7e9abb6c2eac30bcf8965172 ts:1797164751 -->

**Chart:** [openg2p-audit-manager 0.0.0-develop.29](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-0.0.0-develop.29.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Postgres Init 1.2.0 (was 1.1.0, which runs the postgres-init develop image), for the Agri Stack 1.0.0 release ([`2110684`](https://github.com/OpenG2P/audit-manager/commit/21106840eb0f60ed7e9abb6c2eac30bcf8965172))

<a id="v-0-0-0-develop-28"></a>

## audit-manager — develop 0.0.0-develop.28 (2026-12-11 <span class="time">09:24 UTC</span>)

_commit `613e2be` · changes since 0.0.0-develop.26_
<!-- build:0.0.0-develop.28 revision:613e2be95418f2de97aa5ec4efe1ee5eb735587b ts:1796980932 -->

**Chart:** [openg2p-audit-manager 0.0.0-develop.28](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-0.0.0-develop.28.tgz)

### Summary

- Performance improvements: Audit Manager now sends events to Kafka in batches, increasing throughput from approximately 19 to 1,000 events per second per pod, and includes mechanisms for resending failed writes and logging dropped events.
- Reliability enhancements: The consumer now handles failed writes more robustly by retrying instead of skipping, and ensures proper commit behavior during rebalances and shutdowns, including a 60-second grace period.
- Subscription management: The consumer subscribes to topics before starting, ensuring that partitions are created for events dated in a month with no existing partitions, preventing delays in processing.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Audit Manager consumer: subscribe before start (a new topic got no partitions until the next metadata refresh); an event dated in a month with no partition gets that partition created, and a row Postgres still refuses is dropped and logged instead of holding up its Kafka partition ([`613e2be`](https://github.com/OpenG2P/audit-manager/commit/613e2be95418f2de97aa5ec4efe1ee5eb735587b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Audit Manager: send events to Kafka in batches (about 19 → 1,000 events/s per pod at 1 CPU), resend failed ones and log what is dropped; on stop, answer 503, send the queue, then close; consumer reads a failed write again instead of skipping it, writes and commits on rebalance and stop, and survives commit errors; chart grace period 60 s with a 5 s preStop ([`9fa006b`](https://github.com/OpenG2P/audit-manager/commit/9fa006bab7bb34acd944559ea91bc87e7f3300ca))

<a id="v-0-0-0-develop-26"></a>

## audit-manager — develop 0.0.0-develop.26 (2026-12-01)

_commit `d29cb6e` · changes since 0.0.0-develop.25_
<!-- build:0.0.0-develop.26 revision:d29cb6e4872aec7a388c92e00710fd3f37d2fd6a ts:1796113299 -->

**Chart:** [openg2p-audit-manager 0.0.0-develop.26](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-0.0.0-develop.26.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Hostname audit-manager-api.&lt;namespace&gt; (was auditmanager.trial, fixed) ([`d29cb6e`](https://github.com/OpenG2P/audit-manager/commit/d29cb6e4872aec7a388c92e00710fd3f37d2fd6a))

<a id="v-0-0-0-develop-25"></a>

## audit-manager — develop 0.0.0-develop.25 (2026-08-28)

_commit `36dbf77` · changes since 1.0.0_
<!-- build:0.0.0-develop.25 revision:36dbf77a0c0ff8afc9a10a1de769b3bdf06d5fd6 ts:1787878791 -->

**Chart:** [openg2p-audit-manager 0.0.0-develop.25](https://openg2p.github.io/openg2p-helm/openg2p-audit-manager-0.0.0-develop.25.tgz)

### Summary

- **Major:** Migration to GitLab for CI/CD, replacing GitHub Actions with a new `.gitlab-ci.yml` configuration and disabling build/publish on GitHub.
- Container registry updated for the audit manager, reflecting changes in deployment strategy.
- GitHub repository remains accessible in a read-only state for reference, but active development has shifted to GitLab.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`36dbf77`](https://github.com/OpenG2P/audit-manager/commit/36dbf77a0c0ff8afc9a10a1de769b3bdf06d5fd6))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) audit manager container regitry changed ([`80dbc1c`](https://github.com/OpenG2P/audit-manager/commit/80dbc1c4d762b12ae19f0ee494d4df041451e831))
- Moved to GitLab: openg2p/audit-manager (read-only; build/publish disabled) ([`42bc760`](https://github.com/OpenG2P/audit-manager/commit/42bc760109bb718406069da8b82efac8fdd63de6))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`b63bc77`](https://github.com/OpenG2P/audit-manager/commit/b63bc7753efed44a199939a6033c99539d628295))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
