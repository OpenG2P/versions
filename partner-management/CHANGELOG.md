# partner-management

_Published automatically._

**Repository:** [github.com/OpenG2P/partner-management](https://github.com/OpenG2P/partner-management) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.1.0`](#v-1-1-0) | 2026-12-13 <span class="time">02:15</span> | release |  |
| [`0.0.0-develop.63`](#v-0-0-0-develop-63) | 2026-12-13 <span class="time">02:08</span> | develop |  |
| [`0.0.0-develop.62`](#v-0-0-0-develop-62) | 2026-12-10 <span class="time">08:15</span> | develop |  |
| [`0.0.0-develop.60`](#v-0-0-0-develop-60) | 2026-12-10 <span class="time">06:37</span> | develop |  |
| [`0.0.0-develop.47`](#v-0-0-0-develop-47) | 2026-12-09 | develop |  |
| [`0.0.0-develop.46`](#v-0-0-0-develop-46) | 2026-12-07 | develop |  |
| [`0.0.0-develop.45`](#v-0-0-0-develop-45) | 2026-12-01 | develop |  |
| [`0.0.0-develop.44`](#v-0-0-0-develop-44) | 2026-12-01 | develop |  |
| [`0.0.0-develop.43`](#v-0-0-0-develop-43) | 2026-11-30 | develop |  |
| [`0.0.0-develop.42`](#v-0-0-0-develop-42) | 2026-11-30 | develop |  |
| [`0.0.0-develop.41`](#v-0-0-0-develop-41) | 2026-11-27 | develop |  |
| [`0.0.0-develop.40`](#v-0-0-0-develop-40) | 2026-11-19 | develop |  |
| [`0.0.0-develop.38`](#v-0-0-0-develop-38) | 2026-11-14 | develop |  |
| [`0.0.0-develop.37`](#v-0-0-0-develop-37) | 2026-11-10 | develop |  |
| [`0.0.0-develop.36`](#v-0-0-0-develop-36) | 2026-11-06 | develop |  |
| [`0.0.0-develop.35`](#v-0-0-0-develop-35) | 2026-11-02 | develop |  |
| [`0.0.0-develop.33`](#v-0-0-0-develop-33) | 2026-10-28 | develop |  |
| [`0.0.0-develop.32`](#v-0-0-0-develop-32) | 2026-10-21 | develop |  |
| [`0.0.0-develop.31`](#v-0-0-0-develop-31) | 2026-10-21 | develop |  |
| [`0.0.0-develop.30`](#v-0-0-0-develop-30) | 2026-10-21 | develop |  |
| [`0.0.0-develop.29`](#v-0-0-0-develop-29) | 2026-10-05 | develop |  |
| [`1.0.3`](#v-1-0-3) | 2026-11-18 | release |  |
| [`1.0.3-rc.33`](#v-1-0-3-rc-33) | 2026-09-04 | release candidate |  |
| [`1.0.3-rc.30`](#v-1-0-3-rc-30) | 2026-09-04 | release candidate |  |
| [`1.0.2`](#v-1-0-2) | 2026-09-01 | release |  |
| [`1.0.2-rc.28`](#v-1-0-2-rc-28) | 2026-09-01 | release candidate |  |
| [`1.0.1`](#v-1-0-1) | 2026-09-01 | release |  |
| [`1.0.1-rc.26`](#v-1-0-1-rc-26) | 2026-09-01 | release candidate |  |
| [`1.0.0`](#v-1-0-0) | 2026-09-01 | release |  |
| [`1.0.0-rc.25`](#v-1-0-0-rc-25) | 2026-09-01 | release candidate |  |
| [`1.0.0-rc.24`](#v-1-0-0-rc-24) | 2026-09-01 | release candidate |  |

# Releases

<a id="v-1-1-0"></a>

## partner-management 1.1.0 — 2026-12-13 <span class="time">02:15 UTC</span>

<!-- build:1.1.0 revision:59ed0264b6eb71c654c79d054b23e8ac01a9b3a3 ts:1797127536 -->

_commit `59ed026` · changes since release 1.0.3_

**Same artifact as [`0.0.0-develop.63`](#v-0-0-0-develop-63)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [partner-management 1.1.0](https://openg2p.github.io/openg2p-helm/partner-management-1.1.0.tgz)

### Release notes

Partner Management 1.1.0 (Agri Stack 1.0.0)

Partner access policies, versioned per partner and data controller, granting data scopes or use cases (one policy per use case, keyed by use_case); catalogue sources for the policy form; allow_partner_consents and allow_assisted_confirmation; partner keys read from the partner's JWKS URL when needed. Staff UI: Partners first, Approvals, selects for fixed values. Staff API hostname partner-management-staff-api. Pinned: FastAPI Common 1.4.0, Keycloak Init 1.3.0.

### Summary

- **Major:** Policy management overhaul: introduction of per-use-case policies, allowing assisted confirmation by default, and a new structure for partner access policies with versioning and data scope management.
- Keycloak and FastAPI updates: pinned Keycloak Init to 1.3.0 and FastAPI Common to 1.4.0, ensuring compatibility and stability for the Agri Stack release.
- UI enhancements: streamlined Partner Management interface with renamed elements and improved navigation, including a new button for onboarding partners and reduced image sizes for compliance with chart limits.
- Security improvements: updated dependencies to address open security advisories and ensured that partner keys are read from JWKS URLs with caching mechanisms for resilience.
- Refactoring and session management: PolicyService refactored to utilize asynchronous session management, enhancing performance and reliability.
- Testing and validation: expanded test coverage for new policies and UI components, ensuring robustness in the partner management workflows.
- Metadata API enhancements: introduced new endpoints for fixed-value fields in the staff UI, improving data validation and user experience.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop); version 1.1.0, for the Agri Stack 1.0.0 release ([`59ed026`](https://github.com/OpenG2P/partner-management/commit/59ed0264b6eb71c654c79d054b23e8ac01a9b3a3))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 ([`5c80d80`](https://github.com/OpenG2P/partner-management/commit/5c80d8066e86ca505ca3fbc8afa812d7673c06a2))
- Refactor PolicyService to use get_async_session_maker for session management ([`7abd069`](https://github.com/OpenG2P/partner-management/commit/7abd069d579c3ff266149ae270aaac49e4bd1e4a))
- Update FASTAPI_COMMON_REF to 'develop' in workflows and Dockerfiles ([`a5f75cc`](https://github.com/OpenG2P/partner-management/commit/a5f75cc1b091666725e06792b181c2a31b3fbc56))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Catalogue Sources: registries serve their data scope list without a signature; only an older registry needs its unsigned read switched on ([`fd3ca01`](https://github.com/OpenG2P/partner-management/commit/fd3ca01ffca5f5971e26fe791205a5282a55615b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Management: example Composite JWKS URL at agri-composite-partner-api ([`3e8ea41`](https://github.com/OpenG2P/partner-management/commit/3e8ea410bc17910fe3c0979f4d540bdecae3f490))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff API hostname partner-management-staff-api (was partner-management-staff-portal-api) ([`577d1c7`](https://github.com/OpenG2P/partner-management/commit/577d1c7fe5602a8bc9ca3530b9cb1536e134bcf1))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description), crop_year and season details moved to the parameters; Partner Consent Portal in the Composite's API texts ([`d5aa5ae`](https://github.com/OpenG2P/partner-management/commit/d5aa5aedefc23868752b3ac783e02249d022015f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`3d06911`](https://github.com/OpenG2P/partner-management/commit/3d06911fa0240b7d30b4c4f77bd78ff30561f04c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Use-case policies: assisted confirmation on by default for new policies; clearer help for partner-signed consents; tests ([`6068f57`](https://github.com/OpenG2P/partner-management/commit/6068f577a145fbe19932af1c5a7a997fc6f369d4))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Use-case catalogue source example: http://composite-api (the Composite's release is now composite) ([`b92fad3`](https://github.com/OpenG2P/partner-management/commit/b92fad309ab0c84b36a708605c5e3ef23849db92))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy: allow_assisted_confirmation (scope and use-case policies): column, schema, tests, "May collect consents by assisted confirmation" in the policy form ([`6b27013`](https://github.com/OpenG2P/partner-management/commit/6b270133d40ecb4af26e44f80717db1f72e73691))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM UI: Partners first, Requests renamed Approvals, Onboard partner a button on Partners instead of a menu item, home is Partners ([`4209fb8`](https://github.com/OpenG2P/partner-management/commit/4209fb84c4a63f8fcf0160362c07525b88b4f82f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: use-case policies take no allowed_purposes (refused on requests, cleared on existing rows, served as []); UI drops purposes for use cases ([`33dd782`](https://github.com/OpenG2P/partner-management/commit/33dd7822e3b8333cf52f644821a3568a9f448312))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM UI: use-case policy asks only for the use case (and signing algorithm); purposes, ID types and other limits folded under "Optional limits" ([`3ef9b31`](https://github.com/OpenG2P/partner-management/commit/3ef9b31e363e302827c282e67550e603f9aac7f7))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Dockerfiles build fastapi-common develop by default, as CI does ([`32d27cc`](https://github.com/OpenG2P/partner-management/commit/32d27cc6167c36992597ede81eb08ac05c661ae3))
- Keycloak init bumped up. ([`71bef19`](https://github.com/OpenG2P/partner-management/commit/71bef1920e60fe4197deeba65877cad4ab1703a6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: partner keys read from its JWKS URL when needed (keys_from_jwks_url; cached, last good kept while the URL fails); bootstrapPartners onboarded and approved at startup (actor bootstrap, no policy); UI checkbox and labels; tests ([`3094b70`](https://github.com/OpenG2P/partner-management/commit/3094b7082557e5d4015595c2640b4f5e1f33439c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy field allow_partner_consents (default false): model/migration, PolicyInput/PolicyOut, UI checkbox and summaries, tests ([`b17b200`](https://github.com/OpenG2P/partner-management/commit/b17b200598c7d020861e16927ea8cfdc2e9b9f74))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: one policy per use case (use_case key replaces allowed_use_cases; revoke by key; GET /policies/{partner}?use_case= and no-filter = all; PolicyOut carries the version id); partner page: one row per policy with Edit/Revoke, Add policy ([`c7f6952`](https://github.com/OpenG2P/partner-management/commit/c7f695203ed3e115c1e79824eaa3d1cd075d5585))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM policy form: catalogue sources (registry scopes, Composite use cases; GET /catalogue; checked on submit, warning when a source is down); purposes and subject ID types from Master Data code lists; signing algorithms pre-filled from partner keys; console: any 401 means log in again ([`9d488cd`](https://github.com/OpenG2P/partner-management/commit/9d488cdf0ecdfa5fa0bd229a70703b1424223793))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner access policies: versioned per (partner, data controller), granting data scopes or use cases (name@major); set via onboarding or policy requests (active partners only); internal GET /policies read API (fail closed, filter required, cached); staff UI and Helm cache setting ([`5c8f747`](https://github.com/OpenG2P/partner-management/commit/5c8f7474ae36cc26abc5af0667e5ac941ee7f6c1))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Helm: iamRegister.runAsHook (default true); false renders the IAM registration Job and payload ConfigMap as regular resources, for umbrella charts where hooks are chained or skipped ([`d298af2`](https://github.com/OpenG2P/partner-management/commit/d298af262e47c4b31a6b5cbc2cff7819f78c3c9a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin sqlalchemy[asyncio] &gt;=2.0,&lt;2.1: SQLAlchemy 2.1 no longer installs greenlet, so the staff and partner APIs crashed on start-up ([`7104730`](https://github.com/OpenG2P/partner-management/commit/71047300897587d87044fdac5ca812a73b8869f8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Selects for fixed-value fields in the staff UI (key algorithm, partner on key update, keys to revoke, status/type filters) fed by a new GET /metadata; API validates the same sets (algorithm, partner_id/kid format, jwks_url, revoke_kids, list filters); stored rows still load; tests ([`84b0ffd`](https://github.com/OpenG2P/partner-management/commit/84b0ffd29cdbb5845ce667583f5338efddfec4c0))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) bump ui dependencies to clear open security advisories ([`f383795`](https://github.com/OpenG2P/partner-management/commit/f383795af4f9fb9a607c5dcc78859be945584706))

<a id="v-1-0-3"></a>

## partner-management 1.0.3 — 2026-11-18

<!-- build:1.0.3 revision:b5232da650841b7db013f24974c2b392e6a74efc ts:1788517115 -->

_commit `b5232da` · changes since release 1.0.2_

**Same artifact as [`1.0.3-rc.33`](#v-1-0-3-rc-33)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [partner-management 1.0.3](https://openg2p.github.io/openg2p-helm/partner-management-1.0.3.tgz)

### Release notes

## What's Changed
* [G2P-5619](https://openg2p.atlassian.net/browse/G2P-5619) Enhance database connection settings and refactor session management by @tahzeer in https://github.com/OpenG2P/partner-management/pull/8
* Update Dockerfiles and versioning for partner management APIs by @tahzeer in https://github.com/OpenG2P/partner-management/pull/9

## New Contributors
* @tahzeer made their first contribution in https://github.com/OpenG2P/partner-management/pull/8

**Full Changelog**: https://github.com/OpenG2P/partner-management/compare/1.0.2...1.0.3

### Summary

- Dependency updates: Bumped FASTAPI_COMMON_REF to version 1.2.1 and updated Dockerfiles for partner management APIs.
- Database improvements: Enhanced connection settings and refactored session management for better performance and reliability.

### Changes

- Bump FASTAPI_COMMON_REF to version 1.2.1 in Dockerfiles and workflows ([`46bfa9f`](https://github.com/OpenG2P/partner-management/commit/46bfa9f7936f822c6bd7393fb2b823ec2b4782c2))
- Update Dockerfiles and versioning for partner management APIs ([`e08aaef`](https://github.com/OpenG2P/partner-management/commit/e08aaefc41716d81418163a1121fd8a414c25c12))
- [G2P-5619](https://openg2p.atlassian.net/browse/G2P-5619) Enhance database connection settings and refactor session management ([`7d58855`](https://github.com/OpenG2P/partner-management/commit/7d58855be1359f07a24ebff488d95144662622c7))

<a id="v-1-0-2"></a>

## partner-management 1.0.2 — 2026-09-01

<!-- build:1.0.2 revision:5be30ebc43a5aacc2a6e14978cdafe7ee1e04f4d ts:1788260833 -->

_commit `5be30eb` · changes since release 1.0.1_

**Same artifact as [`1.0.2-rc.28`](#v-1-0-2-rc-28)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [partner-management 1.0.2](https://openg2p.github.io/openg2p-helm/partner-management-1.0.2.tgz)

### Release notes

## What's Changed
* Update image tags to version 1.0.2 by @mkumar-02 in https://github.com/OpenG2P/partner-management/pull/7

**Full Changelog**: https://github.com/OpenG2P/partner-management/compare/1.0.1...1.0.2

### Summary

- Dependency update: upgraded image tags to version 1.0.2.

### Changes

- Update image tags to version 1.0.2 ([`7d90e45`](https://github.com/OpenG2P/partner-management/commit/7d90e45ade6054f7c4a48d5bb96c0198fedfd957))

<a id="v-1-0-1"></a>

## partner-management 1.0.1 — 2026-09-01

<!-- build:1.0.1 revision:a90fbed5a350bd26c75967896f4d36c2078b475e ts:1788255698 -->

_commit `a90fbed` · changes since release 1.0.0_

**Same artifact as [`1.0.1-rc.26`](#v-1-0-1-rc-26)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [partner-management 1.0.1](https://openg2p.github.io/openg2p-helm/partner-management-1.0.1.tgz)

### Release notes

**Updated**
 - fastapi-commons : 1.2.0

### Summary

- Dependency update: upgraded FastAPI common version to 1.2.0, impacting Docker configurations. 
- Code maintenance: minor adjustments made with 2 insertions and 2 deletions across relevant files.

### Changes

- Update fastapi common version to 1.2.0 ([`a90fbed`](https://github.com/OpenG2P/partner-management/commit/a90fbed5a350bd26c75967896f4d36c2078b475e))

<a id="v-1-0-0"></a>

## partner-management 1.0.0 — 2026-09-01

<!-- build:1.0.0 revision:f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9 ts:1788253407 -->

_commit `f7cb219` · first release_

**Same artifact as [`1.0.0-rc.25`](#v-1-0-0-rc-25)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [partner-management 1.0.0](https://openg2p.github.io/openg2p-helm/partner-management-1.0.0.tgz)

### Release notes

**Full Changelog**: https://github.com/OpenG2P/partner-management/commits/1.0.0

### Summary

- **Major:** Migration to GitLab CI: switched from GitHub Actions to GitLab CI for build and publish processes, with a new `.gitlab-ci.yml` configuration.
- Authentication updates: fixed environment variable prefixes for partner management, ensuring `AUTH_ENABLED` functions correctly; added IAM registration support.
- Keycloak enhancements: updated keycloak-init to version 1.2.0 and adjusted its location; resolved issues with the keycloak-service-account-role job.
- Dependency management: corrected Docker image sources to prevent pulling from Docker Hub; updated references in fastapi-common.
- Testing improvements: implemented automatic test execution from the bridge, with enhancements to workflow scoping and fixes for sanity tests.
- Minor UI adjustments and corrections made to the default audit manager URL; added `questions.yaml` for improved auditing capabilities.

### Changes

- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) fix InvalidImageName in the keycloak-service-account-role job ([`bb96ff2`](https://github.com/OpenG2P/partner-management/commit/bb96ff24d1d64538d361ad065707729a668b214c))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`9c388db`](https://github.com/OpenG2P/partner-management/commit/9c388db10e676a6ee3b31cc139551640266a3d99))
- Fix PM auth env prefix: the chart set COMMON_AUTH_* but Settings overrides env_prefix to partner_manager_, so with extra="allow" the JSON list arrived as an unparsed str and crashed staff-portal-api with a pydantic list_type ValidationError; renamed all four to PARTNER_MANAGER_AUTH_* (verified against the 0.0.0-develop.18 image), which also makes AUTH_ENABLED actually take effect for the first time ([`0afcbb5`](https://github.com/OpenG2P/partner-management/commit/0afcbb54b48a8ad44ba0c59acb758a78b2cbf5e9))
- Keycloak-init new location and version updated. ([`c2462ac`](https://github.com/OpenG2P/partner-management/commit/c2462ac259961f70f599a1903c053e4f6da1bfe5))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update fastapi-common references and partner management authentication configuration ([`72cd04f`](https://github.com/OpenG2P/partner-management/commit/72cd04f3f3909b201835328b3989d4e5fd47cb1c))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add IAM registration support for Partner Management ([`1d35ff5`](https://github.com/OpenG2P/partner-management/commit/1d35ff58c48eff8afeec6b50d0b5b8ad1a47eeb3))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on partner-management ([`914c6a4`](https://github.com/OpenG2P/partner-management/commit/914c6a4a6728253c585b7d61d38375b440c82a8a))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Dockers were being picked from Docker Hub. Corrected. ([`2085c3d`](https://github.com/OpenG2P/partner-management/commit/2085c3d1c815126e7e0e5b153a29513962f71506))
- git commit -am "Repo moved to GitLab; archive notice, remove CI [skip ci]" ([`c6aab45`](https://github.com/OpenG2P/partner-management/commit/c6aab4558779be8bc6f91d5d138fb632f8dda024))
- Minor edit to test build and push pipeline on Gitlab ([`0951fe0`](https://github.com/OpenG2P/partner-management/commit/0951fe0f018011035818ec4b8b9d9a495a5c68e2))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`7cae5ea`](https://github.com/OpenG2P/partner-management/commit/7cae5ead0b6ffba592676467331ee1722894dfd4))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) New CI implemented. ([`5d68968`](https://github.com/OpenG2P/partner-management/commit/5d68968984ff2f37e119e2fce7390719f7c68af4))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Changes for automatic tests running from bridge. ([`c886641`](https://github.com/OpenG2P/partner-management/commit/c886641bc0f826f8b68759c073aeed5bcfda476a))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) fixes related to sanity tests on bridge. ([`bcf3228`](https://github.com/OpenG2P/partner-management/commit/bcf32282bb84e2244c8924243fbe6a8675e8f180))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Workflow scoped better. ([`9b34617`](https://github.com/OpenG2P/partner-management/commit/9b34617ac2560d72c568a7fa1582114d29bf262e))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Minor changes in UI. ([`feffc35`](https://github.com/OpenG2P/partner-management/commit/feffc35fb635425b41de53adbfe8d3f52eb10e42))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Default audit manager URL corrected. ([`4d1afdd`](https://github.com/OpenG2P/partner-management/commit/4d1afdd8cf81c6aa92e6691902d8d026d2149622))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) questions.yaml added. ([`74a4114`](https://github.com/OpenG2P/partner-management/commit/74a41147c1919c9af2582dc8c398a70fc4081932))
-  [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261)  Auditing added. ([`f9ed65b`](https://github.com/OpenG2P/partner-management/commit/f9ed65bcc6b84340a473a8704ac332c8510a98a7))

# Release candidates

<a id="v-1-0-3-rc-33"></a>

## partner-management 1.0.3-rc.33 — 2026-09-04

_commit `b5232da` · changes since 1.0.3-rc.30_
<!-- build:1.0.3-rc.33 revision:b5232da650841b7db013f24974c2b392e6a74efc ts:1788517115 -->

**Chart:** [partner-management 1.0.3-rc.33](https://openg2p.github.io/openg2p-helm/partner-management-1.0.3-rc.33.tgz)

### Summary

- Dependency updates: bumped FASTAPI_COMMON_REF to version 1.2.1 across Dockerfiles and workflows, ensuring compatibility with the latest features and fixes.
- API enhancements: updated Dockerfiles and versioning for partner management APIs to streamline deployment and integration.
- CI/CD improvements: modified workflows to enhance build processes, reflecting changes in Docker configurations and API management.

### Changes

- Bump FASTAPI_COMMON_REF to version 1.2.1 in Dockerfiles and workflows ([`46bfa9f`](https://github.com/OpenG2P/partner-management/commit/46bfa9f7936f822c6bd7393fb2b823ec2b4782c2))
- Update Dockerfiles and versioning for partner management APIs ([`e08aaef`](https://github.com/OpenG2P/partner-management/commit/e08aaefc41716d81418163a1121fd8a414c25c12))

<a id="v-1-0-3-rc-30"></a>

## partner-management 1.0.3-rc.30 — 2026-09-04

_commit `9cd7d4e` · changes since 0.0.0-develop.24_
<!-- build:1.0.3-rc.30 revision:9cd7d4e016bc12d03258564a559abd06c32c0e04 ts:1788507603 -->

**Chart:** [partner-management 1.0.3-rc.30](https://openg2p.github.io/openg2p-helm/partner-management-1.0.3-rc.30.tgz)

### Summary

- Dependency updates: upgraded FastAPI to version 1.2.0 and Keycloak-init to version 1.2.0, ensuring compatibility and access to new features.
- Database enhancements: improved database connection settings and refactored session management for better performance and reliability.
- Image updates: updated image tags to version 1.0.2, aligning with the latest application standards.

### Changes

- [G2P-5619](https://openg2p.atlassian.net/browse/G2P-5619) Enhance database connection settings and refactor session management ([`7d58855`](https://github.com/OpenG2P/partner-management/commit/7d58855be1359f07a24ebff488d95144662622c7))
- Update image tags to version 1.0.2 ([`7d90e45`](https://github.com/OpenG2P/partner-management/commit/7d90e45ade6054f7c4a48d5bb96c0198fedfd957))
- Update fastapi common version to 1.2.0 ([`a90fbed`](https://github.com/OpenG2P/partner-management/commit/a90fbed5a350bd26c75967896f4d36c2078b475e))
- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))

<a id="v-1-0-2-rc-28"></a>

## partner-management 1.0.2-rc.28 — 2026-09-01

_commit `5be30eb` · changes since 0.0.0-develop.24_
<!-- build:1.0.2-rc.28 revision:5be30ebc43a5aacc2a6e14978cdafe7ee1e04f4d ts:1788260833 -->

**Chart:** [partner-management 1.0.2-rc.28](https://openg2p.github.io/openg2p-helm/partner-management-1.0.2-rc.28.tgz)

### Summary

- Dependency updates: upgraded image tags to version 1.0.2, fastapi common to 1.2.0, and keycloak-init to 1.2.0.

### Changes

- Update image tags to version 1.0.2 ([`7d90e45`](https://github.com/OpenG2P/partner-management/commit/7d90e45ade6054f7c4a48d5bb96c0198fedfd957))
- Update fastapi common version to 1.2.0 ([`a90fbed`](https://github.com/OpenG2P/partner-management/commit/a90fbed5a350bd26c75967896f4d36c2078b475e))
- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))

<a id="v-1-0-1-rc-26"></a>

## partner-management 1.0.1-rc.26 — 2026-09-01

_commit `a90fbed` · changes since 0.0.0-develop.24_
<!-- build:1.0.1-rc.26 revision:a90fbed5a350bd26c75967896f4d36c2078b475e ts:1788255698 -->

**Chart:** [partner-management 1.0.1-rc.26](https://openg2p.github.io/openg2p-helm/partner-management-1.0.1-rc.26.tgz)

### Summary

- Dependency updates: upgraded fastapi common to version 1.2.0 and keycloak-init to version 1.2.0.

### Changes

- Update fastapi common version to 1.2.0 ([`a90fbed`](https://github.com/OpenG2P/partner-management/commit/a90fbed5a350bd26c75967896f4d36c2078b475e))
- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))

<a id="v-1-0-0-rc-25"></a>

## partner-management 1.0.0-rc.25 — 2026-09-01

_commit `f7cb219` · changes since 1.0.0-rc.24_
<!-- build:1.0.0-rc.25 revision:f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9 ts:1788253407 -->

**Chart:** [partner-management 1.0.0-rc.25](https://openg2p.github.io/openg2p-helm/partner-management-1.0.0-rc.25.tgz)

### Changes

- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))

<a id="v-1-0-0-rc-24"></a>

## partner-management 1.0.0-rc.24 — 2026-09-01

_commit `bb96ff2` · changes since 0.0.0-develop.24_
<!-- build:1.0.0-rc.24 revision:bb96ff24d1d64538d361ad065707729a668b214c ts:1787913288 -->

**Chart:** [partner-management 1.0.0-rc.24](https://openg2p.github.io/openg2p-helm/partner-management-1.0.0-rc.24.tgz)

### Changes

_No new commits since 0.0.0-develop.24._

# Develop builds

<a id="v-0-0-0-develop-63"></a>

## partner-management — develop 0.0.0-develop.63 (2026-12-13 <span class="time">02:08 UTC</span>)

_commit `59ed026` · changes since 0.0.0-develop.62_
<!-- build:0.0.0-develop.63 revision:59ed0264b6eb71c654c79d054b23e8ac01a9b3a3 ts:1797127536 -->

**Chart:** [partner-management 0.0.0-develop.63](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.63.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop); version 1.1.0, for the Agri Stack 1.0.0 release ([`59ed026`](https://github.com/OpenG2P/partner-management/commit/59ed0264b6eb71c654c79d054b23e8ac01a9b3a3))

<a id="v-0-0-0-develop-62"></a>

## partner-management — develop 0.0.0-develop.62 (2026-12-10 <span class="time">08:15 UTC</span>)

_commit `f275353` · changes since 0.0.0-develop.60_
<!-- build:0.0.0-develop.62 revision:f2753534dde612c801b76d336b9e581a7ee39318 ts:1796889703 -->

**Chart:** [partner-management 0.0.0-develop.62](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.62.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 ([`5c80d80`](https://github.com/OpenG2P/partner-management/commit/5c80d8066e86ca505ca3fbc8afa812d7673c06a2))

<a id="v-0-0-0-develop-60"></a>

## partner-management — develop 0.0.0-develop.60 (2026-12-10 <span class="time">06:37 UTC</span>)

_commit `960d42b` · changes since 0.0.0-develop.47_
<!-- build:0.0.0-develop.60 revision:960d42b8cd4fc886146ddee641f839f95a9cae70 ts:1796884431 -->

**Chart:** [partner-management 0.0.0-develop.60](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.60.tgz)

### Summary

- Refactoring and session management: PolicyService now utilizes `get_async_session_maker` for improved session management, alongside enhanced database connection settings.
- Dependency updates: Bumped `FASTAPI_COMMON_REF` to version 1.2.1 and updated image tags to version 1.0.2, while also updating the `keycloak-init` version to 1.2.0.
- Dockerfile and workflow improvements: Updated Dockerfiles and versioning for partner management APIs to align with the latest dependency changes.

### Changes

- Refactor PolicyService to use get_async_session_maker for session management ([`7abd069`](https://github.com/OpenG2P/partner-management/commit/7abd069d579c3ff266149ae270aaac49e4bd1e4a))
- Update FASTAPI_COMMON_REF to 'develop' in workflows and Dockerfiles ([`a5f75cc`](https://github.com/OpenG2P/partner-management/commit/a5f75cc1b091666725e06792b181c2a31b3fbc56))
- Bump FASTAPI_COMMON_REF to version 1.2.1 in Dockerfiles and workflows ([`46bfa9f`](https://github.com/OpenG2P/partner-management/commit/46bfa9f7936f822c6bd7393fb2b823ec2b4782c2))
- Update Dockerfiles and versioning for partner management APIs ([`e08aaef`](https://github.com/OpenG2P/partner-management/commit/e08aaefc41716d81418163a1121fd8a414c25c12))
- [G2P-5619](https://openg2p.atlassian.net/browse/G2P-5619) Enhance database connection settings and refactor session management ([`7d58855`](https://github.com/OpenG2P/partner-management/commit/7d58855be1359f07a24ebff488d95144662622c7))
- Update image tags to version 1.0.2 ([`7d90e45`](https://github.com/OpenG2P/partner-management/commit/7d90e45ade6054f7c4a48d5bb96c0198fedfd957))
- Update fastapi common version to 1.2.0 ([`a90fbed`](https://github.com/OpenG2P/partner-management/commit/a90fbed5a350bd26c75967896f4d36c2078b475e))
- Update keycloak-init version to 1.2.0 ([`f7cb219`](https://github.com/OpenG2P/partner-management/commit/f7cb2194c4aed70f74e2ff23f7d9e53973fac2e9))

<a id="v-0-0-0-develop-47"></a>

## partner-management — develop 0.0.0-develop.47 (2026-12-09)

_commit `fd3ca01` · changes since 0.0.0-develop.46_
<!-- build:0.0.0-develop.47 revision:fd3ca01ffca5f5971e26fe791205a5282a55615b ts:1796792300 -->

**Chart:** [partner-management 0.0.0-develop.47](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.47.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Catalogue Sources: registries serve their data scope list without a signature; only an older registry needs its unsigned read switched on ([`fd3ca01`](https://github.com/OpenG2P/partner-management/commit/fd3ca01ffca5f5971e26fe791205a5282a55615b))

<a id="v-0-0-0-develop-46"></a>

## partner-management — develop 0.0.0-develop.46 (2026-12-07)

_commit `3e8ea41` · changes since 0.0.0-develop.45_
<!-- build:0.0.0-develop.46 revision:3e8ea410bc17910fe3c0979f4d540bdecae3f490 ts:1796619505 -->

**Chart:** [partner-management 0.0.0-develop.46](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.46.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Management: example Composite JWKS URL at agri-composite-partner-api ([`3e8ea41`](https://github.com/OpenG2P/partner-management/commit/3e8ea410bc17910fe3c0979f4d540bdecae3f490))

<a id="v-0-0-0-develop-45"></a>

## partner-management — develop 0.0.0-develop.45 (2026-12-01)

_commit `577d1c7` · changes since 0.0.0-develop.44_
<!-- build:0.0.0-develop.45 revision:577d1c7fe5602a8bc9ca3530b9cb1536e134bcf1 ts:1796113299 -->

**Chart:** [partner-management 0.0.0-develop.45](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.45.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff API hostname partner-management-staff-api (was partner-management-staff-portal-api) ([`577d1c7`](https://github.com/OpenG2P/partner-management/commit/577d1c7fe5602a8bc9ca3530b9cb1536e134bcf1))

<a id="v-0-0-0-develop-44"></a>

## partner-management — develop 0.0.0-develop.44 (2026-12-01)

_commit `d5aa5ae` · changes since 0.0.0-develop.43_
<!-- build:0.0.0-develop.44 revision:d5aa5aedefc23868752b3ac783e02249d022015f ts:1796109536 -->

**Chart:** [partner-management 0.0.0-develop.44](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.44.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description), crop_year and season details moved to the parameters; Partner Consent Portal in the Composite's API texts ([`d5aa5ae`](https://github.com/OpenG2P/partner-management/commit/d5aa5aedefc23868752b3ac783e02249d022015f))

<a id="v-0-0-0-develop-43"></a>

## partner-management — develop 0.0.0-develop.43 (2026-11-30)

_commit `3d06911` · changes since 0.0.0-develop.42_
<!-- build:0.0.0-develop.43 revision:3d06911fa0240b7d30b4c4f77bd78ff30561f04c ts:1796058143 -->

**Chart:** [partner-management 0.0.0-develop.43](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.43.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`3d06911`](https://github.com/OpenG2P/partner-management/commit/3d06911fa0240b7d30b4c4f77bd78ff30561f04c))

<a id="v-0-0-0-develop-42"></a>

## partner-management — develop 0.0.0-develop.42 (2026-11-30)

_commit `6068f57` · changes since 0.0.0-develop.41_
<!-- build:0.0.0-develop.42 revision:6068f577a145fbe19932af1c5a7a997fc6f369d4 ts:1796047086 -->

**Chart:** [partner-management 0.0.0-develop.42](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.42.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Use-case policies: assisted confirmation on by default for new policies; clearer help for partner-signed consents; tests ([`6068f57`](https://github.com/OpenG2P/partner-management/commit/6068f577a145fbe19932af1c5a7a997fc6f369d4))

<a id="v-0-0-0-develop-41"></a>

## partner-management — develop 0.0.0-develop.41 (2026-11-27)

_commit `b92fad3` · changes since 0.0.0-develop.40_
<!-- build:0.0.0-develop.41 revision:b92fad309ab0c84b36a708605c5e3ef23849db92 ts:1795745029 -->

**Chart:** [partner-management 0.0.0-develop.41](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.41.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Use-case catalogue source example: http://composite-api (the Composite's release is now composite) ([`b92fad3`](https://github.com/OpenG2P/partner-management/commit/b92fad309ab0c84b36a708605c5e3ef23849db92))

<a id="v-0-0-0-develop-40"></a>

## partner-management — develop 0.0.0-develop.40 (2026-11-19)

_commit `6b27013` · changes since 0.0.0-develop.38_
<!-- build:0.0.0-develop.40 revision:6b270133d40ecb4af26e44f80717db1f72e73691 ts:1795063311 -->

**Chart:** [partner-management 0.0.0-develop.40](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.40.tgz)

### Summary

- UI updates: Renamed "Requests" to "Approvals", prioritized "Partners" in the navigation, and added a direct "Onboard partner" button on the "Partners" page.
- Policy enhancement: Introduced `allow_assisted_confirmation` with new schema, column, and tests to support consent collection via assisted confirmation.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy: allow_assisted_confirmation (scope and use-case policies): column, schema, tests, "May collect consents by assisted confirmation" in the policy form ([`6b27013`](https://github.com/OpenG2P/partner-management/commit/6b270133d40ecb4af26e44f80717db1f72e73691))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM UI: Partners first, Requests renamed Approvals, Onboard partner a button on Partners instead of a menu item, home is Partners ([`4209fb8`](https://github.com/OpenG2P/partner-management/commit/4209fb84c4a63f8fcf0160362c07525b88b4f82f))

<a id="v-0-0-0-develop-38"></a>

## partner-management — develop 0.0.0-develop.38 (2026-11-14)

_commit `33dd782` · changes since 0.0.0-develop.37_
<!-- build:0.0.0-develop.38 revision:33dd7822e3b8333cf52f644821a3568a9f448312 ts:1794618468 -->

**Chart:** [partner-management 0.0.0-develop.38](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.38.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: use-case policies take no allowed_purposes (refused on requests, cleared on existing rows, served as []); UI drops purposes for use cases ([`33dd782`](https://github.com/OpenG2P/partner-management/commit/33dd7822e3b8333cf52f644821a3568a9f448312))

<a id="v-0-0-0-develop-37"></a>

## partner-management — develop 0.0.0-develop.37 (2026-11-10)

_commit `3ef9b31` · changes since 0.0.0-develop.36_
<!-- build:0.0.0-develop.37 revision:3ef9b31e363e302827c282e67550e603f9aac7f7 ts:1794299373 -->

**Chart:** [partner-management 0.0.0-develop.37](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.37.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM UI: use-case policy asks only for the use case (and signing algorithm); purposes, ID types and other limits folded under "Optional limits" ([`3ef9b31`](https://github.com/OpenG2P/partner-management/commit/3ef9b31e363e302827c282e67550e603f9aac7f7))

<a id="v-0-0-0-develop-36"></a>

## partner-management — develop 0.0.0-develop.36 (2026-11-06)

_commit `32d27cc` · changes since 0.0.0-develop.35_
<!-- build:0.0.0-develop.36 revision:32d27cc6167c36992597ede81eb08ac05c661ae3 ts:1793960834 -->

**Chart:** [partner-management 0.0.0-develop.36](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.36.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Dockerfiles build fastapi-common develop by default, as CI does ([`32d27cc`](https://github.com/OpenG2P/partner-management/commit/32d27cc6167c36992597ede81eb08ac05c661ae3))

<a id="v-0-0-0-develop-35"></a>

## partner-management — develop 0.0.0-develop.35 (2026-11-02)

_commit `71bef19` · changes since 0.0.0-develop.33_
<!-- build:0.0.0-develop.35 revision:71bef1920e60fe4197deeba65877cad4ab1703a6 ts:1793585381 -->

**Chart:** [partner-management 0.0.0-develop.35](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.35.tgz)

### Summary

- **Major:** Keycloak initialization updated to the latest version, enhancing security and compatibility.
- Partner management enhancement: implemented dynamic partner key retrieval from JWKS URL with caching for reliability, and streamlined partner onboarding and approval process at startup.
- User interface improvements: added UI checkboxes and labels for better user interaction.
- Testing enhancements: expanded test coverage for new features and functionalities.

### Changes

- Keycloak init bumped up. ([`71bef19`](https://github.com/OpenG2P/partner-management/commit/71bef1920e60fe4197deeba65877cad4ab1703a6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: partner keys read from its JWKS URL when needed (keys_from_jwks_url; cached, last good kept while the URL fails); bootstrapPartners onboarded and approved at startup (actor bootstrap, no policy); UI checkbox and labels; tests ([`3094b70`](https://github.com/OpenG2P/partner-management/commit/3094b7082557e5d4015595c2640b4f5e1f33439c))

<a id="v-0-0-0-develop-33"></a>

## partner-management — develop 0.0.0-develop.33 (2026-10-28)

_commit `b17b200` · changes since 0.0.0-develop.32_
<!-- build:0.0.0-develop.33 revision:b17b200598c7d020861e16927ea8cfdc2e9b9f74 ts:1792588400 -->

**Chart:** [partner-management 0.0.0-develop.33](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.33.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy field allow_partner_consents (default false): model/migration, PolicyInput/PolicyOut, UI checkbox and summaries, tests ([`b17b200`](https://github.com/OpenG2P/partner-management/commit/b17b200598c7d020861e16927ea8cfdc2e9b9f74))

<a id="v-0-0-0-develop-32"></a>

## partner-management — develop 0.0.0-develop.32 (2026-10-21)

_commit `c7f6952` · changes since 0.0.0-develop.31_
<!-- build:0.0.0-develop.32 revision:c7f695203ed3e115c1e79824eaa3d1cd075d5585 ts:1792559293 -->

**Chart:** [partner-management 0.0.0-develop.32](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.32.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM: one policy per use case (use_case key replaces allowed_use_cases; revoke by key; GET /policies/{partner}?use_case= and no-filter = all; PolicyOut carries the version id); partner page: one row per policy with Edit/Revoke, Add policy ([`c7f6952`](https://github.com/OpenG2P/partner-management/commit/c7f695203ed3e115c1e79824eaa3d1cd075d5585))

<a id="v-0-0-0-develop-31"></a>

## partner-management — develop 0.0.0-develop.31 (2026-10-21)

_commit `9d488cd` · changes since 0.0.0-develop.30_
<!-- build:0.0.0-develop.31 revision:9d488cdf0ecdfa5fa0bd229a70703b1424223793 ts:1792557220 -->

**Chart:** [partner-management 0.0.0-develop.31](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.31.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) PM policy form: catalogue sources (registry scopes, Composite use cases; GET /catalogue; checked on submit, warning when a source is down); purposes and subject ID types from Master Data code lists; signing algorithms pre-filled from partner keys; console: any 401 means log in again ([`9d488cd`](https://github.com/OpenG2P/partner-management/commit/9d488cdf0ecdfa5fa0bd229a70703b1424223793))

<a id="v-0-0-0-develop-30"></a>

## partner-management — develop 0.0.0-develop.30 (2026-10-21)

_commit `5c8f747` · changes since 0.0.0-develop.29_
<!-- build:0.0.0-develop.30 revision:5c8f7474ae36cc26abc5af0667e5ac941ee7f6c1 ts:1792488457 -->

**Chart:** [partner-management 0.0.0-develop.30](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.30.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner access policies: versioned per (partner, data controller), granting data scopes or use cases (name@major); set via onboarding or policy requests (active partners only); internal GET /policies read API (fail closed, filter required, cached); staff UI and Helm cache setting ([`5c8f747`](https://github.com/OpenG2P/partner-management/commit/5c8f7474ae36cc26abc5af0667e5ac941ee7f6c1))

<a id="v-0-0-0-develop-29"></a>

## partner-management — develop 0.0.0-develop.29 (2026-10-05)

_commit `d298af2` · changes since 0.0.0-develop.28_
<!-- build:0.0.0-develop.29 revision:d298af262e47c4b31a6b5cbc2cff7819f78c3c9a ts:1791194782 -->

**Chart:** [partner-management 0.0.0-develop.29](https://openg2p.github.io/openg2p-helm/partner-management-0.0.0-develop.29.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Helm: iamRegister.runAsHook (default true); false renders the IAM registration Job and payload ConfigMap as regular resources, for umbrella charts where hooks are chained or skipped ([`d298af2`](https://github.com/OpenG2P/partner-management/commit/d298af262e47c4b31a6b5cbc2cff7819f78c3c9a))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
