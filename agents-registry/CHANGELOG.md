# agents-registry

_Published automatically._

**Repository:** [github.com/OpenG2P/agents-registry](https://github.com/OpenG2P/agents-registry) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Date | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.27`](#v-0-0-0-develop-27) | 2026-12-09 | develop |  |
| [`0.0.0-develop.26`](#v-0-0-0-develop-26) | 2026-12-09 | develop |  |
| [`0.0.0-develop.23`](#v-0-0-0-develop-23) | 2026-12-09 | develop |  |
| [`0.0.0-develop.22`](#v-0-0-0-develop-22) | 2026-12-09 | develop |  |
| [`0.0.0-develop.21`](#v-0-0-0-develop-21) | 2026-12-09 | develop |  |
| [`0.0.0-develop.20`](#v-0-0-0-develop-20) | 2026-12-08 | develop |  |
| [`0.0.0-develop.18`](#v-0-0-0-develop-18) | 2026-12-08 | develop |  |
| [`0.0.0-develop.17`](#v-0-0-0-develop-17) | 2026-11-30 | develop |  |
| [`0.0.0-develop.15`](#v-0-0-0-develop-15) | 2026-11-29 | develop |  |
| [`0.0.0-develop.14`](#v-0-0-0-develop-14) | 2026-11-29 | develop |  |
| [`0.0.0-develop.13`](#v-0-0-0-develop-13) | 2026-11-28 | develop |  |
| [`0.0.0-develop.12`](#v-0-0-0-develop-12) | 2026-11-26 | develop |  |
| [`0.0.0-develop.10`](#v-0-0-0-develop-10) | 2026-11-24 | develop |  |
| [`0.0.0-develop.9`](#v-0-0-0-develop-9) | 2026-11-24 | develop |  |
| [`0.0.0-develop.8`](#v-0-0-0-develop-8) | 2026-11-24 | develop |  |
| [`0.0.0-develop.7`](#v-0-0-0-develop-7) | 2026-11-24 | develop |  |
| [`0.0.0-develop.6`](#v-0-0-0-develop-6) | 2026-11-24 | develop |  |
| [`0.0.0-develop.5`](#v-0-0-0-develop-5) | 2026-11-23 | develop |  |
| [`0.0.0-develop.4`](#v-0-0-0-develop-4) | 2026-11-23 | develop |  |
| [`0.0.0-develop.2`](#v-0-0-0-develop-2) | 2026-11-23 | develop |  |

# Develop builds

<a id="v-0-0-0-develop-27"></a>

## agents-registry — develop 0.0.0-develop.27 (2026-12-09)

_commit `9f7aec8` · changes since 0.0.0-develop.26_
<!-- build:0.0.0-develop.27 revision:9f7aec8850e41db092a810836c4712651d48d19c ts:1796797532 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.27](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.27.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Register tabs: the label is the tab_id (a translation key, as the platform requires) and the tab text its English translation, so a record no longer fails with SYS-ERR-001 once its tabs are cached ([`9f7aec8`](https://github.com/OpenG2P/agents-registry/commit/9f7aec8850e41db092a810836c4712651d48d19c))

<a id="v-0-0-0-develop-26"></a>

## agents-registry — develop 0.0.0-develop.26 (2026-12-09)

_commit `ba6b233` · changes since 0.0.0-develop.23_
<!-- build:0.0.0-develop.26 revision:ba6b2334880a9178af28a9dd462990b5b1460d98 ts:1796792969 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.26](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.26.tgz)

### Summary

- **Major:** Registry platform 1.3.0-rc.895 released, removing the e2e testing tier and the ability to override unsigned data scope reads.
- Sanity checks now limited to smoke tests only, with the e2e tier completely removed.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`ba6b233`](https://github.com/OpenG2P/agents-registry/commit/ba6b2334880a9178af28a9dd462990b5b1460d98))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Unsigned data scope read override dropped (the platform no longer has the switch) ([`7d2da72`](https://github.com/OpenG2P/agents-registry/commit/7d2da72a2f6164b69d678d8087273bd8dd4ec61b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`c824e41`](https://github.com/OpenG2P/agents-registry/commit/c824e418e29df3e8a09ac9452d839db842045d00))

<a id="v-0-0-0-develop-23"></a>

## agents-registry — develop 0.0.0-develop.23 (2026-12-09)

_commit `ab83b5a` · changes since 0.0.0-develop.22_
<!-- build:0.0.0-develop.23 revision:ab83b5a66d2633ad4afb09473d828e9ef94bee2a ts:1796783473 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.23](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.23.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json refs, was develop) ([`ab83b5a`](https://github.com/OpenG2P/agents-registry/commit/ab83b5a66d2633ad4afb09473d828e9ef94bee2a))

<a id="v-0-0-0-develop-22"></a>

## agents-registry — develop 0.0.0-develop.22 (2026-12-09)

_commit `48a71f0` · changes since 0.0.0-develop.21_
<!-- build:0.0.0-develop.22 revision:48a71f04628fe4e5eb1b145de48b8da9635f0779 ts:1796782352 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.22](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.22.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed) ([`48a71f0`](https://github.com/OpenG2P/agents-registry/commit/48a71f04628fe4e5eb1b145de48b8da9635f0779))

<a id="v-0-0-0-develop-21"></a>

## agents-registry — develop 0.0.0-develop.21 (2026-12-09)

_commit `304b98b` · changes since 0.0.0-develop.20_
<!-- build:0.0.0-develop.21 revision:304b98bf5be96766ac3865396d35679a6645f057 ts:1796731981 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.21](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.21.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`304b98b`](https://github.com/OpenG2P/agents-registry/commit/304b98bf5be96766ac3865396d35679a6645f057))

<a id="v-0-0-0-develop-20"></a>

## agents-registry — develop 0.0.0-develop.20 (2026-12-08)

_commit `c155c8d` · changes since 0.0.0-develop.18_
<!-- build:0.0.0-develop.20 revision:c155c8d042bb7eeeeaee1fba65a06e546ee7c466 ts:1796724195 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.20](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.20.tgz)

### Summary

- **Major:** Registry platform upgraded to version 1.3.0-rc.887, introducing S3 settings and object store configurations using s3* values.
- Object store enhancements: integration of minio* with secret commons-s3, while removing commons-minio dependency.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only ([`c155c8d`](https://github.com/OpenG2P/agents-registry/commit/c155c8d042bb7eeeeaee1fba65a06e546ee7c466))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`96e47fb`](https://github.com/OpenG2P/agents-registry/commit/96e47fb606553aa60cc7fa401f197b5355715e0d))

<a id="v-0-0-0-develop-18"></a>

## agents-registry — develop 0.0.0-develop.18 (2026-12-08)

_commit `9231fc7` · changes since 0.0.0-develop.17_
<!-- build:0.0.0-develop.18 revision:9231fc75457d4e52d16ef92b834e6bf54faaae74 ts:1796688125 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.18](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.18.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`9231fc7`](https://github.com/OpenG2P/agents-registry/commit/9231fc75457d4e52d16ef92b834e6bf54faaae74))

<a id="v-0-0-0-develop-17"></a>

## agents-registry — develop 0.0.0-develop.17 (2026-11-30)

_commit `9c9de12` · changes since 0.0.0-develop.15_
<!-- build:0.0.0-develop.17 revision:9c9de123e60127d709764ad1608aef291c606cd9 ts:1796056778 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.17](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.17.tgz)

### Summary

- **Major:** Migration to a new Redis setup for the Registry platform, consolidating connector queues into the registry's own Redis instance and removing the previous connector Redis DB setting.
- New feature: Integration of "Pull submissions from ODK Central" functionality in the form, enhancing data retrieval for registries with activity registers.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`9c9de12`](https://github.com/OpenG2P/agents-registry/commit/9c9de123e60127d709764ad1608aef291c606cd9))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.862 ("Pull submissions from ODK Central" in the form, for registries with activity registers) ([`afb935c`](https://github.com/OpenG2P/agents-registry/commit/afb935cd7a6c5715b875ce0ad617f2da56e45e56))

<a id="v-0-0-0-develop-15"></a>

## agents-registry — develop 0.0.0-develop.15 (2026-11-29)

_commit `d7763e1` · changes since 0.0.0-develop.14_
<!-- build:0.0.0-develop.15 revision:d7763e16e2d49dd86e0da48a96f99fb487b374bc ts:1795944529 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.15](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.15.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.861 (agent portal and beneficiary API images with the notification connector; staff UI without the unused npm package) ([`d7763e1`](https://github.com/OpenG2P/agents-registry/commit/d7763e16e2d49dd86e0da48a96f99fb487b374bc))

<a id="v-0-0-0-develop-14"></a>

## agents-registry — develop 0.0.0-develop.14 (2026-11-29)

_commit `5dd3a77` · changes since 0.0.0-develop.13_
<!-- build:0.0.0-develop.14 revision:5dd3a77010204b9c855f0b9825980e302c945947 ts:1795917590 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.14](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.14.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry Connector on by default (Redis DB 3; hostname and partner API service from the platform defaults); registry platform develop.859 ([`5dd3a77`](https://github.com/OpenG2P/agents-registry/commit/5dd3a77010204b9c855f0b9825980e302c945947))

<a id="v-0-0-0-develop-13"></a>

## agents-registry — develop 0.0.0-develop.13 (2026-11-28)

_commit `a4f88aa` · changes since 0.0.0-develop.12_
<!-- build:0.0.0-develop.13 revision:a4f88aa1973c5092803a3c3bdc399096abbe41d5 ts:1795831269 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.13](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.13.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.858 (DCI search at /dci/registry/sync/search again; consent subject fields per register) ([`a4f88aa`](https://github.com/OpenG2P/agents-registry/commit/a4f88aa1973c5092803a3c3bdc399096abbe41d5))

<a id="v-0-0-0-develop-12"></a>

## agents-registry — develop 0.0.0-develop.12 (2026-11-26)

_commit `6c180ff` · changes since 0.0.0-develop.10_
<!-- build:0.0.0-develop.12 revision:6c180ffa2b456fdadb5afd814f938302e8c3870a ts:1795680709 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.12](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.12.tgz)

### Summary

- **Major:** Integration of staff and agent portal UIs into the registry platform, with versioning updates and CI image support.
- Enhanced CI/CD processes with updated chart configurations for better deployment management.
- Registry platform version updated to 0.0.0-develop.856, reflecting ongoing development and feature enhancements.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.856 ([`6c180ff`](https://github.com/OpenG2P/agents-registry/commit/6c180ffa2b456fdadb5afd814f938302e8c3870a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff and agent portal UIs built in this repo: ui/staff-ui (from 1.2) and ui/agent-ui wrappers on registry-platform develop with overrides/; images in CI and the chart ([`5c1ca49`](https://github.com/OpenG2P/agents-registry/commit/5c1ca491182b778166ecb15375fa738961d1f453))

<a id="v-0-0-0-develop-10"></a>

## agents-registry — develop 0.0.0-develop.10 (2026-11-24)

_commit `3f82c28` · changes since 0.0.0-develop.9_
<!-- build:0.0.0-develop.10 revision:3f82c28b4a39c4af6b45a3146f04072ba0b6c8b4 ts:1795514880 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.10](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.10.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agents Registry theme: teal colours and an illustration of agents at work; admin's theme choice kept on upgrade; existing installs switched once ([`3f82c28`](https://github.com/OpenG2P/agents-registry/commit/3f82c28b4a39c4af6b45a3146f04072ba0b6c8b4))

<a id="v-0-0-0-develop-9"></a>

## agents-registry — develop 0.0.0-develop.9 (2026-11-24)

_commit `1f9c227` · changes since 0.0.0-develop.8_
<!-- build:0.0.0-develop.9 revision:1f9c227e139cc53a62bf876539c23da968d492f0 ts:1795499995 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.9](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.9.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agent ID read-only in the form: no section-editable on a section with a read-only field (it overrode widget-readonly) ([`1f9c227`](https://github.com/OpenG2P/agents-registry/commit/1f9c227e139cc53a62bf876539c23da968d492f0))

<a id="v-0-0-0-develop-8"></a>

## agents-registry — develop 0.0.0-develop.8 (2026-11-24)

_commit `a29d2e2` · changes since 0.0.0-develop.7_
<!-- build:0.0.0-develop.8 revision:a29d2e282a24cdf670db752432ad81e5263dbe4b ts:1795495768 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.8](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.8.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) RP 0.0.0-develop.849: approval policies and demo staff users only with Load Sample Data; templates always uploaded (loadTemplates removed); Master Data token kept in threads ([`a29d2e2`](https://github.com/OpenG2P/agents-registry/commit/a29d2e282a24cdf670db752432ad81e5263dbe4b))

<a id="v-0-0-0-develop-7"></a>

## agents-registry — develop 0.0.0-develop.7 (2026-11-24)

_commit `6028077` · changes since 0.0.0-develop.6_
<!-- build:0.0.0-develop.7 revision:6028077f06851eb8079460802152f7a61f792055 ts:1795495399 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.7](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.7.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sample agents only for the country Master Data holds: no fallback without Master Data or for unknown areas; db-seed stops with the reason ([`6028077`](https://github.com/OpenG2P/agents-registry/commit/6028077f06851eb8079460802152f7a61f792055))

<a id="v-0-0-0-develop-6"></a>

## agents-registry — develop 0.0.0-develop.6 (2026-11-24)

_commit `edc1881` · changes since 0.0.0-develop.5_
<!-- build:0.0.0-develop.6 revision:edc1881f78a8eefab9e7e75795b928cd4f5af699 ts:1795482506 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.6](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.6.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) RP 0.0.0-develop.847: API hostnames &lt;release&gt;-&lt;api&gt;-api, audit source per release ([`edc1881`](https://github.com/OpenG2P/agents-registry/commit/edc1881f78a8eefab9e7e75795b928cd4f5af699))

<a id="v-0-0-0-develop-5"></a>

## agents-registry — develop 0.0.0-develop.5 (2026-11-23)

_commit `91023a6` · changes since 0.0.0-develop.4_
<!-- build:0.0.0-develop.5 revision:91023a6ba30f9e41b9b0fb0ee768a6e0386bc51c ts:1795412030 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.5](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.5.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.845 (fastapi-common JWT classes; Partner API and Consent form groups) ([`91023a6`](https://github.com/OpenG2P/agents-registry/commit/91023a6ba30f9e41b9b0fb0ee768a6e0386bc51c))

<a id="v-0-0-0-develop-4"></a>

## agents-registry — develop 0.0.0-develop.4 (2026-11-23)

_commit `519423f` · changes since 0.0.0-develop.2_
<!-- build:0.0.0-develop.4 revision:519423fa2f60e8f15c2b91aecfc7a3b50121f952 ts:1795404144 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.4](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.4.tgz)

### Summary

- New feature implementation: integrated VC issuance with the agent-portal-api image, including agent_vc_view and OpenG2PAgentCredential, alongside updated card design.
- Configuration updates: disabled consent paths and data-scope catalogue for the beneficiary portal, with registry connector defaults adjusted accordingly.
- Documentation enhancement: updated READMEs to link to the official documentation on docs.openg2p.org.
- Testing improvements: added new tests to ensure functionality and reliability of the Agents Registry features.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agents Registry: consent paths and data-scope catalogue off, beneficiary portal off, registry connector defaults; VC issuance wired (agent-portal-api image, agent_vc_view, OpenG2PAgentCredential, card design; registrant-authentication flag kept across re-seeds); tests ([`519423f`](https://github.com/OpenG2P/agents-registry/commit/519423fa2f60e8f15c2b91aecfc7a3b50121f952))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agents Registry READMEs point to the documentation on docs.openg2p.org ([`425bfb2`](https://github.com/OpenG2P/agents-registry/commit/425bfb289a24cc061bba87cdf9a7cf0c8b3269a8))

<a id="v-0-0-0-develop-2"></a>

## agents-registry — develop 0.0.0-develop.2 (2026-11-23)

_commit `bbcc895` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.2 revision:bbcc895b4a87a5fd73a63a9766c58547b952c697 ts:1795401259 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.2](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.2.tgz)

### Summary

- **Major:** Introduction of the Agents Registry feature, including a comprehensive reference for agents serving farmers, with an 8-digit Agent ID, personal details, employment status, and service qualifications.
- Enhanced functionality with an AgentTraining activity register that tracks trainings and certifications, providing a per-agent summary and reporting views.
- Implementation of data integrity measures, including duplicate checks and AWE approvals for agent entries.
- Initial setup includes seed SQL generated from scripts, sample agents, and training data, along with visual reporting elements like charts and images.
- Comprehensive testing framework established to ensure reliability and performance of the new features.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agents Registry: reference registry of agents who serve farmers — Agent register (8-digit Agent ID, person, national ID, contact, employment, current assignment, service status; specializations and qualifications), AWE approvals, duplicate check; AgentTraining activity register (trainings, certifications, per-agent summary); reporting views; seed SQL generated from scripts/agents_definitions.py; sample agents from the country pack and sample trainings; images, chart, CI; tests ([`bbcc895`](https://github.com/OpenG2P/agents-registry/commit/bbcc895b4a87a5fd73a63a9766c58547b952c697))
- Initial commit ([`7c165be`](https://github.com/OpenG2P/agents-registry/commit/7c165be208f1b271531fb4716a8d3162180fc7f0))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
