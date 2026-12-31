# registry-connector

_Published automatically._

**Repository:** [github.com/OpenG2P/registry-connector](https://github.com/OpenG2P/registry-connector) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.19`](#v-0-0-0-develop-19) | 2026-12-31 <span class="time">02:51</span> | develop |  |
| [`0.0.0-develop.16`](#v-0-0-0-develop-16) | 2026-12-22 <span class="time">05:32</span> | develop |  |
| [`1.1.0`](#v-1-1-0) | 2026-12-13 <span class="time">01:31</span> | release |  |
| [`0.0.0-develop.13`](#v-0-0-0-develop-13) | 2026-11-30 | develop |  |
| [`0.0.0-develop.12`](#v-0-0-0-develop-12) | 2026-11-29 | develop |  |
| [`1.0.0`](#v-1-0-0) | 2026-11-18 | release |  |
| [`1.0.0-rc.12`](#v-1-0-0-rc-12) | 2026-11-17 | release candidate |  |
| [`1.0.0-rc.11`](#v-1-0-0-rc-11) | 2026-11-17 | release candidate |  |
| [`0.0.0-develop.11`](#v-0-0-0-develop-11) | 2026-10-28 | develop |  |
| [`0.0.0-develop.9`](#v-0-0-0-develop-9) | 2026-10-21 | develop |  |

# Releases

<a id="v-1-1-0"></a>

## registry-connector 1.1.0 — 2026-12-13 <span class="time">01:31 UTC</span>

<!-- build:1.1.0 revision:38332e8e5320d4651e511a123997018157d194be ts:1796017697 -->

_commit `38332e8` · changes since release 1.0.0_

**Same artifact as [`0.0.0-develop.13`](#v-0-0-0-develop-13)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [registry-connector 1.1.0](https://openg2p.github.io/openg2p-helm/registry-connector-1.1.0.tgz)

### Release notes

Registry Connector 1.1.0 (Agri Stack 1.0.0)

Chart: the connector hostname, the partner API service and the Redis host may be templates, so a registry can install the connector under its own release names.

### Summary

- Chart enhancements: Redis host and connector hostname can now utilize templates for dynamic configuration (e.g., `<release>-redis-master`, `<release>-connector.<domain>`).
- Improved partner API service configuration with templating support, allowing for more flexible deployment setups.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Chart: Redis host may be a template (e.g. a parent registry's &lt;release&gt;-redis-master) ([`38332e8`](https://github.com/OpenG2P/registry-connector/commit/38332e8e5320d4651e511a123997018157d194be))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Chart: connector hostname and partner API service may be templates (e.g. &lt;release&gt;-connector.&lt;domain&gt;, &lt;release&gt;-partner-api) ([`218da91`](https://github.com/OpenG2P/registry-connector/commit/218da916a0b692549f7186472813868d76aea892))

<a id="v-1-0-0"></a>

## registry-connector 1.0.0 — 2026-11-18

<!-- build:1.0.0 revision:0ec945fe701550fcf2008975a051d886e8cded6d ts:1794912107 -->

_commit `0ec945f` · first release_

**Same artifact as [`1.0.0-rc.12`](#v-1-0-0-rc-12)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [registry-connector 1.0.0](https://openg2p.github.io/openg2p-helm/registry-connector-1.0.0.tgz)

### Release notes

## What's Changed
* feat: add connector API and admin UI by @asierNebiyou in https://github.com/OpenG2P/registry-connector/pull/1
* chore: align packaging with OpenG2P Gen2 layout by @asierNebiyou in https://github.com/OpenG2P/registry-connector/pull/10
* fix: store last_poll_at as TIMESTAMPTZ by @asierNebiyou in https://github.com/OpenG2P/registry-connector/pull/16

## New Contributors
* @asierNebiyou made their first contribution in https://github.com/OpenG2P/registry-connector/pull/1

**Full Changelog**: https://github.com/OpenG2P/registry-connector/commits/1.0.0

### Summary

- **Major:** Introduced connector API and admin UI, enhancing functionality and user interaction.
- Database enhancement: Changed `last_poll_at` to store as TIMESTAMPTZ for improved time zone handling.
- Packaging updates: Renamed components to `registry-connector`, aligned with OpenG2P Gen2 layout, and removed vendoring of the `postgres-init` helm package.
- Code maintenance: Fixed indentation issues in `Chart.yaml` and removed client-specific environment variables, design documents, and demos from the connector PR.

### Changes

- Change image tags to version 1.0.0 ([`0ec945f`](https://github.com/OpenG2P/registry-connector/commit/0ec945fe701550fcf2008975a051d886e8cded6d))
- fix: store last_poll_at as TIMESTAMPTZ ([`42d7c1a`](https://github.com/OpenG2P/registry-connector/commit/42d7c1aa16dac331a22b1b2b1ec59f5998e4fb86))
- fix: repair registry-connector Chart.yaml keywords indent ([`2cf0906`](https://github.com/OpenG2P/registry-connector/commit/2cf090655c7ba49b450aaca2c2fbbbfaf860d016))
- chore: rename packaging parts to registry-connector ([`cc45139`](https://github.com/OpenG2P/registry-connector/commit/cc45139b38c5f72140d22cf82fbd039e30adb3ab))
- chore: align packaging with OpenG2P Gen2 layout ([`663c753`](https://github.com/OpenG2P/registry-connector/commit/663c753f87483e6061f897ae3e0c278568ece88a))
- chore: stop vendoring postgres-init helm package ([`5d07b1e`](https://github.com/OpenG2P/registry-connector/commit/5d07b1ecd808cb840061ea4109e27086c97de884))
- chore: strip client-specific env, design docs, and demos from connector PR ([`905a174`](https://github.com/OpenG2P/registry-connector/commit/905a1747b411cf021062fc5d4ca3641448299cd9))
- feat: add connector API and admin UI ([`458c014`](https://github.com/OpenG2P/registry-connector/commit/458c01481b00efdabad4d357e82e29ce39e1ab30))
- Initial commit ([`1e6c812`](https://github.com/OpenG2P/registry-connector/commit/1e6c8121cf903e065ceeda2923f8927b910a5762))

# Release candidates

<a id="v-1-0-0-rc-12"></a>

## registry-connector 1.0.0-rc.12 — 2026-11-17

_commit `0ec945f` · changes since 1.0.0-rc.11_
<!-- build:1.0.0-rc.12 revision:0ec945fe701550fcf2008975a051d886e8cded6d ts:1794912107 -->

**Chart:** [registry-connector 1.0.0-rc.12](https://openg2p.github.io/openg2p-helm/registry-connector-1.0.0-rc.12.tgz)

### Changes

- Change image tags to version 1.0.0 ([`0ec945f`](https://github.com/OpenG2P/registry-connector/commit/0ec945fe701550fcf2008975a051d886e8cded6d))

<a id="v-1-0-0-rc-11"></a>

## registry-connector 1.0.0-rc.11 — 2026-11-17

_commit `c535ba0` · changes since 0.0.0-develop.11_
<!-- build:1.0.0-rc.11 revision:c535ba0c89c7a53ca4ca618b31c3b863bc92b22a ts:1793185899 -->

**Chart:** [registry-connector 1.0.0-rc.11](https://openg2p.github.io/openg2p-helm/registry-connector-1.0.0-rc.11.tgz)

### Changes

_No new commits since 0.0.0-develop.11._

# Develop builds

<a id="v-0-0-0-develop-19"></a>

## registry-connector — develop 0.0.0-develop.19 (2026-12-31 <span class="time">02:51 UTC</span>)

_commit `587b2f8` · changes since 0.0.0-develop.16_
<!-- build:0.0.0-develop.19 revision:587b2f819c9bd8a173c80d8573687f11c992304b ts:1798685281 -->

**Chart:** [registry-connector 0.0.0-develop.19](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.19.tgz)

### Summary

- New features: added multipart document upload and support for uploading pulled documents through the registry Partner API.

### Changes

- feat: multipart document upload to the registry Partner API ([`a0b0cae`](https://github.com/OpenG2P/registry-connector/commit/a0b0caedd545dc4e2f8f44b5b1f0d50ec89345c3))
- feat: upload pulled documents through the registry Partner API ([`b95ac6d`](https://github.com/OpenG2P/registry-connector/commit/b95ac6d679db5664c1d4067923c812048376e434))

<a id="v-0-0-0-develop-16"></a>

## registry-connector — develop 0.0.0-develop.16 (2026-12-22 <span class="time">05:32 UTC</span>)

_commit `8f4eb97` · changes since 0.0.0-develop.13_
<!-- build:0.0.0-develop.16 revision:8f4eb9722b9b3c6351371822458241092f51214e ts:1797917376 -->

**Chart:** [registry-connector 0.0.0-develop.16](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.16.tgz)

### Summary

- New feature: implemented source-agnostic document pull and review fixes, enhancing flexibility in document handling.
- Enhanced document retrieval: added support for ODK attachment fetching, improving integration with ODK sources.

### Changes

- feat: source-agnostic document pull and review fixes ([`72d0ddb`](https://github.com/OpenG2P/registry-connector/commit/72d0ddb26d6987860ea1f66ca5ef33575b364255))
- feat: document pull support with ODK attachment fetcher ([`e6fc3c5`](https://github.com/OpenG2P/registry-connector/commit/e6fc3c5302e80a9706ee0c2dbddf2ac230a879eb))

<a id="v-0-0-0-develop-13"></a>

## registry-connector — develop 0.0.0-develop.13 (2026-11-30)

_commit `38332e8` · changes since 0.0.0-develop.12_
<!-- build:0.0.0-develop.13 revision:38332e8e5320d4651e511a123997018157d194be ts:1796017697 -->

**Chart:** [registry-connector 0.0.0-develop.13](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.13.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Chart: Redis host may be a template (e.g. a parent registry's &lt;release&gt;-redis-master) ([`38332e8`](https://github.com/OpenG2P/registry-connector/commit/38332e8e5320d4651e511a123997018157d194be))

<a id="v-0-0-0-develop-12"></a>

## registry-connector — develop 0.0.0-develop.12 (2026-11-29)

_commit `218da91` · changes since 0.0.0-develop.11_
<!-- build:0.0.0-develop.12 revision:218da916a0b692549f7186472813868d76aea892 ts:1795917114 -->

**Chart:** [registry-connector 0.0.0-develop.12](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.12.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Chart: connector hostname and partner API service may be templates (e.g. &lt;release&gt;-connector.&lt;domain&gt;, &lt;release&gt;-partner-api) ([`218da91`](https://github.com/OpenG2P/registry-connector/commit/218da916a0b692549f7186472813868d76aea892))

<a id="v-0-0-0-develop-11"></a>

## registry-connector — develop 0.0.0-develop.11 (2026-10-28)

_commit `c535ba0` · changes since 0.0.0-develop.9_
<!-- build:0.0.0-develop.11 revision:c535ba0c89c7a53ca4ca618b31c3b863bc92b22a ts:1793185899 -->

**Chart:** [registry-connector 0.0.0-develop.11](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.11.tgz)

### Changes

- fix: store last_poll_at as TIMESTAMPTZ ([`42d7c1a`](https://github.com/OpenG2P/registry-connector/commit/42d7c1aa16dac331a22b1b2b1ec59f5998e4fb86))

<a id="v-0-0-0-develop-9"></a>

## registry-connector — develop 0.0.0-develop.9 (2026-10-21)

_commit `57c8e96` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.9 revision:57c8e96e3610ebcee596b07a6f53292e830242ff ts:1792578020 -->

**Chart:** [registry-connector 0.0.0-develop.9](https://openg2p.github.io/openg2p-helm/registry-connector-0.0.0-develop.9.tgz)

### Summary

- **Major:** Introduced a new connector API and admin UI, enhancing functionality and user interaction.
- Packaging updates: renamed components to registry-connector and aligned structure with OpenG2P Gen2 layout.
- Cleanup: removed client-specific environment settings, design documentation, and demo content from the connector PR.
- Dependency management: ceased vendoring the postgres-init helm package, streamlining the project.

### Changes

- fix: repair registry-connector Chart.yaml keywords indent ([`2cf0906`](https://github.com/OpenG2P/registry-connector/commit/2cf090655c7ba49b450aaca2c2fbbbfaf860d016))
- chore: rename packaging parts to registry-connector ([`cc45139`](https://github.com/OpenG2P/registry-connector/commit/cc45139b38c5f72140d22cf82fbd039e30adb3ab))
- chore: align packaging with OpenG2P Gen2 layout ([`663c753`](https://github.com/OpenG2P/registry-connector/commit/663c753f87483e6061f897ae3e0c278568ece88a))
- chore: stop vendoring postgres-init helm package ([`5d07b1e`](https://github.com/OpenG2P/registry-connector/commit/5d07b1ecd808cb840061ea4109e27086c97de884))
- chore: strip client-specific env, design docs, and demos from connector PR ([`905a174`](https://github.com/OpenG2P/registry-connector/commit/905a1747b411cf021062fc5d4ca3641448299cd9))
- feat: add connector API and admin UI ([`458c014`](https://github.com/OpenG2P/registry-connector/commit/458c01481b00efdabad4d357e82e29ce39e1ab30))
- Initial commit ([`1e6c812`](https://github.com/OpenG2P/registry-connector/commit/1e6c8121cf903e065ceeda2923f8927b910a5762))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
