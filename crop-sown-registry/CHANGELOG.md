# crop-sown-registry

_Published automatically._

**Repository:** [github.com/OpenG2P/crop-sown-registry](https://github.com/OpenG2P/crop-sown-registry) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.88`](#v-0-0-0-develop-88) | 2026-12-19 <span class="time">02:51</span> | develop |  |
| [`0.0.0-develop.85`](#v-0-0-0-develop-85) | 2026-12-17 <span class="time">10:07</span> | develop |  |
| [`0.0.0-develop.83`](#v-0-0-0-develop-83) | 2026-12-17 <span class="time">01:27</span> | develop |  |
| [`1.0.2`](#v-1-0-2) | 2026-12-14 <span class="time">17:09</span> | release |  |
| [`0.0.0-develop.79`](#v-0-0-0-develop-79) | 2026-12-14 <span class="time">17:02</span> | develop |  |
| [`1.0.1`](#v-1-0-1) | 2026-12-13 <span class="time">12:58</span> | release |  |
| [`0.0.0-develop.74`](#v-0-0-0-develop-74) | 2026-12-13 <span class="time">12:45</span> | develop |  |
| [`1.0.0`](#v-1-0-0) | 2026-12-13 <span class="time">10:44</span> | release |  |
| [`0.0.0-develop.73`](#v-0-0-0-develop-73) | 2026-12-13 <span class="time">10:35</span> | develop |  |
| [`0.0.0-develop.72`](#v-0-0-0-develop-72) | 2026-12-11 <span class="time">07:33</span> | develop |  |
| [`0.0.0-develop.70`](#v-0-0-0-develop-70) | 2026-12-10 <span class="time">08:36</span> | develop |  |
| [`0.0.0-develop.69`](#v-0-0-0-develop-69) | 2026-12-10 | develop |  |
| [`0.0.0-develop.68`](#v-0-0-0-develop-68) | 2026-12-09 | develop |  |
| [`0.0.0-develop.67`](#v-0-0-0-develop-67) | 2026-12-09 | develop |  |
| [`0.0.0-develop.65`](#v-0-0-0-develop-65) | 2026-12-09 | develop |  |
| [`0.0.0-develop.63`](#v-0-0-0-develop-63) | 2026-12-09 | develop |  |
| [`0.0.0-develop.62`](#v-0-0-0-develop-62) | 2026-12-08 | develop |  |
| [`0.0.0-develop.60`](#v-0-0-0-develop-60) | 2026-12-08 | develop |  |
| [`0.0.0-develop.59`](#v-0-0-0-develop-59) | 2026-11-30 | develop |  |
| [`0.0.0-develop.58`](#v-0-0-0-develop-58) | 2026-11-30 | develop |  |
| [`0.0.0-develop.57`](#v-0-0-0-develop-57) | 2026-11-29 | develop |  |
| [`0.0.0-develop.56`](#v-0-0-0-develop-56) | 2026-11-29 | develop |  |
| [`0.0.0-develop.55`](#v-0-0-0-develop-55) | 2026-11-28 | develop |  |

# Releases

<a id="v-1-0-2"></a>

## crop-sown-registry 1.0.2 — 2026-12-14 <span class="time">17:09 UTC</span>

<!-- build:1.0.2 revision:ddfd52b3221eae10cd6d02d0942339588403bdd2 ts:1797266853 -->

_commit `ddfd52b` · changes since release 1.0.1_

**Same artifact as [`0.0.0-develop.79`](#v-0-0-0-develop-79)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-crop-sown-registry 1.0.2](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-1.0.2.tgz)

### Release notes

Crop Sown Registry 1.0.2 (Agri Stack 1.0.1)

On Registry Platform 1.3.2, with its fixes: changing the activity type keeps only the new type's fields ([G2P-6039](https://openg2p.atlassian.net/browse/G2P-6039), [G2P-6047](https://openg2p.atlassian.net/browse/G2P-6047)); approving a change keeps a generated record ID ([G2P-6043](https://openg2p.atlassian.net/browse/G2P-6043)); change requests are listed under the record's current name ([G2P-6051](https://openg2p.atlassian.net/browse/G2P-6051)); recording from a page whose record is not the activity's subject no longer links that record ([G2P-6054](https://openg2p.atlassian.net/browse/G2P-6054)); missing translations no longer flood the browser console ([G2P-6048](https://openg2p.atlassian.net/browse/G2P-6048)); the Staff Portal retries a read on a dropped connection ([G2P-6053](https://openg2p.atlassian.net/browse/G2P-6053)); long values wrap on the crop season page ([G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042)).

Also: the cluster intake form and first tab show readable names ([G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040), [G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042)); the coordinator phone takes a phone number only, and an upgrade script adds the check to existing installs ([G2P-6044](https://openg2p.atlassian.net/browse/G2P-6044)); readable Cluster list column and section names ([G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050)).

### Summary

- **Major:** Registry Platform pinned to version 1.3.2, updating images, chart, and UI source for Agri Stack 1.0.1 release; extension version updated to 1.0.2.
- Enhancements to user interface: added readable translations for Cluster list and change request fields, improving clarity for users.
- Integration testing re-enabled with updated test database configuration, ensuring registry theme and configuration tables are included.
- Validation improvements: Cluster coordinator phone number now accepts a specific format (optional + and 7 to 20 digits), with an upgrade script to enforce this on existing installations while preserving stored numbers.
- User experience improvements: cluster intake form and record tabs renamed for better clarity in menus and submissions.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`ddfd52b`](https://github.com/OpenG2P/crop-sown-registry/commit/ddfd52b3221eae10cd6d02d0942339588403bdd2))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Cluster list and change requests: translations for the list's column fields (Cluster ID, Programme Cluster Code, Cluster Name, Crop, Woreda, Smallholders, Area (ha)) and the Cluster's two sections (Cluster, Location and resources) ([`5e438e4`](https://github.com/OpenG2P/crop-sown-registry/commit/5e438e43c790053388c5ac39a68f19a73e1996e8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Integration tests start again: the test database also gets the registry theme and configuration tables, which zz-upgrades/registry_theme.sql updates (missing since that script was added on 2026-11-24) ([`75e986e`](https://github.com/OpenG2P/crop-sown-registry/commit/75e986e5951471b334270310cbb8c440e644012a))
- [G2P-6044](https://openg2p.atlassian.net/browse/G2P-6044) Cluster coordinator phone takes a phone number only: an optional + and 7 to 20 digits or spaces, as in the other registries; an upgrade script adds the check to existing installs (stored numbers kept) ([`a193c3f`](https://github.com/OpenG2P/crop-sown-registry/commit/a193c3f3b854dda622ad39ae0914e7d6caf75811))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) [G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042) The cluster intake form shows as "Cluster Intake Form" (was cluster_intake_form) in the Form Submissions and Intake Forms menus, and the cluster record's first tab as "Cluster details" (was cluster_details_tab): both added to the registry's translations ([`75961b6`](https://github.com/OpenG2P/crop-sown-registry/commit/75961b67c18b843b3b20be6e12c06e3fd8cd5794))

<a id="v-1-0-1"></a>

## crop-sown-registry 1.0.1 — 2026-12-13 <span class="time">12:58 UTC</span>

<!-- build:1.0.1 revision:358d5be28b12f85ff359c9b30fd7a6fdd3c5793d ts:1797165689 -->

_commit `358d5be` · changes since release 1.0.0_

**Same artifact as [`0.0.0-develop.74`](#v-0-0-0-develop-74)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-crop-sown-registry 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-1.0.1.tgz)

### Release notes

Crop Sown Registry 1.0.1 (Agri Stack 1.0.0)

On Registry Platform 1.3.1, which pins the Postgres Init image inside ID Generator. Otherwise as 1.0.0.

### Summary

- Dependency update: pinned Registry Platform to version 1.3.1 and extension to version 1.0.1 for compatibility with Agri Stack 1.0.0.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`358d5be`](https://github.com/OpenG2P/crop-sown-registry/commit/358d5be28b12f85ff359c9b30fd7a6fdd3c5793d))

<a id="v-1-0-0"></a>

## crop-sown-registry 1.0.0 — 2026-12-13 <span class="time">10:44 UTC</span>

<!-- build:1.0.0 revision:ca3b02a8fe8429193cff29432832a1a48d433e05 ts:1797157904 -->

_commit `ca3b02a` · first release_

**Same artifact as [`0.0.0-develop.73`](#v-0-0-0-develop-73)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-crop-sown-registry 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-1.0.0.tgz)

### Release notes

Crop Sown Registry 1.0.0 (Agri Stack 1.0.0)

First release: the crops-department registry of crops sown, an activity register on Registry Platform 1.3.0. Pinned: Registry Platform 1.3.0 (images, chart and UI source).

### Summary

- **Major:** Registry Platform upgraded to version 1.3.0, introducing significant changes including a new object store at the public Garage host, improved activity register handling, and enhanced API configurations for staff and agent URLs.
- UI enhancements: New Superset dashboards for Crop Area, Production and Yield, and Season Progress and Crop Health, with filters for crop year, season, region, and crop.
- Dependency updates: UI built from the new registry platform 1.3, with a shift from develop to a stable dependencies reference.
- Testing adjustments: Removal of the e2e testing tier, retaining only smoke checks for sanity verification.
- Configuration changes: S3 settings refined for object storage, with a focus on using s3* values and a new commons for S3 integration.
- Data handling improvements: Activity registers now trim stray spaces and enforce required fields in record forms, enhancing data integrity.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source), for the Agri Stack 1.0.0 release ([`ca3b02a`](https://github.com/OpenG2P/crop-sown-registry/commit/ca3b02a8fe8429193cff29432832a1a48d433e05))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`89051f8`](https://github.com/OpenG2P/crop-sown-registry/commit/89051f8537b380168cdab8c84540e228c06eeb96))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`f4f88ee`](https://github.com/OpenG2P/crop-sown-registry/commit/f4f88eed02c4b1805a78e5c629dafd9da25769b5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`c7914d6`](https://github.com/OpenG2P/crop-sown-registry/commit/c7914d6560c9e362b847f697a62005713f5ea93e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`333df75`](https://github.com/OpenG2P/crop-sown-registry/commit/333df75790e92830cd7fb57823e9ca7e88ec4984))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Superset dashboards: Crop Area, Production and Yield, and Season Progress and Crop Health, on the crop season view (filters crop year, season, region, crop); bundle built by scripts/build_dashboards.py, shipped in a ConfigMap and imported by the platform's dashboards Job; test that the bundle matches the view ([`a11f2c5`](https://github.com/OpenG2P/crop-sown-registry/commit/a11f2c522627e9cfa9ffd52b7f104f1905458d7c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`975c5b9`](https://github.com/OpenG2P/crop-sown-registry/commit/975c5b9c0d896ed4bf029676d9290454e87d8160))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`822d6db`](https://github.com/OpenG2P/crop-sown-registry/commit/822d6dbdb1fc11896f28e3d5fae12f9564211f4b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed); chart comments say the pull needs no question ([`64a22f2`](https://github.com/OpenG2P/crop-sown-registry/commit/64a22f2a9857e9ee8b1848524aec9019ae0a93a5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json ref, was develop) ([`bc72e1b`](https://github.com/OpenG2P/crop-sown-registry/commit/bc72e1b86ab9dff47dd165ad09bdab7bb4cf0259))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`5e44c92`](https://github.com/OpenG2P/crop-sown-registry/commit/5e44c9279a784710925d76179fcbd37d155946d6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Registry platform 1.3.0-rc.887 (S3 settings); object store from the s3* values only; local hybrid compose on the S3_* settings ([`6d2622e`](https://github.com/OpenG2P/crop-sown-registry/commit/6d2622e70400114f4e40326ff78417c16210f55a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) [G2P-6011](https://openg2p.atlassian.net/browse/G2P-6011) Object store: s3* values for registry platform 1.3, and minio* with secret commons-s3 for the platform pinned now (a new commons has no commons-minio) ([`64a4b0d`](https://github.com/OpenG2P/crop-sown-registry/commit/64a4b0df51e2f66b792ab1bc71e65a7bbf1bc7c5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.881 (history, change-request labels, geo/attribute value versions, Garage endpoint handling) ([`14d2554`](https://github.com/OpenG2P/crop-sown-registry/commit/14d25544b877f53aebffcd523e672690f1c3a380))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.863 (Registry Connector queues in the registry's own Redis); connector Redis DB setting removed ([`d6493a6`](https://github.com/OpenG2P/crop-sown-registry/commit/d6493a6515a0afb707cff9ea7e3f54d6a17cd55f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.862; "Pull submissions from ODK Central" now from the platform form (own question and ODK settings removed; login from the optional &lt;release&gt;-odk-credentials Secret) ([`b4d2552`](https://github.com/OpenG2P/crop-sown-registry/commit/b4d2552ad575a58bfb5ab00cd4ce462374ffc555))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.861 (agent portal and beneficiary API images with the notification connector; staff UI without the unused npm package) ([`d0122f0`](https://github.com/OpenG2P/crop-sown-registry/commit/d0122f02870b822e53dc940c80f00eb762de6965))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry Connector on by default (Redis DB 2); registry platform develop.859 ([`52cd835`](https://github.com/OpenG2P/crop-sown-registry/commit/52cd835afc9a65095b10d20ac83b304329e8488b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform develop.858 (DCI search at /dci/registry/sync/search again; consent subject fields per register) ([`4e3f3fe`](https://github.com/OpenG2P/crop-sown-registry/commit/4e3f3fe4f40c06123ffa6ecb153124f8ac760296))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 0.0.0-develop.856 ([`dcaa791`](https://github.com/OpenG2P/crop-sown-registry/commit/dcaa7915cf5526372a8bfc9673643fb8eaf38cca))

# Develop builds

<a id="v-0-0-0-develop-88"></a>

## crop-sown-registry — develop 0.0.0-develop.88 (2026-12-19 <span class="time">02:51 UTC</span>)

_commit `f7059e5` · changes since 0.0.0-develop.85_
<!-- build:0.0.0-develop.88 revision:f7059e5512125b09922bb69085e14b6fe6a8f741 ts:1797648437 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.88](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.88.tgz)

### Summary

- **Major:** Upgraded RP to version 1.3.3-rc.932, enhancing image and chart functionalities.
- User interface update: Cluster Name is now integrated into the first column of the cluster list, streamlining the display for existing installations.
- Crop season management improvements: Enforced one farmer per season, corrected woreda adjustments, and ensured no growing stage without a current sowing. Added validation for sowing dates and locations, and made computed yield figures read-only.
- Summary and performance views now accurately reflect crop seasons, with warnings for invalid sowing conditions and rounded summary figures.

### Changes

- [G2P-6068](https://openg2p.atlassian.net/browse/G2P-6068) [G2P-6069](https://openg2p.atlassian.net/browse/G2P-6069) [G2P-6070](https://openg2p.atlassian.net/browse/G2P-6070) [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Bumped up RP to 1.3.3-rc.932 (images and chart) ([`f7059e5`](https://github.com/OpenG2P/crop-sown-registry/commit/f7059e5512125b09922bb69085e14b6fe6a8f741))
- [G2P-6070](https://openg2p.atlassian.net/browse/G2P-6070) Cluster list: Cluster Name is no longer a separate column, since the first column already shows the cluster's name; an upgrade brings existing installs to the same columns ([`13ed948`](https://github.com/OpenG2P/crop-sown-registry/commit/13ed9488ca90ad62c39973a48fb4c64fce6ebe5b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Crop seasons: one farmer per season, a corrected woreda moves the season, no growing stage without a current sowing, replaced seasons counted once in the summary and the performance views, an Other crop, pest or damage cause needs its name, Replaces crop season only on the plan and the sowing, warnings for a sowing in another woreda and for a date outside the crop year, the computed yield is read-only, summary figures rounded; the smoke test follows the verified-sowing rule ([`3064f95`](https://github.com/OpenG2P/crop-sown-registry/commit/3064f95b04ccef19fd0c36a359bcf494b77fa718))

<a id="v-0-0-0-develop-85"></a>

## crop-sown-registry — develop 0.0.0-develop.85 (2026-12-17 <span class="time">10:07 UTC</span>)

_commit `c205bba` · changes since 0.0.0-develop.83_
<!-- build:0.0.0-develop.85 revision:c205bba1651a8ebd1ed1cd8ebb601f0d9e7b8f61 ts:1797501210 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.85](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.85.tgz)

### Summary

- **Major:** Updated RP to version 1.3.3-rc.929, enforcing unique daily records for growth, pest, disease, or weed reports per growth stage, agent, or cause.
- Documentation cleanup: Removed outdated links to the agri-stack repository, streamlining the README to focus solely on the registry's name and documentation link.

### Changes

- [G2P-6067](https://openg2p.atlassian.net/browse/G2P-6067) README: only the registry's name and a link to its documentation, as in the other registries; the old links into the agri-stack repository are gone ([`c205bba`](https://github.com/OpenG2P/crop-sown-registry/commit/c205bba1651a8ebd1ed1cd8ebb601f0d9e7b8f61))
- [G2P-6066](https://openg2p.atlassian.net/browse/G2P-6066) Bumped up RP to 1.3.3-rc.929 (images and chart); growth observed, pest, disease or weed reported and crop damage reported can no longer be recorded twice on one day for the same growth stage, agent or cause ([`20385e4`](https://github.com/OpenG2P/crop-sown-registry/commit/20385e4608aee6e95eb0eb87040bf348862f5670))

<a id="v-0-0-0-develop-83"></a>

## crop-sown-registry — develop 0.0.0-develop.83 (2026-12-17 <span class="time">01:27 UTC</span>)

_commit `3d7eab3` · changes since 0.0.0-develop.79_
<!-- build:0.0.0-develop.83 revision:3d7eab38f6beb0805ab990558a8ffc58c07f5358 ts:1797470603 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.83](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.83.tgz)

### Summary

- **Major:** Updated Registry Platform to version 1.3.3-rc.928, introducing significant changes to activity management, including requirements for verified prior types and handling of rejected activities.
- Enhanced staff portal functionality: added status filter and Columns menu for Current state, improved context status history display, and conditional visibility for Attached Documents based on change requests.
- Improved data integrity: enforced verification of sowings before harvests, ensuring that rejected corrections maintain accurate activity records and that voided harvests do not retain figures.
- Comprehensive testing enhancements: implemented tests for verifying sowings prior to harvests and validating the context status history table.

### Changes

- [G2P-6052](https://openg2p.atlassian.net/browse/G2P-6052) [G2P-6059](https://openg2p.atlassian.net/browse/G2P-6059) [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6061](https://openg2p.atlassian.net/browse/G2P-6061) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) [G2P-6064](https://openg2p.atlassian.net/browse/G2P-6064) Bumped up RP to 1.3.3-rc.928 (images and chart), staff portal UI built from RP branch 1.3 (was the 1.3.2 tag): activity types can require verified prior types, a rejected once-only activity must be corrected or voided first, rule messages use display names, context status history, a rejected correction restores the activity it corrected, current-state figures that no longer apply are cleared; staff portal: status filter and Columns menu on Current state, status history on a context page, Attached Documents shown only when a change request has documents ([`3d7eab3`](https://github.com/OpenG2P/crop-sown-registry/commit/3d7eab38f6beb0805ab990558a8ffc58c07f5358))
- [G2P-6052](https://openg2p.atlassian.net/browse/G2P-6052) [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) Pin the Registry Platform build with the verified-sowing rule, the context status history, the Columns menu and corrections restored on rejection; test that a rejected harvest correction keeps the verified harvest and a voided harvest leaves no figures ([`f4aca50`](https://github.com/OpenG2P/crop-sown-registry/commit/f4aca50b484ff418154c939d96d41dfe8d8fec21))
- [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) Pin the Registry Platform build with the verified-sowing rule, the context status history and the Columns menu ([`49fef40`](https://github.com/OpenG2P/crop-sown-registry/commit/49fef40ec00be0b9cd9f368cf64c121b20ff989d))
- [G2P-6060](https://openg2p.atlassian.net/browse/G2P-6060) [G2P-6062](https://openg2p.atlassian.net/browse/G2P-6062) [G2P-6063](https://openg2p.atlassian.net/browse/G2P-6063) Harvested needs a verified sowing; Current state shows farmer, plot, crop year, season, crop and stage by default; sample farmers whose sowings await verification have no harvest; tests verify sowings before harvests and create the context status history table ([`f5942a5`](https://github.com/OpenG2P/crop-sown-registry/commit/f5942a596e3e56ff4d78c5366c527761c9854d63))

<a id="v-0-0-0-develop-79"></a>

## crop-sown-registry — develop 0.0.0-develop.79 (2026-12-14 <span class="time">17:02 UTC</span>)

_commit `ddfd52b` · changes since 0.0.0-develop.74_
<!-- build:0.0.0-develop.79 revision:ddfd52b3221eae10cd6d02d0942339588403bdd2 ts:1797266853 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.79](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.79.tgz)

### Summary

- **Major:** Registry Platform pinned to version 1.3.2, including updates to images, chart, and UI source; extension version updated to 1.0.2 for Agri Stack 1.0.1 release.
- Enhancements to user interface: added readable names for Cluster list and change requests, improving translations for key fields and sections.
- Testing improvements: reintroduced integration tests with updated test database configuration, ensuring registry theme and configuration tables are included.
- Data validation: updated cluster coordinator phone number format to accept only a phone number with optional + and 7 to 20 digits or spaces, with an upgrade script to enforce this on existing installations.
- User experience improvements: cluster intake form and cluster record tabs now display user-friendly names in menus, enhancing clarity through updated translations.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.2 (was 1.3.1, images, chart and UI source); extension version 1.0.2, for the Agri Stack 1.0.1 release ([`ddfd52b`](https://github.com/OpenG2P/crop-sown-registry/commit/ddfd52b3221eae10cd6d02d0942339588403bdd2))
- [G2P-6050](https://openg2p.atlassian.net/browse/G2P-6050) Readable names on the Cluster list and change requests: translations for the list's column fields (Cluster ID, Programme Cluster Code, Cluster Name, Crop, Woreda, Smallholders, Area (ha)) and the Cluster's two sections (Cluster, Location and resources) ([`5e438e4`](https://github.com/OpenG2P/crop-sown-registry/commit/5e438e43c790053388c5ac39a68f19a73e1996e8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Integration tests start again: the test database also gets the registry theme and configuration tables, which zz-upgrades/registry_theme.sql updates (missing since that script was added on 2026-11-24) ([`75e986e`](https://github.com/OpenG2P/crop-sown-registry/commit/75e986e5951471b334270310cbb8c440e644012a))
- [G2P-6044](https://openg2p.atlassian.net/browse/G2P-6044) Cluster coordinator phone takes a phone number only: an optional + and 7 to 20 digits or spaces, as in the other registries; an upgrade script adds the check to existing installs (stored numbers kept) ([`a193c3f`](https://github.com/OpenG2P/crop-sown-registry/commit/a193c3f3b854dda622ad39ae0914e7d6caf75811))
- [G2P-6040](https://openg2p.atlassian.net/browse/G2P-6040) [G2P-6042](https://openg2p.atlassian.net/browse/G2P-6042) The cluster intake form shows as "Cluster Intake Form" (was cluster_intake_form) in the Form Submissions and Intake Forms menus, and the cluster record's first tab as "Cluster details" (was cluster_details_tab): both added to the registry's translations ([`75961b6`](https://github.com/OpenG2P/crop-sown-registry/commit/75961b67c18b843b3b20be6e12c06e3fd8cd5794))

<a id="v-0-0-0-develop-74"></a>

## crop-sown-registry — develop 0.0.0-develop.74 (2026-12-13 <span class="time">12:45 UTC</span>)

_commit `358d5be` · changes since 0.0.0-develop.73_
<!-- build:0.0.0-develop.74 revision:358d5be28b12f85ff359c9b30fd7a6fdd3c5793d ts:1797165689 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.74](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.74.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.1 (was 1.3.0, images, chart and UI source); extension version 1.0.1, for the Agri Stack 1.0.0 release ([`358d5be`](https://github.com/OpenG2P/crop-sown-registry/commit/358d5be28b12f85ff359c9b30fd7a6fdd3c5793d))

<a id="v-0-0-0-develop-73"></a>

## crop-sown-registry — develop 0.0.0-develop.73 (2026-12-13 <span class="time">10:35 UTC</span>)

_commit `ca3b02a` · changes since 0.0.0-develop.72_
<!-- build:0.0.0-develop.73 revision:ca3b02a8fe8429193cff29432832a1a48d433e05 ts:1797157904 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.73](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.73.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin Registry Platform 1.3.0 (was 1.3.0-rc.917, images, chart and UI source), for the Agri Stack 1.0.0 release ([`ca3b02a`](https://github.com/OpenG2P/crop-sown-registry/commit/ca3b02a8fe8429193cff29432832a1a48d433e05))

<a id="v-0-0-0-develop-72"></a>

## crop-sown-registry — develop 0.0.0-develop.72 (2026-12-11 <span class="time">07:33 UTC</span>)

_commit `89051f8` · changes since 0.0.0-develop.70_
<!-- build:0.0.0-develop.72 revision:89051f8537b380168cdab8c84540e228c06eeb96 ts:1796974055 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.72](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.72.tgz)

### Summary

- **Major:** Registry platform updated to version 1.3.0-rc.917, introducing a new activity register that handles subjects with no records and enhances the approval inbox to show only relevant requests.
- Object store configuration now defaults to the public Garage host, enabling direct browser access for document links and record images.
- Keycloak initialization updated to version develop.62, improving authentication processes within the registry.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.917 (an activity register answers no record for a subject with no records in it; the object store defaults to the public Garage host, so document links and record images open in the browser ([G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987)); the approval inbox and task counts show only this registry's own requests; keycloak-init develop.62) ([`89051f8`](https://github.com/OpenG2P/crop-sown-registry/commit/89051f8537b380168cdab8c84540e228c06eeb96))
- [G2P-5987](https://openg2p.atlassian.net/browse/G2P-5987) Object store at the public Garage host (garage.&lt;baseDomain&gt;, 443, HTTPS) so attachments and record images open in the browser; needs the RP RC with the templated S3 host ([`f4f88ee`](https://github.com/OpenG2P/crop-sown-registry/commit/f4f88eed02c4b1805a78e5c629dafd9da25769b5))

<a id="v-0-0-0-develop-70"></a>

## crop-sown-registry — develop 0.0.0-develop.70 (2026-12-10 <span class="time">08:36 UTC</span>)

_commit `c7914d6` · changes since 0.0.0-develop.69_
<!-- build:0.0.0-develop.70 revision:c7914d6560c9e362b847f697a62005713f5ea93e ts:1796891472 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.70](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.70.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.906 (IAM registration sends separate staff and agent API URLs and marks the application as a registry; agent portal API gets auth, database pool and S3 settings) ([`c7914d6`](https://github.com/OpenG2P/crop-sown-registry/commit/c7914d6560c9e362b847f697a62005713f5ea93e))

<a id="v-0-0-0-develop-69"></a>

## crop-sown-registry — develop 0.0.0-develop.69 (2026-12-10)

_commit `333df75` · changes since 0.0.0-develop.68_
<!-- build:0.0.0-develop.69 revision:333df75790e92830cd7fb57823e9ca7e88ec4984 ts:1796868420 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.69](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.69.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.898 (activity registers trim stray spaces from record IDs, codes and locations, and the record form saves only once its required fields are filled; the date field in the Add Record pop-up keeps its DD / MM / YYYY widths) ([`333df75`](https://github.com/OpenG2P/crop-sown-registry/commit/333df75790e92830cd7fb57823e9ca7e88ec4984))

<a id="v-0-0-0-develop-68"></a>

## crop-sown-registry — develop 0.0.0-develop.68 (2026-12-09)

_commit `a11f2c5` · changes since 0.0.0-develop.67_
<!-- build:0.0.0-develop.68 revision:a11f2c522627e9cfa9ffd52b7f104f1905458d7c ts:1796806617 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.68](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.68.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Superset dashboards: Crop Area, Production and Yield, and Season Progress and Crop Health, on the crop season view (filters crop year, season, region, crop); bundle built by scripts/build_dashboards.py, shipped in a ConfigMap and imported by the platform's dashboards Job; test that the bundle matches the view ([`a11f2c5`](https://github.com/OpenG2P/crop-sown-registry/commit/a11f2c522627e9cfa9ffd52b7f104f1905458d7c))

<a id="v-0-0-0-develop-67"></a>

## crop-sown-registry — develop 0.0.0-develop.67 (2026-12-09)

_commit `975c5b9` · changes since 0.0.0-develop.65_
<!-- build:0.0.0-develop.67 revision:975c5b9c0d896ed4bf029676d9290454e87d8160 ts:1796792969 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.67](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.67.tgz)

### Summary

- **Major:** Registry platform 1.3.0-rc.895 introduces a significant change by removing the end-to-end testing tier, leaving only smoke checks for sanity validation.
- Data handling: The data scope list is now always served without a signature, with the previous switch functionality removed. 
- Testing adjustments: The runE2e override has been eliminated, aligning with the platform's focus on smoke checks only.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.895 (sanity is smoke checks only, its e2e tier removed; the data scope list always served without a signature, its switch removed) ([`975c5b9`](https://github.com/OpenG2P/crop-sown-registry/commit/975c5b9c0d896ed4bf029676d9290454e87d8160))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity: runE2e override dropped with the platform's e2e tier; smoke checks only ([`822d6db`](https://github.com/OpenG2P/crop-sown-registry/commit/822d6dbdb1fc11896f28e3d5fae12f9564211f4b))

<a id="v-0-0-0-develop-65"></a>

## crop-sown-registry — develop 0.0.0-develop.65 (2026-12-09)

_commit `64a22f2` · changes since 0.0.0-develop.63_
<!-- build:0.0.0-develop.65 revision:64a22f2a9857e9ee8b1848524aec9019ae0a93a5 ts:1796782352 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.65](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.65.tgz)

### Summary

- **Major:** Upgraded to Registry platform 1.3.0-rc.893, enabling ODK Central pull by default and removing the associated form question requirement.
- UI enhancements: Built from the new registry platform 1.3, updating dependencies to reflect the latest version.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.893 (activity registers: ODK Central pull on by default, its form question removed); chart comments say the pull needs no question ([`64a22f2`](https://github.com/OpenG2P/crop-sown-registry/commit/64a22f2a9857e9ee8b1848524aec9019ae0a93a5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) UI built from registry platform 1.3 (deps.json ref, was develop) ([`bc72e1b`](https://github.com/OpenG2P/crop-sown-registry/commit/bc72e1b86ab9dff47dd165ad09bdab7bb4cf0259))

<a id="v-0-0-0-develop-63"></a>

## crop-sown-registry — develop 0.0.0-develop.63 (2026-12-09)

_commit `5e44c92` · changes since 0.0.0-develop.62_
<!-- build:0.0.0-develop.63 revision:5e44c9279a784710925d76179fcbd37d155946d6 ts:1796731981 -->

**Chart:** [openg2p-crop-sown-registry 0.0.0-develop.63](https://openg2p.github.io/openg2p-helm/openg2p-crop-sown-registry-0.0.0-develop.63.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Registry platform 1.3.0-rc.892 (register index names within PostgreSQL's limit; optional LOAD_AWE_POLICIES seed switch, default unchanged) ([`5e44c92`](https://github.com/OpenG2P/crop-sown-registry/commit/5e44c9279a784710925d76179fcbd37d155946d6))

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

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
