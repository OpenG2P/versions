# crop-sown-registry

_Published automatically._

**Repository:** [github.com/OpenG2P/crop-sown-registry](https://github.com/OpenG2P/crop-sown-registry) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Date | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.62`](#v-0-0-0-develop-62) | 2026-12-08 | develop |  |
| [`0.0.0-develop.60`](#v-0-0-0-develop-60) | 2026-12-08 | develop |  |
| [`0.0.0-develop.59`](#v-0-0-0-develop-59) | 2026-11-30 | develop |  |
| [`0.0.0-develop.58`](#v-0-0-0-develop-58) | 2026-11-30 | develop |  |
| [`0.0.0-develop.57`](#v-0-0-0-develop-57) | 2026-11-29 | develop |  |
| [`0.0.0-develop.56`](#v-0-0-0-develop-56) | 2026-11-29 | develop |  |
| [`0.0.0-develop.55`](#v-0-0-0-develop-55) | 2026-11-28 | develop |  |
| [`0.0.0-develop.54`](#v-0-0-0-develop-54) | 2026-11-26 | develop |  |
| [`0.0.0-develop.52`](#v-0-0-0-develop-52) | 2026-11-24 | develop |  |
| [`0.0.0-develop.51`](#v-0-0-0-develop-51) | 2026-11-24 | develop |  |
| [`0.0.0-develop.50`](#v-0-0-0-develop-50) | 2026-11-24 | develop |  |
| [`0.0.0-develop.49`](#v-0-0-0-develop-49) | 2026-11-24 | develop |  |
| [`0.0.0-develop.48`](#v-0-0-0-develop-48) | 2026-11-24 | develop |  |
| [`0.0.0-develop.47`](#v-0-0-0-develop-47) | 2026-11-23 | develop |  |
| [`0.0.0-develop.46`](#v-0-0-0-develop-46) | 2026-11-23 | develop |  |
| [`0.0.0-develop.45`](#v-0-0-0-develop-45) | 2026-11-20 | develop |  |
| [`0.0.0-develop.44`](#v-0-0-0-develop-44) | 2026-11-07 | develop |  |
| [`0.0.0-develop.43`](#v-0-0-0-develop-43) | 2026-10-28 | develop |  |
| [`0.0.0-develop.41`](#v-0-0-0-develop-41) | 2026-10-21 | develop |  |
| [`0.0.0-develop.38`](#v-0-0-0-develop-38) | 2026-10-19 | develop |  |

# Develop builds

<a id="v-0-0-0-develop-62"></a>

## crop-sown-registry — develop 0.0.0-develop.62 (2026-12-08)

_commit `6d2622e` · changes since 0.0.0-develop.60_
<!-- build:0.0.0-develop.62 revision:6d2622e70400114f4e40326ff78417c16210f55a ts:1796724195 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.62](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.62.tgz)

### Summary

- **Major:** Registry platform upgraded to version 1.3.0-rc.887, introducing S3 settings for object storage and local hybrid compose configurations.
- Object store enhancements: integrated support for s3* values and updated minio* settings with the new commons-s3, removing the previous commons-minio dependency.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only; local hybrid compose on the S3_* settings ([`6d2622e`](https://github.com/OpenG2P/crop-sown-registry/commit/6d2622e70400114f4e40326ff78417c16210f55a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`64a4b0d`](https://github.com/OpenG2P/crop-sown-registry/commit/64a4b0df51e2f66b792ab1bc71e65a7bbf1bc7c5))

<a id="v-0-0-0-develop-60"></a>

## crop-sown-registry — develop 0.0.0-develop.60 (2026-12-08)

_commit `14d2554` · changes since 0.0.0-develop.59_
<!-- build:0.0.0-develop.60 revision:14d25544b877f53aebffcd523e672690f1c3a380 ts:1796688125 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.60](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.60.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`14d2554`](https://github.com/OpenG2P/crop-sown-registry/commit/14d25544b877f53aebffcd523e672690f1c3a380))

<a id="v-0-0-0-develop-59"></a>

## crop-sown-registry — develop 0.0.0-develop.59 (2026-11-30)

_commit `d6493a6` · changes since 0.0.0-develop.58_
<!-- build:0.0.0-develop.59 revision:d6493a6515a0afb707cff9ea7e3f54d6a17cd55f ts:1796056763 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.59](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.59.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`d6493a6`](https://github.com/OpenG2P/crop-sown-registry/commit/d6493a6515a0afb707cff9ea7e3f54d6a17cd55f))

<a id="v-0-0-0-develop-58"></a>

## crop-sown-registry — develop 0.0.0-develop.58 (2026-11-30)

_commit `b4d2552` · changes since 0.0.0-develop.57_
<!-- build:0.0.0-develop.58 revision:b4d2552ad575a58bfb5ab00cd4ce462374ffc555 ts:1796004436 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.58](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.58.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.862; "Pull submissions from ODK Central" now from the platform form (own question and ODK settings removed; login from the optional &lt;release&gt;-odk-credentials Secret) ([`b4d2552`](https://github.com/OpenG2P/crop-sown-registry/commit/b4d2552ad575a58bfb5ab00cd4ce462374ffc555))

<a id="v-0-0-0-develop-57"></a>

## crop-sown-registry — develop 0.0.0-develop.57 (2026-11-29)

_commit `d0122f0` · changes since 0.0.0-develop.56_
<!-- build:0.0.0-develop.57 revision:d0122f02870b822e53dc940c80f00eb762de6965 ts:1795944513 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.57](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.57.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.861 (agent portal and beneficiary API images with the notification connector; staff UI without the unused npm package) ([`d0122f0`](https://github.com/OpenG2P/crop-sown-registry/commit/d0122f02870b822e53dc940c80f00eb762de6965))

<a id="v-0-0-0-develop-56"></a>

## crop-sown-registry — develop 0.0.0-develop.56 (2026-11-29)

_commit `52cd835` · changes since 0.0.0-develop.55_
<!-- build:0.0.0-develop.56 revision:52cd835afc9a65095b10d20ac83b304329e8488b ts:1795917572 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.56](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.56.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry Connector on by default (Redis DB 2); registry platform develop.859 ([`52cd835`](https://github.com/OpenG2P/crop-sown-registry/commit/52cd835afc9a65095b10d20ac83b304329e8488b))

<a id="v-0-0-0-develop-55"></a>

## crop-sown-registry — develop 0.0.0-develop.55 (2026-11-28)

_commit `4e3f3fe` · changes since 0.0.0-develop.54_
<!-- build:0.0.0-develop.55 revision:4e3f3fe4f40c06123ffa6ecb153124f8ac760296 ts:1795831259 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.55](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.55.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.858 (DCI search at /dci/registry/sync/search again; consent subject fields per register) ([`4e3f3fe`](https://github.com/OpenG2P/crop-sown-registry/commit/4e3f3fe4f40c06123ffa6ecb153124f8ac760296))

<a id="v-0-0-0-develop-54"></a>

## crop-sown-registry — develop 0.0.0-develop.54 (2026-11-26)

_commit `dcaa791` · changes since 0.0.0-develop.52_
<!-- build:0.0.0-develop.54 revision:dcaa7915cf5526372a8bfc9673643fb8eaf38cca ts:1795680721 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.54](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.54.tgz)

### Summary

- **Major:** Introduction of the registry platform version 0.0.0-develop.856, establishing a foundational backend for the application.
- UI enhancements: Development of staff and agent portal UIs as wrappers around the registry platform, incorporating custom overrides and image support in CI.
- CI improvements: Updates to the CI pipeline to accommodate new UI components and ensure seamless integration with the registry platform.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.856 ([`dcaa791`](https://github.com/OpenG2P/crop-sown-registry/commit/dcaa7915cf5526372a8bfc9673643fb8eaf38cca))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff and agent portal UIs built in this repo: ui/staff-ui (from 1.2) and ui/agent-ui wrappers on registry-platform develop with overrides/; images in CI and the chart ([`cb11d98`](https://github.com/OpenG2P/crop-sown-registry/commit/cb11d98d39c982a813ebc11aeb39ea8b092cff60))

<a id="v-0-0-0-develop-52"></a>

## crop-sown-registry — develop 0.0.0-develop.52 (2026-11-24)

_commit `d656c18` · changes since 0.0.0-develop.51_
<!-- build:0.0.0-develop.52 revision:d656c18bc1baa4aba1519b2067d86d3d7b431148 ts:1795514908 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.52](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.52.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Crop Sown Registry theme: green colours and a crop-field illustration; admin's theme choice kept on upgrade; existing installs switched once ([`d656c18`](https://github.com/OpenG2P/crop-sown-registry/commit/d656c18bc1baa4aba1519b2067d86d3d7b431148))

<a id="v-0-0-0-develop-51"></a>

## crop-sown-registry — develop 0.0.0-develop.51 (2026-11-24)

_commit `ec39167` · changes since 0.0.0-develop.50_
<!-- build:0.0.0-develop.51 revision:ec39167f9b21349e7251da28961f9263b981179a ts:1795500023 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.51](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.51.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Cluster ID read-only in the form: section-editable removed from the Cluster section, also on existing installs; tests ([`ec39167`](https://github.com/OpenG2P/crop-sown-registry/commit/ec39167f9b21349e7251da28961f9263b981179a))

<a id="v-0-0-0-develop-50"></a>

## crop-sown-registry — develop 0.0.0-develop.50 (2026-11-24)

_commit `7a32bc1` · changes since 0.0.0-develop.49_
<!-- build:0.0.0-develop.50 revision:7a32bc19612bb403e90b3ac791ac5366c24b9650 ts:1795495768 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.50](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.50.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) RP 0.0.0-develop.849: approval policies and demo staff users only with Load Sample Data; templates always uploaded (loadTemplates removed); Master Data token kept in threads ([`7a32bc1`](https://github.com/OpenG2P/crop-sown-registry/commit/7a32bc19612bb403e90b3ac791ac5366c24b9650))

<a id="v-0-0-0-develop-49"></a>

## crop-sown-registry — develop 0.0.0-develop.49 (2026-11-24)

_commit `cc96f2d` · changes since 0.0.0-develop.48_
<!-- build:0.0.0-develop.49 revision:cc96f2d870435de784309c12ba02b7a483e7aee2 ts:1795495381 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.49](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.49.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sample clusters only when Master Data holds their woredas (ETH): no fallback; db-seed stops with the reason ([`cc96f2d`](https://github.com/OpenG2P/crop-sown-registry/commit/cc96f2d870435de784309c12ba02b7a483e7aee2))

<a id="v-0-0-0-develop-48"></a>

## crop-sown-registry — develop 0.0.0-develop.48 (2026-11-24)

_commit `b3ef0fc` · changes since 0.0.0-develop.47_
<!-- build:0.0.0-develop.48 revision:b3ef0fc7441f782709dbed974c1d7cbd7f319a9e ts:1795482491 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.48](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.48.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) RP 0.0.0-develop.847: API hostnames &lt;release&gt;-&lt;api&gt;-api, audit source per release ([`b3ef0fc`](https://github.com/OpenG2P/crop-sown-registry/commit/b3ef0fc7441f782709dbed974c1d7cbd7f319a9e))

<a id="v-0-0-0-develop-47"></a>

## crop-sown-registry — develop 0.0.0-develop.47 (2026-11-23)

_commit `5e3840c` · changes since 0.0.0-develop.46_
<!-- build:0.0.0-develop.47 revision:5e3840c962ef064edf89cd35fa07f73fa2b40972 ts:1795412017 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.47](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.47.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.845 (fastapi-common JWT classes; Partner API and Consent form groups) ([`5e3840c`](https://github.com/OpenG2P/crop-sown-registry/commit/5e3840c962ef064edf89cd35fa07f73fa2b40972))

<a id="v-0-0-0-develop-46"></a>

## crop-sown-registry — develop 0.0.0-develop.46 (2026-11-23)

_commit `92de55a` · changes since 0.0.0-develop.45_
<!-- build:0.0.0-develop.46 revision:92de55a87420f8db00b2531a1479a9a3735a339e ts:1795396331 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.46](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.46.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.843 (1.2 merged into develop) ([`92de55a`](https://github.com/OpenG2P/crop-sown-registry/commit/92de55a87420f8db00b2531a1479a9a3735a339e))

<a id="v-0-0-0-develop-45"></a>

## crop-sown-registry — develop 0.0.0-develop.45 (2026-11-20)

_commit `320589c` · changes since 0.0.0-develop.44_
<!-- build:0.0.0-develop.45 revision:320589c5100b894152848cd8a566f01e9d62c81b ts:1795147416 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.45](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.45.tgz)

### Changes

- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Move to registry platform 0.0.0-develop.721 ([`320589c`](https://github.com/OpenG2P/crop-sown-registry/commit/320589c5100b894152848cd8a566f01e9d62c81b))

<a id="v-0-0-0-develop-44"></a>

## crop-sown-registry — develop 0.0.0-develop.44 (2026-11-07)

_commit `79c4cc3` · changes since 0.0.0-develop.43_
<!-- build:0.0.0-develop.44 revision:79c4cc3566788ff328290c58be56a75a42b8a111 ts:1794011072 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.44](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.44.tgz)

### Changes

- Bumped up RP to 0.0.0-develop.716 ([`79c4cc3`](https://github.com/OpenG2P/crop-sown-registry/commit/79c4cc3566788ff328290c58be56a75a42b8a111))

<a id="v-0-0-0-develop-43"></a>

## crop-sown-registry — develop 0.0.0-develop.43 (2026-10-28)

_commit `83f5f7e` · changes since 0.0.0-develop.41_
<!-- build:0.0.0-develop.43 revision:83f5f7e4a81e1d0b58a83b4da511c54c6eeab5f5 ts:1793152481 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.43](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.43.tgz)

### Summary

- **Major:** Updated RP to version 0.0.0-develop.625, introducing significant changes to the registry.
- Data model adjustment: changed `consentSubjectIdTypes` from UIN to FAYDA_FAN for improved consent lookup functionality.

### Changes

- Bumped up RP to 0.0.0-develop.625 ([`83f5f7e`](https://github.com/OpenG2P/crop-sown-registry/commit/83f5f7e4a81e1d0b58a83b4da511c54c6eeab5f5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Chart: consentSubjectIdTypes UIN → FAYDA_FAN for consent lookup ([`dba6bb2`](https://github.com/OpenG2P/crop-sown-registry/commit/dba6bb289f086ab0ee45c79f20642f385f69ea61))

<a id="v-0-0-0-develop-41"></a>

## crop-sown-registry — develop 0.0.0-develop.41 (2026-10-21)

_commit `b2335d1` · changes since 0.0.0-develop.38_
<!-- build:0.0.0-develop.41 revision:b2335d1b7ce606fa1c4cb91abf6238e08211b468 ts:1792544087 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.41](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.41.tgz)

### Summary

- **Major:** Updated the registry configuration for CSR seed to support insert-or-update for themes, theme values, and languages, ensuring safe re-runs similar to the Farmer Registry.
- Enhanced CSR form functionality by establishing database mapping for ODK descriptions, although a user interface is not yet implemented.
- Version bump to RP 0.0.0-develop.621 to reflect recent changes and improvements.

### Changes

- Bumped up RP to 0.0.0-develop.621 ([`b2335d1`](https://github.com/OpenG2P/crop-sown-registry/commit/b2335d1b7ce606fa1c4cb91abf6238e08211b468))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CSR seed: registry configuration, themes, theme values and languages are insert-or-update (safe to re-run, as in the Farmer Registry) ([`60b7268`](https://github.com/OpenG2P/crop-sown-registry/commit/60b72687cb6ce95ef391729691b5900f8348c8ba))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CSR form: ODK description — the form mapping is set in the database (no screen yet) ([`1588a79`](https://github.com/OpenG2P/crop-sown-registry/commit/1588a79718d5e8efd3a9eadbcec15d2ff2c3313a))

<a id="v-0-0-0-develop-38"></a>

## crop-sown-registry — develop 0.0.0-develop.38 (2026-10-19)

_commit `9a2d71f` · changes since 0.0.0-develop.36_
<!-- build:0.0.0-develop.38 revision:9a2d71fdf96048f95227be0d92dbe16770958138 ts:1792407977 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.38](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.38.tgz)

### Summary

- **Major:** Retired CROP_WHEAT in the ETH pack, replacing it with CROP_BREAD_WHEAT for sample crops.
- Version bump to RP 0.0.0-develop.615.

### Changes

- Bumped up RP version to 0.0.0-develop.615. ([`9a2d71f`](https://github.com/OpenG2P/crop-sown-registry/commit/9a2d71fdf96048f95227be0d92dbe16770958138))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) sample crop CROP_WHEAT -&gt; CROP_BREAD_WHEAT (CROP_WHEAT retired in the ETH pack) ([`e758b63`](https://github.com/OpenG2P/crop-sown-registry/commit/e758b63da091cb0ce61f4b094fc874a513e9c24b))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
