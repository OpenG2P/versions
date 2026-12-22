# consent-manager

_Published automatically._

**Repository:** [github.com/OpenG2P/consent-manager](https://github.com/OpenG2P/consent-manager) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.1.1-rc.121`](#v-1-1-1-rc-121) | 2026-12-22 <span class="time">08:53</span> | release candidate |  |
| [`1.1.0`](#v-1-1-0) | 2026-12-13 <span class="time">02:13</span> | release |  |
| [`1.1.1-rc.119`](#v-1-1-1-rc-119) | 2026-12-22 <span class="time">06:27</span> | release candidate |  |
| [`0.0.0-develop.119`](#v-0-0-0-develop-119) | 2026-12-13 <span class="time">02:07</span> | develop |  |
| [`0.0.0-develop.118`](#v-0-0-0-develop-118) | 2026-12-11 <span class="time">09:25</span> | develop |  |
| [`0.0.0-develop.117`](#v-0-0-0-develop-117) | 2026-12-10 <span class="time">08:13</span> | develop |  |
| [`0.0.0-develop.115`](#v-0-0-0-develop-115) | 2026-12-10 <span class="time">06:37</span> | develop |  |
| [`0.0.0-develop.104`](#v-0-0-0-develop-104) | 2026-12-09 | develop |  |
| [`0.0.0-develop.103`](#v-0-0-0-develop-103) | 2026-12-07 | develop |  |
| [`0.0.0-develop.102`](#v-0-0-0-develop-102) | 2026-12-01 | develop |  |
| [`0.0.0-develop.101`](#v-0-0-0-develop-101) | 2026-12-01 | develop |  |
| [`0.0.0-develop.99`](#v-0-0-0-develop-99) | 2026-12-01 | develop |  |
| [`0.0.0-develop.98`](#v-0-0-0-develop-98) | 2026-11-30 | develop |  |
| [`0.0.0-develop.96`](#v-0-0-0-develop-96) | 2026-11-27 | develop |  |
| [`0.0.0-develop.95`](#v-0-0-0-develop-95) | 2026-11-26 | develop |  |
| [`0.0.0-develop.94`](#v-0-0-0-develop-94) | 2026-11-19 | develop |  |
| [`1.0.4`](#v-1-0-4) | 2026-11-18 | release |  |
| [`1.0.4-rc.65`](#v-1-0-4-rc-65) | 2026-11-18 | release candidate |  |
| [`0.0.0-develop.93`](#v-0-0-0-develop-93) | 2026-11-14 | develop |  |
| [`0.0.0-develop.92`](#v-0-0-0-develop-92) | 2026-11-06 | develop |  |
| [`0.0.0-develop.91`](#v-0-0-0-develop-91) | 2026-11-05 | develop |  |
| [`0.0.0-develop.90`](#v-0-0-0-develop-90) | 2026-11-04 | develop |  |
| [`0.0.0-develop.89`](#v-0-0-0-develop-89) | 2026-11-02 | develop |  |
| [`0.0.0-develop.87`](#v-0-0-0-develop-87) | 2026-10-31 | develop |  |
| [`0.0.0-develop.86`](#v-0-0-0-develop-86) | 2026-10-28 | develop |  |
| [`1.0.3`](#v-1-0-3) | 2026-09-04 | release |  |
| [`1.0.3-rc.63`](#v-1-0-3-rc-63) | 2026-09-04 | release candidate |  |
| [`1.0.2`](#v-1-0-2) | 2026-09-01 | release |  |
| [`1.0.2-rc.61`](#v-1-0-2-rc-61) | 2026-09-01 | release candidate |  |
| [`1.0.1`](#v-1-0-1) | 2026-09-01 | release |  |
| [`1.0.1-rc.59`](#v-1-0-1-rc-59) | 2026-09-01 | release candidate |  |
| [`1.0.1-rc.58`](#v-1-0-1-rc-58) | 2026-09-01 | release candidate |  |
| [`1.0.0`](#v-1-0-0) | 2026-09-01 | release |  |
| [`1.0.0-rc.57`](#v-1-0-0-rc-57) | 2026-09-01 | release candidate |  |

# Releases

<a id="v-1-1-0"></a>

## consent-manager 1.1.0 — 2026-12-13 <span class="time">02:13 UTC</span>

<!-- build:1.1.0 revision:727bbbc29f6a561da26576fb45db5dd6db24a6cb ts:1797127488 -->

_commit `727bbbc` · changes since release 1.0.4_

**Same artifact as [`0.0.0-develop.119`](#v-0-0-0-develop-119)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.1.0](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.1.0.tgz)

### Release notes

Consent Manager 1.1.0 (Agri Stack 1.0.0)

Consent only: partner policies are read from Partner Management (one policy per use case), and validate takes the caller's terms from the token presenter. Partner Consent Portal (partner-consent-portal.<domain>): consents, approved use cases, history, consent record download, assisted confirmation after a national-ID login, a signed form kept with the consent. Staff consent page with revoke on the subject's request. Consent token type consent-token+jwt (the old type still accepted). Partner API hostname consent-manager-partner-api. Sanity: smoke and contract checks only. Pinned: FastAPI Common 1.4.0, Keycloak Init 1.3.0.

### Summary

- **Major:** Overhauled Partner Consent Portal: renamed to partner-consent-portal, updated Keycloak client redirects, and introduced mandatory fields for consent submissions, enhancing user experience and compliance.
- **Major:** Transitioned to a single consent model: implemented a streamlined consent lifecycle, with new scenarios for assisted confirmation and national-ID login, ensuring tighter integration with partner policies and user authentication.
- Security enhancements: improved JWT handling for national-ID logins, enforced stricter validation on consent requests, and refined consent token management to bolster data protection.
- CI/build improvements: pinned dependencies including FastAPI Common and SQLAlchemy to ensure compatibility, and updated Dockerfile to streamline builds.
- Testing framework updates: removed end-to-end tests from the Sanity suite, focusing on smoke and contract checks, while enhancing test coverage for new consent scenarios and portal functionalities.
- User interface updates: revamped the CM console and partner portal with a consistent design, improved navigation, and clearer labeling of required fields, enhancing usability.
- Chart configuration updates: introduced new settings for IAM registration, partner realm setup, and consent receipt management, ensuring smoother deployments and operational consistency.
- Deprecated features: removed legacy consent approval paths and outdated API routes, redirecting to new structures to simplify the consent management process.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop); version 1.1.0, for the Agri Stack 1.0.0 release ([`727bbbc`](https://github.com/OpenG2P/consent-manager/commit/727bbbc29f6a561da26576fb45db5dd6db24a6cb))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent Manager chart: 2 gunicorn workers per pod (consentManagerApi.workers, was the image's 4) to match the 1 CPU limit; partner API pods set on their own (partnerApi.replicaCount, partnerApi.autoscaling) and in the Rancher form's Scaling group, staff API fields relabelled ([`3f45706`](https://github.com/OpenG2P/consent-manager/commit/3f457063448a964f636c8fa626c164817e6838b5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 ([`c3c8b5e`](https://github.com/OpenG2P/consent-manager/commit/c3c8b5e91796594c94256c03879696a5e61a9a03))
- Update image tags and framework reference to 'develop' for consistency across deployments ([`eacc96b`](https://github.com/OpenG2P/consent-manager/commit/eacc96b6653206098ff3ba3c650f28c765c70e81))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity is smoke and contract checks only: the e2e tier removed (its signed /validate test, Partner Management test partner seeding, test key, pm-seed Job, Run Full E2E option and seed-only settings); end-to-end flows belong to the automation suite ([`e540f55`](https://github.com/OpenG2P/consent-manager/commit/e540f5512df2b30a5e58bece1b1f23cf7ca76f45))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Consent Portal at partner-consent-portal.&lt;domain&gt; (was consent-partner-portal): its Keycloak client redirect and the eSignet callback follow ([`3d43b3f`](https://github.com/OpenG2P/consent-manager/commit/3d43b3f78e005f4e5a54f42711dd666e94470cb3))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner API hostname consent-manager-partner-api (was consent-manager-partner); departments' default Exchange JWKS URL follows ([`765345f`](https://github.com/OpenG2P/consent-manager/commit/765345f136fca6935c2364513aad8c52e0400b2e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Consent Portal (was "partner portal") in the portal, Rancher form, OpenAPI tag and texts; identifiers unchanged. Required fields marked with a red * (subject IDs, purpose or consent template, data, document and kind, the "I agree" tick), "* Required" note on the forms, aria-required on the controls ([`a1bda1f`](https://github.com/OpenG2P/consent-manager/commit/a1bda1fc0f4a23d8d5b765e41957dcf25dc46dda))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: required fields marked with a red * (subject IDs, purpose or consent template, data, document and kind, the "I agree" tick), "* Required" note on the forms, aria-required on the controls ([`4c0fa6f`](https://github.com/OpenG2P/consent-manager/commit/4c0fa6fa13d5300eea4c3aa9342485bd534b5ded))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Assisted confirmation: no install switch, offered wherever the national-ID login is on and the partner's policy allows it (validity and login age stay as chart settings, out of the Rancher form); Staff Portal tile icon 5 KB instead of 64 KB; tests ([`7736e2a`](https://github.com/OpenG2P/consent-manager/commit/7736e2ab008e9072e722ced40a3b040d06460ac1))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent Manager chart: registers the console in IAM at install and upgrade (iamRegister), so it shows in the Staff Portal for users with a Consent Manager role ([`b61433e`](https://github.com/OpenG2P/consent-manager/commit/b61433e6eb918d392f0e7da1c0b4aeefd2f59b13))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: the subject's national ID and the Farmer ID in separate fields, no ID-type drop-down when only the national ID can log in; requests refused at creation when the subject ID cannot log in; the subject's own ID counts as a required identifier; tests ([`8b91f31`](https://github.com/OpenG2P/consent-manager/commit/8b91f311e90dacaf35a973323f4d7491ba6396bf))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Default consent-template source http://composite-api (the Composite's release is now composite) ([`de1b5bc`](https://github.com/OpenG2P/consent-manager/commit/de1b5bc3668e53be4754d454f3390c95df18d239))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent scenario 0: the signed form is uploaded (required) and kept with the consent, not checked; no Consent Approver; consent record carries it with no verification; partner portal shows the upload before "Record the agreement"; console, chart text, tests ([`f4f1f9d`](https://github.com/OpenG2P/consent-manager/commit/f4f1f9dd3c757d487ab70e3b801f15013694a5df))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent scenario 0, assisted confirmation: after the national-ID login one "I agree" makes the consent active at once (no form, no approver); allowed per install and per policy or consent template; statement recorded and in the consent record; partner portal "How the person agrees"; console shows how it was given; chart settings; tests ([`a8ce87f`](https://github.com/OpenG2P/consent-manager/commit/a8ce87fb3dfb4486f952dff5ceffc39833ecb8d6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM unaware of use cases: validate takes caller terms (purpose, scopes, limits) from the token presenter; consents from consent templates (generic template source); use_case → template (migration); partner portal "Consent templates" ([`7b4cc42`](https://github.com/OpenG2P/consent-manager/commit/7b4cc4272be78a86025c461c0e04cd18a2f47b8d))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Crypto from openg2p_fastapi_common.crypto (CryptoFactory.build); Dockerfile builds fastapi-common develop, as CI does ([`3e99b2e`](https://github.com/OpenG2P/consent-manager/commit/3e99b2e5d1c53977e3376c25c48dc89323c414e0))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: Consents (home, New consent, in-progress requests first), Use cases (approved, read-only; Data access outside an Exchange), History (all requests); Requests and catalogue tabs removed, old paths redirect ([`a54c7bf`](https://github.com/OpenG2P/consent-manager/commit/a54c7bf7f2031019265d2245d39c4030dc1deb18))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent: Farmer ID optional and kept as entered (no staff check; registries' subject enforcement keeps other farmers' data out); request flow steps 4–7; consent lifecycle table; CM API/deployment, registries and Collecting a Consent updated ([`52f4b05`](https://github.com/OpenG2P/consent-manager/commit/52f4b050e0634382f4d3270ee7aa671fbed3e3b8))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart form: partner portal realm set up at install; users added in Keycloak ([`93b40b6`](https://github.com/OpenG2P/consent-manager/commit/93b40b6e54c9151f716d444eb687cbca3955392c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: partner realm keycloak-init develop.61 (partner_id attribute, mapper, PKCE) ([`68697be`](https://github.com/OpenG2P/consent-manager/commit/68697be91209bf6eef016c7d3d9a192e330db725))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner realm from keycloak-init: partner_id user-profile attribute, token mapper and PKCE S256; setup-partner-realm.sh now for users (realm steps only for older installs) ([`798651c`](https://github.com/OpenG2P/consent-manager/commit/798651c4fa953ad595c9bb62927ce5071eb029f6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM: staff consent page and revoke on the subject's request (reason recorded); farmer pages removed from the staff console; receipt withdrawal method is a setting ([`efc351c`](https://github.com/OpenG2P/consent-manager/commit/efc351c5132f85c38b0de4e31784ce14accba8ff))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM: partner API routes only JWKS (+ optional token status) publicly; partner policy TTLs in Rancher form; console tabs Consent Approvals / Access Log; partner portal purposes and subject ID types from Master Data code lists ([`6615b6d`](https://github.com/OpenG2P/consent-manager/commit/6615b6d5b74e17e67bda8ddc225de53b072003b6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent token typ renamed to consent-token+jwt (consent-receipt+jwt still recognised, so the Exchange and departments can upgrade separately) ([`054f310`](https://github.com/OpenG2P/consent-manager/commit/054f3109f7b6a01b467954d95a5ea9bb86db78f3))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM: one PM policy per use case (?use_case=, use_case_not_granted); full policy reference (policy_id + kind:key) recorded on decisions, consents and grants; Decisions page shows it and links to PM ([`b4fe457`](https://github.com/OpenG2P/consent-manager/commit/b4fe45703aa7d488f6595928344a96b1ed984212))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM is consent only: partner policies read from Partner Management (cached client, policy_unavailable); use-case mode on validate (use_case, purpose, use_case_not_granted); Exchange consents made by use case; bindings, policies and AWE removed; records keep audience + policy_version; partner-portal /bindings → /access; chart, sanity and UIs updated ([`93c4c54`](https://github.com/OpenG2P/consent-manager/commit/93c4c54ad8266b3745395da2affa5ef36c807929))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: Base Domain (global.baseDomain) — every hostname derives from it; inside commons-services it follows commons' Base Domain (fixes the partner portal, eSignet and AWE hostnames); Rancher field ([`4591963`](https://github.com/OpenG2P/consent-manager/commit/45919633b146cf67f588a89b2b641e884375d485))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM console: OpenG2P shell as in the Master Data UI and the partner portal — black left pane with the full logo and "Consent Manager", menu with icons, user, role and sign-out at the bottom (top bar on phones); lucide-react icons ([`b616631`](https://github.com/OpenG2P/consent-manager/commit/b616631ff3a4c3b786ced4d2d1ed8628dd69895b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart form: "Exchange" capitalised as the module name in descriptions ([`008a890`](https://github.com/OpenG2P/consent-manager/commit/008a890057c75e230eb955a367d388486eb621a4))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart form: "Exchange Role" and group "Exchange" — consent tokens described for any data exchange (e.g. Agri Stack), not Agri Stack only ([`c1fde54`](https://github.com/OpenG2P/consent-manager/commit/c1fde54c33e4e3034e3055076f000f2252af83f6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: Agri Stack Exchange Role (none | exchange | department) with working defaults: exchange issues as agri-stack-exchange-cm to agri-composite, and with the partner portal turns on the national-ID login, requires FARMER_ID and points at agri-composite.&lt;domain&gt;; department trusts agri-stack-exchange-cm / agri-composite with the JWKS at agrix.&lt;parent domain&gt; (or Exchange Domain); fields only override; explicit fields without a role work as before ([`8393bc0`](https://github.com/OpenG2P/consent-manager/commit/8393bc0934d6dd931cd4f4c5ecb4b6101e9edd05))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) "consent token" for the exchange's per-query, per-registry token in form labels, chart comments, docstrings and OpenAPI descriptions (API fields, settings and messages unchanged; the consent receipt document keeps its name) ([`b69fa58`](https://github.com/OpenG2P/consent-manager/commit/b69fa58309748855cbe02a41b55be082a8509caf))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: .p12 password read from the key's Secret unless set separately; required subject identifiers accept a comma-separated string (Rancher); form fields for the national-ID login and required identifiers; partner portal form text points to setup-partner-realm.sh ([`f48f34e`](https://github.com/OpenG2P/consent-manager/commit/f48f34e257190967444ea66be6a281ce0a32dcef))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: the evidence bucket is created by the commons-base Garage init job (manual step only for older commons) ([`69cd69c`](https://github.com/OpenG2P/consent-manager/commit/69cd69cd47b5f8b02055fd89d03e241538c1eeaa))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) assisted consent: other subject identifiers (e.g. FARMER_ID) on requests and consents — required per deployment (partnerPortal.requiredSubjectIdentifiers), shown in the portal, staff page, consent and consent record; approver must confirm them in the registry (recorded in assurance); national-ID login demographics shown labelled with their source, never compared; tests ([`262e80c`](https://github.com/OpenG2P/consent-manager/commit/262e80c801186ede05d0473eb9f69e2cde5144d5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) national-ID login, checked against the registry's VC flow and the mock identity system: the userinfo JWT (identity system's key and own iss, aud = client, no exp) accepted as fetched over HTTPS with aud and sub checked; a callback that never finished reads as failed; tests mirror eSignet's answer ([`ba467f4`](https://github.com/OpenG2P/consent-manager/commit/ba467f419f7aa3b85108e8455357c012c56a97f9))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) national-ID login: a userinfo JWT signed with a key eSignet does not publish (the identity system's) is accepted as fetched over HTTPS with the access token (OIDC Core 5.3.2), with iss/aud/exp/sub still checked; signature checked when the key is published; tests ([`c612b99`](https://github.com/OpenG2P/consent-manager/commit/c612b9967cfe468a92eb7868e4f65e97d0b123b5))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) partner portal: OpenG2P shell as in the Master Data UI — black left pane with the full logo and "Partner Portal", menu with icons, user and sign-out at the bottom (top bar on phones); lucide-react icons ([`382dfdb`](https://github.com/OpenG2P/consent-manager/commit/382dfdb63e48e3ab376cee9ca636faf1b48d9ecb))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) /validate: a request with neither or both of consent_jws / consent_id is a 200 deny (malformed_object), not a 400 — the partner api's contract (CM sanity contract test failed on install) ([`3b4d78f`](https://github.com/OpenG2P/consent-manager/commit/3b4d78f2bc4780916dfff6eb8797bc35e5a5585d))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) partner's copy of a consent: "Download consent record" (GET …/partner-portal/consents/{id}/record) — a ZIP with the unchanged receipt, the uploaded evidence, a CM-signed statement (same key/JWKS) tying them together by SHA-256 with the national-ID authentication and the verification time, a printable summary and how to check it; refused if stored evidence no longer matches its SHA-256; chart partnerPortal.consentRecordJwksUrl; tests ([`1545ade`](https://github.com/OpenG2P/consent-manager/commit/1545ade028282582e821d8afffc02750845fa5ce))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) consent scenario 1 phase 2: the subject's national-ID login (eSignet) in the partner portal — authorization code + PKCE, private_key_jwt, single-use state in Postgres, ID token and signed userinfo checked (signature, iss, aud, exp, nonce, sub), individual_id matched to the request's subject; mandatory when on (submit and approve need it, with the signed form and staff check); assurance records it; portal "Authenticate with national ID" (popup + polling), console shows it on verification; chart partnerPortal.subjectAuth (off by default) with a Job that keeps the client key in a Secret and registers the client in eSignet; tests ([`0115010`](https://github.com/OpenG2P/consent-manager/commit/01150107ef56e4f723cf45fd0567bb6d1d062b85))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM approvals inbox when AWE approvals are off: empty list with awe_enabled false instead of AWE's 404 (AWE need not be installed); console Approvals page says approvals are off; test ([`7d49c45`](https://github.com/OpenG2P/consent-manager/commit/7d49c45910738fdb5a5cb8b9e87a172f78589c84))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) consent scenario 1 (phase 1): partner realm auth, partner-portal API and SPA (requests, signed-form evidence in Garage, submit/cancel, consents and receipts, use-case prefill), staff "Consent verifications" in the console, assurance on consents, /validate by consent_id with receipts and grants; chart partnerPortal/evidence (off by default) + partner keycloak-init; setup-partner-realm.sh; CI builds the portal image ([`1e29e4b`](https://github.com/OpenG2P/consent-manager/commit/1e29e4bebe76417639ae4c9dbb104a39c48cc418))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM exchange receipts (opt-in, off by default): issue_receipts on /validate signs one consent receipt per controller for configured presenters with the CM signing key; GET /receipts/{jti}/status (revoked with the consent, expired by time); department role accepts receipts from trusted issuers (JWKS cache + unknown-kid refresh, aud/presenter/time, status check, standing policy for the presenter, scopes intersected) and logs receipt jti/issuer; chart values + Rancher "Agri Stack exchange" group; tests ([`8e9ef7b`](https://github.com/OpenG2P/consent-manager/commit/8e9ef7b10a4d66ba968ff38ac9394a936bac1c8e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy form selects fed by GET /consent/v1/meta with server-side validation; clearing an "any when empty" list counts as widening; AWE approvals ready to enable (still off by default): seed job seeds the approval policy, admin token forwarded with external-issuer fallback, callback URL from the staff API service name, failed/stale states, one pending version per binding, resubmit endpoint + UI, configurable hook annotations, inbox lists open and claimed tasks, AWE error parsing, requester, fetch type/interval count as widening, first-policy gate configurable; tests ([`b6950f1`](https://github.com/OpenG2P/consent-manager/commit/b6950f1505be67fc1950b2da6c86ec68cae688b0))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Policy form: signing algs as checkboxes, fetch type and durations as pickers fed by GET /consent/v1/meta; policy fields, binding status and decision filter validated server-side; stored invalid values load flagged via issues; clearing an "any when empty" list (purposes, subject ID types, signing algs) now counts as widening and needs approval; tests ([`b01788d`](https://github.com/OpenG2P/consent-manager/commit/b01788d67d2d758e3b6d8eab8e860050ac2a5404))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin sqlalchemy[asyncio] &lt;2.1: the image died at import without greenlet ([`21e817a`](https://github.com/OpenG2P/consent-manager/commit/21e817aaede8dbecd11f78775932aae7cb139786))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Return a stored consent decision only after the binding and signature check, and only for the same consent (reused jti → replay); tests; .env.example wording ([`c6c6382`](https://github.com/OpenG2P/consent-manager/commit/c6c63829dd0edf492365b93689717095530b797a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Single consent with one grant per registry: grants claim, data_controller on /validate, bindings per (partner, controller), replay per (jti, controller), subject_mismatch, consent requests with grants, UI, tests ([`87648fe`](https://github.com/OpenG2P/consent-manager/commit/87648fe12ae2c0d80f2595538bfe8bd4bd5ff0aa))
- Change FASTAPI_COMMON_REF to version 1.2.0 ([`5361069`](https://github.com/OpenG2P/consent-manager/commit/536106974a7f6d67501a45dfc02cb9da95348f37))

<a id="v-1-0-4"></a>

## consent-manager 1.0.4 — 2026-11-18

<!-- build:1.0.4 revision:41f69dbd9cea55f52de8e2736b9f2ee71408b3dd ts:1794993801 -->

_commit `41f69db` · changes since release 1.0.3_

**Same artifact as [`1.0.4-rc.65`](#v-1-0-4-rc-65)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.0.4](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.4.tgz)

### Release notes

## What's Changed
* Update openg2p-fastapi-common dependency to version 1.3.0 and adjust … by @mkumar-02 in https://github.com/OpenG2P/consent-manager/pull/16


**Full Changelog**: https://github.com/OpenG2P/consent-manager/compare/1.0.3...1.0.4

### Summary

- Dependency updates: upgraded `openg2p-fastapi-common` to version 1.3.0, with corresponding adjustments in Dockerfile and CI workflow files.
- Code refactor: modified crypto helper initialization in the verification service to utilize `CryptoFactory`, enhancing modularity and maintainability.

### Changes

- Update openg2p-fastapi-common dependency to version 1.3.0 and adjust related configurations in Dockerfile and workflow files. Refactor crypto helper initialization in verification service to use CryptoFactory. ([`e355498`](https://github.com/OpenG2P/consent-manager/commit/e3554987ba835f54f6a587d965fd87cb37f302db))

<a id="v-1-0-3"></a>

## consent-manager 1.0.3 — 2026-09-04

<!-- build:1.0.3 revision:b83b37cdcb3bd2d42d1e1cbdfb481a72ed15e3e0 ts:1788520876 -->

_commit `b83b37c` · changes since release 1.0.2_

**Same artifact as [`1.0.3-rc.63`](#v-1-0-3-rc-63)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.0.3](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.3.tgz)

### Release notes

## What's Changed
* Bump version to 1.0.3 and update image tags to 1.0.3 by @vin0dkhichar in https://github.com/OpenG2P/consent-manager/pull/7

## New Contributors
* @vin0dkhichar made their first contribution in https://github.com/OpenG2P/consent-manager/pull/7

**Full Changelog**: https://github.com/OpenG2P/consent-manager/compare/1.0.2...1.0.3

### Summary

- Version update: bumped to 1.0.3 and updated image tags accordingly.

### Changes

- Bump version to 1.0.3 and update image tags to 1.0.3 ([`2d9357e`](https://github.com/OpenG2P/consent-manager/commit/2d9357e0e79a22eb0077c938bee491d1bf52a0a3))

<a id="v-1-0-2"></a>

## consent-manager 1.0.2 — 2026-09-01

<!-- build:1.0.2 revision:52bb1b021c3efd61103db332d7b1cc748cef9a30 ts:1788261125 -->

_commit `52bb1b0` · changes since release 1.0.1_

**Same artifact as [`1.0.2-rc.61`](#v-1-0-2-rc-61)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.0.2](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.2.tgz)

### Release notes

## What's Changed
* Update image tags to version 1.0.2 by @mkumar-02 in https://github.com/OpenG2P/consent-manager/pull/6


**Full Changelog**: https://github.com/OpenG2P/consent-manager/compare/1.0.1...1.0.2

### Summary

- Dependency update: upgraded image tags to version 1.0.2 for improved performance and security.

### Changes

- Update image tags to version 1.0.2 ([`8bce8bc`](https://github.com/OpenG2P/consent-manager/commit/8bce8bc5b544efd2a468c0f801d63273419be706))

<a id="v-1-0-1"></a>

## consent-manager 1.0.1 — 2026-09-01

<!-- build:1.0.1 revision:c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd ts:1788255147 -->

_commit `c84a6dd` · changes since release 1.0.0_

**Same artifact as [`1.0.1-rc.59`](#v-1-0-1-rc-59)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.0.1](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.1.tgz)

### Release notes

**Updated**
 - keycloak-init version to 1.2.0
 - fastapi-common version set to 1.2.0

### Summary

- Dependency updates: upgraded FASTAPI_COMMON_REF and keycloak-init to version 1.2.0, ensuring compatibility with the latest features and fixes.

### Changes

- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))
- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-1-0-0"></a>

## consent-manager 1.0.0 — 2026-09-01

<!-- build:1.0.0 revision:c67030b14e70decb46d2ebdbba07e4c9e63def7f ts:1787881677 -->

_commit `c67030b` · first release_

**Same artifact as [`1.0.0-rc.57`](#v-1-0-0-rc-57)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-consent-manager 1.0.0](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.0.tgz)

### Release notes

**Consent Manager 1.0.0**
First production-ready release of the OpenG2P Consent Manager (CM): a dedicated Policy Decision Point for outbound data sharing.

No personal data leaves a registry (or any other data-holding module) without a positive CM decision. The registry stays a Policy Enforcement Point — it never interprets consent, never holds partner signing keys, and never evaluates policy.

One CM instance is shared across modules (registry, PBMS, and others). Partner identity and keys live in Partner Management; CM holds only a thin policy binding.

Documentation: [docs.openg2p.org → Consent Management](https://docs.openg2p.org/platform/platform-services/consent-management)

**Highlights**

- Verify & enforce — partners embed a compact JWS consent object; CM verifies the signature against Partner Management keys, evaluates the partner’s data-share policy, and returns the effective fields the PEP may release (consent ∩ policy).
- Cryptographic proof — partner-signed consent objects; CM-signed Kantara/ISO 27560-aligned receipts published at /.well-known/jwks.json.
- Versioned partner policy — allowed fields, purposes, subject ID types, signing algorithms, validity ceiling, and fetch semantics. Policy widening can be gated by the Approval Workflow Engine (AWE).
- Consent origination — request → OIDC authenticate → approve/deny → artefact + receipt, plus revocation and scheduled expiry.
- Staff console — partner policy bindings, an AWE approvals inbox, and an immutable decision log.
- Platform-ready deploy — Helm chart with staff + partner APIs (beneficiary API scaffolded), Keycloak and Postgres init, Istio routing, HPA, signing-key Secret, expiry CronJob, and a release-blocking sanity Job.
-

Links

- Source: https://github.com/OpenG2P/consent-manager
- Design & API: https://docs.openg2p.org/platform/platform-services/consent-management
- License: Mozilla Public License 2.0

### Summary

- **Major:** Migration to GitLab: repository moved from GitHub, with updated README to reflect the change and disabled auto build/publish on GitHub.
- CI/CD enhancements: replaced docker-build and helm-publish with a centralized build-publish workflow, and published consent-manager images and charts exclusively to GitLab.
- Job configuration fixes: resolved duplicate environment variable issues in the cm-sanity Job and added nameOverride for better alignment with renamed API components.
- Keycloak updates: new location and version adjustments implemented for Keycloak initialization.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub again ([`c67030b`](https://github.com/OpenG2P/consent-manager/commit/c67030b14e70decb46d2ebdbba07e4c9e63def7f))
- Keycloak-init new location and version updated. ([`a434f9b`](https://github.com/OpenG2P/consent-manager/commit/a434f9b73a744aaa2687aa6917e39de3f514ebd4))
- [G2P-5222](https://openg2p.atlassian.net/browse/G2P-5222) Point image source and project URLs at the new GitLab location (openg2p/platform-services/consent-manager). ([`81e8fd6`](https://github.com/OpenG2P/consent-manager/commit/81e8fd6f8a0bd1bcdc53ea83ae474abaa1bebe2c))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) Changes applied the platform-service group change on consent-manager ([`9b09d4c`](https://github.com/OpenG2P/consent-manager/commit/9b09d4c655eaab0d52f456d9e07ed316736f0a94))
- Fix duplicate SANITY_VERIFY_TLS env in the cm-sanity Job (emitted both inline and via the shared pmSeedEnv helper), which made server-side apply reject the Job with "duplicate entries for key" and fail the release ([`a9f7c06`](https://github.com/OpenG2P/consent-manager/commit/a9f7c0684d3c0eb3286da61d81ed6f3343c6915b))
- The sanity and pm-seed Jobs hardcoded &lt;release&gt;-sanity / &lt;release&gt;-pm-seed, so when the API components are renamed via nameOverride the sanity Job name no longer lines up with them. Add sanity.nameOverride (default "" = no change) inserted as an infix: e.g. "cm" -&gt; &lt;release&gt;-cm-sanity / &lt;release&gt;-cm-pm-seed. ([`954ee5f`](https://github.com/OpenG2P/consent-manager/commit/954ee5f21b87245c3c5dfc2583552881f23d4f77))
- Minor edit to just stimulate helm publish. ([`64fa696`](https://github.com/OpenG2P/consent-manager/commit/64fa6965a4a6dcd68af70ba02290271a59deff09))
- [G2P-5222](https://openg2p.atlassian.net/browse/G2P-5222) Freeze GitHub repo: add "moved to GitLab" README notice and disable auto build/publish (remove push/tag triggers). ([`d826db5`](https://github.com/OpenG2P/consent-manager/commit/d826db55ac86bac7cd3e6c70b55540bce3caeaf6))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Re-run GitLab pipeline with fixed chart job ([`51fd07c`](https://github.com/OpenG2P/consent-manager/commit/51fd07c2a7e90c6ccd76436172f331ae373f023d))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Minor edit of README. ([`58f81a4`](https://github.com/OpenG2P/consent-manager/commit/58f81a4a14490f5d5edefde87efbdfc35b376f9f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Minor edit of README. ([`f87a6ea`](https://github.com/OpenG2P/consent-manager/commit/f87a6eaea7eda4839134990bc82c6a1da88e3a98))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Moved repo from Github as is. ([`8bf5787`](https://github.com/OpenG2P/consent-manager/commit/8bf57873609d7fafd1030d7d91b40f02fab4852b))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Grant packages: write in caller to satisfy reusable workflow (fix startup failure) ([`88041e0`](https://github.com/OpenG2P/consent-manager/commit/88041e0bb0e001338e2ccdded9eb334108c614d3))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish consent-manager images and chart to GitLab; drop GHCR ([`b38f1e7`](https://github.com/OpenG2P/consent-manager/commit/b38f1e7e9691d25f6e50ebcdd6d882412dcb0a3c))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) consent-manager: publish images + chart to GHCR (chart under charts/ to avoid image name clash) ([`b736910`](https://github.com/OpenG2P/consent-manager/commit/b73691010948b6fb58607aef4825f28b4f23ae3b))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Publish images + chart to GHCR only (OCI), values to ghcr.io ([`6f7508a`](https://github.com/OpenG2P/consent-manager/commit/6f7508aa35737986fec55598e0a692384da7bf63))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) clarify changelog workflow_dispatch input descriptions ([`326edee`](https://github.com/OpenG2P/consent-manager/commit/326edeebd7ca9b5284da5991f14b571046442ce6))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) forward changelog dispatch inputs to central workflow ([`75b649f`](https://github.com/OpenG2P/consent-manager/commit/75b649f3ceafb79f250ea20d8464e94323d56d63))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Fix in publish. ([`9ff69b6`](https://github.com/OpenG2P/consent-manager/commit/9ff69b6b74defc2d7f51095bd9504db1f108f95b))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) ci: replace docker-build + helm-publish with central build-publish workflow ([`0a508a6`](https://github.com/OpenG2P/consent-manager/commit/0a508a6e8ecbbb33d5b1d6ad898c28e409c051b1))

# Release candidates

<a id="v-1-1-1-rc-121"></a>

## consent-manager 1.1.1-rc.121 — 2026-12-22 <span class="time">08:53 UTC</span>

_commit `6d01158` · changes since 1.1.1-rc.119_
<!-- build:1.1.1-rc.121 revision:6d01158c386643b99e85db4f288bf4761eaf01d3 ts:1797929372 -->

**Chart:** [openg2p-consent-manager 1.1.1-rc.121](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.1.1-rc.121.tgz)

### Changes

- [G2P-6078](https://openg2p.atlassian.net/browse/G2P-6078) fix(auth): resolve national ID from eSignet userinfo ([`981a4b5`](https://github.com/OpenG2P/consent-manager/commit/981a4b5b6d68bc99b6f2d6c7f778b9c9774a78a7))

<a id="v-1-1-1-rc-119"></a>

## consent-manager 1.1.1-rc.119 — 2026-12-22 <span class="time">06:27 UTC</span>

_commit `727bbbc` · changes since 0.0.0-develop.119_
<!-- build:1.1.1-rc.119 revision:727bbbc29f6a561da26576fb45db5dd6db24a6cb ts:1797127488 -->

**Chart:** [openg2p-consent-manager 1.1.1-rc.119](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.1.1-rc.119.tgz)

### Changes

_No new commits since 0.0.0-develop.119._

<a id="v-1-0-4-rc-65"></a>

## consent-manager 1.0.4-rc.65 — 2026-11-18

_commit `41f69db` · changes since 0.0.0-develop.57_
<!-- build:1.0.4-rc.65 revision:41f69dbd9cea55f52de8e2736b9f2ee71408b3dd ts:1794993801 -->

**Chart:** [openg2p-consent-manager 1.0.4-rc.65](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.4-rc.65.tgz)

### Summary

- Dependency updates: upgraded `openg2p-fastapi-common` to version 1.3.0, `FASTAPI_COMMON_REF` to 1.2.0, and `keycloak-init` to 1.2.0, with corresponding adjustments in Dockerfile and workflow configurations.
- Version bump: released version 1.0.3 and updated image tags to reflect this change, alongside a previous update to version 1.0.2. 
- Refactoring: modified crypto helper initialization in the verification service to utilize `CryptoFactory`.

### Changes

- Update openg2p-fastapi-common dependency to version 1.3.0 and adjust related configurations in Dockerfile and workflow files. Refactor crypto helper initialization in verification service to use CryptoFactory. ([`e355498`](https://github.com/OpenG2P/consent-manager/commit/e3554987ba835f54f6a587d965fd87cb37f302db))
- Bump version to 1.0.3 and update image tags to 1.0.3 ([`2d9357e`](https://github.com/OpenG2P/consent-manager/commit/2d9357e0e79a22eb0077c938bee491d1bf52a0a3))
- Update image tags to version 1.0.2 ([`8bce8bc`](https://github.com/OpenG2P/consent-manager/commit/8bce8bc5b544efd2a468c0f801d63273419be706))
- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))
- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-1-0-3-rc-63"></a>

## consent-manager 1.0.3-rc.63 — 2026-09-04

_commit `b83b37c` · changes since 0.0.0-develop.57_
<!-- build:1.0.3-rc.63 revision:b83b37cdcb3bd2d42d1e1cbdfb481a72ed15e3e0 ts:1788520876 -->

**Chart:** [openg2p-consent-manager 1.0.3-rc.63](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.3-rc.63.tgz)

### Summary

- Version updates: bumped to 1.0.3, with image tags updated accordingly; FASTAPI_COMMON_REF and keycloak-init upgraded to versions 1.2.0.

### Changes

- Bump version to 1.0.3 and update image tags to 1.0.3 ([`2d9357e`](https://github.com/OpenG2P/consent-manager/commit/2d9357e0e79a22eb0077c938bee491d1bf52a0a3))
- Update image tags to version 1.0.2 ([`8bce8bc`](https://github.com/OpenG2P/consent-manager/commit/8bce8bc5b544efd2a468c0f801d63273419be706))
- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))
- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-1-0-2-rc-61"></a>

## consent-manager 1.0.2-rc.61 — 2026-09-01

_commit `52bb1b0` · changes since 0.0.0-develop.57_
<!-- build:1.0.2-rc.61 revision:52bb1b021c3efd61103db332d7b1cc748cef9a30 ts:1788261125 -->

**Chart:** [openg2p-consent-manager 1.0.2-rc.61](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.2-rc.61.tgz)

### Summary

- Dependency updates: upgraded image tags to version 1.0.2, FASTAPI_COMMON_REF to version 1.2.0, and keycloak-init to version 1.2.0.

### Changes

- Update image tags to version 1.0.2 ([`8bce8bc`](https://github.com/OpenG2P/consent-manager/commit/8bce8bc5b544efd2a468c0f801d63273419be706))
- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))
- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-1-0-1-rc-59"></a>

## consent-manager 1.0.1-rc.59 — 2026-09-01

_commit `c84a6dd` · changes since 1.0.1-rc.58_
<!-- build:1.0.1-rc.59 revision:c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd ts:1788255147 -->

**Chart:** [openg2p-consent-manager 1.0.1-rc.59](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.1-rc.59.tgz)

### Changes

- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))

<a id="v-1-0-1-rc-58"></a>

## consent-manager 1.0.1-rc.58 — 2026-09-01

_commit `167a49e` · changes since 0.0.0-develop.57_
<!-- build:1.0.1-rc.58 revision:167a49ec5e708856651a8145b73b527ad910f76e ts:1788254415 -->

**Chart:** [openg2p-consent-manager 1.0.1-rc.58](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.1-rc.58.tgz)

### Changes

- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-1-0-0-rc-57"></a>

## consent-manager 1.0.0-rc.57 — 2026-09-01

_commit `c67030b` · changes since 0.0.0-develop.57_
<!-- build:1.0.0-rc.57 revision:c67030b14e70decb46d2ebdbba07e4c9e63def7f ts:1787881677 -->

**Chart:** [openg2p-consent-manager 1.0.0-rc.57](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-1.0.0-rc.57.tgz)

### Changes

_No new commits since 0.0.0-develop.57._

# Develop builds

<a id="v-0-0-0-develop-119"></a>

## consent-manager — develop 0.0.0-develop.119 (2026-12-13 <span class="time">02:07 UTC</span>)

_commit `727bbbc` · changes since 0.0.0-develop.118_
<!-- build:0.0.0-develop.119 revision:727bbbc29f6a561da26576fb45db5dd6db24a6cb ts:1797127488 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.119](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.119.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop); version 1.1.0, for the Agri Stack 1.0.0 release ([`727bbbc`](https://github.com/OpenG2P/consent-manager/commit/727bbbc29f6a561da26576fb45db5dd6db24a6cb))

<a id="v-0-0-0-develop-118"></a>

## consent-manager — develop 0.0.0-develop.118 (2026-12-11 <span class="time">09:25 UTC</span>)

_commit `3f45706` · changes since 0.0.0-develop.117_
<!-- build:0.0.0-develop.118 revision:3f457063448a964f636c8fa626c164817e6838b5 ts:1796975523 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.118](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.118.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent Manager chart: 2 gunicorn workers per pod (consentManagerApi.workers, was the image's 4) to match the 1 CPU limit; partner API pods set on their own (partnerApi.replicaCount, partnerApi.autoscaling) and in the Rancher form's Scaling group, staff API fields relabelled ([`3f45706`](https://github.com/OpenG2P/consent-manager/commit/3f457063448a964f636c8fa626c164817e6838b5))

<a id="v-0-0-0-develop-117"></a>

## consent-manager — develop 0.0.0-develop.117 (2026-12-10 <span class="time">08:13 UTC</span>)

_commit `7ec449d` · changes since 0.0.0-develop.115_
<!-- build:0.0.0-develop.117 revision:7ec449dfec190d679d9eb5e89650fef85e30ef05 ts:1796889717 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.117](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.117.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 ([`c3c8b5e`](https://github.com/OpenG2P/consent-manager/commit/c3c8b5e91796594c94256c03879696a5e61a9a03))

<a id="v-0-0-0-develop-115"></a>

## consent-manager — develop 0.0.0-develop.115 (2026-12-10 <span class="time">06:37 UTC</span>)

_commit `f046d82` · changes since 0.0.0-develop.104_
<!-- build:0.0.0-develop.115 revision:f046d82c73466f3e8824a84cba52106adce9512a ts:1796884489 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.115](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.115.tgz)

### Summary

- Dependency updates: upgraded `openg2p-fastapi-common` to version 1.3.0, `FASTAPI_COMMON_REF` to 1.2.0, and `keycloak-init` to 1.2.0, with corresponding adjustments in Dockerfile and workflow files.
- Versioning: bumped application version to 1.0.3 and updated image tags to reflect this change, including a previous update to version 1.0.2 for consistency across deployments.
- Refactoring: modified crypto helper initialization in the verification service to utilize `CryptoFactory`, enhancing the overall architecture.

### Changes

- Update image tags and framework reference to 'develop' for consistency across deployments ([`eacc96b`](https://github.com/OpenG2P/consent-manager/commit/eacc96b6653206098ff3ba3c650f28c765c70e81))
- Update openg2p-fastapi-common dependency to version 1.3.0 and adjust related configurations in Dockerfile and workflow files. Refactor crypto helper initialization in verification service to use CryptoFactory. ([`e355498`](https://github.com/OpenG2P/consent-manager/commit/e3554987ba835f54f6a587d965fd87cb37f302db))
- Bump version to 1.0.3 and update image tags to 1.0.3 ([`2d9357e`](https://github.com/OpenG2P/consent-manager/commit/2d9357e0e79a22eb0077c938bee491d1bf52a0a3))
- Update image tags to version 1.0.2 ([`8bce8bc`](https://github.com/OpenG2P/consent-manager/commit/8bce8bc5b544efd2a468c0f801d63273419be706))
- Update FASTAPI_COMMON_REF to version 1.2.0 ([`c84a6dd`](https://github.com/OpenG2P/consent-manager/commit/c84a6ddeec6dcac06c9ef19ae18aa32ff81971dd))
- Update keycloak-init version to 1.2.0 ([`167a49e`](https://github.com/OpenG2P/consent-manager/commit/167a49ec5e708856651a8145b73b527ad910f76e))

<a id="v-0-0-0-develop-104"></a>

## consent-manager — develop 0.0.0-develop.104 (2026-12-09)

_commit `e540f55` · changes since 0.0.0-develop.103_
<!-- build:0.0.0-develop.104 revision:e540f5512df2b30a5e58bece1b1f23cf7ca76f45 ts:1796799163 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.104](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.104.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Sanity is smoke and contract checks only: the e2e tier removed (its signed /validate test, Partner Management test partner seeding, test key, pm-seed Job, Run Full E2E option and seed-only settings); end-to-end flows belong to the automation suite ([`e540f55`](https://github.com/OpenG2P/consent-manager/commit/e540f5512df2b30a5e58bece1b1f23cf7ca76f45))

<a id="v-0-0-0-develop-103"></a>

## consent-manager — develop 0.0.0-develop.103 (2026-12-07)

_commit `3d43b3f` · changes since 0.0.0-develop.102_
<!-- build:0.0.0-develop.103 revision:3d43b3f78e005f4e5a54f42711dd666e94470cb3 ts:1796619442 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.103](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.103.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Consent Portal at partner-consent-portal.&lt;domain&gt; (was consent-partner-portal): its Keycloak client redirect and the eSignet callback follow ([`3d43b3f`](https://github.com/OpenG2P/consent-manager/commit/3d43b3f78e005f4e5a54f42711dd666e94470cb3))

<a id="v-0-0-0-develop-102"></a>

## consent-manager — develop 0.0.0-develop.102 (2026-12-01)

_commit `765345f` · changes since 0.0.0-develop.101_
<!-- build:0.0.0-develop.102 revision:765345f136fca6935c2364513aad8c52e0400b2e ts:1796113299 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.102](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.102.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner API hostname consent-manager-partner-api (was consent-manager-partner); departments' default Exchange JWKS URL follows ([`765345f`](https://github.com/OpenG2P/consent-manager/commit/765345f136fca6935c2364513aad8c52e0400b2e))

<a id="v-0-0-0-develop-101"></a>

## consent-manager — develop 0.0.0-develop.101 (2026-12-01)

_commit `a1bda1f` · changes since 0.0.0-develop.99_
<!-- build:0.0.0-develop.101 revision:a1bda1fc0f4a23d8d5b765e41957dcf25dc46dda ts:1796109270 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.101](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.101.tgz)

### Summary

- Feature enhancement: introduction of the Partner Consent Portal, including required fields for subject IDs, purpose, consent template, data, document type, and an "I agree" checkbox, with accessibility improvements through aria-required attributes.
- User interface improvements: consistent marking of required fields across forms with a red asterisk and explanatory notes for better user guidance.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner Consent Portal (was "partner portal") in the portal, Rancher form, OpenAPI tag and texts; identifiers unchanged. Required fields marked with a red * (subject IDs, purpose or consent template, data, document and kind, the "I agree" tick), "* Required" note on the forms, aria-required on the controls ([`a1bda1f`](https://github.com/OpenG2P/consent-manager/commit/a1bda1fc0f4a23d8d5b765e41957dcf25dc46dda))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: required fields marked with a red * (subject IDs, purpose or consent template, data, document and kind, the "I agree" tick), "* Required" note on the forms, aria-required on the controls ([`4c0fa6f`](https://github.com/OpenG2P/consent-manager/commit/4c0fa6fa13d5300eea4c3aa9342485bd534b5ded))

<a id="v-0-0-0-develop-99"></a>

## consent-manager — develop 0.0.0-develop.99 (2026-12-01)

_commit `7736e2a` · changes since 0.0.0-develop.98_
<!-- build:0.0.0-develop.99 revision:7736e2ab008e9072e722ced40a3b040d06460ac1 ts:1796058114 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.99](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.99.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Assisted confirmation: no install switch, offered wherever the national-ID login is on and the partner's policy allows it (validity and login age stay as chart settings, out of the Rancher form); Staff Portal tile icon 5 KB instead of 64 KB; tests ([`7736e2a`](https://github.com/OpenG2P/consent-manager/commit/7736e2ab008e9072e722ced40a3b040d06460ac1))

<a id="v-0-0-0-develop-98"></a>

## consent-manager — develop 0.0.0-develop.98 (2026-11-30)

_commit `b61433e` · changes since 0.0.0-develop.96_
<!-- build:0.0.0-develop.98 revision:b61433e6eb918d392f0e7da1c0b4aeefd2f59b13 ts:1796056249 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.98](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.98.tgz)

### Summary

- **Major:** Consent Manager chart now registers the console in IAM during install and upgrade, enabling visibility in the Staff Portal for users with the Consent Manager role.
- Enhancements to the Partner Portal include separate fields for national ID and Farmer ID, removal of the ID-type drop-down for national ID logins, and stricter validation to prevent creation of requests with non-loggable subject IDs.
- New tests implemented to ensure functionality and compliance within the Partner Portal changes.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent Manager chart: registers the console in IAM at install and upgrade (iamRegister), so it shows in the Staff Portal for users with a Consent Manager role ([`b61433e`](https://github.com/OpenG2P/consent-manager/commit/b61433e6eb918d392f0e7da1c0b4aeefd2f59b13))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: the subject's national ID and the Farmer ID in separate fields, no ID-type drop-down when only the national ID can log in; requests refused at creation when the subject ID cannot log in; the subject's own ID counts as a required identifier; tests ([`8b91f31`](https://github.com/OpenG2P/consent-manager/commit/8b91f311e90dacaf35a973323f4d7491ba6396bf))

<a id="v-0-0-0-develop-96"></a>

## consent-manager — develop 0.0.0-develop.96 (2026-11-27)

_commit `de1b5bc` · changes since 0.0.0-develop.95_
<!-- build:0.0.0-develop.96 revision:de1b5bc3668e53be4754d454f3390c95df18d239 ts:1795744981 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.96](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.96.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Default consent-template source http://composite-api (the Composite's release is now composite) ([`de1b5bc`](https://github.com/OpenG2P/consent-manager/commit/de1b5bc3668e53be4754d454f3390c95df18d239))

<a id="v-0-0-0-develop-95"></a>

## consent-manager — develop 0.0.0-develop.95 (2026-11-26)

_commit `f4f1f9d` · changes since 0.0.0-develop.94_
<!-- build:0.0.0-develop.95 revision:f4f1f9dd3c757d487ab70e3b801f15013694a5df ts:1795680815 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.95](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.95.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent scenario 0: the signed form is uploaded (required) and kept with the consent, not checked; no Consent Approver; consent record carries it with no verification; partner portal shows the upload before "Record the agreement"; console, chart text, tests ([`f4f1f9d`](https://github.com/OpenG2P/consent-manager/commit/f4f1f9dd3c757d487ab70e3b801f15013694a5df))

<a id="v-0-0-0-develop-94"></a>

## consent-manager — develop 0.0.0-develop.94 (2026-11-19)

_commit `a8ce87f` · changes since 0.0.0-develop.93_
<!-- build:0.0.0-develop.94 revision:a8ce87fb3dfb4486f952dff5ceffc39833ecb8d6 ts:1795063293 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.94](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.94.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent scenario 0, assisted confirmation: after the national-ID login one "I agree" makes the consent active at once (no form, no approver); allowed per install and per policy or consent template; statement recorded and in the consent record; partner portal "How the person agrees"; console shows how it was given; chart settings; tests ([`a8ce87f`](https://github.com/OpenG2P/consent-manager/commit/a8ce87fb3dfb4486f952dff5ceffc39833ecb8d6))

<a id="v-0-0-0-develop-93"></a>

## consent-manager — develop 0.0.0-develop.93 (2026-11-14)

_commit `7b4cc42` · changes since 0.0.0-develop.92_
<!-- build:0.0.0-develop.93 revision:7b4cc4272be78a86025c461c0e04cd18a2f47b8d ts:1794618431 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.93](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.93.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM unaware of use cases: validate takes caller terms (purpose, scopes, limits) from the token presenter; consents from consent templates (generic template source); use_case → template (migration); partner portal "Consent templates" ([`7b4cc42`](https://github.com/OpenG2P/consent-manager/commit/7b4cc4272be78a86025c461c0e04cd18a2f47b8d))

<a id="v-0-0-0-develop-92"></a>

## consent-manager — develop 0.0.0-develop.92 (2026-11-06)

_commit `3e99b2e` · changes since 0.0.0-develop.91_
<!-- build:0.0.0-develop.92 revision:3e99b2e5d1c53977e3376c25c48dc89323c414e0 ts:1793960438 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.92](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.92.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Crypto from openg2p_fastapi_common.crypto (CryptoFactory.build); Dockerfile builds fastapi-common develop, as CI does ([`3e99b2e`](https://github.com/OpenG2P/consent-manager/commit/3e99b2e5d1c53977e3376c25c48dc89323c414e0))

<a id="v-0-0-0-develop-91"></a>

## consent-manager — develop 0.0.0-develop.91 (2026-11-05)

_commit `a54c7bf` · changes since 0.0.0-develop.90_
<!-- build:0.0.0-develop.91 revision:a54c7bf7f2031019265d2245d39c4030dc1deb18 ts:1793758791 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.91](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.91.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner portal: Consents (home, New consent, in-progress requests first), Use cases (approved, read-only; Data access outside an Exchange), History (all requests); Requests and catalogue tabs removed, old paths redirect ([`a54c7bf`](https://github.com/OpenG2P/consent-manager/commit/a54c7bf7f2031019265d2245d39c4030dc1deb18))

<a id="v-0-0-0-develop-90"></a>

## consent-manager — develop 0.0.0-develop.90 (2026-11-04)

_commit `52f4b05` · changes since 0.0.0-develop.89_
<!-- build:0.0.0-develop.90 revision:52f4b050e0634382f4d3270ee7aa671fbed3e3b8 ts:1793757898 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.90](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.90.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent: Farmer ID optional and kept as entered (no staff check; registries' subject enforcement keeps other farmers' data out); request flow steps 4–7; consent lifecycle table; CM API/deployment, registries and Collecting a Consent updated ([`52f4b05`](https://github.com/OpenG2P/consent-manager/commit/52f4b050e0634382f4d3270ee7aa671fbed3e3b8))

<a id="v-0-0-0-develop-89"></a>

## consent-manager — develop 0.0.0-develop.89 (2026-11-02)

_commit `93b40b6` · changes since 0.0.0-develop.87_
<!-- build:0.0.0-develop.89 revision:93b40b6e54c9151f716d444eb687cbca3955392c ts:1793585280 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.89](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.89.tgz)

### Summary

- **Major:** Integration of Keycloak for partner portal realm setup during installation, including user addition and configuration of partner_id attribute and PKCE support.
- Enhancements to the CM chart for improved Keycloak initialization and mapping functionality.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart form: partner portal realm set up at install; users added in Keycloak ([`93b40b6`](https://github.com/OpenG2P/consent-manager/commit/93b40b6e54c9151f716d444eb687cbca3955392c))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM chart: partner realm keycloak-init develop.61 (partner_id attribute, mapper, PKCE) ([`68697be`](https://github.com/OpenG2P/consent-manager/commit/68697be91209bf6eef016c7d3d9a192e330db725))

<a id="v-0-0-0-develop-87"></a>

## consent-manager — develop 0.0.0-develop.87 (2026-10-31)

_commit `798651c` · changes since 0.0.0-develop.86_
<!-- build:0.0.0-develop.87 revision:798651c4fa953ad595c9bb62927ce5071eb029f6 ts:1793433143 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.87](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.87.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Partner realm from keycloak-init: partner_id user-profile attribute, token mapper and PKCE S256; setup-partner-realm.sh now for users (realm steps only for older installs) ([`798651c`](https://github.com/OpenG2P/consent-manager/commit/798651c4fa953ad595c9bb62927ce5071eb029f6))

<a id="v-0-0-0-develop-86"></a>

## consent-manager — develop 0.0.0-develop.86 (2026-10-28)

_commit `efc351c` · changes since 0.0.0-develop.83_
<!-- build:0.0.0-develop.86 revision:efc351c5132f85c38b0de4e31784ce14accba8ff ts:1792804224 -->

**Chart:** [openg2p-consent-manager 0.0.0-develop.86](https://openg2p.github.io/openg2p-helm/openg2p-consent-manager-0.0.0-develop.86.tgz)

### Summary

- **Major:** Revamped consent management: introduced staff consent page with revocation on request, removed farmer pages from staff console, and added receipt withdrawal method as a configurable setting.
- Enhanced partner API: restricted routes to JWKS with optional token status, implemented partner policy TTLs in Rancher, and updated console with new tabs for Consent Approvals and Access Log.
- Updated data handling: renamed consent token type to `consent-token+jwt`, maintaining backward compatibility with `consent-receipt+jwt` for smoother upgrades across systems.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM: staff consent page and revoke on the subject's request (reason recorded); farmer pages removed from the staff console; receipt withdrawal method is a setting ([`efc351c`](https://github.com/OpenG2P/consent-manager/commit/efc351c5132f85c38b0de4e31784ce14accba8ff))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CM: partner API routes only JWKS (+ optional token status) publicly; partner policy TTLs in Rancher form; console tabs Consent Approvals / Access Log; partner portal purposes and subject ID types from Master Data code lists ([`6615b6d`](https://github.com/OpenG2P/consent-manager/commit/6615b6d5b74e17e67bda8ddc225de53b072003b6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Consent token typ renamed to consent-token+jwt (consent-receipt+jwt still recognised, so the Exchange and departments can upgrade separately) ([`054f310`](https://github.com/OpenG2P/consent-manager/commit/054f3109f7b6a01b467954d95a5ea9bb86db78f3))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
