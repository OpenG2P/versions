# live-stock-registry

_Published automatically._

**Repository:** [github.com/OpenG2P/live-stock-registry](https://github.com/OpenG2P/live-stock-registry) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.34`](#v-0-0-0-develop-34) | 2026-12-31 <span class="time">04:38</span> | develop |  |
| [`0.0.0-develop.33`](#v-0-0-0-develop-33) | 2026-12-29 <span class="time">10:27</span> | develop |  |
| [`0.0.0-develop.32`](#v-0-0-0-develop-32) | 2026-12-19 <span class="time">02:52</span> | develop |  |
| [`0.0.0-develop.31`](#v-0-0-0-develop-31) | 2026-12-17 <span class="time">10:05</span> | develop |  |
| [`0.0.0-develop.30`](#v-0-0-0-develop-30) | 2026-12-17 <span class="time">01:28</span> | develop |  |
| [`1.0.2`](#v-1-0-2) | 2026-12-14 <span class="time">17:07</span> | release |  |
| [`0.0.0-develop.28`](#v-0-0-0-develop-28) | 2026-12-14 <span class="time">17:03</span> | develop |  |
| [`0.0.0-develop.25`](#v-0-0-0-develop-25) | 2026-12-14 <span class="time">05:18</span> | develop |  |
| [`1.0.1`](#v-1-0-1) | 2026-12-13 <span class="time">12:59</span> | release |  |
| [`0.0.0-develop.24`](#v-0-0-0-develop-24) | 2026-12-13 <span class="time">12:47</span> | develop |  |
| [`1.0.0`](#v-1-0-0) | 2026-12-13 <span class="time">10:46</span> | release |  |
| [`0.0.0-develop.23`](#v-0-0-0-develop-23) | 2026-12-13 <span class="time">10:36</span> | develop |  |
| [`0.0.0-develop.22`](#v-0-0-0-develop-22) | 2026-12-11 <span class="time">07:34</span> | develop |  |
| [`0.0.0-develop.20`](#v-0-0-0-develop-20) | 2026-12-10 <span class="time">08:38</span> | develop |  |
| [`0.0.0-develop.19`](#v-0-0-0-develop-19) | 2026-12-10 | develop |  |
| [`0.0.0-develop.18`](#v-0-0-0-develop-18) | 2026-12-09 | develop |  |
| [`0.0.0-develop.17`](#v-0-0-0-develop-17) | 2026-12-09 | develop |  |
| [`0.0.0-develop.15`](#v-0-0-0-develop-15) | 2026-12-09 | develop |  |
| [`0.0.0-develop.14`](#v-0-0-0-develop-14) | 2026-12-09 | develop |  |
| [`0.0.0-develop.13`](#v-0-0-0-develop-13) | 2026-12-09 | develop |  |
| [`0.0.0-develop.12`](#v-0-0-0-develop-12) | 2026-12-08 | develop |  |
| [`0.0.0-develop.10`](#v-0-0-0-develop-10) | 2026-12-08 | develop |  |
| [`0.0.0-develop.9`](#v-0-0-0-develop-9) | 2026-11-30 | develop |  |

# Releases

<a id="v-1-0-2"></a>

## live-stock-registry 1.0.2 — 2026-12-14 <span class="time">17:07 UTC</span>

<!-- build:1.0.2 revision:268cc74e16cf767c751087b3a8b61c5abd4934fe ts:1797266853 -->

_commit `268cc74` · changes since release 1.0.1_

**Same artifact as [`0.0.0-develop.28`](#v-0-0-0-develop-28)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-livestock-registry 1.0.2](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-1.0.2.tgz)

### Release notes

Livestock Registry 1.0.2 (Agri Stack 1.0.1)

On Registry Platform 1.3.2, with its fixes: changing the activity type keeps only the new type's fields ([G2P-6039](https://openg2p.atlassian.net/browse/G2P-6039), [G2P-6047](https://openg2p.atlassian.net/browse/G2P-6047)); approving a change keeps a generated record ID ([G2P-6043](https://openg2p.atlassian.net/browse/G2P-6043)); change requests are listed under the record's current name ([G2P-6051](https://openg2p.atlassian.net/browse/G2P-6051)); recording from a page whose record is not the activity's subject no longer links that record ([G2P-6054](https://openg2p.atlassian.net/browse/G2P-6054)); missing translations no longer flood the browser console ([G2P-6048](https://openg2p.atlassian.net/browse/G2P-6048)); the Staff Portal retries a read on a dropped connection ([G2P-6053](https://openg2p.atlassian.net/browse/G2P-6053)); long values wrap on the crop season page ([G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042)).

Also: the intake forms show readable names ([G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040)); readable Animal and Veterinarian list column and section names ([G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050)).

### Summary

- Enhancements to user interface: improved readability with named columns for Animal and Veterinarian lists, and updated intake form labels in the staff portal menus.
- Documentation updates: README now includes links to the Livestock Registry's new location under the Registry product.
- Dependency management: pinned Registry Platform to version 1.3.2 and updated extension version to 1.0.2 for the Agri Stack 1.0.1 release.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`268cc74`](https://github.com/OpenG2P/live-stock-registry/commit/268cc74e16cf767c751087b3a8b61c5abd4934fe))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Animal and Veterinarian lists and in change requests: the generator adds the list columns (by field name) and the sections (by section mnemonic) to the registry's translations; fields the two lists label differently get one shared name (ID, Name, Area), and the generator stops if a new one has none ([`8864d04`](https://github.com/OpenG2P/live-stock-registry/commit/8864d045c020ca76f86362d7e899e48c7dcba7f7))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) Intake forms show as "Animal Intake Form" and "Veterinarian Intake Form" (were their snake_case mnemonics) in the staff portal menus: the seed generator adds each intake form's name to the registry's translations ([`897285a`](https://github.com/OpenG2P/live-stock-registry/commit/897285a55402d82eddc79968e8e200177d7560a5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) README: docs links to the Livestock Registry's new place under the Registry product ([`47349b9`](https://github.com/OpenG2P/live-stock-registry/commit/47349b9ffc9e1a082e4ea9aa4cfa0c3035686d39))

<a id="v-1-0-1"></a>

## live-stock-registry 1.0.1 — 2026-12-13 <span class="time">12:59 UTC</span>

<!-- build:1.0.1 revision:f99a9a4d4b015b2fcb6e11f77cfabe4f8244d35b ts:1797165736 -->

_commit `f99a9a4` · changes since release 1.0.0_

**Same artifact as [`0.0.0-develop.24`](#v-0-0-0-develop-24)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-livestock-registry 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-1.0.1.tgz)

### Release notes

Livestock Registry 1.0.1 (Agri Stack 1.0.0)

On Registry Platform 1.3.1, which pins the Postgres Init image inside ID Generator. Otherwise as 1.0.0.

### Summary

- Dependency updates: pinned Registry Platform to version 1.3.1 and extension to version 1.0.1 for compatibility with Agri Stack 1.0.0.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`f99a9a4`](https://github.com/OpenG2P/live-stock-registry/commit/f99a9a4d4b015b2fcb6e11f77cfabe4f8244d35b))

<a id="v-1-0-0"></a>

## live-stock-registry 1.0.0 — 2026-12-13 <span class="time">10:46 UTC</span>

<!-- build:1.0.0 revision:71f7faa8671bcf4b69af6618daf9171e59b4b2a0 ts:1797157951 -->

_commit `71f7faa` · first release_

**Same artifact as [`0.0.0-develop.23`](#v-0-0-0-develop-23)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-livestock-registry 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-1.0.0.tgz)

### Release notes

Livestock Registry 1.0.0 (Agri Stack 1.0.0)

First release: the livestock-department registry of animals and their events (vaccinations, treatments, sales, deaths) on Registry Platform 1.3.0, with the Livestock lists from OpenG2P Data. Pinned: Registry Platform 1.3.0 (images, chart and UI source), OpenG2P Data 1.0.0.

### Summary

- **Major:** Registry platform updated to version 1.3.0, introducing significant features such as improved activity register handling, public object store integration, and enhanced API configurations for staff and agent interactions.
- Object store enhancements: attachments and record images now open in the browser via the public Garage host, and S3 settings have been refined to use specific values for the new registry platform.
- UI improvements: the user interface is now built from the updated registry platform, with better handling of record forms and tab translations to prevent errors during caching.
- Testing framework changes: the e2e testing tier has been removed in favor of smoke checks only, streamlining the testing process.
- Configuration adjustments: the registry platform now includes refined settings for Redis and PostgreSQL, ensuring better performance and compliance with naming limits.
- Data handling updates: sample animals are now read from a shared JSON file, enhancing consistency across registries, while the activity register's ODK Central pull is enabled by default.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source) and OpenG2P Data 1.0.0 (was develop), for the Agri Stack 1.0.0 release ([`71f7faa`](https://github.com/OpenG2P/live-stock-registry/commit/71f7faa8671bcf4b69af6618daf9171e59b4b2a0))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`bab8fe0`](https://github.com/OpenG2P/live-stock-registry/commit/bab8fe05a3f2d907f08d8bf56e2006e9f1e5f9f2))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`75cb368`](https://github.com/OpenG2P/live-stock-registry/commit/75cb3680dc344a7631284a5938b51be04ac87c7c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`0ff1978`](https://github.com/OpenG2P/live-stock-registry/commit/0ff19781b53cfc99d0064f6af587cd7c55b5bd63))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`0ac078a`](https://github.com/OpenG2P/live-stock-registry/commit/0ac078ab94b02615cc332cec4a53d204183e04ef))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Register tabs: the label is the tab_id (a translation key, as the platform requires) and the tab text its English translation, so a record no longer fails with SYS-ERR-001 once its tabs are cached ([`c386410`](https://github.com/OpenG2P/live-stock-registry/commit/c3864102e11e608081dcac80ee66c660c720db49))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`b29807e`](https://github.com/OpenG2P/live-stock-registry/commit/b29807e7b7a209233103f23d42cd12e217a4a68e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`2b2f1c1`](https://github.com/OpenG2P/live-stock-registry/commit/2b2f1c1549253bcd88f5e6a91e1c304a0f4c832f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json refs, was develop) ([`eebb3c2`](https://github.com/OpenG2P/live-stock-registry/commit/eebb3c2af0574b7966c051e3ed14be6cf6cd50cd))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed) ([`1f13a46`](https://github.com/OpenG2P/live-stock-registry/commit/1f13a466380ae69fe24780091a17ff1b6bb0f906))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`50b3f70`](https://github.com/OpenG2P/live-stock-registry/commit/50b3f70a18f1c83546249eec04f392e128da8059))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only ([`6db459a`](https://github.com/OpenG2P/live-stock-registry/commit/6db459a0ff1ea0ce4822631121a446ce31997b9a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`59dc0ef`](https://github.com/OpenG2P/live-stock-registry/commit/59dc0ef911889509012446bded6b891ac0f87a64))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`7435d27`](https://github.com/OpenG2P/live-stock-registry/commit/7435d27dbf457d1065a233c272fbf98834f29dee))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`1bea409`](https://github.com/OpenG2P/live-stock-registry/commit/1bea409e715d67575c681aae370fd341b3e39b63))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.862 ("Pull submissions from ODK Central" in the form, for registries with activity registers) ([`a1448ed`](https://github.com/OpenG2P/live-stock-registry/commit/a1448edca8229d409bb04758216cd4e9378b8344))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.861 (agent portal and beneficiary API images with the notification connector; staff UI without the unused npm package) ([`f14da87`](https://github.com/OpenG2P/live-stock-registry/commit/f14da876e4e5d62cac944a747e44dfdd03fbdaf5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry Connector on by default (Redis DB 4); registry platform develop.859 ([`08a794d`](https://github.com/OpenG2P/live-stock-registry/commit/08a794d9f29fd496bce07a1169fa9de53f081421))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.858 (DCI search at /dci/registry/sync/search again; consent subject fields per register) ([`77f787a`](https://github.com/OpenG2P/live-stock-registry/commit/77f787a3b26ecfe3ff7e10d3e9498e1c620bfb46))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sample animals read from the pack's samples/animals.json (shared with the Farmer Registry's sample herds) instead of being derived in the loader; animal codes test runs in checks ([`5747ca8`](https://github.com/OpenG2P/live-stock-registry/commit/5747ca802fd268e231e9e8b4c8f94c01f6e62853))

# Develop builds

<a id="v-0-0-0-develop-34"></a>

## live-stock-registry — develop 0.0.0-develop.34 (2026-12-31 <span class="time">04:38 UTC</span>)

_commit `d15da4b` · changes since 0.0.0-develop.33_
<!-- build:0.0.0-develop.34 revision:d15da4bdd82bfd0215632585e6a136fd66bd766a ts:1798613989 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.34](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.34.tgz)

### Changes

- [G2P-6072](https://openg2p.atlassian.net/browse/G2P-6072) Livestock events: the new registered owner can sell an animal again on the day they bought it; the limit of one sale per day is removed, as a second sale by anyone else is already refused ([`d15da4b`](https://github.com/OpenG2P/live-stock-registry/commit/d15da4bdd82bfd0215632585e6a136fd66bd766a))

<a id="v-0-0-0-develop-33"></a>

## live-stock-registry — develop 0.0.0-develop.33 (2026-12-29 <span class="time">10:27 UTC</span>)

_commit `0a97644` · changes since 0.0.0-develop.32_
<!-- build:0.0.0-develop.33 revision:0a97644dfb7f6af25cde43d15d4147fe86f0b413 ts:1798539709 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.33](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.33.tgz)

### Changes

- [G2P-6072](https://openg2p.atlassian.net/browse/G2P-6072) [G2P-6073](https://openg2p.atlassian.net/browse/G2P-6073) Bumped up RP to 1.3.3-rc.935 (images and chart); livestock events: an animal already sold can be sold again only by its new registered owner; no event on or after the day the animal died, earlier ones still accepted with a warning; no event before its birth ([`0a97644`](https://github.com/OpenG2P/live-stock-registry/commit/0a97644dfb7f6af25cde43d15d4147fe86f0b413))

<a id="v-0-0-0-develop-32"></a>

## live-stock-registry — develop 0.0.0-develop.32 (2026-12-19 <span class="time">02:52 UTC</span>)

_commit `5613181` · changes since 0.0.0-develop.31_
<!-- build:0.0.0-develop.32 revision:56131814adb9018cf18363925925a5fef374091a ts:1797648440 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.32](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.32.tgz)

### Changes

- [G2P-6068](https://openg2p.atlassian.net/browse/G2P-6068) [G2P-6069](https://openg2p.atlassian.net/browse/G2P-6069) [G2P-6070](https://openg2p.atlassian.net/browse/G2P-6070) [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Bumped up RP to 1.3.3-rc.932 (images and chart) ([`5613181`](https://github.com/OpenG2P/live-stock-registry/commit/56131814adb9018cf18363925925a5fef374091a))

<a id="v-0-0-0-develop-31"></a>

## live-stock-registry — develop 0.0.0-develop.31 (2026-12-17 <span class="time">10:05 UTC</span>)

_commit `c578e30` · changes since 0.0.0-develop.30_
<!-- build:0.0.0-develop.31 revision:c578e301dbc4b3aa5de0fcec46b230df07e0b8f4 ts:1797492714 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.31](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.31.tgz)

### Changes

- [G2P-6066](https://openg2p.atlassian.net/browse/G2P-6066) Bumped up RP to 1.3.3-rc.929 (images and chart); the same vaccination, the same treatment, or a sale can no longer be recorded twice on one day for an animal ([`c578e30`](https://github.com/OpenG2P/live-stock-registry/commit/c578e301dbc4b3aa5de0fcec46b230df07e0b8f4))

<a id="v-0-0-0-develop-30"></a>

## live-stock-registry — develop 0.0.0-develop.30 (2026-12-17 <span class="time">01:28 UTC</span>)

_commit `8eebc2f` · changes since 0.0.0-develop.28_
<!-- build:0.0.0-develop.30 revision:8eebc2f80e11c6d5d1459bb9b6f416d7e5f35d3c ts:1797470605 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.30](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.30.tgz)

### Summary

- **Major:** Upgraded RP to version 1.3.3-rc.928, introducing significant changes in the staff portal UI, including enhanced activity type management and improved status handling.
- Enhanced activity management: implemented requirements for verified prior activity types, enforced correction or voiding of rejected once-only activities, and improved rule message clarity with display names.
- Staff portal improvements: added status filter and Columns menu for Current state, integrated status history on context pages, and refined document visibility in change requests to show only when applicable.
- Document management: aligned document field keys with their labels for consistency, ensuring accurate document retrieval in the staff portal and enforcing stricter validation on mismatched labels and keys.

### Changes

- [G2P-6052](https://openg2p.atlassian.net/browse/G2P-6052) [G2P-6059](https://openg2p.atlassian.net/browse/G2P-6059) [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6061](https://openg2p.atlassian.net/browse/G2P-6061) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) [G2P-6064](https://openg2p.atlassian.net/browse/G2P-6064) Bumped up RP to 1.3.3-rc.928 (images and chart), staff portal UI built from RP branch 1.3 (was the 1.3.2 tag): activity types can require verified prior types, a rejected once-only activity must be corrected or voided first, rule messages use display names, context status history, a rejected correction restores the activity it corrected, current-state figures that no longer apply are cleared; staff portal: status filter and Columns menu on Current state, status history on a context page, Attached Documents shown only when a change request has documents ([`8eebc2f`](https://github.com/OpenG2P/live-stock-registry/commit/8eebc2f80e11c6d5d1459bb9b6f416d7e5f35d3c))
- [G2P-6023](https://openg2p.atlassian.net/browse/G2P-6023) Animal documents show in their change request and on the record: each document field's key now matches its label, which the staff portal uses to find an uploaded document again; the definitions refuse a document field whose label and key differ ([`b92e5e7`](https://github.com/OpenG2P/live-stock-registry/commit/b92e5e78debb503af5c17849ac7087e3160e4f3e))

<a id="v-0-0-0-develop-28"></a>

## live-stock-registry — develop 0.0.0-develop.28 (2026-12-14 <span class="time">17:03 UTC</span>)

_commit `268cc74` · changes since 0.0.0-develop.25_
<!-- build:0.0.0-develop.28 revision:268cc74e16cf767c751087b3a8b61c5abd4934fe ts:1797266853 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.28](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.28.tgz)

### Summary

- User interface enhancements: improved readability with human-friendly names for Animal and Veterinarian lists, and updated intake form labels in the staff portal menus.
- Registry updates: pinned Registry Platform to version 1.3.2 and extension version to 1.0.2 for Agri Stack 1.0.1 release, ensuring compatibility and stability.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`268cc74`](https://github.com/OpenG2P/live-stock-registry/commit/268cc74e16cf767c751087b3a8b61c5abd4934fe))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Animal and Veterinarian lists and in change requests: the generator adds the list columns (by field name) and the sections (by section mnemonic) to the registry's translations; fields the two lists label differently get one shared name (ID, Name, Area), and the generator stops if a new one has none ([`8864d04`](https://github.com/OpenG2P/live-stock-registry/commit/8864d045c020ca76f86362d7e899e48c7dcba7f7))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) Intake forms show as "Animal Intake Form" and "Veterinarian Intake Form" (were their snake_case mnemonics) in the staff portal menus: the seed generator adds each intake form's name to the registry's translations ([`897285a`](https://github.com/OpenG2P/live-stock-registry/commit/897285a55402d82eddc79968e8e200177d7560a5))

<a id="v-0-0-0-develop-25"></a>

## live-stock-registry — develop 0.0.0-develop.25 (2026-12-14 <span class="time">05:18 UTC</span>)

_commit `47349b9` · changes since 0.0.0-develop.24_
<!-- build:0.0.0-develop.25 revision:47349b9ffc9e1a082e4ea9aa4cfa0c3035686d39 ts:1797225307 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.25](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.25.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) README: docs links to the Livestock Registry's new place under the Registry product ([`47349b9`](https://github.com/OpenG2P/live-stock-registry/commit/47349b9ffc9e1a082e4ea9aa4cfa0c3035686d39))

<a id="v-0-0-0-develop-24"></a>

## live-stock-registry — develop 0.0.0-develop.24 (2026-12-13 <span class="time">12:47 UTC</span>)

_commit `f99a9a4` · changes since 0.0.0-develop.23_
<!-- build:0.0.0-develop.24 revision:f99a9a4d4b015b2fcb6e11f77cfabe4f8244d35b ts:1797165736 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.24](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.24.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`f99a9a4`](https://github.com/OpenG2P/live-stock-registry/commit/f99a9a4d4b015b2fcb6e11f77cfabe4f8244d35b))

<a id="v-0-0-0-develop-23"></a>

## live-stock-registry — develop 0.0.0-develop.23 (2026-12-13 <span class="time">10:36 UTC</span>)

_commit `71f7faa` · changes since 0.0.0-develop.22_
<!-- build:0.0.0-develop.23 revision:71f7faa8671bcf4b69af6618daf9171e59b4b2a0 ts:1797157951 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.23](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.23.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source) and OpenG2P Data 1.0.0 (was develop), for the Agri Stack 1.0.0 release ([`71f7faa`](https://github.com/OpenG2P/live-stock-registry/commit/71f7faa8671bcf4b69af6618daf9171e59b4b2a0))

<a id="v-0-0-0-develop-22"></a>

## live-stock-registry — develop 0.0.0-develop.22 (2026-12-11 <span class="time">07:34 UTC</span>)

_commit `bab8fe0` · changes since 0.0.0-develop.20_
<!-- build:0.0.0-develop.22 revision:bab8fe05a3f2d907f08d8bf56e2006e9f1e5f9f2 ts:1796974055 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.22](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.22.tgz)

### Summary

- **Major:** Registry platform updated to version 1.3.0-rc.917, introducing a new activity register that handles subjects with no records and improves document link handling by defaulting to the public Garage host for attachments and images.
- Enhanced user experience: Approval inbox and task counts now display only the current registry's requests, streamlining task management.
- Infrastructure change: Object store configured to utilize the public Garage host over HTTPS, ensuring secure access to attachments and record images.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`bab8fe0`](https://github.com/OpenG2P/live-stock-registry/commit/bab8fe05a3f2d907f08d8bf56e2006e9f1e5f9f2))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`75cb368`](https://github.com/OpenG2P/live-stock-registry/commit/75cb3680dc344a7631284a5938b51be04ac87c7c))

<a id="v-0-0-0-develop-20"></a>

## live-stock-registry — develop 0.0.0-develop.20 (2026-12-10 <span class="time">08:38 UTC</span>)

_commit `0ff1978` · changes since 0.0.0-develop.19_
<!-- build:0.0.0-develop.20 revision:0ff19781b53cfc99d0064f6af587cd7c55b5bd63 ts:1796891472 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.20](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.20.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`0ff1978`](https://github.com/OpenG2P/live-stock-registry/commit/0ff19781b53cfc99d0064f6af587cd7c55b5bd63))

<a id="v-0-0-0-develop-19"></a>

## live-stock-registry — develop 0.0.0-develop.19 (2026-12-10)

_commit `0ac078a` · changes since 0.0.0-develop.18_
<!-- build:0.0.0-develop.19 revision:0ac078ab94b02615cc332cec4a53d204183e04ef ts:1796868420 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.19](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.19.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`0ac078a`](https://github.com/OpenG2P/live-stock-registry/commit/0ac078ab94b02615cc332cec4a53d204183e04ef))

<a id="v-0-0-0-develop-18"></a>

## live-stock-registry — develop 0.0.0-develop.18 (2026-12-09)

_commit `c386410` · changes since 0.0.0-develop.17_
<!-- build:0.0.0-develop.18 revision:c3864102e11e608081dcac80ee66c660c720db49 ts:1796797550 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.18](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.18.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Register tabs: the label is the tab_id (a translation key, as the platform requires) and the tab text its English translation, so a record no longer fails with SYS-ERR-001 once its tabs are cached ([`c386410`](https://github.com/OpenG2P/live-stock-registry/commit/c3864102e11e608081dcac80ee66c660c720db49))

<a id="v-0-0-0-develop-17"></a>

## live-stock-registry — develop 0.0.0-develop.17 (2026-12-09)

_commit `b29807e` · changes since 0.0.0-develop.15_
<!-- build:0.0.0-develop.17 revision:b29807e7b7a209233103f23d42cd12e217a4a68e ts:1796792969 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.17](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.17.tgz)

### Summary

- **Major:** Registry platform updated to 1.3.0-rc.895, removing the e2e testing tier and switching to smoke checks only; the data scope list now always served without a signature.
- Sanity checks streamlined with the removal of the runE2e override, focusing solely on smoke tests.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`b29807e`](https://github.com/OpenG2P/live-stock-registry/commit/b29807e7b7a209233103f23d42cd12e217a4a68e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`2b2f1c1`](https://github.com/OpenG2P/live-stock-registry/commit/2b2f1c1549253bcd88f5e6a91e1c304a0f4c832f))

<a id="v-0-0-0-develop-15"></a>

## live-stock-registry — develop 0.0.0-develop.15 (2026-12-09)

_commit `eebb3c2` · changes since 0.0.0-develop.14_
<!-- build:0.0.0-develop.15 revision:eebb3c2af0574b7966c051e3ed14be6cf6cd50cd ts:1796783485 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.15](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.15.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json refs, was develop) ([`eebb3c2`](https://github.com/OpenG2P/live-stock-registry/commit/eebb3c2af0574b7966c051e3ed14be6cf6cd50cd))

<a id="v-0-0-0-develop-14"></a>

## live-stock-registry — develop 0.0.0-develop.14 (2026-12-09)

_commit `1f13a46` · changes since 0.0.0-develop.13_
<!-- build:0.0.0-develop.14 revision:1f13a466380ae69fe24780091a17ff1b6bb0f906 ts:1796782352 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.14](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.14.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed) ([`1f13a46`](https://github.com/OpenG2P/live-stock-registry/commit/1f13a466380ae69fe24780091a17ff1b6bb0f906))

<a id="v-0-0-0-develop-13"></a>

## live-stock-registry — develop 0.0.0-develop.13 (2026-12-09)

_commit `50b3f70` · changes since 0.0.0-develop.12_
<!-- build:0.0.0-develop.13 revision:50b3f70a18f1c83546249eec04f392e128da8059 ts:1796731981 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.13](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.13.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`50b3f70`](https://github.com/OpenG2P/live-stock-registry/commit/50b3f70a18f1c83546249eec04f392e128da8059))

<a id="v-0-0-0-develop-12"></a>

## live-stock-registry — develop 0.0.0-develop.12 (2026-12-08)

_commit `6db459a` · changes since 0.0.0-develop.10_
<!-- build:0.0.0-develop.12 revision:6db459a0ff1ea0ce4822631121a446ce31997b9a ts:1796724195 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.12](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.12.tgz)

### Summary

- **Major:** Registry platform upgraded to version 1.3.0-rc.887, with a shift to using S3 settings exclusively for object storage.
- Object store configuration now utilizes `s3*` values and integrates with `minio*`, while the commons dependency has been updated to remove `commons-minio`.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only ([`6db459a`](https://github.com/OpenG2P/live-stock-registry/commit/6db459a0ff1ea0ce4822631121a446ce31997b9a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`59dc0ef`](https://github.com/OpenG2P/live-stock-registry/commit/59dc0ef911889509012446bded6b891ac0f87a64))

<a id="v-0-0-0-develop-10"></a>

## live-stock-registry — develop 0.0.0-develop.10 (2026-12-08)

_commit `7435d27` · changes since 0.0.0-develop.9_
<!-- build:0.0.0-develop.10 revision:7435d27dbf457d1065a233c272fbf98834f29dee ts:1796688125 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.10](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.10.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`7435d27`](https://github.com/OpenG2P/live-stock-registry/commit/7435d27dbf457d1065a233c272fbf98834f29dee))

<a id="v-0-0-0-develop-9"></a>

## live-stock-registry — develop 0.0.0-develop.9 (2026-11-30)

_commit `1bea409` · changes since 0.0.0-develop.8_
<!-- build:0.0.0-develop.9 revision:1bea409e715d67575c681aae370fd341b3e39b63 ts:1796056771 -->

**Chart:** [openg2p-livestock-registry 0.0.0-develop.9](https://openg2p.github.io/openg2p-helm/openg2p-livestock-registry-0.0.0-develop.9.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`1bea409`](https://github.com/OpenG2P/live-stock-registry/commit/1bea409e715d67575c681aae370fd341b3e39b63))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
