# keycloak-init

_Published automatically._

**Repository:** [github.com/OpenG2P/keycloak-init](https://github.com/OpenG2P/keycloak-init) · **Container images:** [Container Registry](https://hub.docker.com/r/openg2p/keycloak-init)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.3.0`](#v-1-3-0) | 2026-12-13 <span class="time">01:28</span> | release |  |
| [`0.0.0-develop.62`](#v-0-0-0-develop-62) | 2026-12-10 <span class="time">05:55</span> | develop |  |
| [`0.0.0-develop.61`](#v-0-0-0-develop-61) | 2026-10-31 | develop |  |
| [`1.2.0`](#v-1-2-0) | 2026-09-01 | release |  |
| [`1.2.0-rc.60`](#v-1-2-0-rc-60) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.60`](#v-0-0-0-develop-60) | 2026-08-28 | develop |  |

# Releases

<a id="v-1-3-0"></a>

## keycloak-init 1.3.0 — 2026-12-13 <span class="time">01:28 UTC</span>

<!-- build:1.3.0 revision:58fb55dcdab5c7117d0ab7000784de81f73cd218 ts:1796881989 -->

_commit `58fb55d` · changes since release 1.2.0_

**Same artifact as [`0.0.0-develop.62`](#v-0-0-0-develop-62)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [keycloak-init 1.3.0](https://openg2p.github.io/openg2p-helm/keycloak-init-1.3.0.tgz)

### Release notes

Keycloak Init 1.3.0 (Agri Stack 1.0.0)

Realm user-profile attributes and client protocol mappers and attributes, also applied to existing clients. One Secret and one Job volume per client ID, so a client defined in more than one realm installs.

### Summary

- Keycloak enhancements: support for one Secret and one Job volume per client ID across multiple realms, and improved handling of user profile attributes and client protocol mappers with upsert functionality.
- Configuration updates: all realm keys are now passed through the ConfigMap, ensuring that previously dropped attributes like displayName are retained.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) One Secret and one Job volume per client ID: a client defined in more than one realm (IAM's iam-provision in staff and agent) shares one Secret, instead of failing the install with a duplicate ([`58fb55d`](https://github.com/OpenG2P/keycloak-init/commit/58fb55dcdab5c7117d0ab7000784de81f73cd218))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init: realm userProfileAttributes and client protocolMappers/attributes (upserted, also on existing clients); pass every realm key through the ConfigMap (displayName was dropped) ([`247cbe7`](https://github.com/OpenG2P/keycloak-init/commit/247cbe74c82eb47d7cd6bf841894d1a1480f3fdc))

<a id="v-1-2-0"></a>

## keycloak-init 1.2.0 — 2026-09-01

<!-- build:1.2.0 revision:480a3241b49e0b9a9c827a19bd57d112da94178a ts:1787881518 -->

_commit `480a324` · changes since release v1.0.0_

**Same artifact as [`1.2.0-rc.60`](#v-1-2-0-rc-60)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [keycloak-init 1.2.0](https://openg2p.github.io/openg2p-helm/keycloak-init-1.2.0.tgz)

### Release notes

keycloak-init 1.2.0 sets the CI pipeline proper for the repo

### Summary

- **Major:** Migration to GitLab for CI/CD, dropping GitHub Actions and reconfiguring workflows to use GitLab CI with updated chart pointing to the GitLab registry.
- User management enhancements: Added options to disable client authentication, introduced WebOrigin, and implemented checks to prevent script crashes when users already exist.
- Realm customization: Enabled realms to set their display names on login pages, improving user experience.
- Versioning updates: Corrected image tags and development versioning, ensuring consistency in deployments.
- Sync and stability improvements: Fixed sync issues when the registry is uninstalled and addressed issues related to user first and last name handling.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`480a324`](https://github.com/OpenG2P/keycloak-init/commit/480a3241b49e0b9a9c827a19bd57d112da94178a))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Let a realm set the display name shown on its login page ([`f41c5e7`](https://github.com/OpenG2P/keycloak-init/commit/f41c5e79360fd75877b24e8e4361d8f27ffe9117))
- Moved to GitLab: openg2p/keycloak/keycloak-init (read-only; build/publish disabled) ([`4e24219`](https://github.com/OpenG2P/keycloak-init/commit/4e24219b8bc2bebc3addb161c0606d89d97dc3ce))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Point the chart at the GitLab registry, drop the superseded Docker Hub workflows, and name the init Job by its pod-template hash ([`d9d792d`](https://github.com/OpenG2P/keycloak-init/commit/d9d792d2a0812cc81417cfbef147039de11e0884))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`9c34ee3`](https://github.com/OpenG2P/keycloak-init/commit/9c34ee3cf88f410b63f6565e20d4861acc02fa9b))
- Image tag corrected. ([`0372871`](https://github.com/OpenG2P/keycloak-init/commit/0372871de5ecdd78776162991e25ca7f18ebda12))
- Develop version corrected. ([`281115a`](https://github.com/OpenG2P/keycloak-init/commit/281115a8c97126b1432b6619c033211fbee8760b))
- [G2P-4456](https://openg2p.atlassian.net/browse/G2P-4456) Option to disable client authentication added. ([`e33d576`](https://github.com/OpenG2P/keycloak-init/commit/e33d576c392420c678019f94d5aac742c46f7e7a))
- [G2P-4456](https://openg2p.atlassian.net/browse/G2P-4456) Changes for parent chart passing a variable name instead of hardcoded values. ([`3a618e8`](https://github.com/OpenG2P/keycloak-init/commit/3a618e8787abcea39e1c9099c0ade97afe1cd6e4))
- [G2P-4456](https://openg2p.atlassian.net/browse/G2P-4456) WebOrigin added. ([`dbe2733`](https://github.com/OpenG2P/keycloak-init/commit/dbe27330e99f8c70ab3a365c7326a6a3224079e7))
- [G2P-4610](https://openg2p.atlassian.net/browse/G2P-4610) Created 1.1 branch ([`4b30609`](https://github.com/OpenG2P/keycloak-init/commit/4b3060962b96f8b1a1bde91cbabf734140e8ce6f))
- [G2P-4610](https://openg2p.atlassian.net/browse/G2P-4610) Sync issue when registry is uninstalled fixed. ([`6ccd704`](https://github.com/OpenG2P/keycloak-init/commit/6ccd70409624aa6b3e5baf868744972402a1bc8c))
- [G2P-4610](https://openg2p.atlassian.net/browse/G2P-4610) First and last name added as it was giving issues. ([`a9614a7`](https://github.com/OpenG2P/keycloak-init/commit/a9614a7d61e1e482d709a58e69b9eeaf8ca5a1f6))
- [G2P-4610](https://openg2p.atlassian.net/browse/G2P-4610) Check added for existence of user such that script does not crash. ([`d2eb77c`](https://github.com/OpenG2P/keycloak-init/commit/d2eb77c5e0278afaf488d41c1737af4a48908424))
- [G2P-4422](https://openg2p.atlassian.net/browse/G2P-4422) Major changes to add users. ([`d88ca8a`](https://github.com/OpenG2P/keycloak-init/commit/d88ca8a5ee97835c6554b5a4ce6c010d3824c977))

# Release candidates

<a id="v-1-2-0-rc-60"></a>

## keycloak-init 1.2.0-rc.60 — 2026-09-01

_commit `480a324` · changes since 0.0.0-develop.60_
<!-- build:1.2.0-rc.60 revision:480a3241b49e0b9a9c827a19bd57d112da94178a ts:1787881518 -->

**Chart:** [keycloak-init 1.2.0-rc.60](https://openg2p.github.io/openg2p-helm/keycloak-init-1.2.0-rc.60.tgz)

### Changes

_No new commits since 0.0.0-develop.60._

# Develop builds

<a id="v-0-0-0-develop-62"></a>

## keycloak-init — develop 0.0.0-develop.62 (2026-12-10 <span class="time">05:55 UTC</span>)

_commit `58fb55d` · changes since 0.0.0-develop.61_
<!-- build:0.0.0-develop.62 revision:58fb55dcdab5c7117d0ab7000784de81f73cd218 ts:1796881989 -->

**Chart:** [keycloak-init 0.0.0-develop.62](https://openg2p.github.io/openg2p-helm/keycloak-init-0.0.0-develop.62.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) One Secret and one Job volume per client ID: a client defined in more than one realm (IAM's iam-provision in staff and agent) shares one Secret, instead of failing the install with a duplicate ([`58fb55d`](https://github.com/OpenG2P/keycloak-init/commit/58fb55dcdab5c7117d0ab7000784de81f73cd218))

<a id="v-0-0-0-develop-61"></a>

## keycloak-init — develop 0.0.0-develop.61 (2026-10-31)

_commit `247cbe7` · changes since 0.0.0-develop.60_
<!-- build:0.0.0-develop.61 revision:247cbe74c82eb47d7cd6bf841894d1a1480f3fdc ts:1793433097 -->

**Chart:** [keycloak-init 0.0.0-develop.61](https://openg2p.github.io/openg2p-helm/keycloak-init-0.0.0-develop.61.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init: realm userProfileAttributes and client protocolMappers/attributes (upserted, also on existing clients); pass every realm key through the ConfigMap (displayName was dropped) ([`247cbe7`](https://github.com/OpenG2P/keycloak-init/commit/247cbe74c82eb47d7cd6bf841894d1a1480f3fdc))

<a id="v-0-0-0-develop-60"></a>

## keycloak-init — develop 0.0.0-develop.60 (2026-08-28)

_commit `480a324` · changes since v1.1.1_
<!-- build:0.0.0-develop.60 revision:480a3241b49e0b9a9c827a19bd57d112da94178a ts:1787881518 -->

**Chart:** [keycloak-init 0.0.0-develop.60](https://openg2p.github.io/openg2p-helm/keycloak-init-0.0.0-develop.60.tgz)

### Summary

- **Major:** Migration to GitLab for CI/CD, including the switch from GitHub Actions to GitLab CI and the removal of GitHub build/publish workflows.
- Build and publish processes reinstated on GitHub for legacy support, while new workflows point to the GitLab registry.
- Realm display name customization added for login pages, enhancing user experience.
- Minor corrections made to image tags and development versioning for consistency.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`480a324`](https://github.com/OpenG2P/keycloak-init/commit/480a3241b49e0b9a9c827a19bd57d112da94178a))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Let a realm set the display name shown on its login page ([`f41c5e7`](https://github.com/OpenG2P/keycloak-init/commit/f41c5e79360fd75877b24e8e4361d8f27ffe9117))
- Moved to GitLab: openg2p/keycloak/keycloak-init (read-only; build/publish disabled) ([`4e24219`](https://github.com/OpenG2P/keycloak-init/commit/4e24219b8bc2bebc3addb161c0606d89d97dc3ce))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Point the chart at the GitLab registry, drop the superseded Docker Hub workflows, and name the init Job by its pod-template hash ([`d9d792d`](https://github.com/OpenG2P/keycloak-init/commit/d9d792d2a0812cc81417cfbef147039de11e0884))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`9c34ee3`](https://github.com/OpenG2P/keycloak-init/commit/9c34ee3cf88f410b63f6565e20d4861acc02fa9b))
- Image tag corrected. ([`0372871`](https://github.com/OpenG2P/keycloak-init/commit/0372871de5ecdd78776162991e25ca7f18ebda12))
- Develop version corrected. ([`281115a`](https://github.com/OpenG2P/keycloak-init/commit/281115a8c97126b1432b6619c033211fbee8760b))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
