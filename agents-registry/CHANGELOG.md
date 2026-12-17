# agents-registry

_Published automatically._

**Repository:** [github.com/OpenG2P/agents-registry](https://github.com/OpenG2P/agents-registry) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.38`](#v-0-0-0-develop-38) | 2026-12-17 <span class="time">01:29</span> | develop |  |
| [`1.0.2`](#v-1-0-2) | 2026-12-14 <span class="time">17:08</span> | release |  |
| [`0.0.0-develop.37`](#v-0-0-0-develop-37) | 2026-12-14 <span class="time">17:04</span> | develop |  |
| [`0.0.0-develop.34`](#v-0-0-0-develop-34) | 2026-12-14 <span class="time">05:19</span> | develop |  |
| [`1.0.1`](#v-1-0-1) | 2026-12-13 <span class="time">13:01</span> | release |  |
| [`0.0.0-develop.33`](#v-0-0-0-develop-33) | 2026-12-13 <span class="time">12:46</span> | develop |  |
| [`1.0.0`](#v-1-0-0) | 2026-12-13 <span class="time">10:48</span> | release |  |
| [`0.0.0-develop.32`](#v-0-0-0-develop-32) | 2026-12-13 <span class="time">10:37</span> | develop |  |
| [`0.0.0-develop.31`](#v-0-0-0-develop-31) | 2026-12-11 <span class="time">07:34</span> | develop |  |
| [`0.0.0-develop.29`](#v-0-0-0-develop-29) | 2026-12-10 <span class="time">08:36</span> | develop |  |
| [`0.0.0-develop.28`](#v-0-0-0-develop-28) | 2026-12-10 | develop |  |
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

# Releases

<a id="v-1-0-2"></a>

## agents-registry 1.0.2 — 2026-12-14 <span class="time">17:08 UTC</span>

<!-- build:1.0.2 revision:f9555192e8babc831d8cdcbde8eea3086587cc15 ts:1797266853 -->

_commit `f955519` · changes since release 1.0.1_

**Same artifact as [`0.0.0-develop.37`](#v-0-0-0-develop-37)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-agents-registry 1.0.2](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-1.0.2.tgz)

### Release notes

Agents Registry 1.0.2 (Agri Stack 1.0.1)

On Registry Platform 1.3.2, with its fixes: changing the activity type keeps only the new type's fields ([G2P-6039](https://openg2p.atlassian.net/browse/G2P-6039), [G2P-6047](https://openg2p.atlassian.net/browse/G2P-6047)); approving a change keeps a generated record ID ([G2P-6043](https://openg2p.atlassian.net/browse/G2P-6043)); change requests are listed under the record's current name ([G2P-6051](https://openg2p.atlassian.net/browse/G2P-6051)); recording from a page whose record is not the activity's subject no longer links that record ([G2P-6054](https://openg2p.atlassian.net/browse/G2P-6054)); missing translations no longer flood the browser console ([G2P-6048](https://openg2p.atlassian.net/browse/G2P-6048)); the Staff Portal retries a read on a dropped connection ([G2P-6053](https://openg2p.atlassian.net/browse/G2P-6053)); long values wrap on the crop season page ([G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042)).

Also: the intake form shows a readable name ([G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040)); readable Agent list column and section names ([G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050)).

### Summary

- Registry updates: pinned Registry Platform to version 1.3.2 and extension to 1.0.2 for Agri Stack 1.0.1 compatibility.
- User interface enhancements: improved readability with translated names for the Agent list and change requests, and updated the agent intake form display in the staff portal menus.
- Documentation improvements: updated README with new links to the Agents Registry's location under the Registry product.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`f955519`](https://github.com/OpenG2P/agents-registry/commit/f9555192e8babc831d8cdcbde8eea3086587cc15))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Agent list and in change requests: the generator adds the list columns, the child sections' columns (by field name) and the sections (by section mnemonic) to the registry's translations, and stops if two registers label a field differently ([`d47d13e`](https://github.com/OpenG2P/agents-registry/commit/d47d13e8f142edc60de47bd81993b5410902de6c))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) The agent intake form shows as "Agent Intake Form" (was agent_intake_form) in the staff portal menus: the seed generator adds the intake form's name to the registry's translations ([`b47f3c1`](https://github.com/OpenG2P/agents-registry/commit/b47f3c183473c8096ce3cc486f390d1ed1db0dc1))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) README: docs links to the Agents Registry's new place under the Registry product ([`23bc3b5`](https://github.com/OpenG2P/agents-registry/commit/23bc3b517793c881bfa98a439fddb0a9c103dd63))

<a id="v-1-0-1"></a>

## agents-registry 1.0.1 — 2026-12-13 <span class="time">13:01 UTC</span>

<!-- build:1.0.1 revision:f52a134a23f8b6c25c8dd37b8cfdeb8cf58df243 ts:1797165783 -->

_commit `f52a134` · changes since release 1.0.0_

**Same artifact as [`0.0.0-develop.33`](#v-0-0-0-develop-33)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-agents-registry 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-1.0.1.tgz)

### Release notes

Agents Registry 1.0.1 (Agri Stack 1.0.0)

On Registry Platform 1.3.1, which pins the Postgres Init image inside ID Generator. Otherwise as 1.0.0.

### Summary

- Dependency updates: pinned Registry Platform to version 1.3.1, updated extension to version 1.0.1 for Agri Stack 1.0.0 release.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`f52a134`](https://github.com/OpenG2P/agents-registry/commit/f52a134a23f8b6c25c8dd37b8cfdeb8cf58df243))

<a id="v-1-0-0"></a>

## agents-registry 1.0.0 — 2026-12-13 <span class="time">10:48 UTC</span>

<!-- build:1.0.0 revision:a029223cd576d58841f1484bd026f9dea2ce1d15 ts:1797157998 -->

_commit `a029223` · first release_

**Same artifact as [`0.0.0-develop.32`](#v-0-0-0-develop-32)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-agents-registry 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-1.0.0.tgz)

### Release notes

Agents Registry 1.0.0 (Agri Stack 1.0.0)

First release: the generic reference registry of field agents on Registry Platform 1.3.0, with the Agents Registry lists from OpenG2P Data. Pinned: Registry Platform 1.3.0 (images, chart and UI source), OpenG2P Data 1.0.0.

### Summary

- **Major:** Registry Platform 1.3.0 released, introducing significant updates including a new object store at the public Garage host for attachments and record images, and improved handling of activity registers.
- Enhancements to the UI and functionality: the approval inbox now displays only the current registry's requests, and record forms enforce required fields before saving.
- Configuration changes: S3 settings are now sourced from specific values, and the platform has dropped the unsigned data scope read override and the e2e testing tier, simplifying the testing process.
- Improved error handling: the tab labels now correctly reference translation keys, preventing SYS-ERR-001 when caching tabs.
- Dependency updates: pinned versions for Registry Platform and OpenG2P Data to ensure stability for the Agri Stack 1.0.0 release, with adjustments to Redis settings for the Registry Connector.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source) and OpenG2P Data 1.0.0 (was develop), for the Agri Stack 1.0.0 release ([`a029223`](https://github.com/OpenG2P/agents-registry/commit/a029223cd576d58841f1484bd026f9dea2ce1d15))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`1a1c775`](https://github.com/OpenG2P/agents-registry/commit/1a1c775808f337ed7070d08016411652fb637511))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`ae00936`](https://github.com/OpenG2P/agents-registry/commit/ae00936b6814a5920e2021eaffd278c9547b3946))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`a94a52d`](https://github.com/OpenG2P/agents-registry/commit/a94a52d13334f0a8ae2a247e5994a3dfe21e21bd))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`32c9e4b`](https://github.com/OpenG2P/agents-registry/commit/32c9e4b35e5db9723a594b12c8d5246a583d5408))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Register tabs: the label is the tab_id (a translation key, as the platform requires) and the tab text its English translation, so a record no longer fails with SYS-ERR-001 once its tabs are cached ([`9f7aec8`](https://github.com/OpenG2P/agents-registry/commit/9f7aec8850e41db092a810836c4712651d48d19c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`ba6b233`](https://github.com/OpenG2P/agents-registry/commit/ba6b2334880a9178af28a9dd462990b5b1460d98))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Unsigned data scope read override dropped (the platform no longer has the switch) ([`7d2da72`](https://github.com/OpenG2P/agents-registry/commit/7d2da72a2f6164b69d678d8087273bd8dd4ec61b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`c824e41`](https://github.com/OpenG2P/agents-registry/commit/c824e418e29df3e8a09ac9452d839db842045d00))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json refs, was develop) ([`ab83b5a`](https://github.com/OpenG2P/agents-registry/commit/ab83b5a66d2633ad4afb09473d828e9ef94bee2a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed) ([`48a71f0`](https://github.com/OpenG2P/agents-registry/commit/48a71f04628fe4e5eb1b145de48b8da9635f0779))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`304b98b`](https://github.com/OpenG2P/agents-registry/commit/304b98bf5be96766ac3865396d35679a6645f057))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only ([`c155c8d`](https://github.com/OpenG2P/agents-registry/commit/c155c8d042bb7eeeeaee1fba65a06e546ee7c466))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`96e47fb`](https://github.com/OpenG2P/agents-registry/commit/96e47fb606553aa60cc7fa401f197b5355715e0d))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`9231fc7`](https://github.com/OpenG2P/agents-registry/commit/9231fc75457d4e52d16ef92b834e6bf54faaae74))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`9c9de12`](https://github.com/OpenG2P/agents-registry/commit/9c9de123e60127d709764ad1608aef291c606cd9))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.862 ("Pull submissions from ODK Central" in the form, for registries with activity registers) ([`afb935c`](https://github.com/OpenG2P/agents-registry/commit/afb935cd7a6c5715b875ce0ad617f2da56e45e56))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.861 (agent portal and beneficiary API images with the notification connector; staff UI without the unused npm package) ([`d7763e1`](https://github.com/OpenG2P/agents-registry/commit/d7763e16e2d49dd86e0da48a96f99fb487b374bc))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry Connector on by default (Redis DB 3; hostname and partner API service from the platform defaults); registry platform develop.859 ([`5dd3a77`](https://github.com/OpenG2P/agents-registry/commit/5dd3a77010204b9c855f0b9825980e302c945947))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.858 (DCI search at /dci/registry/sync/search again; consent subject fields per register) ([`a4f88aa`](https://github.com/OpenG2P/agents-registry/commit/a4f88aa1973c5092803a3c3bdc399096abbe41d5))

# Develop builds

<a id="v-0-0-0-develop-38"></a>

## agents-registry — develop 0.0.0-develop.38 (2026-12-17 <span class="time">01:29 UTC</span>)

_commit `e568cd0` · changes since 0.0.0-develop.37_
<!-- build:0.0.0-develop.38 revision:e568cd02c1bf651dd3285987f80a11e582b77b8b ts:1797470601 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.38](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.38.tgz)

### Changes

- [G2P-6052](https://openg2p.atlassian.net/browse/G2P-6052) [G2P-6059](https://openg2p.atlassian.net/browse/G2P-6059) [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6061](https://openg2p.atlassian.net/browse/G2P-6061) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) [G2P-6064](https://openg2p.atlassian.net/browse/G2P-6064) Bumped up RP to 1.3.3-rc.928 (images and chart), staff portal UI built from RP branch 1.3 (was the 1.3.2 tag): activity types can require verified prior types, a rejected once-only activity must be corrected or voided first, rule messages use display names, context status history, a rejected correction restores the activity it corrected, current-state figures that no longer apply are cleared; staff portal: status filter and Columns menu on Current state, status history on a context page, Attached Documents shown only when a change request has documents ([`e568cd0`](https://github.com/OpenG2P/agents-registry/commit/e568cd02c1bf651dd3285987f80a11e582b77b8b))

<a id="v-0-0-0-develop-37"></a>

## agents-registry — develop 0.0.0-develop.37 (2026-12-14 <span class="time">17:04 UTC</span>)

_commit `f955519` · changes since 0.0.0-develop.34_
<!-- build:0.0.0-develop.37 revision:f9555192e8babc831d8cdcbde8eea3086587cc15 ts:1797266853 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.37](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.37.tgz)

### Summary

- Enhancements to user interface: improved readability with human-friendly names for the Agent list and change requests, and updated the agent intake form display in the staff portal menus.
- Registry updates: pinned Registry Platform to version 1.3.2 and extension version to 1.0.2 for compatibility with Agri Stack 1.0.1 release.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`f955519`](https://github.com/OpenG2P/agents-registry/commit/f9555192e8babc831d8cdcbde8eea3086587cc15))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Agent list and in change requests: the generator adds the list columns, the child sections' columns (by field name) and the sections (by section mnemonic) to the registry's translations, and stops if two registers label a field differently ([`d47d13e`](https://github.com/OpenG2P/agents-registry/commit/d47d13e8f142edc60de47bd81993b5410902de6c))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) The agent intake form shows as "Agent Intake Form" (was agent_intake_form) in the staff portal menus: the seed generator adds the intake form's name to the registry's translations ([`b47f3c1`](https://github.com/OpenG2P/agents-registry/commit/b47f3c183473c8096ce3cc486f390d1ed1db0dc1))

<a id="v-0-0-0-develop-34"></a>

## agents-registry — develop 0.0.0-develop.34 (2026-12-14 <span class="time">05:19 UTC</span>)

_commit `23bc3b5` · changes since 0.0.0-develop.33_
<!-- build:0.0.0-develop.34 revision:23bc3b517793c881bfa98a439fddb0a9c103dd63 ts:1797225254 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.34](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.34.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) README: docs links to the Agents Registry's new place under the Registry product ([`23bc3b5`](https://github.com/OpenG2P/agents-registry/commit/23bc3b517793c881bfa98a439fddb0a9c103dd63))

<a id="v-0-0-0-develop-33"></a>

## agents-registry — develop 0.0.0-develop.33 (2026-12-13 <span class="time">12:46 UTC</span>)

_commit `f52a134` · changes since 0.0.0-develop.32_
<!-- build:0.0.0-develop.33 revision:f52a134a23f8b6c25c8dd37b8cfdeb8cf58df243 ts:1797165783 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.33](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.33.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`f52a134`](https://github.com/OpenG2P/agents-registry/commit/f52a134a23f8b6c25c8dd37b8cfdeb8cf58df243))

<a id="v-0-0-0-develop-32"></a>

## agents-registry — develop 0.0.0-develop.32 (2026-12-13 <span class="time">10:37 UTC</span>)

_commit `a029223` · changes since 0.0.0-develop.31_
<!-- build:0.0.0-develop.32 revision:a029223cd576d58841f1484bd026f9dea2ce1d15 ts:1797157998 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.32](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.32.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source) and OpenG2P Data 1.0.0 (was develop), for the Agri Stack 1.0.0 release ([`a029223`](https://github.com/OpenG2P/agents-registry/commit/a029223cd576d58841f1484bd026f9dea2ce1d15))

<a id="v-0-0-0-develop-31"></a>

## agents-registry — develop 0.0.0-develop.31 (2026-12-11 <span class="time">07:34 UTC</span>)

_commit `1a1c775` · changes since 0.0.0-develop.29_
<!-- build:0.0.0-develop.31 revision:1a1c775808f337ed7070d08016411652fb637511 ts:1796974055 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.31](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.31.tgz)

### Summary

- **Major:** Registry platform updated to version 1.3.0-rc.917, introducing a new activity register that handles subjects with no records and improves document link handling by defaulting to the public Garage host for attachments and record images.
- Enhanced user experience: Approval inbox and task counts now reflect only the current registry's requests, streamlining task management.
- Infrastructure changes: Object store configuration updated to utilize the public Garage host with HTTPS, ensuring secure access to attachments.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`1a1c775`](https://github.com/OpenG2P/agents-registry/commit/1a1c775808f337ed7070d08016411652fb637511))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`ae00936`](https://github.com/OpenG2P/agents-registry/commit/ae00936b6814a5920e2021eaffd278c9547b3946))

<a id="v-0-0-0-develop-29"></a>

## agents-registry — develop 0.0.0-develop.29 (2026-12-10 <span class="time">08:36 UTC</span>)

_commit `a94a52d` · changes since 0.0.0-develop.28_
<!-- build:0.0.0-develop.29 revision:a94a52d13334f0a8ae2a247e5994a3dfe21e21bd ts:1796891472 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.29](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.29.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`a94a52d`](https://github.com/OpenG2P/agents-registry/commit/a94a52d13334f0a8ae2a247e5994a3dfe21e21bd))

<a id="v-0-0-0-develop-28"></a>

## agents-registry — develop 0.0.0-develop.28 (2026-12-10)

_commit `32c9e4b` · changes since 0.0.0-develop.27_
<!-- build:0.0.0-develop.28 revision:32c9e4b35e5db9723a594b12c8d5246a583d5408 ts:1796868420 -->

**Chart:** [openg2p-agents-registry 0.0.0-develop.28](https://openg2p.github.io/openg2p-helm/openg2p-agents-registry-0.0.0-develop.28.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`32c9e4b`](https://github.com/OpenG2P/agents-registry/commit/32c9e4b35e5db9723a594b12c8d5246a583d5408))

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

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
