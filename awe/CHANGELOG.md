# awe

_Published automatically._

**Repository:** [github.com/OpenG2P/awe](https://github.com/OpenG2P/awe) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.113`](#v-0-0-0-develop-113) | 2026-12-28 <span class="time">11:49</span> | develop |  |
| [`0.0.0-develop.111`](#v-0-0-0-develop-111) | 2026-12-24 <span class="time">04:01</span> | develop |  |
| [`1.3.0`](#v-1-3-0) | 2026-12-13 <span class="time">02:18</span> | release |  |
| [`0.0.0-develop.109`](#v-0-0-0-develop-109) | 2026-12-13 <span class="time">02:09</span> | develop |  |
| [`0.0.0-develop.108`](#v-0-0-0-develop-108) | 2026-12-13 <span class="time">00:49</span> | develop |  |
| [`0.0.0-develop.107`](#v-0-0-0-develop-107) | 2026-12-10 <span class="time">10:19</span> | develop |  |
| [`0.0.0-develop.106`](#v-0-0-0-develop-106) | 2026-12-10 <span class="time">08:07</span> | develop |  |
| [`0.0.0-develop.105`](#v-0-0-0-develop-105) | 2026-11-30 | develop |  |
| [`1.2.4`](#v-1-2-4) | 2026-11-17 | release |  |
| [`1.2.4-rc.88`](#v-1-2-4-rc-88) | 2026-11-17 | release candidate |  |
| [`1.3.0-rc.104`](#v-1-3-0-rc-104) | 2026-11-17 | release candidate |  |
| [`0.0.0-develop.104`](#v-0-0-0-develop-104) | 2026-11-17 | develop |  |
| [`0.0.0-develop.95`](#v-0-0-0-develop-95) | 2026-11-04 | develop |  |
| [`0.0.0-develop.92`](#v-0-0-0-develop-92) | 2026-10-05 | develop |  |
| [`1.2.3`](#v-1-2-3) | 2026-11-17 | release |  |
| [`1.2.3-rc.86`](#v-1-2-3-rc-86) | 2026-10-05 | release candidate |  |
| [`0.0.0-develop.90`](#v-0-0-0-develop-90) | 2026-09-03 | develop |  |
| [`1.2.2`](#v-1-2-2) | 2026-09-02 | release |  |
| [`1.2.2-rc.84`](#v-1-2-2-rc-84) | 2026-09-02 | release candidate |  |
| [`0.0.0-develop.87`](#v-0-0-0-develop-87) | 2026-09-02 | develop |  |
| [`1.2.1`](#v-1-2-1) | 2026-09-01 | release |  |
| [`1.2.1-rc.82`](#v-1-2-1-rc-82) | 2026-09-01 | release candidate |  |
| [`1.2.0`](#v-1-2-0) | 2026-09-01 | release |  |
| [`1.2.0-rc.81`](#v-1-2-0-rc-81) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.81`](#v-0-0-0-develop-81) | 2026-09-01 | develop |  |
| [`1.2.0-rc.80`](#v-1-2-0-rc-80) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.80`](#v-0-0-0-develop-80) | 2026-09-01 | develop |  |
| [`1.1.1-rc.69`](#v-1-1-1-rc-69) | 2026-08-28 | release candidate |  |
| [`0.0.0-develop.78`](#v-0-0-0-develop-78) | 2026-08-28 | develop |  |
| [`1.1.0`](#v-1-1-0) | 2026-07-17 | release |  |

# Releases

<a id="v-1-3-0"></a>

## awe 1.3.0 — 2026-12-13 <span class="time">02:18 UTC</span>

<!-- build:1.3.0 revision:934912dbd7dae04ce5e91851973b1483228d73f5 ts:1797127630 -->

_commit `934912d` · changes since release 1.2.3_

**Same artifact as [`0.0.0-develop.109`](#v-0-0-0-develop-109)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.3.0](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.3.0.tgz)

### Release notes

AWE 1.3.0 (Agri Stack 1.0.0)

Tasks list and stats take several policy keys (one AWE serves several registries) and a task_id filter; open-task queries filtered by status; Gunicorn as the server, connection pooling and query caching; search_path and pg_trgm index fixes; IAM registration as a regular resource when needed. Pinned: notification connector 1.0.0, Keycloak Init 1.3.0.

### Summary

- **Major:** Switched application server from Uvicorn to Gunicorn, updating related environment variables for improved performance.
- Database enhancements: Refactored schema setup for simplified search_path, restored pg_trgm GIN index on approval_task search_text, and optimized connection pooling and query performance with caching.
- Task management improvements: Updated task retrieval queries to include a status filter for open tasks and modified tasks list to support multiple policy_keys.
- Notification and Helm updates: Pinned notification connector and Keycloak Init versions for Agri Stack release, and adjusted Helm configuration for IAM registration hooks.
- Search functionality improvement: Enhanced search by trimming whitespace in search text.
- Miscellaneous optimizations: Reduced Staff Portal tile icon size to meet chart limits and increased UVICORN workers for better concurrency.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin the notification connector 1.0.0 and Keycloak Init 1.3.0 (were develop), for the Agri Stack 1.0.0 release ([`934912d`](https://github.com/OpenG2P/awe/commit/934912dbd7dae04ce5e91851973b1483228d73f5))
- chore: auto-generate OpenAPI spec [skip ci] ([`5df39a6`](https://github.com/OpenG2P/awe/commit/5df39a672175224e809b6ae4cc34b08aaa68125d))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Tasks list and stats take policy_key more than once (one AWE serves several registries; a registry passes its own policies to see only its own tasks), and the tasks list takes task_id to check a task is one of the caller's policies ([`67cae0a`](https://github.com/OpenG2P/awe/commit/67cae0a141def72321f6c6b56f7edf5eac900fd5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 (was 1.2.0) ([`36aeef5`](https://github.com/OpenG2P/awe/commit/36aeef5cb482859aada90dd7d6a682da2e1acc19))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`cf5689e`](https://github.com/OpenG2P/awe/commit/cf5689e2b8e474a0d07e66b262d5864b30034f2d))
- chore: auto-generate OpenAPI spec [skip ci] ([`1bc907a`](https://github.com/OpenG2P/awe/commit/1bc907a8dece8762cc12925bd7bec0bc9f9624bd))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Helm: iamRegister.runAsHook (default true); false renders the IAM registration Job and payload ConfigMap as regular resources, for umbrella charts where hooks are chained or skipped ([`717065c`](https://github.com/OpenG2P/awe/commit/717065c805858329a4216eb6ed34addcf249f045))
- [G2P-5720](https://openg2p.atlassian.net/browse/G2P-5720) Update task retrieval queries to include status filter for open tasks ([`4f69b79`](https://github.com/OpenG2P/awe/commit/4f69b7943aae91d34556ebc2a9b487ed64a92e48))
- Improve search functionality by trimming whitespace in search text ([`a5ae79c`](https://github.com/OpenG2P/awe/commit/a5ae79c9347634b4c226e2743db7d92c9cf234f3))
- [G2P-5646](https://openg2p.atlassian.net/browse/G2P-5646) Switch from Uvicorn to Gunicorn as the application server and update related environment variables ([`4923e14`](https://github.com/OpenG2P/awe/commit/4923e1462c4900051ae6da16fcb4737791af9ad8))
- chore: auto-generate OpenAPI spec [skip ci] ([`19e556c`](https://github.com/OpenG2P/awe/commit/19e556c70075c1d4338ac637bc24936f14f1826e))
- Increase UVICORN workers to improve concurrency and adjust database connection pool settings for optimized performance ([`072e943`](https://github.com/OpenG2P/awe/commit/072e94325f467231b42b21b3b99e54d62f882f86))
- Refactor database schema setup: simplify search_path and enhance public schema privileges ([`b70bf5f`](https://github.com/OpenG2P/awe/commit/b70bf5feb853efa4968259a505dac9da4b56fa91))
- Restore pg_trgm GIN index on approval_task search_text. ([`96fa26f`](https://github.com/OpenG2P/awe/commit/96fa26fa37be77a425c70751c124fe2f0892d0c6))
- Fix AWE startup when the Postgres role has an empty search_path. ([`b8ca14d`](https://github.com/OpenG2P/awe/commit/b8ca14d80092971c98b48a47c30b26c6f935a2d5))
- Enhance database connection pooling and optimize query performance with caching ([`155463b`](https://github.com/OpenG2P/awe/commit/155463b2e0b7bdfe4eb0fe5a555efafc835071f2))
- updated fastapi-common to 1.2.0 ([`5f393eb`](https://github.com/OpenG2P/awe/commit/5f393eb0e64c3ae444ce4c0a5de42f32277f698f))

<a id="v-1-2-4"></a>

## awe 1.2.4 — 2026-11-17

<!-- build:1.2.4 revision:06e7abd4ac03f77510b801b808fcdb6fd31ed15e ts:1794911818 -->

_commit `06e7abd` · changes since release 1.2.3_

**Same artifact as [`1.2.4-rc.88`](#v-1-2-4-rc-88)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.2.4](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.4.tgz)

### Release notes

## What's Changed
* Update image tags for AWE and AWE UI to version 1.2.4 by @mkumar-02 in https://github.com/OpenG2P/awe/pull/41


**Full Changelog**: https://github.com/OpenG2P/awe/compare/1.2.3...1.2.4

### Summary

- Dependency updates: AWE and AWE UI images upgraded to version 1.2.4.

### Changes

- Update image tags for AWE and AWE UI to version 1.2.4 ([`211933b`](https://github.com/OpenG2P/awe/commit/211933b9fda07698e20cb11060ad67c0237dd766))

<a id="v-1-2-3"></a>

## awe 1.2.3 — 2026-11-17

<!-- build:1.2.3 revision:2cf70b9d2b55cad8a66b616f58a80eeabe4921f7 ts:1791179557 -->

_commit `2cf70b9` · changes since release 1.2.2_

**Same artifact as [`1.2.3-rc.86`](#v-1-2-3-rc-86)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.2.3](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.3.tgz)

### Release notes

## What's Changed
* [G2P-5697](https://openg2p.atlassian.net/browse/G2P-5697) Implement notification system using openg2p-notifcation for AWE events and add helm configs by @tahzeer in https://github.com/OpenG2P/awe/pull/37


**Full Changelog**: https://github.com/OpenG2P/awe/compare/1.2.2...1.2.3

### Summary

- Notification system: implemented using openg2p-notification for AWE.

### Changes

- [G2P-5697](https://openg2p.atlassian.net/browse/G2P-5697) Implement notification system using openg2p-notifcation for AWE ([`1bd3ee0`](https://github.com/OpenG2P/awe/commit/1bd3ee09cb3c072c019f75fc1b0ff62884a4d571))

<a id="v-1-2-2"></a>

## awe 1.2.2 — 2026-09-02

<!-- build:1.2.2 revision:792e93dfe38eba671dbe09a83c533826a4afebea ts:1788339916 -->

_commit `792e93d` · changes since release 1.2.1_

**Same artifact as [`1.2.2-rc.84`](#v-1-2-2-rc-84)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.2.2](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.2.tgz)

### Release notes

## What's Changed
* Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_t… by @mkumar-02 in https://github.com/OpenG2P/awe/pull/30

## New Contributors
* @mkumar-02 made their first contribution in https://github.com/OpenG2P/awe/pull/30

**Full Changelog**: https://github.com/OpenG2P/awe/compare/1.2.1...1.2.2

### Summary

- Database enhancement: updated PostgreSQL to version 1.2.2 and added the 'pg_trgm' extension for improved text search capabilities.

### Changes

- Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_trgm' ([`844ea35`](https://github.com/OpenG2P/awe/commit/844ea355e21cf94fc09bcc24001d20ec8c515317))

<a id="v-1-2-1"></a>

## awe 1.2.1 — 2026-09-01

<!-- build:1.2.1 revision:b76e63a471f0aeb690216a5337f47f7783dcc39c ts:1788259714 -->

_commit `b76e63a` · changes since release 1.2.0_

**Same artifact as [`1.2.1-rc.82`](#v-1-2-1-rc-82)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.2.1](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.1.tgz)

### Release notes

Updated docker image tag in helm chart values to 1.2.1.

### Summary

- Dependency update: upgraded image tags to version 1.2.1 for improved performance and security.

### Changes

- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))

<a id="v-1-2-0"></a>

## awe 1.2.0 — 2026-09-01

<!-- build:1.2.0 revision:623beec073a3e405066c53e7d2f5c6193a75dad4 ts:1788256395 -->

_commit `623beec` · changes since release 1.1.0_

**Same artifact as [`1.2.0-rc.81`](#v-1-2-0-rc-81)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-awe 1.2.0](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.0.tgz)

### Release notes

## What's Changed
* Enhance indexing for ApprovalTask and ApprovalDecision models by @vin0dkhichar in https://github.com/OpenG2P/awe/pull/28


**Full Changelog**: https://github.com/OpenG2P/awe/compare/1.1.0...1.2.0

### Summary

- **Major:** Migration to GitLab for repository management; GitHub repository is now read-only with build/publish disabled.
- Keycloak integration: updated to version 1.2.0, with new location and pinned version for stability; added configurable SSL verification for HTTP calls.
- Enhancements to token management: support for multiple token issuers to resolve 'Invalid issuer' errors, improving compatibility with public Keycloak hostname.
- New features: added IAM registration Job and ConfigMap for AWE admin SPA, and introduced an option to view policies.
- Improved data handling: enhanced indexing for ApprovalTask and ApprovalDecision models to optimize performance.

### Changes

- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))
- Enhance indexing for ApprovalTask and ApprovalDecision models ([`a4fb948`](https://github.com/OpenG2P/awe/commit/a4fb948280d2c45c005ea94ef2cc51479708f82e))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Pin keycloak-init to a version published on GitHub ([`5ce7e7e`](https://github.com/OpenG2P/awe/commit/5ce7e7e1cb1d3cf15b486bc3789b2ed38b77356c))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`c3759d1`](https://github.com/OpenG2P/awe/commit/c3759d17ae2b704ee6ed27a62b2bc05a5fb69007))
- Keycloak-init new location and version updated. ([`28b16cc`](https://github.com/OpenG2P/awe/commit/28b16ccd573c6a9b5d21831f23d999db48f7b8a0))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add IAM registration Job and ConfigMap for AWE admin SPA ([`3131c68`](https://github.com/OpenG2P/awe/commit/3131c6856f5e5273639fd96f0599a4df8f0fd9bc))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on awe ([`4037431`](https://github.com/OpenG2P/awe/commit/4037431fe9cd5d824c3cf04ff513e4ea4a1de2f7))
- [G2P-5521](https://openg2p.atlassian.net/browse/G2P-5521) Option to view policy added. ([`dce3f9c`](https://github.com/OpenG2P/awe/commit/dce3f9c036b3dbf8d4a1ad4f81fa2ccd0e7aafc5))
- [G2P-5498](https://openg2p.atlassian.net/browse/G2P-5498) Add configurable SSL verification for Keycloak HTTP calls ([`b75612d`](https://github.com/OpenG2P/awe/commit/b75612d89ce98e5b4e9501b4cfb84d2222406264))
- [G2P-5378](https://openg2p.atlassian.net/browse/G2P-5378) AWE: accept multiple token issuers (issuer + additional_issuers) so tokens minted via the public Keycloak hostname validate alongside in-cluster ones; fixes 'Invalid issuer' on registry-forwarded user tokens ([`201996b`](https://github.com/OpenG2P/awe/commit/201996b6919f3e74def2b6bac25cf5306c5f2e3c))
- Moved to GitLab: openg2p/awe (read-only; build/publish disabled) ([`1f4f542`](https://github.com/OpenG2P/awe/commit/1f4f54287f09724901502f689642ef042331717c))

<a id="v-1-1-0"></a>

## awe 1.1.0 — 2026-07-17

<!-- build:1.1.0 revision:eb178cd ts:1784246400 -->

_commit `eb178cd` · changes since release v1.0.0_

**Chart:** [openg2p-awe 1.1.0](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.1.0.tgz)

### Summary

- Breaking Change: CI has been switched from GitHub Actions to GitLab CI, impacting the build and publish process.
- New Feature: Added Keycloak user management endpoints and integrated UI in the application.
- New Feature: Introduced `assignee_name` field to the ApprovalTask model and updated related logic.
- Dependency Update: Version numbers have been updated in Chart.yaml, pyproject.toml, package.json, and package-lock.json.
- Chore: Auto-generated OpenAPI specification to improve API documentation.

### Changes

- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`eb178cd`](https://gitlab.com/openg2p/awe/-/commit/eb178cd8dfdd9b5a4b18f36615664b48a69e0f5f))
- chore: auto-generate OpenAPI spec [skip ci] ([`11235c6`](https://gitlab.com/openg2p/awe/-/commit/11235c6c39a50bc3f3f38dbbaa90e69447bd204e))
- fix(ci): use PEP 440-valid version placeholder in pyproject.toml ([`b786573`](https://gitlab.com/openg2p/awe/-/commit/b786573f57d08750e265e81c5006f9e8291ff3f3))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335)  New CI implemented. ([`308c276`](https://gitlab.com/openg2p/awe/-/commit/308c276ff851945a4cf108085631aae9f53e6c83))
- Update version to develop in Chart.yaml and pyproject.toml ([`c5dd71c`](https://gitlab.com/openg2p/awe/-/commit/c5dd71cded22fbe00df5be33d2c61b9a94c78da9))
- Update version to develop in package.json and package-lock.json ([`8d5e562`](https://gitlab.com/openg2p/awe/-/commit/8d5e5622942140f5a4d049f71b4e9cbb7ad634c4))
- Versions updated ([`77d4013`](https://gitlab.com/openg2p/awe/-/commit/77d4013a147aee60c6351a887d66740c83b24e09))
- chore: auto-generate OpenAPI spec [skip ci] ([`2208256`](https://gitlab.com/openg2p/awe/-/commit/2208256f50113df1f707385651ec6857adb9485c))
- [G2P-5232](https://openg2p.atlassian.net/browse/G2P-5232) Add assignee_name field to ApprovalTask model and update related logic ([`04cda7b`](https://gitlab.com/openg2p/awe/-/commit/04cda7b97caa0c682d3245c86966d1bf219762b8))
- [G2P-5147](https://openg2p.atlassian.net/browse/G2P-5147) Add Keycloak user management endpoints and UI integration in awe ([`169c313`](https://gitlab.com/openg2p/awe/-/commit/169c3137d97f6dd2598e7e3985ee9f1ba2bf1abe))

# Release candidates

<a id="v-1-3-0-rc-104"></a>

## awe 1.3.0-rc.104 — 2026-11-17

_commit `9ba51e2` · changes since 0.0.0-develop.104_
<!-- build:1.3.0-rc.104 revision:9ba51e23514b394a9c969c6f704280f2deeee3ec ts:1794900959 -->

**Chart:** [openg2p-awe 1.3.0-rc.104](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.3.0-rc.104.tgz)

### Changes

_No new commits since 0.0.0-develop.104._

<a id="v-1-2-4-rc-88"></a>

## awe 1.2.4-rc.88 — 2026-11-17

_commit `06e7abd` · changes since 0.0.0-develop.80_
<!-- build:1.2.4-rc.88 revision:06e7abd4ac03f77510b801b808fcdb6fd31ed15e ts:1794911818 -->

**Chart:** [openg2p-awe 1.2.4-rc.88](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.4-rc.88.tgz)

### Summary

- Dependency updates: AWE and AWE UI images upgraded to versions 1.2.4, 1.2.2, and 1.2.1; PostgreSQL extension 'pg_trgm' added; keycloak-init version bumped to 1.2.0.
- New feature: implemented a notification system using openg2p-notification for AWE.

### Changes

- Update image tags for AWE and AWE UI to version 1.2.4 ([`211933b`](https://github.com/OpenG2P/awe/commit/211933b9fda07698e20cb11060ad67c0237dd766))
- [G2P-5697](https://openg2p.atlassian.net/browse/G2P-5697) Implement notification system using openg2p-notifcation for AWE ([`1bd3ee0`](https://github.com/OpenG2P/awe/commit/1bd3ee09cb3c072c019f75fc1b0ff62884a4d571))
- Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_trgm' ([`844ea35`](https://github.com/OpenG2P/awe/commit/844ea355e21cf94fc09bcc24001d20ec8c515317))
- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))
- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-1-2-3-rc-86"></a>

## awe 1.2.3-rc.86 — 2026-10-05

_commit `2cf70b9` · changes since 0.0.0-develop.80_
<!-- build:1.2.3-rc.86 revision:2cf70b9d2b55cad8a66b616f58a80eeabe4921f7 ts:1791179557 -->

**Chart:** [openg2p-awe 1.2.3-rc.86](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.3-rc.86.tgz)

### Summary

- Notification system: implemented using openg2p-notification for AWE.
- Dependency updates: image tags updated to version 1.2.2, added PostgreSQL extension 'pg_trgm', and bumped keycloak-init version to 1.2.0.

### Changes

- [G2P-5697](https://openg2p.atlassian.net/browse/G2P-5697) Implement notification system using openg2p-notifcation for AWE ([`1bd3ee0`](https://github.com/OpenG2P/awe/commit/1bd3ee09cb3c072c019f75fc1b0ff62884a4d571))
- Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_trgm' ([`844ea35`](https://github.com/OpenG2P/awe/commit/844ea355e21cf94fc09bcc24001d20ec8c515317))
- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))
- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-1-2-2-rc-84"></a>

## awe 1.2.2-rc.84 — 2026-09-02

_commit `792e93d` · changes since 0.0.0-develop.80_
<!-- build:1.2.2-rc.84 revision:792e93dfe38eba671dbe09a83c533826a4afebea ts:1788339916 -->

**Chart:** [openg2p-awe 1.2.2-rc.84](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.2-rc.84.tgz)

### Summary

- Dependency updates: upgraded image tags to versions 1.2.2 and 1.2.1, and bumped keycloak-init to version 1.2.0. 
- Database enhancement: added PostgreSQL extension 'pg_trgm' for improved text search capabilities.

### Changes

- Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_trgm' ([`844ea35`](https://github.com/OpenG2P/awe/commit/844ea355e21cf94fc09bcc24001d20ec8c515317))
- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))
- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-1-2-1-rc-82"></a>

## awe 1.2.1-rc.82 — 2026-09-01

_commit `b76e63a` · changes since 0.0.0-develop.80_
<!-- build:1.2.1-rc.82 revision:b76e63a471f0aeb690216a5337f47f7783dcc39c ts:1788259714 -->

**Chart:** [openg2p-awe 1.2.1-rc.82](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.1-rc.82.tgz)

### Summary

- Dependency updates: updated image tags to version 1.2.1 and bumped keycloak-init version to 1.2.0.

### Changes

- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))
- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-1-2-0-rc-81"></a>

## awe 1.2.0-rc.81 — 2026-09-01

_commit `623beec` · changes since 1.2.0-rc.80_
<!-- build:1.2.0-rc.81 revision:623beec073a3e405066c53e7d2f5c6193a75dad4 ts:1788256395 -->

**Chart:** [openg2p-awe 1.2.0-rc.81](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.0-rc.81.tgz)

### Changes

- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-1-2-0-rc-80"></a>

## awe 1.2.0-rc.80 — 2026-09-01

_commit `fb0c1f2` · changes since 0.0.0-develop.80_
<!-- build:1.2.0-rc.80 revision:fb0c1f298729a8fc60ec5557200429439f8db638 ts:1788256034 -->

**Chart:** [openg2p-awe 1.2.0-rc.80](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.2.0-rc.80.tgz)

### Changes

_No new commits since 0.0.0-develop.80._

<a id="v-1-1-1-rc-69"></a>

## awe 1.1.1-rc.69 — 2026-08-28

_commit `27c7f19` · changes since 1.1.0_
<!-- build:1.1.1-rc.69 revision:27c7f193d85b09af7f457a0a44fba7386f4085d7 ts:1787914240 -->

**Chart:** [openg2p-awe 1.1.1-rc.69](https://openg2p.github.io/openg2p-helm/openg2p-awe-1.1.1-rc.69.tgz)

### Changes

- Update version to 1.1.0 in Chart.yaml, pyproject.toml, package.json, and package-lock.json ([`e5a25b4`](https://github.com/OpenG2P/awe/commit/e5a25b441a5d04671b55f035b126c0a0c7ab5632))

# Develop builds

<a id="v-0-0-0-develop-113"></a>

## awe — develop 0.0.0-develop.113 (2026-12-28 <span class="time">11:49 UTC</span>)

_commit `c7a5b5b` · changes since 0.0.0-develop.111_
<!-- build:0.0.0-develop.113 revision:c7a5b5b36c2422fdf43ccac53da082005210b33e ts:1798458380 -->

**Chart:** [openg2p-awe 0.0.0-develop.113](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.113.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Remove documentation from the repo; README now only links to the docs site ([`801c632`](https://github.com/OpenG2P/awe/commit/801c6323ea02c72cbcdf0e4c757b11302d4b4bcd))

<a id="v-0-0-0-develop-111"></a>

## awe — develop 0.0.0-develop.111 (2026-12-24 <span class="time">04:01 UTC</span>)

_commit `dc4d45a` · changes since 0.0.0-develop.109_
<!-- build:0.0.0-develop.111 revision:dc4d45a260d19270d34aaa4b285d3d8dfb5c1229 ts:1798084747 -->

**Chart:** [openg2p-awe 0.0.0-develop.111](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.111.tgz)

### Changes

- [G2P-6082](https://openg2p.atlassian.net/browse/G2P-6082) Update client ID references from awe-admin-portal to awe-staff across configuration and scripts ([`1d56381`](https://github.com/OpenG2P/awe/commit/1d5638171b959f83ce70f2ca8651adaf3f9646e3))

<a id="v-0-0-0-develop-109"></a>

## awe — develop 0.0.0-develop.109 (2026-12-13 <span class="time">02:09 UTC</span>)

_commit `934912d` · changes since 0.0.0-develop.108_
<!-- build:0.0.0-develop.109 revision:934912dbd7dae04ce5e91851973b1483228d73f5 ts:1797127630 -->

**Chart:** [openg2p-awe 0.0.0-develop.109](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.109.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin the notification connector 1.0.0 and Keycloak Init 1.3.0 (were develop), for the Agri Stack 1.0.0 release ([`934912d`](https://github.com/OpenG2P/awe/commit/934912dbd7dae04ce5e91851973b1483228d73f5))

<a id="v-0-0-0-develop-108"></a>

## awe — develop 0.0.0-develop.108 (2026-12-13 <span class="time">00:49 UTC</span>)

_commit `5df39a6` · changes since 0.0.0-develop.107_
<!-- build:0.0.0-develop.108 revision:5df39a672175224e809b6ae4cc34b08aaa68125d ts:1796897850 -->

**Chart:** [openg2p-awe 0.0.0-develop.108](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.108.tgz)

### Changes

- chore: auto-generate OpenAPI spec [skip ci] ([`5df39a6`](https://github.com/OpenG2P/awe/commit/5df39a672175224e809b6ae4cc34b08aaa68125d))

<a id="v-0-0-0-develop-107"></a>

## awe — develop 0.0.0-develop.107 (2026-12-10 <span class="time">10:19 UTC</span>)

_commit `67cae0a` · changes since 0.0.0-develop.106_
<!-- build:0.0.0-develop.107 revision:67cae0a141def72321f6c6b56f7edf5eac900fd5 ts:1796897818 -->

**Chart:** [openg2p-awe 0.0.0-develop.107](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.107.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Tasks list and stats take policy_key more than once (one AWE serves several registries; a registry passes its own policies to see only its own tasks), and the tasks list takes task_id to check a task is one of the caller's policies ([`67cae0a`](https://github.com/OpenG2P/awe/commit/67cae0a141def72321f6c6b56f7edf5eac900fd5))

<a id="v-0-0-0-develop-106"></a>

## awe — develop 0.0.0-develop.106 (2026-12-10 <span class="time">08:07 UTC</span>)

_commit `36aeef5` · changes since 0.0.0-develop.105_
<!-- build:0.0.0-develop.106 revision:36aeef5cb482859aada90dd7d6a682da2e1acc19 ts:1796889318 -->

**Chart:** [openg2p-awe 0.0.0-develop.106](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.106.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 (was 1.2.0) ([`36aeef5`](https://github.com/OpenG2P/awe/commit/36aeef5cb482859aada90dd7d6a682da2e1acc19))

<a id="v-0-0-0-develop-105"></a>

## awe — develop 0.0.0-develop.105 (2026-11-30)

_commit `cf5689e` · changes since 0.0.0-develop.104_
<!-- build:0.0.0-develop.105 revision:cf5689e2b8e474a0d07e66b262d5864b30034f2d ts:1796058152 -->

**Chart:** [openg2p-awe 0.0.0-develop.105](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.105.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`cf5689e`](https://github.com/OpenG2P/awe/commit/cf5689e2b8e474a0d07e66b262d5864b30034f2d))

<a id="v-0-0-0-develop-104"></a>

## awe — develop 0.0.0-develop.104 (2026-11-17)

_commit `9ba51e2` · changes since 0.0.0-develop.95_
<!-- build:0.0.0-develop.104 revision:9ba51e23514b394a9c969c6f704280f2deeee3ec ts:1794900959 -->

**Chart:** [openg2p-awe 0.0.0-develop.104](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.104.tgz)

### Summary

- **Major:** Implemented a notification system using `openg2p-notification` for AWE, enhancing communication features.
- Updated dependencies: bumped `keycloak-init` to version 1.2.0 and PostgreSQL image tags to version 1.2.2, adding the `pg_trgm` extension.
- Auto-generated OpenAPI specification to improve API documentation and integration.

### Changes

- chore: auto-generate OpenAPI spec [skip ci] ([`1bc907a`](https://github.com/OpenG2P/awe/commit/1bc907a8dece8762cc12925bd7bec0bc9f9624bd))
- [G2P-5697](https://openg2p.atlassian.net/browse/G2P-5697) Implement notification system using openg2p-notifcation for AWE ([`1bd3ee0`](https://github.com/OpenG2P/awe/commit/1bd3ee09cb3c072c019f75fc1b0ff62884a4d571))
- Update image tags to version 1.2.2 and add PostgreSQL extension 'pg_trgm' ([`844ea35`](https://github.com/OpenG2P/awe/commit/844ea355e21cf94fc09bcc24001d20ec8c515317))
- Update image tags to version 1.2.1 ([`b76e63a`](https://github.com/OpenG2P/awe/commit/b76e63a471f0aeb690216a5337f47f7783dcc39c))
- Bump keycloak-init version to 1.2.0 ([`623beec`](https://github.com/OpenG2P/awe/commit/623beec073a3e405066c53e7d2f5c6193a75dad4))

<a id="v-0-0-0-develop-95"></a>

## awe — develop 0.0.0-develop.95 (2026-11-04)

_commit `968ae6e` · changes since 0.0.0-develop.92_
<!-- build:0.0.0-develop.95 revision:968ae6e2cb16f990ebfb1f8ecfb26ea75cc46944 ts:1793780326 -->

**Chart:** [openg2p-awe 0.0.0-develop.95](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.95.tgz)

### Summary

- Search enhancement: improved functionality by trimming whitespace in search text for better query accuracy.
- Task management: updated task retrieval queries to include a status filter for open tasks, streamlining task tracking. 
- Code maintenance: minor adjustments across 6 files with a total of 33 insertions and 18 deletions, including updates to tests.

### Changes

- [G2P-5720](https://openg2p.atlassian.net/browse/G2P-5720) Update task retrieval queries to include status filter for open tasks ([`4f69b79`](https://github.com/OpenG2P/awe/commit/4f69b7943aae91d34556ebc2a9b487ed64a92e48))
- Improve search functionality by trimming whitespace in search text ([`a5ae79c`](https://github.com/OpenG2P/awe/commit/a5ae79c9347634b4c226e2743db7d92c9cf234f3))

<a id="v-0-0-0-develop-92"></a>

## awe — develop 0.0.0-develop.92 (2026-10-05)

_commit `f0e55a1` · changes since 0.0.0-develop.90_
<!-- build:0.0.0-develop.92 revision:f0e55a1bb8af7baf058f13e724119fafb6a12475 ts:1791194839 -->

**Chart:** [openg2p-awe 0.0.0-develop.92](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.92.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Helm: iamRegister.runAsHook (default true); false renders the IAM registration Job and payload ConfigMap as regular resources, for umbrella charts where hooks are chained or skipped ([`717065c`](https://github.com/OpenG2P/awe/commit/717065c805858329a4216eb6ed34addcf249f045))

<a id="v-0-0-0-develop-90"></a>

## awe — develop 0.0.0-develop.90 (2026-09-03)

_commit `656ae20` · changes since 0.0.0-develop.87_
<!-- build:0.0.0-develop.90 revision:656ae20874bbbb725aea78d009c38b8cdeb0aad3 ts:1788431597 -->

**Chart:** [openg2p-awe 0.0.0-develop.90](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.90.tgz)

### Summary

- **Major:** Switched application server from Uvicorn to Gunicorn, necessitating updates to related environment variables.
- Auto-generated OpenAPI specification to enhance API documentation.
- Updated dependency manifests in `pyproject.toml` to reflect changes in project dependencies.
- Adjusted Docker configuration to align with the new application server setup.

### Changes

- [G2P-5646](https://openg2p.atlassian.net/browse/G2P-5646) Switch from Uvicorn to Gunicorn as the application server and update related environment variables ([`4923e14`](https://github.com/OpenG2P/awe/commit/4923e1462c4900051ae6da16fcb4737791af9ad8))
- chore: auto-generate OpenAPI spec [skip ci] ([`19e556c`](https://github.com/OpenG2P/awe/commit/19e556c70075c1d4338ac637bc24936f14f1826e))

<a id="v-0-0-0-develop-87"></a>

## awe — develop 0.0.0-develop.87 (2026-09-02)

_commit `b011e38` · changes since 0.0.0-develop.81_
<!-- build:0.0.0-develop.87 revision:b011e38da401fe7be0b797a474a26db7fa9dc8b6 ts:1788325443 -->

**Chart:** [openg2p-awe 0.0.0-develop.87](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.87.tgz)

### Summary

- Performance optimization: increased UVICORN workers for better concurrency, adjusted database connection pool settings, and enhanced query performance with caching.
- Database schema improvements: simplified search_path, restored pg_trgm GIN index on approval_task search_text, and fixed AWE startup issues related to empty search_path.

### Changes

- Increase UVICORN workers to improve concurrency and adjust database connection pool settings for optimized performance ([`072e943`](https://github.com/OpenG2P/awe/commit/072e94325f467231b42b21b3b99e54d62f882f86))
- Refactor database schema setup: simplify search_path and enhance public schema privileges ([`b70bf5f`](https://github.com/OpenG2P/awe/commit/b70bf5feb853efa4968259a505dac9da4b56fa91))
- Restore pg_trgm GIN index on approval_task search_text. ([`96fa26f`](https://github.com/OpenG2P/awe/commit/96fa26fa37be77a425c70751c124fe2f0892d0c6))
- Fix AWE startup when the Postgres role has an empty search_path. ([`b8ca14d`](https://github.com/OpenG2P/awe/commit/b8ca14d80092971c98b48a47c30b26c6f935a2d5))
- Enhance database connection pooling and optimize query performance with caching ([`155463b`](https://github.com/OpenG2P/awe/commit/155463b2e0b7bdfe4eb0fe5a555efafc835071f2))

<a id="v-0-0-0-develop-81"></a>

## awe — develop 0.0.0-develop.81 (2026-09-01)

_commit `5f393eb` · changes since 0.0.0-develop.80_
<!-- build:0.0.0-develop.81 revision:5f393eb0e64c3ae444ce4c0a5de42f32277f698f ts:1788256326 -->

**Chart:** [openg2p-awe 0.0.0-develop.81](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.81.tgz)

### Changes

- updated fastapi-common to 1.2.0 ([`5f393eb`](https://github.com/OpenG2P/awe/commit/5f393eb0e64c3ae444ce4c0a5de42f32277f698f))

<a id="v-0-0-0-develop-80"></a>

## awe — develop 0.0.0-develop.80 (2026-09-01)

_commit `fb0c1f2` · changes since 0.0.0-develop.78_
<!-- build:0.0.0-develop.80 revision:fb0c1f298729a8fc60ec5557200429439f8db638 ts:1788256034 -->

**Chart:** [openg2p-awe 0.0.0-develop.80](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.80.tgz)

### Changes

- Enhance indexing for ApprovalTask and ApprovalDecision models ([`a4fb948`](https://github.com/OpenG2P/awe/commit/a4fb948280d2c45c005ea94ef2cc51479708f82e))

<a id="v-0-0-0-develop-78"></a>

## awe — develop 0.0.0-develop.78 (2026-08-28)

_commit `5ce7e7e` · changes since 1.1.0_
<!-- build:0.0.0-develop.78 revision:5ce7e7e1cb1d3cf15b486bc3789b2ed38b77356c ts:1787885128 -->

**Chart:** [openg2p-awe 0.0.0-develop.78](https://openg2p.github.io/openg2p-helm/openg2p-awe-0.0.0-develop.78.tgz)

### Summary

- **Major:** Migration to GitLab for repository management; GitHub repository is now read-only with build/publish disabled.
- Keycloak updates: pinned `keycloak-init` to a specific version, updated its location, and added configurable SSL verification for HTTP calls.
- New features: introduced IAM registration Job and ConfigMap for AWE admin SPA, and added an option to view policies.
- Token handling improvements: enabled support for multiple token issuers to resolve 'Invalid issuer' errors for user tokens. 
- Platform service adjustments: applied changes related to the platform-service group for AWE.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Pin keycloak-init to a version published on GitHub ([`5ce7e7e`](https://github.com/OpenG2P/awe/commit/5ce7e7e1cb1d3cf15b486bc3789b2ed38b77356c))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`c3759d1`](https://github.com/OpenG2P/awe/commit/c3759d17ae2b704ee6ed27a62b2bc05a5fb69007))
- Keycloak-init new location and version updated. ([`28b16cc`](https://github.com/OpenG2P/awe/commit/28b16ccd573c6a9b5d21831f23d999db48f7b8a0))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add IAM registration Job and ConfigMap for AWE admin SPA ([`3131c68`](https://github.com/OpenG2P/awe/commit/3131c6856f5e5273639fd96f0599a4df8f0fd9bc))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on awe ([`4037431`](https://github.com/OpenG2P/awe/commit/4037431fe9cd5d824c3cf04ff513e4ea4a1de2f7))
- [G2P-5521](https://openg2p.atlassian.net/browse/G2P-5521) Option to view policy added. ([`dce3f9c`](https://github.com/OpenG2P/awe/commit/dce3f9c036b3dbf8d4a1ad4f81fa2ccd0e7aafc5))
- [G2P-5498](https://openg2p.atlassian.net/browse/G2P-5498) Add configurable SSL verification for Keycloak HTTP calls ([`b75612d`](https://github.com/OpenG2P/awe/commit/b75612d89ce98e5b4e9501b4cfb84d2222406264))
- [G2P-5378](https://openg2p.atlassian.net/browse/G2P-5378) AWE: accept multiple token issuers (issuer + additional_issuers) so tokens minted via the public Keycloak hostname validate alongside in-cluster ones; fixes 'Invalid issuer' on registry-forwarded user tokens ([`201996b`](https://github.com/OpenG2P/awe/commit/201996b6919f3e74def2b6bac25cf5306c5f2e3c))
- Moved to GitLab: openg2p/awe (read-only; build/publish disabled) ([`1f4f542`](https://github.com/OpenG2P/awe/commit/1f4f54287f09724901502f689642ef042331717c))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
