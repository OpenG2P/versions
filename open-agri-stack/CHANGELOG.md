# open-agri-stack

_Published automatically._

**Repository:** [github.com/OpenG2P/open-agri-stack](https://github.com/OpenG2P/open-agri-stack) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.95`](#v-0-0-0-develop-95) | 2026-12-17 <span class="time">09:51</span> | develop |  |
| [`1.0.1`](#v-1-0-1) | 2026-12-15 <span class="time">04:45</span> | release |  |
| [`0.0.0-develop.92`](#v-0-0-0-develop-92) | 2026-12-15 <span class="time">04:38</span> | develop |  |
| [`0.0.0-develop.91`](#v-0-0-0-develop-91) | 2026-12-15 <span class="time">04:31</span> | develop |  |
| [`1.0.0`](#v-1-0-0) | 2026-12-13 <span class="time">10:49</span> | release |  |
| [`0.0.0-develop.90`](#v-0-0-0-develop-90) | 2026-12-13 <span class="time">10:38</span> | develop |  |
| [`0.0.0-develop.89`](#v-0-0-0-develop-89) | 2026-12-13 <span class="time">00:50</span> | develop |  |
| [`0.0.0-develop.86`](#v-0-0-0-develop-86) | 2026-12-07 | develop |  |
| [`0.0.0-develop.84`](#v-0-0-0-develop-84) | 2026-12-01 | develop |  |
| [`0.0.0-develop.82`](#v-0-0-0-develop-82) | 2026-11-30 | develop |  |
| [`0.0.0-develop.80`](#v-0-0-0-develop-80) | 2026-11-27 | develop |  |
| [`0.0.0-develop.78`](#v-0-0-0-develop-78) | 2026-11-26 | develop |  |
| [`0.0.0-develop.76`](#v-0-0-0-develop-76) | 2026-11-19 | develop |  |
| [`0.0.0-develop.75`](#v-0-0-0-develop-75) | 2026-11-14 | develop |  |
| [`0.0.0-develop.73`](#v-0-0-0-develop-73) | 2026-11-06 | develop |  |
| [`0.0.0-develop.71`](#v-0-0-0-develop-71) | 2026-11-02 | develop |  |
| [`0.0.0-develop.69`](#v-0-0-0-develop-69) | 2026-10-28 | develop |  |
| [`0.0.0-develop.67`](#v-0-0-0-develop-67) | 2026-10-23 | develop |  |
| [`0.0.0-develop.64`](#v-0-0-0-develop-64) | 2026-10-21 | develop |  |
| [`0.0.0-develop.61`](#v-0-0-0-develop-61) | 2026-10-21 | develop |  |
| [`0.0.0-develop.59`](#v-0-0-0-develop-59) | 2026-10-19 | develop |  |
| [`0.0.0-develop.58`](#v-0-0-0-develop-58) | 2026-10-14 | develop |  |

# Releases

<a id="v-1-0-1"></a>

## agri-stack 1.0.1 — 2026-12-15 <span class="time">04:45 UTC</span>

<!-- build:1.0.1 revision:47da210ded9c3cd1a014e30ef593943893774b4d ts:1797309395 -->

_commit `47da210` · changes since release 1.0.0_

**Same artifact as [`0.0.0-develop.92`](#v-0-0-0-develop-92)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-agri-composite 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-1.0.1.tgz)

### Release notes

Agri Stack Composite 1.0.1

Fixes: a source whose query template renders a DCI idtype-value query goes to the registry as written (it failed with an internal AttributeError), and one with an empty value is not sent (GitHub issue #7); an upgrade that changes the use cases restarts the API pods, so the change takes effect at once (issue #8). Console UI on Next.js 16.4.6 (was 16.4.0), with updated build tooling. Otherwise as 1.0.0. Pinned: FastAPI Common 1.4.0, iam-core 1.5.0.

### Summary

- **Major:** Upgraded Next.js from 16.4.0 to 16.4.6, enhancing build tooling with updates to cross-spawn, typescript-eslint, and zod, while ensuring npm audit is clean.
- Composite console improvements: Resolved issues with DCI idtype-value queries to the registry, preventing internal errors and ensuring empty values are not sent; API pods restart on significant use case upgrades.
- Versioning: Released Composite 1.0.1 as part of Agri Stack 1.0.0, consolidating recent changes and fixes.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite console: Next.js 16.4.0 → 16.4.6 (with eslint-config-next); build tooling cross-spawn, typescript-eslint (and its minimatch) and zod updated in the lock file; npm audit clean ([`47da210`](https://github.com/OpenG2P/agri-stack/commit/47da210ded9c3cd1a014e30ef593943893774b4d))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite 1.0.1: a source with a DCI idtype-value query goes to the registry as written instead of failing with an internal error, and one with an empty value is not sent (issue #7); an upgrade that changes the use cases restarts the API pods (issue #8); version 1.0.1, for the Agri Stack 1.0.0 release ([`7229ff5`](https://github.com/OpenG2P/agri-stack/commit/7229ff598aa82c64666b38fdfd3c3705edbf6b85))

<a id="v-1-0-0"></a>

## agri-stack 1.0.0 — 2026-12-13 <span class="time">10:49 UTC</span>

<!-- build:1.0.0 revision:7892361632e527b415a495c071cdff6af7e8dd3e ts:1797158045 -->

_commit `7892361` · first release_

**Same artifact as [`0.0.0-develop.90`](#v-0-0-0-develop-90)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-agri-composite 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-1.0.0.tgz)

### Release notes

Agri Stack Composite 1.0.0 (Agri Stack 1.0.0)

First release of the Composite at the Exchange: use cases (consent templates) that combine data from the department registries, the partner API at agri-composite-partner-api.<domain> and the console at agri-composite.<domain>. Pinned: FastAPI Common 1.4.0, iam-core 1.5.0.

### Summary

- **Major:** Composite release 1.0.0 includes significant updates such as new host names for the console and partner API, circuit breaker implementation, and a revamped loan-profile feature with optional livestock data integration.
- Enhanced testing capabilities: introduced a load test script with stepped concurrency, real signed partner queries, and improved test installation scripts for better validation of configurations and user profiles.
- API improvements: added plain-language descriptions in loan profiles, refined consent templates, and ensured compliance with CORS policies while maintaining internal APIs off the public host.
- Dependency management: pinned FastAPI Common to version 1.4.0 and iam-core to 1.5.0 to stabilize the Agri Stack environment.
- Miscellaneous updates: reduced the size of the Staff Portal tile icon, fixed YAML validation issues in the Composite chart, and made minor documentation updates.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: pin FastAPI Common 1.4.0 and iam-core 1.5.0 (were develop); version 1.0.0, for the Agri Stack 1.0.0 release ([`7892361`](https://github.com/OpenG2P/agri-stack/commit/7892361632e527b415a495c071cdff6af7e8dd3e))
- Just to trigger a build ([`7617536`](https://github.com/OpenG2P/agri-stack/commit/76175365c97bd418a02fad74ea1575255e7a486a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite load test script: stepped concurrency with real signed partner queries (a consent per request), reporting throughput, latency and errors per step ([`48dad94`](https://github.com/OpenG2P/agri-stack/commit/48dad948a0e7eec2211e600ed81f48a25128c70c))
- Minor comments update. ([`5e6ce30`](https://github.com/OpenG2P/agri-stack/commit/5e6ce30a69773ff9ef43adda363c0bd115039c90))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: console at agri-composite.&lt;domain&gt; (was agri-composite-console), partner API at agri-composite-partner-api.&lt;domain&gt; (was agri-composite); test script defaults for the new hosts ([`07284b8`](https://github.com/OpenG2P/agri-stack/commit/07284b88786a2607fee25dcdb5dfdab6d9992bb8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Test script: Partner Management staff API at partner-management-staff-api.&lt;domain&gt; ([`2a70bbe`](https://github.com/OpenG2P/agri-stack/commit/2a70bbe39d961c2469d1c27ce03355c320376152))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description), crop_year and season details moved to the parameters; Partner Consent Portal in the Composite's API texts ([`72ba0d7`](https://github.com/OpenG2P/agri-stack/commit/72ba0d7a332dbd173fc9b44df7fe970f54ab9b1a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description); the crop_year and season details moved to the parameters' descriptions ([`ec9224f`](https://github.com/OpenG2P/agri-stack/commit/ec9224fd7ea155377ee4b78ddb3999871c98b9d5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`ec3ddb2`](https://github.com/OpenG2P/agri-stack/commit/ec3ddb2d34b0f00d7efb3a89fc1c9bae9c32d329))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: circuit breaker per registry (5 failures in a row → unavailable at once for 30 s, then one try); limit on Partner Management key lookups for senders not seen recently (429 sender_lookup_throttled; format check; failed lookups not cached); admin API not routed on the public host; optional PodDisruptionBudget (off by default); tests; OpenAPI regenerated ([`e630a54`](https://github.com/OpenG2P/agri-stack/commit/e630a545bd481274b59835041f64c203692c8368))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite release name composite: uninstall script default, console UI BACKEND_URL example ([`6c37e30`](https://github.com/OpenG2P/agri-stack/commit/6c37e30eb210bea66af315b385a3b5f8c2d62de6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite chart: questions.yaml valid YAML again (CORS description quoted), so Rancher can read the form ([`0c0d26c`](https://github.com/OpenG2P/agri-stack/commit/0c0d26c99cb88b06d90fce65bbad08964f0a8c01))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile 1.1.0: the farmer's animals from the Livestock Registry, as an optional source by the owner's farmer ID (species, breed, sex, birth date); livestock-registry endpoint in values and the Rancher form; install test config lists the Livestock Registry in dept1; tests ([`fc69972`](https://github.com/OpenG2P/agri-stack/commit/fc699720e8c9a2564ac1d3fae786d72ebdc06de0))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite test: FR partner URL in the new hostname form ([`58ae81e`](https://github.com/OpenG2P/agri-stack/commit/58ae81e666bf728b442605eb56abc26a557fcd60))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: allow_assisted_confirmation from the use-case policy in consent templates and validate limits; tests ([`309febe`](https://github.com/OpenG2P/agri-stack/commit/309febe64cac787da21c0e32844927bf253e2788))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: only grant check; sends purpose, scopes and policy limits to the Exchange CM; internal consent-templates API kept off the public host; CORS empty by default; test_install: no purposes on use-case policies, internal path checked ([`1c0591a`](https://github.com/OpenG2P/agri-stack/commit/1c0591a76f92b9a8bb300039a17ecf417f07f9b8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) test_install: Composite key checked in departments' PMs only; response verified against the Composite's JWKS, as partners do ([`f4e5ed8`](https://github.com/OpenG2P/agri-stack/commit/f4e5ed8327634d9381d7e3aec247438f5bf55d74))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite on current fastapi-common: crypto from openg2p_fastapi_common.crypto (CryptoFactory.build, PartnerMgmtKeyStore) ([`441af8f`](https://github.com/OpenG2P/agri-stack/commit/441af8f3a7addfa0f18cd9a447b65804698a04bc))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) test_install: partner portal user created with email, first and last name (Keycloak's required profile); an existing one is completed, password kept ([`aadfabb`](https://github.com/OpenG2P/agri-stack/commit/aadfabba74786eec93578e43c771177e04314d39))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) One install test: scripts/test_install.py with test_install.yaml (namespaces, domains, registries, credentials from config); removed setup_exchange.py, exchange_test.sh, partner_test.py, partner_kit.py; tests ([`48c63fe`](https://github.com/OpenG2P/agri-stack/commit/48c63fe4339dc3174897b35b5eb71d86974aacc7))

# Develop builds

<a id="v-0-0-0-develop-95"></a>

## open-agri-stack — develop 0.0.0-develop.95 (2026-12-17 <span class="time">09:51 UTC</span>)

_commit `6a09191` · changes since 0.0.0-develop.92_
<!-- build:0.0.0-develop.95 revision:6a091916bfe779acf6869a86e91f706c16a3e4df ts:1797500945 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.95](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.95.tgz)

### Summary

- Repository renaming: changed from G2P to open-agri-stack, updating all relevant metadata, documentation, and comments throughout the project.
- Documentation updates: enhanced README.md for clarity and completeness.

### Changes

- [G2P-6067](https://openg2p.atlassian.net/browse/G2P-6067) Repository renamed open-agri-stack: repository URL in the package metadata, the Rancher app readme, and the Dockerfile, workflow, test and README comments that name the repository ([`4d4dfee`](https://github.com/OpenG2P/open-agri-stack/commit/4d4dfee45a8fd79a40c69a11a2c5fc125ff83380))
- Update README.md ([`7cf3bb4`](https://github.com/OpenG2P/open-agri-stack/commit/7cf3bb478fbe416293d8f121b8896ddb65b3b54f))

<a id="v-0-0-0-develop-92"></a>

## agri-stack — develop 0.0.0-develop.92 (2026-12-15 <span class="time">04:38 UTC</span>)

_commit `47da210` · changes since 0.0.0-develop.91_
<!-- build:0.0.0-develop.92 revision:47da210ded9c3cd1a014e30ef593943893774b4d ts:1797309395 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.92](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.92.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite console: Next.js 16.4.0 → 16.4.6 (with eslint-config-next); build tooling cross-spawn, typescript-eslint (and its minimatch) and zod updated in the lock file; npm audit clean ([`47da210`](https://github.com/OpenG2P/agri-stack/commit/47da210ded9c3cd1a014e30ef593943893774b4d))

<a id="v-0-0-0-develop-91"></a>

## agri-stack — develop 0.0.0-develop.91 (2026-12-15 <span class="time">04:31 UTC</span>)

_commit `7229ff5` · changes since 0.0.0-develop.90_
<!-- build:0.0.0-develop.91 revision:7229ff598aa82c64666b38fdfd3c3705edbf6b85 ts:1797308927 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.91](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.91.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite 1.0.1: a source with a DCI idtype-value query goes to the registry as written instead of failing with an internal error, and one with an empty value is not sent (issue #7); an upgrade that changes the use cases restarts the API pods (issue #8); version 1.0.1, for the Agri Stack 1.0.0 release ([`7229ff5`](https://github.com/OpenG2P/agri-stack/commit/7229ff598aa82c64666b38fdfd3c3705edbf6b85))

<a id="v-0-0-0-develop-90"></a>

## agri-stack — develop 0.0.0-develop.90 (2026-12-13 <span class="time">10:38 UTC</span>)

_commit `7892361` · changes since 0.0.0-develop.89_
<!-- build:0.0.0-develop.90 revision:7892361632e527b415a495c071cdff6af7e8dd3e ts:1797158045 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.90](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.90.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: pin FastAPI Common 1.4.0 and iam-core 1.5.0 (were develop); version 1.0.0, for the Agri Stack 1.0.0 release ([`7892361`](https://github.com/OpenG2P/agri-stack/commit/7892361632e527b415a495c071cdff6af7e8dd3e))

<a id="v-0-0-0-develop-89"></a>

## agri-stack — develop 0.0.0-develop.89 (2026-12-13 <span class="time">00:50 UTC</span>)

_commit `7617536` · changes since 0.0.0-develop.86_
<!-- build:0.0.0-develop.89 revision:76175365c97bd418a02fad74ea1575255e7a486a ts:1797058427 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.89](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.89.tgz)

### Summary

- Testing enhancements: introduced a composite load test script with stepped concurrency, real signed partner queries, and detailed reporting on throughput, latency, and errors.
- Minor updates: included comments improvements for better code clarity.

### Changes

- Just to trigger a build ([`7617536`](https://github.com/OpenG2P/agri-stack/commit/76175365c97bd418a02fad74ea1575255e7a486a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite load test script: stepped concurrency with real signed partner queries (a consent per request), reporting throughput, latency and errors per step ([`48dad94`](https://github.com/OpenG2P/agri-stack/commit/48dad948a0e7eec2211e600ed81f48a25128c70c))
- Minor comments update. ([`5e6ce30`](https://github.com/OpenG2P/agri-stack/commit/5e6ce30a69773ff9ef43adda363c0bd115039c90))

<a id="v-0-0-0-develop-86"></a>

## agri-stack — develop 0.0.0-develop.86 (2026-12-07)

_commit `07284b8` · changes since 0.0.0-develop.84_
<!-- build:0.0.0-develop.86 revision:07284b88786a2607fee25dcdb5dfdab6d9992bb8 ts:1796619483 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.86](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.86.tgz)

### Summary

- **Major:** Renamed services for clarity: console is now at agri-composite.<domain> and partner API at agri-composite-partner-api.<domain>, with updated test script defaults for these new hosts.
- Introduced a new Partner Management staff API, accessible at partner-management-staff-api.<domain>.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: console at agri-composite.&lt;domain&gt; (was agri-composite-console), partner API at agri-composite-partner-api.&lt;domain&gt; (was agri-composite); test script defaults for the new hosts ([`07284b8`](https://github.com/OpenG2P/agri-stack/commit/07284b88786a2607fee25dcdb5dfdab6d9992bb8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Test script: Partner Management staff API at partner-management-staff-api.&lt;domain&gt; ([`2a70bbe`](https://github.com/OpenG2P/agri-stack/commit/2a70bbe39d961c2469d1c27ce03355c320376152))

<a id="v-0-0-0-develop-84"></a>

## agri-stack — develop 0.0.0-develop.84 (2026-12-01)

_commit `72ba0d7` · changes since 0.0.0-develop.82_
<!-- build:0.0.0-develop.84 revision:72ba0d7a332dbd173fc9b44df7fe970f54ab9b1a ts:1796109669 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.84](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.84.tgz)

### Summary

- Feature enhancement: updated loan-profile consent template with plain-language descriptions for partner staff and farmers, and moved crop_year and season details to parameter descriptions.
- API improvements: refined texts in the Partner Consent Portal within the Composite's API for better clarity and usability.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description), crop_year and season details moved to the parameters; Partner Consent Portal in the Composite's API texts ([`72ba0d7`](https://github.com/OpenG2P/agri-stack/commit/72ba0d7a332dbd173fc9b44df7fe970f54ab9b1a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile: plain-language description (shown to partner staff and the farmer as the consent template's description); the crop_year and season details moved to the parameters' descriptions ([`ec9224f`](https://github.com/OpenG2P/agri-stack/commit/ec9224fd7ea155377ee4b78ddb3999871c98b9d5))

<a id="v-0-0-0-develop-82"></a>

## agri-stack — develop 0.0.0-develop.82 (2026-11-30)

_commit `ec3ddb2` · changes since 0.0.0-develop.80_
<!-- build:0.0.0-develop.82 revision:ec3ddb2d34b0f00d7efb3a89fc1c9bae9c32d329 ts:1796058186 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.82](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.82.tgz)

### Summary

- **Major:** Enhanced resilience: implemented a circuit breaker for registry failures, limiting unavailability to 30 seconds after 5 consecutive failures, and added throttling for recent sender lookups.
- Security improvements: restricted admin API access to internal hosts only and added format checks for sender lookups to prevent invalid requests.
- Performance optimization: reduced Staff Portal tile icon size from 64 KB to 5 KB, ensuring compliance with Rancher's 1 MiB chart limit.
- Infrastructure updates: introduced an optional PodDisruptionBudget feature, currently disabled by default, to improve deployment stability.
- Testing enhancements: added new tests and regenerated OpenAPI documentation to reflect recent changes.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal tile icon 5 KB instead of 64 KB (the same image), keeping Commons Services under Rancher's 1 MiB chart limit ([`ec3ddb2`](https://github.com/OpenG2P/agri-stack/commit/ec3ddb2d34b0f00d7efb3a89fc1c9bae9c32d329))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: circuit breaker per registry (5 failures in a row → unavailable at once for 30 s, then one try); limit on Partner Management key lookups for senders not seen recently (429 sender_lookup_throttled; format check; failed lookups not cached); admin API not routed on the public host; optional PodDisruptionBudget (off by default); tests; OpenAPI regenerated ([`e630a54`](https://github.com/OpenG2P/agri-stack/commit/e630a545bd481274b59835041f64c203692c8368))

<a id="v-0-0-0-develop-80"></a>

## agri-stack — develop 0.0.0-develop.80 (2026-11-27)

_commit `6c37e30` · changes since 0.0.0-develop.78_
<!-- build:0.0.0-develop.80 revision:6c37e30eb210bea66af315b385a3b5f8c2d62de6 ts:1795745061 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.80](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.80.tgz)

### Summary

- **Major:** Updated composite release name and uninstall script defaults, enhancing deployment consistency.
- Improved console UI with a valid BACKEND_URL example for better configuration guidance.
- Fixed questions.yaml to ensure valid YAML format, enabling proper reading by Rancher.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite release name composite: uninstall script default, console UI BACKEND_URL example ([`6c37e30`](https://github.com/OpenG2P/agri-stack/commit/6c37e30eb210bea66af315b385a3b5f8c2d62de6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite chart: questions.yaml valid YAML again (CORS description quoted), so Rancher can read the form ([`0c0d26c`](https://github.com/OpenG2P/agri-stack/commit/0c0d26c99cb88b06d90fce65bbad08964f0a8c01))

<a id="v-0-0-0-develop-78"></a>

## agri-stack — develop 0.0.0-develop.78 (2026-11-26)

_commit `fc69972` · changes since 0.0.0-develop.76_
<!-- build:0.0.0-develop.78 revision:fc699720e8c9a2564ac1d3fae786d72ebdc06de0 ts:1795687290 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.78](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.78.tgz)

### Summary

- New feature: integration of the Livestock Registry into loan profiles, allowing optional inclusion of animal details (species, breed, sex, birth date) via farmer ID; includes updates to the Rancher form and endpoint values.
- Testing enhancements: added composite tests for the FR partner URL in the new hostname form, improving test coverage and reliability.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) loan-profile 1.1.0: the farmer's animals from the Livestock Registry, as an optional source by the owner's farmer ID (species, breed, sex, birth date); livestock-registry endpoint in values and the Rancher form; install test config lists the Livestock Registry in dept1; tests ([`fc69972`](https://github.com/OpenG2P/agri-stack/commit/fc699720e8c9a2564ac1d3fae786d72ebdc06de0))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite test: FR partner URL in the new hostname form ([`58ae81e`](https://github.com/OpenG2P/agri-stack/commit/58ae81e666bf728b442605eb56abc26a557fcd60))

<a id="v-0-0-0-develop-76"></a>

## agri-stack — develop 0.0.0-develop.76 (2026-11-19)

_commit `309febe` · changes since 0.0.0-develop.75_
<!-- build:0.0.0-develop.76 revision:309febe64cac787da21c0e32844927bf253e2788 ts:1795063331 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.76](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.76.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: allow_assisted_confirmation from the use-case policy in consent templates and validate limits; tests ([`309febe`](https://github.com/OpenG2P/agri-stack/commit/309febe64cac787da21c0e32844927bf253e2788))

<a id="v-0-0-0-develop-75"></a>

## agri-stack — develop 0.0.0-develop.75 (2026-11-14)

_commit `1c0591a` · changes since 0.0.0-develop.73_
<!-- build:0.0.0-develop.75 revision:1c0591a76f92b9a8bb300039a17ecf417f07f9b8 ts:1794618451 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.75](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.75.tgz)

### Summary

- Security enhancements: implemented a composite key check for department PMs, verified responses against the Composite's JWKS, and restricted internal consent-templates API access.
- API adjustments: updated CORS settings to be empty by default and refined the test_install process to exclude purposes on use-case policies while checking internal paths.
- Compliance improvements: ensured that purpose, scopes, and policy limits are sent to the Exchange CM during grant checks.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: only grant check; sends purpose, scopes and policy limits to the Exchange CM; internal consent-templates API kept off the public host; CORS empty by default; test_install: no purposes on use-case policies, internal path checked ([`1c0591a`](https://github.com/OpenG2P/agri-stack/commit/1c0591a76f92b9a8bb300039a17ecf417f07f9b8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) test_install: Composite key checked in departments' PMs only; response verified against the Composite's JWKS, as partners do ([`f4e5ed8`](https://github.com/OpenG2P/agri-stack/commit/f4e5ed8327634d9381d7e3aec247438f5bf55d74))

<a id="v-0-0-0-develop-73"></a>

## agri-stack — develop 0.0.0-develop.73 (2026-11-06)

_commit `441af8f` · changes since 0.0.0-develop.71_
<!-- build:0.0.0-develop.73 revision:441af8f3a7addfa0f18cd9a447b65804698a04bc ts:1793960460 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.73](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.73.tgz)

### Summary

- Crypto integration: migrated crypto functionality to `openg2p_fastapi_common.crypto` with updates to `CryptoFactory.build` and `PartnerMgmtKeyStore`.
- User management enhancement: implemented partner portal user creation with mandatory fields (email, first name, last name) in Keycloak, ensuring existing users have completed profiles while retaining passwords.
- Testing improvements: added a new test for user installation processes.
- Build configuration: updated Docker setup with a new `.gitignore` file to streamline builds.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite on current fastapi-common: crypto from openg2p_fastapi_common.crypto (CryptoFactory.build, PartnerMgmtKeyStore) ([`441af8f`](https://github.com/OpenG2P/agri-stack/commit/441af8f3a7addfa0f18cd9a447b65804698a04bc))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) test_install: partner portal user created with email, first and last name (Keycloak's required profile); an existing one is completed, password kept ([`aadfabb`](https://github.com/OpenG2P/agri-stack/commit/aadfabba74786eec93578e43c771177e04314d39))

<a id="v-0-0-0-develop-71"></a>

## agri-stack — develop 0.0.0-develop.71 (2026-11-02)

_commit `48c63fe` · changes since 0.0.0-develop.69_
<!-- build:0.0.0-develop.71 revision:48c63fe4339dc3174897b35b5eb71d86974aacc7 ts:1793585258 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.71](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.71.tgz)

### Summary

- **Major:** Installation process overhaul: introduced `scripts/test_install.py` for installation testing, removed legacy scripts including `setup_exchange.py` and `partner_test.py`.
- Key management enhancement: signing key is now generated during installation, with PEM Secret retained through upgrades and public keys accessible at `/.well-known/jwks.json`.
- Testing improvements: added comprehensive tests for installation and key management functionalities, ensuring robust validation of the new processes.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) One install test: scripts/test_install.py with test_install.yaml (namespaces, domains, registries, credentials from config); removed setup_exchange.py, exchange_test.sh, partner_test.py, partner_kit.py; tests ([`48c63fe`](https://github.com/OpenG2P/agri-stack/commit/48c63fe4339dc3174897b35b5eb71d86974aacc7))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: signing key generated at install (PEM Secret kept on upgrades; a hand-made Secret or .p12 wins); public keys at /.well-known/jwks.json; tests ([`6d25737`](https://github.com/OpenG2P/agri-stack/commit/6d25737b424b78d3875331c5460219e8dfb404fa))

<a id="v-0-0-0-develop-69"></a>

## agri-stack — develop 0.0.0-develop.69 (2026-10-28)

_commit `995f13f` · changes since 0.0.0-develop.67_
<!-- build:0.0.0-develop.69 revision:995f13fe4714a9d894979b3f4f61f270c0e03562 ts:1793151904 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.69](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.69.tgz)

### Summary

- **Major:** Implemented composite rate limits with per-partner buckets in Redis, including an atomic script and local fallback, alongside an edge limit at the Istio ingress gateway using EnvoyFilter.
- Updated the questions.yml configuration for enhanced functionality.

### Changes

- Updated questions.yml ([`995f13f`](https://github.com/OpenG2P/agri-stack/commit/995f13fe4714a9d894979b3f4f61f270c0e03562))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite rate limits: per-partner buckets shared in Redis (atomic script, local fallback); edge limit at the Istio ingress gateway (EnvoyFilter per release, Rancher "Rate Limits") ([`1351c2b`](https://github.com/OpenG2P/agri-stack/commit/1351c2bf738e66abadd13045af5d3f6acebbc562))

<a id="v-0-0-0-develop-67"></a>

## agri-stack — develop 0.0.0-develop.67 (2026-10-23)

_commit `c5b4f73` · changes since 0.0.0-develop.64_
<!-- build:0.0.0-develop.67 revision:c5b4f7344dcf2bb24171d3d7a2bd89ea1009a8d6 ts:1792742493 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.67](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.67.tgz)

### Summary

- Consent management overhaul: exchange is now the default consent mode across all components, including service, engine, and chart fallback; test partner's policy allows partner-signed consents only when it signs its own consent.
- Policy configuration: introduced a hard TTL for the partner policy in Rancher, enhancing control over consent validity.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: exchange is the default consent mode everywhere (service, engine, chart fallback, setup_exchange); Rancher field for the partner policy hard TTL ([`c5b4f73`](https://github.com/OpenG2P/agri-stack/commit/c5b4f7344dcf2bb24171d3d7a2bd89ea1009a8d6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) partner_kit keys: the test partner's printed policy allows partner-signed consents (call signs its own) ([`6091ee8`](https://github.com/OpenG2P/agri-stack/commit/6091ee855faf75fb45be1056a4abad12754ecb6a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) partner_test/partner_kit: allow_partner_consents on the test partner's policy only when it signs its own consent ([`2d343b6`](https://github.com/OpenG2P/agri-stack/commit/2d343b656f4082165afd0adb198aaf347ce9c02b))

<a id="v-0-0-0-develop-64"></a>

## agri-stack — develop 0.0.0-develop.64 (2026-10-21)

_commit `14438b4` · changes since 0.0.0-develop.61_
<!-- build:0.0.0-develop.64 revision:14438b468f40b9602ccce2a84a2bbc20534f0631 ts:1792559350 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.64](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.64.tgz)

### Summary

- Policy enhancements: Introduced one PM policy per use case with caching per partner and use case, and updated partner_kit/partner_test to grant the use case's own policy and revoke list.
- Connection management: Removed keep-alive from setup_exchange.py to address issues with reused idle connections leading to disconnections.
- Testing improvements: Updated exchange_test.sh to pass --use-case and --fan parameters, and implemented a retry mechanism in partner_test for grant refusals, allowing retries for up to 90 seconds after PM changes.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) One PM policy per use case: Composite checks ?use_case= (cached per partner and use case), console drops the per-partner policy version; partner_kit/partner_test grant the use case's own policy, revoke list ([`14438b4`](https://github.com/OpenG2P/agri-stack/commit/14438b468f40b9602ccce2a84a2bbc20534f0631))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) setup_exchange.py: no keep-alive (a reused idle connection through a port-forward failed with "Server disconnected") ([`b6ce8cf`](https://github.com/OpenG2P/agri-stack/commit/b6ce8cf05c3195d028e570a5e3a333becea963fd))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) exchange_test.sh: --use-case and --fan passed through; partner_test retries a grant refusal for up to 90 s after this run's PM change (Composite/CM policy caches) ([`3496be6`](https://github.com/OpenG2P/agri-stack/commit/3496be6d8c6edb7a573f2c5c8883390d7626a241))

<a id="v-0-0-0-develop-61"></a>

## agri-stack — develop 0.0.0-develop.61 (2026-10-21)

_commit `c4cf682` · changes since 0.0.0-develop.59_
<!-- build:0.0.0-develop.61 revision:c4cf682bfce77161ea5d55d517981c4ed5ad2131 ts:1792488495 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.61](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.61.tgz)

### Summary

- **Major:** Revamped partner access management in Composite and scripts, introducing use-case grant checks and improved consent handling, while removing legacy allowed_partners and CM bindings.
- Enhanced Composite console functionality with new features like "Source (search)" and "If it can't answer", along with a streamlined consent-grant section and version display.
- Improved error handling with a 503 response on Partner Management outages, ensuring better user experience during service disruptions.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite and scripts: partner access from Partner Management policies (use-case grant check, 503 on PM outage; consent call sends use_case and purpose; console "Granted to" from PM); allowed_partners and CM bindings removed; setup_exchange sets the Composite's ceiling in department PMs ([`c4cf682`](https://github.com/OpenG2P/agri-stack/commit/c4cf682bfce77161ea5d55d517981c4ed5ad2131))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite console use case page: "Source (search)", "If it can't answer", "Runs after"; consent-grant section removed; version shown as "name · version x (partners call @N)" ([`c2c113f`](https://github.com/OpenG2P/agri-stack/commit/c2c113faf93c2bc66e1aedaf6a925acca3e12af5))

<a id="v-0-0-0-develop-59"></a>

## agri-stack — develop 0.0.0-develop.59 (2026-10-19)

_commit `392f27f` · changes since 0.0.0-develop.58_
<!-- build:0.0.0-develop.59 revision:392f27f4e52112171adbc6e5b5b3ad29c8267049 ts:1792124830 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.59](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.59.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) sample crop CROP_WHEAT -&gt; CROP_BREAD_WHEAT (CROP_WHEAT retired in the ETH pack) ([`392f27f`](https://github.com/OpenG2P/agri-stack/commit/392f27f4e52112171adbc6e5b5b3ad29c8267049))

<a id="v-0-0-0-develop-58"></a>

## agri-stack — develop 0.0.0-develop.58 (2026-10-14)

_commit `bf68523` · changes since 0.0.0-develop.54_
<!-- build:0.0.0-develop.58 revision:bf6852326baceab2f9dc5d0085d132dfe12fe2d4 ts:1791971760 -->

**Chart:** [openg2p-agri-composite 0.0.0-develop.58](https://openg2p.github.io/openg2p-helm/openg2p-agri-composite-0.0.0-develop.58.tgz)

### Summary

- Composite chart enhancement: Introduced a base domain configuration for hostnames, cookie domains, CORS origins, and portal links, improving consistency across the application.
- Documentation improvements: Generated OpenAPI specification for the composite service, detailing partner and console endpoints with comprehensive descriptions, examples, and error codes.
- User interface updates: Enhanced the "Exchange Role" form field with clearer naming hints and improved consent-token trust hints pointing to the Agri Stack Exchange Role in the commons-services form.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite chart: Base Domain (global.baseDomain, default &lt;namespace&gt;.openg2p.org) — every hostname, cookie domain, CORS origin and portal link derives from it; Rancher field ([`bf68523`](https://github.com/OpenG2P/agri-stack/commit/bf6852326baceab2f9dc5d0085d132dfe12fe2d4))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Composite: OpenAPI spec generated by backend/scripts/generate_openapi.py into docs/openapi/openapi-composite.json, partner and console endpoints documented (descriptions, examples, error codes); form descriptions capitalise "Composite"; exchange_test.sh saves the whole run to scripts/out/ ([`3d15eac`](https://github.com/OpenG2P/agri-stack/commit/3d15eac05294f6b75a67451ddd1dbe8355511157))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) setup_exchange.py: hints name the "Exchange Role" form field ([`fa76d24`](https://github.com/OpenG2P/agri-stack/commit/fa76d2490c4db8b086417a7f908b57abc6374ba1))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) setup_exchange.py: consent-token trust hints point to the Agri Stack Exchange Role in the commons-services form ([`cb61b18`](https://github.com/OpenG2P/agri-stack/commit/cb61b1887a3652df7f17d045947fa3c371f44df8))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
