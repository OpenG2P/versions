# keycloak-themes

_Published automatically._

**Repository:** [github.com/OpenG2P/keycloak-themes](https://github.com/OpenG2P/keycloak-themes) · **Container images:** [Container Registry](https://hub.docker.com/r/openg2p/keycloak/tags)

| Version | Date | Type | Notes |
| --- | --- | --- | --- |
| [`24.0.5-debian-12-r1-g2p4`](#v-24-0-5-debian-12-r1-g2p4) | 2026-12-01 | release |  |
| [`24.0.5-debian-12-r1-g2p3`](#v-24-0-5-debian-12-r1-g2p3) | 2026-10-13 | release |  |
| [`24.0.5-debian-12-r1-g2p2`](#v-24-0-5-debian-12-r1-g2p2) | 2026-08-28 | release |  |

# Releases

<a id="v-24-0-5-debian-12-r1-g2p4"></a>

## keycloak-themes 24.0.5-debian-12-r1-g2p4 — 2026-12-01

<!-- build:24.0.5-debian-12-r1-g2p4 revision:4d49e41d6687af6e36b2589be900e10cec48d60a ts:1796109295 -->

_commit `4d49e41` · first release_

### Release notes

Themes updated

### Summary

- **Major:** CI/CD overhaul: switched from GitHub Actions to GitLab CI, with the addition of a pipeline input for image tags and removal of GitHub artifacts.
- User interface updates: enhanced login and forgot-password pages for staff, agents, and partners to support "Username or email" input; added agent portal UI theme.
- Themed Keycloak image management: published images to GitLab registry instead of Docker Hub, and included version tags with operator-supplied notes.
- Bug fixes: resolved issues with user password changes affecting fallback themes, and corrected logo display issues, including replacing the Keycloak logo with OpenG2P branding.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Login and forgot-password pages: "Username or email" (was "Email"; both log in), or "Username" where the realm turns email login off; partner-portal theme titled "Partner Consent Portal" ([`4d49e41`](https://github.com/OpenG2P/keycloak-themes/commit/4d49e41d6687af6e36b2589be900e10cec48d60a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff, agent and partner portal login and forgot-password pages: "Username or email" (was "Email"; both log in), or "Username" where the realm turns email login off; autocomplete username ([`19ea072`](https://github.com/OpenG2P/keycloak-themes/commit/19ea072a0480c0731112778712fe2a28cc850f31))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal login theme (partner-portal, as agent-portal with "Partner Portal") for the Consent Manager's partner realm; added to the image ([`eaa7019`](https://github.com/OpenG2P/keycloak-themes/commit/eaa701904a83ff25fc55f0b17a3ed31d890648eb))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`bf25896`](https://github.com/OpenG2P/keycloak-themes/commit/bf258964bb3b9c932d4c62d8566f117f30d0e02f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish the themed Keycloak image to this project's GitLab registry instead of Docker Hub ([`b58373e`](https://github.com/OpenG2P/keycloak-themes/commit/b58373ed1d691ccc4dee07e14d542ccfff59f7ac))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish keycloak-themes image tags to the versions catalogue, with an operator-supplied note ([`d2c690b`](https://github.com/OpenG2P/keycloak-themes/commit/d2c690b95a036706a7c6f7b850208e25ea52c632))
- Github artifacts removed. ([`5f49be6`](https://github.com/OpenG2P/keycloak-themes/commit/5f49be694fea692d06f8aa6958baffb01b89f46f))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Ask for the image tag as a pipeline input instead of a variable ([`78c044a`](https://github.com/OpenG2P/keycloak-themes/commit/78c044a5bc86c281c9e72aa4c41020203c39a76b))
- Agent portal UI theme added. ([`18a41e6`](https://github.com/OpenG2P/keycloak-themes/commit/18a41e6939fd2ce6c3d37658477349fdac3203f1))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`7dc1707`](https://github.com/OpenG2P/keycloak-themes/commit/7dc1707bd2e118f303686b4ea9fc8aa86a161090))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Bug related to user changing password and thereby fallback theme issue fixed. ([`ce2e49d`](https://github.com/OpenG2P/keycloak-themes/commit/ce2e49d02ac2fe8155f61b5f6a616ef6c5c08d69))
- Revert "Replace logoUrl with logo" ([`cd633c5`](https://github.com/OpenG2P/keycloak-themes/commit/cd633c56b80230b80ebce340091939f1dbde516b))
- Fix themes issue ([`88d880e`](https://github.com/OpenG2P/keycloak-themes/commit/88d880ee8ef9a63482c89fcb102857193ec5b08e))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`5fb4cb4`](https://github.com/OpenG2P/keycloak-themes/commit/5fb4cb4eca11c81b88edda84bffe998d1fe1f31b))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`42e68e7`](https://github.com/OpenG2P/keycloak-themes/commit/42e68e762fe21b0a40219c268681d264480281f1))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Logo issue fixed ([`9a68dc2`](https://github.com/OpenG2P/keycloak-themes/commit/9a68dc26dbbab5b79b7f4059ac718c299d35ce8f))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Keycloak logo replaced with OpenG2P. ([`df8ef36`](https://github.com/OpenG2P/keycloak-themes/commit/df8ef36f4d0c7a202e73f1e4a7d6fe02661bc686))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Existing tag check removed ([`8692386`](https://github.com/OpenG2P/keycloak-themes/commit/86923863a7029cd1b26952a06bf603f4ef6a1911))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Reorg. ([`00b3167`](https://github.com/OpenG2P/keycloak-themes/commit/00b316726f6211885c39710239fc0f03e4f578c5))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Workflow corrected ([`c1de386`](https://github.com/OpenG2P/keycloak-themes/commit/c1de38615a7a8bf246e4a4bcb789000797fa0545))

<a id="v-24-0-5-debian-12-r1-g2p3"></a>

## keycloak-themes 24.0.5-debian-12-r1-g2p3 — 2026-10-13

<!-- build:24.0.5-debian-12-r1-g2p3 revision:eaa701904a83ff25fc55f0b17a3ed31d890648eb ts:1791869425 -->

_commit `eaa7019` · first release_

### Release notes

Theme for partner potal added.

### Summary

- **Major:** CI transition to GitLab with removal of GitHub Actions; themed Keycloak image now published to GitLab registry instead of Docker Hub.
- Partner portal enhancements: new login theme for the Consent Manager's partner realm and addition of the agent portal UI theme.
- Bug fixes: resolved issues with user password changes affecting fallback themes and fixed logo display problems, including replacing the Keycloak logo with OpenG2P branding.
- Build process updates: GitHub artifacts removed, and image tag now requested as a pipeline input rather than a variable.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal login theme (partner-portal, as agent-portal with "Partner Portal") for the Consent Manager's partner realm; added to the image ([`eaa7019`](https://github.com/OpenG2P/keycloak-themes/commit/eaa701904a83ff25fc55f0b17a3ed31d890648eb))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`bf25896`](https://github.com/OpenG2P/keycloak-themes/commit/bf258964bb3b9c932d4c62d8566f117f30d0e02f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish the themed Keycloak image to this project's GitLab registry instead of Docker Hub ([`b58373e`](https://github.com/OpenG2P/keycloak-themes/commit/b58373ed1d691ccc4dee07e14d542ccfff59f7ac))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish keycloak-themes image tags to the versions catalogue, with an operator-supplied note ([`d2c690b`](https://github.com/OpenG2P/keycloak-themes/commit/d2c690b95a036706a7c6f7b850208e25ea52c632))
- Github artifacts removed. ([`5f49be6`](https://github.com/OpenG2P/keycloak-themes/commit/5f49be694fea692d06f8aa6958baffb01b89f46f))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Ask for the image tag as a pipeline input instead of a variable ([`78c044a`](https://github.com/OpenG2P/keycloak-themes/commit/78c044a5bc86c281c9e72aa4c41020203c39a76b))
- Agent portal UI theme added. ([`18a41e6`](https://github.com/OpenG2P/keycloak-themes/commit/18a41e6939fd2ce6c3d37658477349fdac3203f1))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`7dc1707`](https://github.com/OpenG2P/keycloak-themes/commit/7dc1707bd2e118f303686b4ea9fc8aa86a161090))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Bug related to user changing password and thereby fallback theme issue fixed. ([`ce2e49d`](https://github.com/OpenG2P/keycloak-themes/commit/ce2e49d02ac2fe8155f61b5f6a616ef6c5c08d69))
- Revert "Replace logoUrl with logo" ([`cd633c5`](https://github.com/OpenG2P/keycloak-themes/commit/cd633c56b80230b80ebce340091939f1dbde516b))
- Fix themes issue ([`88d880e`](https://github.com/OpenG2P/keycloak-themes/commit/88d880ee8ef9a63482c89fcb102857193ec5b08e))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`5fb4cb4`](https://github.com/OpenG2P/keycloak-themes/commit/5fb4cb4eca11c81b88edda84bffe998d1fe1f31b))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`42e68e7`](https://github.com/OpenG2P/keycloak-themes/commit/42e68e762fe21b0a40219c268681d264480281f1))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Logo issue fixed ([`9a68dc2`](https://github.com/OpenG2P/keycloak-themes/commit/9a68dc26dbbab5b79b7f4059ac718c299d35ce8f))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Keycloak logo replaced with OpenG2P. ([`df8ef36`](https://github.com/OpenG2P/keycloak-themes/commit/df8ef36f4d0c7a202e73f1e4a7d6fe02661bc686))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Existing tag check removed ([`8692386`](https://github.com/OpenG2P/keycloak-themes/commit/86923863a7029cd1b26952a06bf603f4ef6a1911))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Reorg. ([`00b3167`](https://github.com/OpenG2P/keycloak-themes/commit/00b316726f6211885c39710239fc0f03e4f578c5))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Workflow corrected ([`c1de386`](https://github.com/OpenG2P/keycloak-themes/commit/c1de38615a7a8bf246e4a4bcb789000797fa0545))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Reorg. OpenG2P-Admin added. ([`72f6581`](https://github.com/OpenG2P/keycloak-themes/commit/72f6581027ba1ddf5691871dc7d63eb1c0c91781))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Favicon updated. ([`43c558f`](https://github.com/OpenG2P/keycloak-themes/commit/43c558f1f085803ecfc1760d295bb067805750d9))

<a id="v-24-0-5-debian-12-r1-g2p2"></a>

## keycloak-themes 24.0.5-debian-12-r1-g2p2 — 2026-08-28

<!-- build:24.0.5-debian-12-r1-g2p2 revision:bf258964bb3b9c932d4c62d8566f117f30d0e02f ts:1787893122 -->

_commit `bf25896` · first release_

### Release notes

Added Agent portal login page theme. Rebuilt on Docker Hub after the move back to GitHub — same source tree as the GitLab-era g2p2.

### Summary

- **Major:** CI/CD overhaul: switched from GitHub Actions to GitLab CI, removed GitHub artifacts, and updated pipeline inputs for image tagging.
- New features: added Agent portal UI theme and OpenG2P-Admin, updated favicon, and replaced Keycloak logo with OpenG2P branding.
- Bug fixes: resolved issues with user password changes affecting fallback themes and fixed various theme-related problems.
- Documentation: added a README for better project guidance and published themed Keycloak image tags to the versions catalogue.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`bf25896`](https://github.com/OpenG2P/keycloak-themes/commit/bf258964bb3b9c932d4c62d8566f117f30d0e02f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish the themed Keycloak image to this project's GitLab registry instead of Docker Hub ([`b58373e`](https://github.com/OpenG2P/keycloak-themes/commit/b58373ed1d691ccc4dee07e14d542ccfff59f7ac))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish keycloak-themes image tags to the versions catalogue, with an operator-supplied note ([`d2c690b`](https://github.com/OpenG2P/keycloak-themes/commit/d2c690b95a036706a7c6f7b850208e25ea52c632))
- Github artifacts removed. ([`5f49be6`](https://github.com/OpenG2P/keycloak-themes/commit/5f49be694fea692d06f8aa6958baffb01b89f46f))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Ask for the image tag as a pipeline input instead of a variable ([`78c044a`](https://github.com/OpenG2P/keycloak-themes/commit/78c044a5bc86c281c9e72aa4c41020203c39a76b))
- Agent portal UI theme added. ([`18a41e6`](https://github.com/OpenG2P/keycloak-themes/commit/18a41e6939fd2ce6c3d37658477349fdac3203f1))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`7dc1707`](https://github.com/OpenG2P/keycloak-themes/commit/7dc1707bd2e118f303686b4ea9fc8aa86a161090))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Bug related to user changing password and thereby fallback theme issue fixed. ([`ce2e49d`](https://github.com/OpenG2P/keycloak-themes/commit/ce2e49d02ac2fe8155f61b5f6a616ef6c5c08d69))
- Revert "Replace logoUrl with logo" ([`cd633c5`](https://github.com/OpenG2P/keycloak-themes/commit/cd633c56b80230b80ebce340091939f1dbde516b))
- Fix themes issue ([`88d880e`](https://github.com/OpenG2P/keycloak-themes/commit/88d880ee8ef9a63482c89fcb102857193ec5b08e))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`5fb4cb4`](https://github.com/OpenG2P/keycloak-themes/commit/5fb4cb4eca11c81b88edda84bffe998d1fe1f31b))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Minor change in title ([`42e68e7`](https://github.com/OpenG2P/keycloak-themes/commit/42e68e762fe21b0a40219c268681d264480281f1))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Logo issue fixed ([`9a68dc2`](https://github.com/OpenG2P/keycloak-themes/commit/9a68dc26dbbab5b79b7f4059ac718c299d35ce8f))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Keycloak logo replaced with OpenG2P. ([`df8ef36`](https://github.com/OpenG2P/keycloak-themes/commit/df8ef36f4d0c7a202e73f1e4a7d6fe02661bc686))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Existing tag check removed ([`8692386`](https://github.com/OpenG2P/keycloak-themes/commit/86923863a7029cd1b26952a06bf603f4ef6a1911))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Reorg. ([`00b3167`](https://github.com/OpenG2P/keycloak-themes/commit/00b316726f6211885c39710239fc0f03e4f578c5))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Workflow corrected ([`c1de386`](https://github.com/OpenG2P/keycloak-themes/commit/c1de38615a7a8bf246e4a4bcb789000797fa0545))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Reorg. OpenG2P-Admin added. ([`72f6581`](https://github.com/OpenG2P/keycloak-themes/commit/72f6581027ba1ddf5691871dc7d63eb1c0c91781))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) Favicon updated. ([`43c558f`](https://github.com/OpenG2P/keycloak-themes/commit/43c558f1f085803ecfc1760d295bb067805750d9))
- [G2P-4477](https://openg2p.atlassian.net/browse/G2P-4477) README added. ([`ba33b7e`](https://github.com/OpenG2P/keycloak-themes/commit/ba33b7e5d6459b984a9f84dba6b7fe93f67cb4fd))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
