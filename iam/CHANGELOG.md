# iam

_Published automatically._

**Repository:** [github.com/OpenG2P/iam](https://github.com/OpenG2P/iam) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.5.0`](#v-1-5-0) | 2026-12-13 <span class="time">01:47</span> | release |  |
| [`0.0.0-develop.181`](#v-0-0-0-develop-181) | 2026-12-13 <span class="time">01:44</span> | develop |  |
| [`0.0.0-develop.180`](#v-0-0-0-develop-180) | 2026-12-10 <span class="time">10:33</span> | develop |  |
| [`0.0.0-develop.179`](#v-0-0-0-develop-179) | 2026-12-10 <span class="time">08:07</span> | develop |  |
| [`0.0.0-develop.178`](#v-0-0-0-develop-178) | 2026-12-10 <span class="time">04:52</span> | develop |  |
| [`0.0.0-develop.177`](#v-0-0-0-develop-177) | 2026-12-10 | develop |  |
| [`0.0.0-develop.175`](#v-0-0-0-develop-175) | 2026-12-09 | develop |  |
| [`1.5.0-rc.171`](#v-1-5-0-rc-171) | 2026-12-09 | release candidate |  |
| [`0.0.0-develop.161`](#v-0-0-0-develop-161) | 2026-12-07 | develop |  |
| [`1.5.0-rc.169`](#v-1-5-0-rc-169) | 2026-12-01 | release candidate |  |
| [`0.0.0-develop.160`](#v-0-0-0-develop-160) | 2026-11-30 | develop |  |
| [`0.0.0-develop.159`](#v-0-0-0-develop-159) | 2026-11-27 | develop |  |
| [`1.5.0-rc.158`](#v-1-5-0-rc-158) | 2026-11-20 | release candidate |  |
| [`0.0.0-develop.158`](#v-0-0-0-develop-158) | 2026-11-20 | develop |  |
| [`1.4.4`](#v-1-4-4) | 2026-11-18 | release |  |
| [`1.4.4-rc.144`](#v-1-4-4-rc-144) | 2026-11-17 | release candidate |  |
| [`0.0.0-develop.150`](#v-0-0-0-develop-150) | 2026-11-17 | develop |  |
| [`0.0.0-develop.147`](#v-0-0-0-develop-147) | 2026-11-06 | develop |  |
| [`1.4.4-rc.142`](#v-1-4-4-rc-142) | 2026-11-04 | release candidate |  |
| [`1.4.4-rc.127`](#v-1-4-4-rc-127) | 2026-10-27 | release candidate |  |
| [`0.0.0-develop.102`](#v-0-0-0-develop-102) | 2026-10-12 | develop |  |
| [`1.4.4-rc.125`](#v-1-4-4-rc-125) | 2026-10-08 | release candidate |  |
| [`0.0.0-develop.101`](#v-0-0-0-develop-101) | 2026-10-08 | develop |  |
| [`1.4.4-rc.123`](#v-1-4-4-rc-123) | 2026-10-07 | release candidate |  |
| [`1.4.4-rc.121`](#v-1-4-4-rc-121) | 2026-10-07 | release candidate |  |
| [`0.0.0-develop.99`](#v-0-0-0-develop-99) | 2026-10-07 | develop |  |
| [`1.4.4-rc.120`](#v-1-4-4-rc-120) | 2026-10-07 | release candidate |  |
| [`1.4.3-rc.118`](#v-1-4-3-rc-118) | 2026-09-30 | release candidate |  |
| [`1.4.2`](#v-1-4-2) | 2026-09-04 | release |  |
| [`1.4.2-rc.115`](#v-1-4-2-rc-115) | 2026-09-04 | release candidate |  |
| [`1.4.2-rc.113`](#v-1-4-2-rc-113) | 2026-09-04 | release candidate |  |
| [`1.4.1`](#v-1-4-1) | 2026-09-02 | release |  |
| [`1.4.1-rc.111`](#v-1-4-1-rc-111) | 2026-09-02 | release candidate |  |
| [`1.4.0`](#v-1-4-0) | 2026-09-01 | release |  |
| [`1.4.0-rc.101`](#v-1-4-0-rc-101) | 2026-09-01 | release candidate |  |
| [`0.0.0-develop.98`](#v-0-0-0-develop-98) | 2026-09-02 | develop |  |
| [`1.4.0-rc.100`](#v-1-4-0-rc-100) | 2026-08-28 | release candidate |  |
| [`0.0.0-develop.97`](#v-0-0-0-develop-97) | 2026-08-28 | develop |  |

# Releases

<a id="v-1-5-0"></a>

## iam 1.5.0 — 2026-12-13 <span class="time">01:47 UTC</span>

<!-- build:1.5.0 revision:e2b8d0ca91367f6a6f852a16391fd744de2f1f4e ts:1797125921 -->

_commit `e2b8d0c` · changes since release 1.4.3_

**Same artifact as [`0.0.0-develop.181`](#v-0-0-0-develop-181)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-iam-service 1.5.0](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.5.0.tgz)

### Release notes

IAM 1.5.0 (Agri Stack 1.0.0)

Registry applications in data policies and the middleware; login provider keyed by application type; IAM services create and seed their tables one at a time at start-up (advisory lock in iam-core); iam-core validates partner JWTs with FastAPI Common's helpers (its partner_auth module removed); OIDC client secret no longer in the provider payload; MinIO tile removed from the Staff Portal. Pinned: FastAPI Common 1.4.0, Keycloak Init 1.3.0. iam-core 1.5.0 is released with this tag.

### Summary

- **Major:** IAM services now create and seed their tables sequentially at startup using a Postgres advisory lock, preventing duplicate key errors and ensuring complete database initialization. 
- Security enhancements: updated session cookie handling to slide max age on refresh, removed Max-Age and Expires from CSRF cookies, and verified signed userinfo responses to match ID tokens.
- Refactor and feature updates: login provider key changed from user_type to application_type; added support for registry applications in data policies; implemented soft delete functionality for applications, roles, and permissions; and enhanced application management with agent support and improved UX.
- CI/CD improvements: switched CI to GitLab, pinned dependencies for compatibility, and built the iam-celery image with proper tagging.
- Staff Portal updates: removed MinIO tile, adjusted built-in application tiles based on installation status, and restricted application and permission management in the staff UI.
- Dependency management: pinned FastAPI Common and Keycloak Init versions for stability; removed openg2p-fastapi-common dependency; and updated SQLAlchemy version constraints to ensure compatibility with greenlet.
- Testing improvements: added identity, auth, and user access tests; updated tests for renamed components; and fixed unit tests for better reliability.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop) for the Agri Stack 1.0.0 release ([`e2b8d0c`](https://github.com/OpenG2P/iam/commit/e2b8d0ca91367f6a6f852a16391fd744de2f1f4e))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff realm admin (the super admin) gets IAM_ADMIN, so the Staff Portal's IAM tile opens for it, as every other service grants admin its role ([`6414c29`](https://github.com/OpenG2P/iam/commit/6414c2992b3f83c54d353e1a25a3ec7eb4430338))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 (was 1.2.0): iam-provision, defined in both the staff and agent realms, gets one Secret and one Job volume instead of failing the install ([`2e3d7d3`](https://github.com/OpenG2P/iam/commit/2e3d7d3a3bf3b28184f880ab2f9023ce75b78c79))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CI builds the iam-celery image (the chart's Celery worker and beat had no published image) and sets its tag in the chart on each build ([`3bb50e5`](https://github.com/OpenG2P/iam/commit/3bb50e55382367b2c025d6c991f9559c149f7cc7))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Dockerfiles build with openg2p-fastapi-common develop by default (was 1.3), as CI does ([`4b6338f`](https://github.com/OpenG2P/iam/commit/4b6338f656ec4633f23b6254431969564304389b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) IAM services create and seed their tables one at a time at start-up (a Postgres advisory lock in iam-core shared by the staff, agent and bene APIs; replicas, workers and services starting together no longer fail with "duplicate key ... pg_type_typname_nsp_index" and leave the database half created); the staff API no longer prints the database URL with its password; chart renders again: the agent realm's redirect URIs read the agent API and IAM agent UI hostnames from new globals (agentPortalApiHostname, iamAgentUiHostname), as the keycloak-init subchart sees only globals; tests updated for the 1.5 rename (iam_staff_api, applications.json, new controllers and the data policy middleware) and pytest.ini points at the renamed test folders ([`623c49c`](https://github.com/OpenG2P/iam/commit/623c49c5a6b78259d9fc6af043de042211e9d8be))
- [G2P-6013](https://openg2p.atlassian.net/browse/G2P-6013) Refactor login provider key from user_type to application_type and update related data handling in DataLoader and UI components ([`6816083`](https://github.com/OpenG2P/iam/commit/68160833a984242533d8d39be8f916a6e94d554f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal: built-in tiles of applications not installed (IAM_STAFF_DATA_APPLICATIONS_NOT_INSTALLED, e.g. openg2p-superset) not added and switched off where seeded, back on once installed; tests ([`ffa6641`](https://github.com/OpenG2P/iam/commit/ffa6641b7132987b9ff9bdd2066c566d2bd5e246))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal: MinIO tile removed (replaced by Garage, which has no web console) and switched off where an earlier version seeded it; tests ([`b2c6275`](https://github.com/OpenG2P/iam/commit/b2c6275938dde64de3f691cb1c637a6efb7592ce))
- Update IAM registration job to support new API URLs ([`0a711d7`](https://github.com/OpenG2P/iam/commit/0a711d7f0efe811647acc63ccf72e22fcbcbd931))
- Just to trigger a build ([`ab6a1f8`](https://github.com/OpenG2P/iam/commit/ab6a1f801880534ef1c706edea858bc24b02a9da))
- Add registry application support to data policies and middleware ([`838942f`](https://github.com/OpenG2P/iam/commit/838942f4a983d135ab9720c5356250f28a2ba2d4))
-  Enhance application management with registry support ([`291487c`](https://github.com/OpenG2P/iam/commit/291487c964116cc7b5ceb5f7f65df38156f0aba7))
- Refactor IAM agent portal API configuration and improve import structure in agent UI ([`5c92b4e`](https://github.com/OpenG2P/iam/commit/5c92b4e37e5b1d178c581fe192bab9e1567edf31))
-  Restrict application and permission management in staff UI; enhance agency management ([`d09ce8b`](https://github.com/OpenG2P/iam/commit/d09ce8b41b619367f468ae55020423e1507f46b5))
- Enhance IAM user management with pagination and partner API improvements ([`f2ce7f5`](https://github.com/OpenG2P/iam/commit/f2ce7f53722c631c52475f7d4acfaf461f4a6663))
- Implement soft delete functionality for applications, roles, permissions, and data policies; update user and agency role management logic ([`08fd369`](https://github.com/OpenG2P/iam/commit/08fd369440f5a72af1c886dd533f6636f3245eca))
- Enhance application management with agent support, status labels, improved data policy UX, and toast notifications ([`8d294e8`](https://github.com/OpenG2P/iam/commit/8d294e814922ddc68946dba8e9f1460954986fc0))
- Add identity, auth, and user access tests with agency and admin management UI ([`e7cf65d`](https://github.com/OpenG2P/iam/commit/e7cf65d834ab6f709e6d7a5d6593cc9a7cbc3dd6))
- [G2P-5963](https://openg2p.atlassian.net/browse/G2P-5963) IAM user provisioning through Celery, with agency API and renamed access tables ([`0e06a0e`](https://github.com/OpenG2P/iam/commit/0e06a0e4e0ae4fd2f85f5c9b4ff2adbcdab53a2f))
- update FASTAPI_COMMON_REF to version 1.3 in portal API Dockerfiles ([`74030da`](https://github.com/OpenG2P/iam/commit/74030da55fee6fb715f5dbe566fb6d2f5eb9ce59))
- [G2P-5956](https://openg2p.atlassian.net/browse/G2P-5956) refactor(auth): remove partner_auth module and update imports for JWT validation ([`1ce19e2`](https://github.com/OpenG2P/iam/commit/1ce19e2411f7f2a8ba4a56f08c0f1d8af9872c19))
- fix(cookie_helper): update session cookie handling to slide max age on refresh ([`5696f75`](https://github.com/OpenG2P/iam/commit/5696f75347e2e884d4e50a197c711bf701ff7c15))
- fix(values.yaml): update refresh token TTL to match Keycloak configuration and adjust cookie max age ([`4127cc5`](https://github.com/OpenG2P/iam/commit/4127cc56615103c992f6b24e411fc49a88ca35a5))
- feat(auth): add OIDC client ID configuration and refactor token client ID retrieval ([`6ccc38f`](https://github.com/OpenG2P/iam/commit/6ccc38f74b1342a30d8aae9f7b0a474808fd904b))
- fix(provider_repository): improve caching logic and handle None values in issuer cache ([`b3e4125`](https://github.com/OpenG2P/iam/commit/b3e4125e8dfadd08db2bf115dbe7323b0fe51d79))
- [G2P-5948](https://openg2p.atlassian.net/browse/G2P-5948) Feat(auth): update OIDC client secret handling and remove client_secret from provider payload ([`4bba418`](https://github.com/OpenG2P/iam/commit/4bba418957734122a5bdfa0bedbd89cf2051df4a))
- fix(values.yaml): update iamStaffUiApplicationUrl to use templated hostname ([`22a6801`](https://github.com/OpenG2P/iam/commit/22a680174771a2f316165ace43bb00e600c59b4a))
- [G2P-5900](https://openg2p.atlassian.net/browse/G2P-5900) Fix(csrf): remove Max-Age and Expires from CSRF cookie to ensure persistence until logout ([`6f320a8`](https://github.com/OpenG2P/iam/commit/6f320a8f3fc6f8902ea3ef696c4f8b3b9986b85a))
- fix(iam-core): decrypt eSignet encrypted userinfo JWT ([`3b1fb5a`](https://github.com/OpenG2P/iam/commit/3b1fb5a1c530c8fd0552b9474350dbe382609876))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Verify signed userinfo responses and require their subject to match the ID token ([`509f7ec`](https://github.com/OpenG2P/iam/commit/509f7ecd435839d8609736f25d40c5c9e8fc5b4c))
- Add nameOverride for keycloak-init in values.yaml becuase it was conflicting with commons-services keycloak-init job. ([`3e6b362`](https://github.com/OpenG2P/iam/commit/3e6b362b0f971632518db54e10c0e8582e2d6c94))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) IAM APIs: pin sqlalchemy[asyncio] &gt;=2.0,&lt;2.1 so greenlet is installed (SQLAlchemy 2.1 no longer pulls it in, and the APIs crash on start) ([`125fbe9`](https://github.com/OpenG2P/iam/commit/125fbe94a708d764626c918e13a706d1d940d904))
- Update FASTAPI_COMMON_REF to version 1.2 in Dockerfiles and workflow ([`3c5a49d`](https://github.com/OpenG2P/iam/commit/3c5a49d5d9fb3607d60674899745f385906daf1a))
- Clean up staff portal SSO login flow documentation ([`a1e1156`](https://github.com/OpenG2P/iam/commit/a1e115645c0cccc27ef01f93a93f8212cc76abe6))
- Update staff-portal-sso-login-flow.md ([`c63bb04`](https://github.com/OpenG2P/iam/commit/c63bb04fab000ef6a970df304471e858aa3ebba1))
- Update keycloak-init redirect URI in values.yaml to use global application URL ([`fac8a03`](https://github.com/OpenG2P/iam/commit/fac8a03a5a69a4a90feb1e239e8ab9ddb45aae7a))
- Remove openg2p-fastapi-common dependency from pyproject.toml ([`e65e4ac`](https://github.com/OpenG2P/iam/commit/e65e4ac4786482ed60dcc60568c9a64ba8ed845a))
- [G2P-5647](https://openg2p.atlassian.net/browse/G2P-5647) Implement caching for JWKS and OIDC metadata ([`4c1888b`](https://github.com/OpenG2P/iam/commit/4c1888b5225dacca0f76c302c6ea2158aa157844))
- Update fastapi-common version from 1.1 to develop ([`7a23b8c`](https://github.com/OpenG2P/iam/commit/7a23b8c7acb07b8b479bc49793f27d01e9bf42a1))
- Fix unit tests ([`fd581c1`](https://github.com/OpenG2P/iam/commit/fd581c112bec4a8cd496ea0c99816413507eb1d3))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`64b5920`](https://github.com/OpenG2P/iam/commit/64b59207abdced4ac19fcf48eadcaa3b81586d84))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Restore the role-permission caching work dropped by the merge ([`ef8d34b`](https://github.com/OpenG2P/iam/commit/ef8d34b9e26cdfe77832b552bcc1449499ecb3a4))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the performance-test branch with GitHub ([`7bfd957`](https://github.com/OpenG2P/iam/commit/7bfd95706afb7913699ac988818267c28a2bec1f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`895fcc1`](https://github.com/OpenG2P/iam/commit/895fcc1c6086e9ebe81915f9481f8881b21b7599))
- [G2P-5515](https://openg2p.atlassian.net/browse/G2P-5515) Add fastapi-cache dependency and implement caching for role permissions resolution ([`fe6d788`](https://github.com/OpenG2P/iam/commit/fe6d788cdb84ab07fdd510fb76a4b14ce7fdd6b0))

<a id="v-1-4-4"></a>

## iam 1.4.4 — 2026-11-18

<!-- build:1.4.4 revision:9d40a9023baba5dfa9c8d8d0aaaaefe5b9b95e5f ts:1794910587 -->

_commit `9d40a90` · changes since release 1.4.3_

**Same artifact as [`1.4.4-rc.144`](#v-1-4-4-rc-144)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-iam-service 1.4.4](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4.tgz)

### Release notes

## What's Changed
* [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services by @vin0dkhichar in https://github.com/OpenG2P/iam/pull/4
* Update keycloak-init redirect URI in values.yaml to use global applic… by @mkumar-02 in https://github.com/OpenG2P/iam/pull/13
* Update FASTAPI_COMMON_REF to version 1.2 in Dockerfiles and workflow by @mkumar-02 in https://github.com/OpenG2P/iam/pull/14
* Add nameOverride for keycloak-init in values.yaml becuase it was conf… by @mkumar-02 in https://github.com/OpenG2P/iam/pull/19
* fix(iam-core): decrypt eSignet encrypted userinfo JWT by @asierNebiyou in https://github.com/OpenG2P/iam/pull/21
* Merge branch 'performance-test' into 1.4 by @vin0dkhichar in https://github.com/OpenG2P/iam/pull/23
* Update FASTAPI_COMMON_REF to version 1.3.0 and bump iam API image tag… by @mkumar-02 in https://github.com/OpenG2P/iam/pull/27

## New Contributors
* @asierNebiyou made their first contribution in https://github.com/OpenG2P/iam/pull/21

**Full Changelog**: https://github.com/OpenG2P/iam/compare/1.4.3...1.4.4

### Summary

- **Major:** CI transition to GitLab, removing GitHub Actions for build and publish processes.
- Security enhancement: CSRF cookie persistence adjusted for logout behavior, and decryption of eSignet encrypted userinfo JWT implemented.
- Caching improvements: Added fastapi-cache for role permissions and implemented caching for JWKS and OIDC metadata.
- Dependency updates: FASTAPI_COMMON_REF updated to version 1.3.0, and openg2p-fastapi-common removed from project dependencies.
- Refactoring: Database session management standardized across services, and role-permission caching restored.
- Documentation: Staff portal SSO login flow documentation cleaned up for clarity.
- Minor fixes: Unit tests corrected and keycloak-init redirect URI updated to align with global application URL.

### Changes

- Update FASTAPI_COMMON_REF to version 1.3.0 and bump iam API image tags to 1.4.4 in Dockerfiles and workflow configuration. ([`f16de1a`](https://github.com/OpenG2P/iam/commit/f16de1aa5fb342e7a7e5bc3c530f315d3de9b5fc))
- [G2P-5900](https://openg2p.atlassian.net/browse/G2P-5900) Fix(csrf): remove Max-Age and Expires from CSRF cookie to ensure persistence until logout ([`6f320a8`](https://github.com/OpenG2P/iam/commit/6f320a8f3fc6f8902ea3ef696c4f8b3b9986b85a))
- fix(iam-core): decrypt eSignet encrypted userinfo JWT ([`3b1fb5a`](https://github.com/OpenG2P/iam/commit/3b1fb5a1c530c8fd0552b9474350dbe382609876))
- Add nameOverride for keycloak-init in values.yaml becuase it was conflicting with commons-services keycloak-init job. ([`3e6b362`](https://github.com/OpenG2P/iam/commit/3e6b362b0f971632518db54e10c0e8582e2d6c94))
- Update FASTAPI_COMMON_REF to version 1.2 in Dockerfiles and workflow ([`3c5a49d`](https://github.com/OpenG2P/iam/commit/3c5a49d5d9fb3607d60674899745f385906daf1a))
- Clean up staff portal SSO login flow documentation ([`a1e1156`](https://github.com/OpenG2P/iam/commit/a1e115645c0cccc27ef01f93a93f8212cc76abe6))
- Update keycloak-init redirect URI in values.yaml to use global application URL ([`fac8a03`](https://github.com/OpenG2P/iam/commit/fac8a03a5a69a4a90feb1e239e8ab9ddb45aae7a))
- Remove openg2p-fastapi-common dependency from pyproject.toml ([`e65e4ac`](https://github.com/OpenG2P/iam/commit/e65e4ac4786482ed60dcc60568c9a64ba8ed845a))
- [G2P-5647](https://openg2p.atlassian.net/browse/G2P-5647) Implement caching for JWKS and OIDC metadata ([`4c1888b`](https://github.com/OpenG2P/iam/commit/4c1888b5225dacca0f76c302c6ea2158aa157844))
- Update fastapi-common version from 1.1 to develop ([`7a23b8c`](https://github.com/OpenG2P/iam/commit/7a23b8c7acb07b8b479bc49793f27d01e9bf42a1))
- Fix unit tests ([`fd581c1`](https://github.com/OpenG2P/iam/commit/fd581c112bec4a8cd496ea0c99816413507eb1d3))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`64b5920`](https://github.com/OpenG2P/iam/commit/64b59207abdced4ac19fcf48eadcaa3b81586d84))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Restore the role-permission caching work dropped by the merge ([`ef8d34b`](https://github.com/OpenG2P/iam/commit/ef8d34b9e26cdfe77832b552bcc1449499ecb3a4))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the performance-test branch with GitHub ([`7bfd957`](https://github.com/OpenG2P/iam/commit/7bfd95706afb7913699ac988818267c28a2bec1f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`895fcc1`](https://github.com/OpenG2P/iam/commit/895fcc1c6086e9ebe81915f9481f8881b21b7599))
- [G2P-5515](https://openg2p.atlassian.net/browse/G2P-5515) Add fastapi-cache dependency and implement caching for role permissions resolution ([`fe6d788`](https://github.com/OpenG2P/iam/commit/fe6d788cdb84ab07fdd510fb76a4b14ce7fdd6b0))

<a id="v-1-4-2"></a>

## iam 1.4.2 — 2026-09-04

<!-- build:1.4.2 revision:410978d99a81adcc18aa960fe4b92846223c021a ts:1788516183 -->

_commit `410978d` · changes since release 1.4.1_

**Same artifact as [`1.4.2-rc.115`](#v-1-4-2-rc-115)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-iam-service 1.4.2](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.2.tgz)

### Release notes

## What's Changed
* [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services by @vin0dkhichar in https://github.com/OpenG2P/iam/pull/6
* Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 … by @vin0dkhichar in https://github.com/OpenG2P/iam/pull/7


**Full Changelog**: https://github.com/OpenG2P/iam/compare/1.4.1...1.4.2

### Summary

- Dependency updates: Bumped FASTAPI_COMMON_REF to 1.2.1 and updated version numbers to 1.4.2 across multiple files.
- Code refactor: Improved database session management by implementing get_async_session_maker across services.

### Changes

- Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 across multiple files ([`a60d876`](https://github.com/OpenG2P/iam/commit/a60d8761f44e0ffa56011676cecd901a15481250))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`13c0691`](https://github.com/OpenG2P/iam/commit/13c06911830c98ba542d37e9ef52df89cd8dd90d))

<a id="v-1-4-1"></a>

## iam 1.4.1 — 2026-09-02

<!-- build:1.4.1 revision:7398f88d3fe3cee5fd26b2bab3b4b54ffa75e560 ts:1788335866 -->

_commit `7398f88` · changes since release 1.4.0_

**Same artifact as [`1.4.1-rc.111`](#v-1-4-1-rc-111)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-iam-service 1.4.1](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.1.tgz)

### Release notes

## What's Changed
- Separate agent vs staff auth cookies (agent- prefix) so shared cookie domains do not overwrite sessions
- Return 401 instead of 500 when a token cannot be verified against this portal’s JWKS
- Agent API auth now matches staff: GET /auth/logout (OIDC end-session), GET /auth/get_logged_in_user
- Enable CSRF on the agent API (the 1.4.0 Helm flag was unused)
- Seed the agent-realm login provider by issuer so agent tokens can be validated
- Seed staff login providers by issuer as well (shared login_providers table)
- Render Keycloak base URL with tpl (1.4.0 left a nested template in the pod env)
- Point the agent application URL at the agent portal host, not the IAM staff UI
- Add global.agentPortalHostname; derive redirect URI and CORS from it
- Remove keycloak-init from this chart (owned by commons)
- Bump image tags to 1.4.1; pin FASTAPI_COMMON_REF to 1.2.0
- Add tests for cookie prefix, agent data loader, and unverifiable-token 401

### Summary

- **Major:** Keycloak integration: configured the agent app to connect to the Keycloak base URL and aligned the agent portal API with the staff portal's authentication surface.
- Security enhancements: separated agent and staff authentication cookies, implemented 401 responses for unverifiable tokens, and seeded the agent realm's login provider for token validation.
- CI improvements: transitioned to a single looping job for pre-commit checks without a local cache and established build and publish processes on GitHub.
- Code quality: applied black formatting across the repository to enforce a consistent 110-column line length.

### Changes

- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Render the Keycloak base URL and point the agent app at the agent portal ([`6ebcbf3`](https://github.com/OpenG2P/iam/commit/6ebcbf3b1b7d03dfa21016e8a47eb611c751ac40))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub ([`8682df5`](https://github.com/OpenG2P/iam/commit/8682df599b0dc919606c8e9f77387d09d0479829))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) applied the platform-service group change on iam service ([`0d0ba76`](https://github.com/OpenG2P/iam/commit/0d0ba7675231135ba843f99eaa598bab9dfdf60a))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Run pre-commit as a single looping job without a runner-local cache ([`4c9d599`](https://github.com/OpenG2P/iam/commit/4c9d599acd40e81a8620243632ea80a86a3b0bd4))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Match the staff portal's auth surface in the agent portal API ([`31250d7`](https://github.com/OpenG2P/iam/commit/31250d7f4207e9d946c1986fa0ea3311d8dbfcce))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Keep agent and staff auth cookies apart and 401 on unverifiable tokens ([`2c74a91`](https://github.com/OpenG2P/iam/commit/2c74a91033590b4355e9d0ce1898adbe900edd14))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Apply black formatting at the repo's 110-column line length ([`29983b7`](https://github.com/OpenG2P/iam/commit/29983b7ccd0e6a9d4ab68ca61e642e13efc129ad))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Seed the agent realm's login provider so agent tokens validate ([`d6ecd80`](https://github.com/OpenG2P/iam/commit/d6ecd80f634a0306d02458a9474144abc24b324f))

<a id="v-1-4-0"></a>

## iam 1.4.0 — 2026-09-01

<!-- build:1.4.0 revision:ebafe2eaeea1e3d69e1760bf60624f76d5162c2a ts:1788258730 -->

_commit `ebafe2e` · changes since release v1.3.0_

**Same artifact as [`1.4.0-rc.101`](#v-1-4-0-rc-101)** — built from the
same commit and *promoted* (retagged), not rebuilt. No code changed between them.

**Chart:** [openg2p-iam-service 1.4.0](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.0.tgz)

### Release notes

**IAM 1.4.0**
OpenG2P Identity and Access Management — first staff admin console, data-policy enforcement, and a production-ready agent portal.

Compared with 1.3.0, this release turns IAM from an auth backend into an operable identity platform: you can manage applications, roles, login providers, and row-level data policies in the UI, and agents get their own Keycloak realm and API.


**Docs**: [Staff portal SSO login flow](https://github.com/OpenG2P/iam/blob/1.4/docs/staff-portal-sso-login-flow.md)

**Highlights**

- IAM Staff UI — new Next.js 16 admin console (applications, roles, permissions, login providers, data policies).
- Data policies — ALLOW/DISALLOW filters on register records, geo, and attributes; published to Keycloak as DP_<mnemonic> client roles; evaluate API for PEPs.
- Application management APIs — CRUD for applications, roles, permissions, role-permission mappings, and login providers; roles sync to Keycloak.
- Agent portal API — shipped in Helm on by default, with an agent realm and agent-portal client (code existed in 1.3.0 but was not deployed).
- openg2p-fastapi-common 1.2.0 — partner JWT verification via CryptoFactory.
- Session TTLs tuned so refresh tokens outlive the access cookie.

### Summary

- **Major:** CI overhaul: migrated from GitHub Actions to GitLab CI, implementing new workflows and dropping outdated configurations.
- Security enhancements: updated FastAPI common library to version 1.2.0, improved JWT validation using CryptoFactory, and added Keycloak initialization configuration.
- Session management improvements: updated Redis token TTLs and cache expiration settings for better performance.
- Feature additions: implemented data policy management and middleware, added roles and permissions management tabs, and enhanced application management with Keycloak integration.
- UI/UX refinements: refactored multiple components for consistency and accessibility, improved modal styling, and added reusable UI components.
- Cleanup and maintenance: removed unused SQL seed scripts and API URLs, fixed templating issues for Keycloak, and updated IAM_STAFF_UI_PERMISSIONS.
- Testing improvements: enhanced unit test coverage for IAM staff portal API components and core functionality, and updated middleware tests for accuracy.

### Changes

- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))
- [G2P-5572](https://openg2p.atlassian.net/browse/G2P-5572) Bump version to 1.4.0 and update image tags in values.yaml ([`1eb3a25`](https://github.com/OpenG2P/iam/commit/1eb3a250b00aefbec03aaadf96e2516f4bc07756))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Add iam-staff-ui to the build/publish pipeline and pin its chart image tag ([`d7fdd9c`](https://github.com/OpenG2P/iam/commit/d7fdd9c233643770a9f132d96649ec0ee76f5248))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Fix pre-commit ([`a2157ea`](https://github.com/OpenG2P/iam/commit/a2157eaed5056c130daac1cf760b0e63a8af78fe))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Remove registry API URL from env and add API URL to staff portal application ([`69495bf`](https://github.com/OpenG2P/iam/commit/69495bf53b3fb5b2ef72d4ecf3772017c6d8d3d2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Enable the agent portal API by default and fix show_if conditions ([`da9db90`](https://github.com/OpenG2P/iam/commit/da9db90f1c0dd7702b650d205c8535b819a4d6a8))
- [G2P-5537](https://openg2p.atlassian.net/browse/G2P-5537) Port attribute-management API routes and hooks from upstream develop; drop wrongly-ported role-permission caching ([`74c5879`](https://github.com/OpenG2P/iam/commit/74c587992636e1c4fa913457035817272c3e573e))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Complete GitLab migration: port GitHub workflows to CI guards, drop .github, and port pending upstream commits ([`e04966e`](https://github.com/OpenG2P/iam/commit/e04966ec74808402fc600f9f1e936a5c8351595f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`3ed9ea0`](https://github.com/OpenG2P/iam/commit/3ed9ea066ce582c301e59ef4fc01d4b083b42fe2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Wire iam-agent-portal-api into the IAM chart behind a disabled-by-default switch ([`9de210b`](https://github.com/OpenG2P/iam/commit/9de210b49892450a651173bdd85538db21e692b9))
- Remove unused SQL seed script and login providers JSON; update IAM_STAFF_UI_PERMISSIONS to include delete permissions ([`1c5a6a6`](https://github.com/OpenG2P/iam/commit/1c5a6a633a477e72d5d16ff6e67fd97fc0fd39eb))
- Enhance values.yaml: Add backend API URLs for iam-staff-ui and update login provider ID ([`6d1d4f9`](https://github.com/OpenG2P/iam/commit/6d1d4f9d7708a7484dbff19db6fc89ab2cbfac34))
- Refactor: Remove unused use client directives and implement ApplicationsPageClient component ([`a694c5d`](https://github.com/OpenG2P/iam/commit/a694c5d11faf44ea65ea3197bc173ec56486d6f4))
- [G2P-5485](https://openg2p.atlassian.net/browse/G2P-5485) Enhance IconBase64Field with MIME type detection ([`2556ffa`](https://github.com/OpenG2P/iam/commit/2556ffa32f5137038cffca59e9e5deb91e5a82af))
- [G2P-5479](https://openg2p.atlassian.net/browse/G2P-5479) Add policy filter preview and view data policy modal components ([`5234a36`](https://github.com/OpenG2P/iam/commit/5234a3655cc2f27e4bb0471743df402ff66df143))
- Test: Update data policy middleware tests for accuracy and coverage ([`35f3bd9`](https://github.com/OpenG2P/iam/commit/35f3bd9004798e51b97bcdec69528df7cd9e9476))
- Feat: Implement data policy management and middleware ([`8a1c8cd`](https://github.com/OpenG2P/iam/commit/8a1c8cdca49d67828304428cd64f38da89570977))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Enhance application management with Keycloak integration ([`d7b1c7f`](https://github.com/OpenG2P/iam/commit/d7b1c7f348009636a95db8db1d0fd2c060250b12))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor UI components for consistency: update styles, improve accessibility, and enhance user experience across error, button, input, and modal components ([`0c1d936`](https://github.com/OpenG2P/iam/commit/0c1d93694207a526adc4162de79743275c451bde))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Add reusable UI components, improve modal styling, and refactor application and login provider pages ([`12956d8`](https://github.com/OpenG2P/iam/commit/12956d893015c299b7f4057572f7bd9b6f33c6f0))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor application and login provider components ([`b582d6f`](https://github.com/OpenG2P/iam/commit/b582d6fcd7a74a1202f7a642e1fa410c093301ed))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Add Roles, Permissions, and Role-Permissions management tabs with reusable modals, enhanced tables, login provider improvements, and loading skeletons ([`e70231c`](https://github.com/OpenG2P/iam/commit/e70231c8b56f1b0c908f5075025dbc038dc69abf))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor authentication and RBAC contexts, introduce reusable hooks/components, and add typed application and login provider data management ([`7ff270c`](https://github.com/OpenG2P/iam/commit/7ff270cb101d0861b808be879b220880a3c8e5c9))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor ApplicationAccess, Applications, and LoginProviders controllers to use strongly typed response models ([`ab5686d`](https://github.com/OpenG2P/iam/commit/ab5686dd272343ca932825f65a8acbc83da3cbfe))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Implement Application Management module in IAM Staff UI ([`235f138`](https://github.com/OpenG2P/iam/commit/235f138d8a691ee6efb123d4791238748ec74a8e))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Fix chart-image-paths to .iamStaffPortalApi.image.tag (chart shipped unpinned) ([`947f58f`](https://github.com/OpenG2P/iam/commit/947f58f1b04920854189aa65c8b9c99ff708da39))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) New CI implemented ([`8109437`](https://github.com/OpenG2P/iam/commit/810943725a2040fadbf4c18868471f205daa930c))
- 0.0.0-develop.N versioning implemented. ([`a1579ba`](https://github.com/OpenG2P/iam/commit/a1579ba229373a333ceb75797685e3a086d2b9d8))
- [G2P-5313](https://openg2p.atlassian.net/browse/G2P-5313) Add unit tests for IAM staff portal API components ([`8670822`](https://github.com/OpenG2P/iam/commit/867082285f362b88550be7ba2a265621eb0b8a4d))
- [G2P-5313](https://openg2p.atlassian.net/browse/G2P-5313) Improve unit test coverage for core IAM functionality ([`c762c7b`](https://github.com/OpenG2P/iam/commit/c762c7b741a5c9d19bbd30b6875daacbd5d88717))

# Release candidates

<a id="v-1-5-0-rc-171"></a>

## iam 1.5.0-rc.171 — 2026-12-09

_commit `656b5b2` · changes since 1.5.0-rc.169_
<!-- build:1.5.0-rc.171 revision:656b5b2b76c41089919cb9cadadfe53f0b11e38e ts:1796791941 -->

**Chart:** [openg2p-iam-service 1.5.0-rc.171](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.5.0-rc.171.tgz)

### Changes

- [G2P-6013](https://openg2p.atlassian.net/browse/G2P-6013) Refactor login provider key from user_type to application_type and update related data handling in DataLoader and UI components ([`6816083`](https://github.com/OpenG2P/iam/commit/68160833a984242533d8d39be8f916a6e94d554f))

<a id="v-1-5-0-rc-169"></a>

## iam 1.5.0-rc.169 — 2026-12-01

_commit `b87d404` · changes since 1.5.0-rc.158_
<!-- build:1.5.0-rc.169 revision:b87d404be35acdca4a745ca94fa9323adc373866 ts:1796102266 -->

**Chart:** [openg2p-iam-service 1.5.0-rc.169](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.5.0-rc.169.tgz)

### Summary

- **Major:** Enhanced IAM functionality with registry application support in data policies and middleware, improving application management and user experience.
- Improved IAM user management with pagination, partner API enhancements, and soft delete functionality for applications, roles, and permissions.
- Refactored IAM agent portal API configuration and import structure, streamlining agency management and restricting application and permission management in the staff UI.
- Added comprehensive identity, auth, and user access tests, bolstering agency and admin management UI reliability.
- Implemented IAM user provisioning through Celery, including updates to agency API and renamed access tables for better clarity.

### Changes

- Update IAM registration job to support new API URLs ([`0a711d7`](https://github.com/OpenG2P/iam/commit/0a711d7f0efe811647acc63ccf72e22fcbcbd931))
- Add registry application support to data policies and middleware ([`838942f`](https://github.com/OpenG2P/iam/commit/838942f4a983d135ab9720c5356250f28a2ba2d4))
-  Enhance application management with registry support ([`291487c`](https://github.com/OpenG2P/iam/commit/291487c964116cc7b5ceb5f7f65df38156f0aba7))
- Refactor IAM agent portal API configuration and improve import structure in agent UI ([`5c92b4e`](https://github.com/OpenG2P/iam/commit/5c92b4e37e5b1d178c581fe192bab9e1567edf31))
-  Restrict application and permission management in staff UI; enhance agency management ([`d09ce8b`](https://github.com/OpenG2P/iam/commit/d09ce8b41b619367f468ae55020423e1507f46b5))
- Enhance IAM user management with pagination and partner API improvements ([`f2ce7f5`](https://github.com/OpenG2P/iam/commit/f2ce7f53722c631c52475f7d4acfaf461f4a6663))
- Implement soft delete functionality for applications, roles, permissions, and data policies; update user and agency role management logic ([`08fd369`](https://github.com/OpenG2P/iam/commit/08fd369440f5a72af1c886dd533f6636f3245eca))
- Enhance application management with agent support, status labels, improved data policy UX, and toast notifications ([`8d294e8`](https://github.com/OpenG2P/iam/commit/8d294e814922ddc68946dba8e9f1460954986fc0))
- Add identity, auth, and user access tests with agency and admin management UI ([`e7cf65d`](https://github.com/OpenG2P/iam/commit/e7cf65d834ab6f709e6d7a5d6593cc9a7cbc3dd6))
- [G2P-5963](https://openg2p.atlassian.net/browse/G2P-5963) IAM user provisioning through Celery, with agency API and renamed access tables ([`0e06a0e`](https://github.com/OpenG2P/iam/commit/0e06a0e4e0ae4fd2f85f5c9b4ff2adbcdab53a2f))

<a id="v-1-5-0-rc-158"></a>

## iam 1.5.0-rc.158 — 2026-11-20

_commit `3f1c5bf` · changes since 0.0.0-develop.158_
<!-- build:1.5.0-rc.158 revision:3f1c5bf2839ce97913fb7cf91cb60a240da725c5 ts:1795161128 -->

**Chart:** [openg2p-iam-service 1.5.0-rc.158](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.5.0-rc.158.tgz)

### Changes

_No new commits since 0.0.0-develop.158._

<a id="v-1-4-4-rc-144"></a>

## iam 1.4.4-rc.144 — 2026-11-17

_commit `9d40a90` · changes since 1.4.4-rc.142_
<!-- build:1.4.4-rc.144 revision:9d40a9023baba5dfa9c8d8d0aaaaefe5b9b95e5f ts:1794910587 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.144](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.144.tgz)

### Changes

- Update FASTAPI_COMMON_REF to version 1.3.0 and bump iam API image tags to 1.4.4 in Dockerfiles and workflow configuration. ([`f16de1a`](https://github.com/OpenG2P/iam/commit/f16de1aa5fb342e7a7e5bc3c530f315d3de9b5fc))

<a id="v-1-4-4-rc-142"></a>

## iam 1.4.4-rc.142 — 2026-11-04

_commit `fe8c7d6` · changes since 1.4.4-rc.127_
<!-- build:1.4.4-rc.142 revision:fe8c7d658244e4145c9611042269382caf449f8b ts:1793799501 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.142](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.142.tgz)

### Summary

- **Major:** CI transition to GitLab with removal of GitHub Actions for build and publish processes.
- Caching enhancements: implemented caching for JWKS, OIDC metadata, and role permissions resolution using fastapi-cache.
- Security update: CSRF cookie configuration modified to ensure persistence until logout by removing Max-Age and Expires attributes.
- Dependency management: removed openg2p-fastapi-common and updated fastapi-common version to develop.
- Database refactor: standardized session management across services using get_async_session_maker.
- Testing improvements: fixed unit tests and restored previously dropped role-permission caching functionality.

### Changes

- [G2P-5900](https://openg2p.atlassian.net/browse/G2P-5900) Fix(csrf): remove Max-Age and Expires from CSRF cookie to ensure persistence until logout ([`6f320a8`](https://github.com/OpenG2P/iam/commit/6f320a8f3fc6f8902ea3ef696c4f8b3b9986b85a))
- Remove openg2p-fastapi-common dependency from pyproject.toml ([`e65e4ac`](https://github.com/OpenG2P/iam/commit/e65e4ac4786482ed60dcc60568c9a64ba8ed845a))
- [G2P-5647](https://openg2p.atlassian.net/browse/G2P-5647) Implement caching for JWKS and OIDC metadata ([`4c1888b`](https://github.com/OpenG2P/iam/commit/4c1888b5225dacca0f76c302c6ea2158aa157844))
- Update fastapi-common version from 1.1 to develop ([`7a23b8c`](https://github.com/OpenG2P/iam/commit/7a23b8c7acb07b8b479bc49793f27d01e9bf42a1))
- Fix unit tests ([`fd581c1`](https://github.com/OpenG2P/iam/commit/fd581c112bec4a8cd496ea0c99816413507eb1d3))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`64b5920`](https://github.com/OpenG2P/iam/commit/64b59207abdced4ac19fcf48eadcaa3b81586d84))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Restore the role-permission caching work dropped by the merge ([`ef8d34b`](https://github.com/OpenG2P/iam/commit/ef8d34b9e26cdfe77832b552bcc1449499ecb3a4))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the performance-test branch with GitHub ([`7bfd957`](https://github.com/OpenG2P/iam/commit/7bfd95706afb7913699ac988818267c28a2bec1f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`895fcc1`](https://github.com/OpenG2P/iam/commit/895fcc1c6086e9ebe81915f9481f8881b21b7599))
- [G2P-5515](https://openg2p.atlassian.net/browse/G2P-5515) Add fastapi-cache dependency and implement caching for role permissions resolution ([`fe6d788`](https://github.com/OpenG2P/iam/commit/fe6d788cdb84ab07fdd510fb76a4b14ce7fdd6b0))

<a id="v-1-4-4-rc-127"></a>

## iam 1.4.4-rc.127 — 2026-10-27

_commit `a73ef00` · changes since 1.4.4-rc.125_
<!-- build:1.4.4-rc.127 revision:a73ef0090926dc9ea9b1edec0994b405670df7c1 ts:1793085450 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.127](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.127.tgz)

### Changes

- fix(iam-core): decrypt eSignet encrypted userinfo JWT ([`3b1fb5a`](https://github.com/OpenG2P/iam/commit/3b1fb5a1c530c8fd0552b9474350dbe382609876))

<a id="v-1-4-4-rc-125"></a>

## iam 1.4.4-rc.125 — 2026-10-08

_commit `a073fa2` · changes since 1.4.4-rc.123_
<!-- build:1.4.4-rc.125 revision:a073fa2b277fd45369407f00915ab22a08fed657 ts:1791446307 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.125](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.125.tgz)

### Changes

- Add nameOverride for keycloak-init in values.yaml becuase it was conflicting with commons-services keycloak-init job. ([`3e6b362`](https://github.com/OpenG2P/iam/commit/3e6b362b0f971632518db54e10c0e8582e2d6c94))

<a id="v-1-4-4-rc-123"></a>

## iam 1.4.4-rc.123 — 2026-10-07

_commit `4969f08` · changes since 1.4.4-rc.121_
<!-- build:1.4.4-rc.123 revision:4969f08f9fff815f0a64b839536491b13cc59140 ts:1791387237 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.123](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.123.tgz)

### Changes

- Update FASTAPI_COMMON_REF to version 1.2 in Dockerfiles and workflow ([`3c5a49d`](https://github.com/OpenG2P/iam/commit/3c5a49d5d9fb3607d60674899745f385906daf1a))

<a id="v-1-4-4-rc-121"></a>

## iam 1.4.4-rc.121 — 2026-10-07

_commit `a1e1156` · changes since 1.4.4-rc.120_
<!-- build:1.4.4-rc.121 revision:a1e115645c0cccc27ef01f93a93f8212cc76abe6 ts:1791384337 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.121](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.121.tgz)

### Changes

- Clean up staff portal SSO login flow documentation ([`a1e1156`](https://github.com/OpenG2P/iam/commit/a1e115645c0cccc27ef01f93a93f8212cc76abe6))

<a id="v-1-4-4-rc-120"></a>

## iam 1.4.4-rc.120 — 2026-10-07

_commit `052c1c4` · changes since 0.0.0-develop.98_
<!-- build:1.4.4-rc.120 revision:052c1c4e8deb2086dc1a7e68a49fbc9d8d7102e1 ts:1791383925 -->

**Chart:** [openg2p-iam-service 1.4.4-rc.120](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.4-rc.120.tgz)

### Summary

- Configuration updates: Added Keycloak initialization settings and updated redirect URI in `values.yaml`, along with IAM admin user settings.
- Dependency management: Bumped `FASTAPI_COMMON_REF` to 1.2.1 and updated `fastapi-commons` to 1.2.0, aligning version numbers across multiple files.
- Database improvements: Refactored session management to utilize `get_async_session_maker` across services and updated Redis token TTLs for better session management.
- UI enhancements: Added missing translations and updated translation keys for consistency, along with refactoring the `GeoLocationPickerModal` for improved state management.
- JWT validation: Refactored to use `CryptoFactory` and updated related tests for component registration.
- API adjustments: Removed `include_domains` from request payloads in attribute API calls and fixed templating for Keycloak base URL in IAM Staff and Agent APIs.

### Changes

- Update keycloak-init redirect URI in values.yaml to use global application URL ([`fac8a03`](https://github.com/OpenG2P/iam/commit/fac8a03a5a69a4a90feb1e239e8ab9ddb45aae7a))
- [G2P-5703](https://openg2p.atlassian.net/browse/G2P-5703) Add keycloak-init configuration and IAM admin user settings to values.yaml ([`273c34b`](https://github.com/OpenG2P/iam/commit/273c34b5a20c40d886a92aceeff9744c2ddba229))
- [G2P-5699](https://openg2p.atlassian.net/browse/G2P-5699) Add missing translations and update translation keys for UI consistency ([`67ac82a`](https://github.com/OpenG2P/iam/commit/67ac82a825983347aabf35f78b1d39aa70ef96a0))
- Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 across multiple files ([`a60d876`](https://github.com/OpenG2P/iam/commit/a60d8761f44e0ffa56011676cecd901a15481250))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`13c0691`](https://github.com/OpenG2P/iam/commit/13c06911830c98ba542d37e9ef52df89cd8dd90d))
- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))

<a id="v-1-4-3-rc-118"></a>

## iam 1.4.3-rc.118 — 2026-09-30

_commit `174e30d` · changes since 0.0.0-develop.98_
<!-- build:1.4.3-rc.118 revision:174e30d2df17ad2a85bd4bde0b37eeed92584f6a ts:1790769685 -->

**Chart:** [openg2p-iam-service 1.4.3-rc.118](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.3-rc.118.tgz)

### Summary

- **Major:** Refactor database session management to utilize `get_async_session_maker` across services, enhancing session handling.
- Keycloak integration: Added initialization configuration and IAM admin user settings, along with fixes for Keycloak base URL templating in IAM APIs.
- Dependency updates: Bumped `FASTAPI_COMMON_REF` to 1.2.1 and updated `fastapi-commons` to 1.2.0, aligning version numbers to 1.4.2.
- UI consistency improvements: Added missing translations and updated translation keys, alongside a refactor of `GeoLocationPickerModal` for better state management.
- Session management enhancements: Updated Redis token TTLs and cache expiration settings for improved performance.
- Miscellaneous changes: Removed `include_domains` from attribute API calls and refactored `DataPoliciesTab` layout.

### Changes

- [G2P-5703](https://openg2p.atlassian.net/browse/G2P-5703) Add keycloak-init configuration and IAM admin user settings to values.yaml ([`273c34b`](https://github.com/OpenG2P/iam/commit/273c34b5a20c40d886a92aceeff9744c2ddba229))
- [G2P-5699](https://openg2p.atlassian.net/browse/G2P-5699) Add missing translations and update translation keys for UI consistency ([`67ac82a`](https://github.com/OpenG2P/iam/commit/67ac82a825983347aabf35f78b1d39aa70ef96a0))
- Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 across multiple files ([`a60d876`](https://github.com/OpenG2P/iam/commit/a60d8761f44e0ffa56011676cecd901a15481250))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`13c0691`](https://github.com/OpenG2P/iam/commit/13c06911830c98ba542d37e9ef52df89cd8dd90d))
- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))

<a id="v-1-4-2-rc-115"></a>

## iam 1.4.2-rc.115 — 2026-09-04

_commit `410978d` · changes since 1.4.2-rc.113_
<!-- build:1.4.2-rc.115 revision:410978d99a81adcc18aa960fe4b92846223c021a ts:1788516183 -->

**Chart:** [openg2p-iam-service 1.4.2-rc.115](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.2-rc.115.tgz)

### Changes

- Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 across multiple files ([`a60d876`](https://github.com/OpenG2P/iam/commit/a60d8761f44e0ffa56011676cecd901a15481250))

<a id="v-1-4-2-rc-113"></a>

## iam 1.4.2-rc.113 — 2026-09-04

_commit `a284b8b` · changes since 0.0.0-develop.98_
<!-- build:1.4.2-rc.113 revision:a284b8ba9d4098bfa469afa3b9e915ef4d0576cf ts:1788507500 -->

**Chart:** [openg2p-iam-service 1.4.2-rc.113](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.2-rc.113.tgz)

### Summary

- **Major:** Refactor database session management to utilize `get_async_session_maker` across services, enhancing session handling.
- Dependency updates: Upgraded `fastapi-commons` to version 1.2.0 and aligned the 1.4 release line with GitHub.
- Session management improvements: Updated Redis token TTLs and cache expiration for better performance.
- Refactorings: Improved `GeoLocationPickerModal` state management and utility function usage; refactored JWT validation to leverage `CryptoFactory`.
- API adjustments: Added registration for MDS, AWE, and partner APIs; removed `include_domains` from request payload in attribute API calls.
- Fixes: Corrected templating for Keycloak base URL in IAM Staff and Agent APIs.

### Changes

- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`13c0691`](https://github.com/OpenG2P/iam/commit/13c06911830c98ba542d37e9ef52df89cd8dd90d))
- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))

<a id="v-1-4-1-rc-111"></a>

## iam 1.4.1-rc.111 — 2026-09-02

_commit `7398f88` · changes since 0.0.0-develop.98_
<!-- build:1.4.1-rc.111 revision:7398f88d3fe3cee5fd26b2bab3b4b54ffa75e560 ts:1788335866 -->

**Chart:** [openg2p-iam-service 1.4.1-rc.111](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.1-rc.111.tgz)

### Summary

- **Major:** Updated FastAPI common library to version 1.2.0, including Keycloak initialization configuration and refactored JWT validation to utilize CryptoFactory.
- Session management enhancements: Updated Redis token TTLs and cache expiration for improved performance.
- Refactoring: GeoLocationPickerModal now uses new utility functions for geo level fetching, and DataPoliciesTab layout has been adjusted.
- API modifications: Removed `include_domains` from request payload in attribute API calls and added registration for mds, awe, and partner API.
- Fixes: Corrected templating for Keycloak base URL in IAM Staff and Agent APIs.

### Changes

- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))

<a id="v-1-4-0-rc-101"></a>

## iam 1.4.0-rc.101 — 2026-09-01

_commit `ebafe2e` · changes since 1.4.0-rc.100_
<!-- build:1.4.0-rc.101 revision:ebafe2eaeea1e3d69e1760bf60624f76d5162c2a ts:1788258730 -->

**Chart:** [openg2p-iam-service 1.4.0-rc.101](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.0-rc.101.tgz)

### Changes

- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))

<a id="v-1-4-0-rc-100"></a>

## iam 1.4.0-rc.100 — 2026-08-28

_commit `f8bccfe` · changes since v1.3.0_
<!-- build:1.4.0-rc.100 revision:f8bccfe85f60a9793ff290a785f58e37e0a95927 ts:1787897855 -->

**Chart:** [openg2p-iam-service 1.4.0-rc.100](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-1.4.0-rc.100.tgz)

### Summary

- **Major:** CI migration to GitLab, dropping GitHub Actions, and implementing new CI workflows; completed GitLab migration by porting workflows and dropping unused scripts.
- Security enhancements: updated FastAPI library to version 1.2 and added Keycloak initialization configuration; refactored JWT validation using CryptoFactory.
- Session management improvements: updated Redis token TTLs and cache expiration settings for better session handling.
- Feature additions: implemented data policy management and middleware, added policy filter preview and view data policy modal components, and enhanced application management with Keycloak integration.
- UI/UX refinements: refactored application and login provider components for consistency, improved accessibility, and introduced reusable UI components; enhanced modal styling and user experience across various components.
- API updates: enabled agent portal API by default, wired iam-agent-portal-api into the IAM chart, and removed include_domains from attribute API calls.
- Testing improvements: updated data policy middleware tests for accuracy and coverage, added unit tests for IAM staff portal API components, and improved overall unit test coverage for core IAM functionality.
- Versioning and dependency updates: bumped version to 1.4.0, aligned release line with GitHub, and updated image tags in values.yaml.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))
- [G2P-5572](https://openg2p.atlassian.net/browse/G2P-5572) Bump version to 1.4.0 and update image tags in values.yaml ([`1eb3a25`](https://github.com/OpenG2P/iam/commit/1eb3a250b00aefbec03aaadf96e2516f4bc07756))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Add iam-staff-ui to the build/publish pipeline and pin its chart image tag ([`d7fdd9c`](https://github.com/OpenG2P/iam/commit/d7fdd9c233643770a9f132d96649ec0ee76f5248))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Fix pre-commit ([`a2157ea`](https://github.com/OpenG2P/iam/commit/a2157eaed5056c130daac1cf760b0e63a8af78fe))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Remove registry API URL from env and add API URL to staff portal application ([`69495bf`](https://github.com/OpenG2P/iam/commit/69495bf53b3fb5b2ef72d4ecf3772017c6d8d3d2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Enable the agent portal API by default and fix show_if conditions ([`da9db90`](https://github.com/OpenG2P/iam/commit/da9db90f1c0dd7702b650d205c8535b819a4d6a8))
- [G2P-5537](https://openg2p.atlassian.net/browse/G2P-5537) Port attribute-management API routes and hooks from upstream develop; drop wrongly-ported role-permission caching ([`74c5879`](https://github.com/OpenG2P/iam/commit/74c587992636e1c4fa913457035817272c3e573e))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Complete GitLab migration: port GitHub workflows to CI guards, drop .github, and port pending upstream commits ([`e04966e`](https://github.com/OpenG2P/iam/commit/e04966ec74808402fc600f9f1e936a5c8351595f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`3ed9ea0`](https://github.com/OpenG2P/iam/commit/3ed9ea066ce582c301e59ef4fc01d4b083b42fe2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Wire iam-agent-portal-api into the IAM chart behind a disabled-by-default switch ([`9de210b`](https://github.com/OpenG2P/iam/commit/9de210b49892450a651173bdd85538db21e692b9))
- Remove unused SQL seed script and login providers JSON; update IAM_STAFF_UI_PERMISSIONS to include delete permissions ([`1c5a6a6`](https://github.com/OpenG2P/iam/commit/1c5a6a633a477e72d5d16ff6e67fd97fc0fd39eb))
- Enhance values.yaml: Add backend API URLs for iam-staff-ui and update login provider ID ([`6d1d4f9`](https://github.com/OpenG2P/iam/commit/6d1d4f9d7708a7484dbff19db6fc89ab2cbfac34))
- Refactor: Remove unused use client directives and implement ApplicationsPageClient component ([`a694c5d`](https://github.com/OpenG2P/iam/commit/a694c5d11faf44ea65ea3197bc173ec56486d6f4))
- [G2P-5485](https://openg2p.atlassian.net/browse/G2P-5485) Enhance IconBase64Field with MIME type detection ([`2556ffa`](https://github.com/OpenG2P/iam/commit/2556ffa32f5137038cffca59e9e5deb91e5a82af))
- [G2P-5479](https://openg2p.atlassian.net/browse/G2P-5479) Add policy filter preview and view data policy modal components ([`5234a36`](https://github.com/OpenG2P/iam/commit/5234a3655cc2f27e4bb0471743df402ff66df143))
- Test: Update data policy middleware tests for accuracy and coverage ([`35f3bd9`](https://github.com/OpenG2P/iam/commit/35f3bd9004798e51b97bcdec69528df7cd9e9476))
- Feat: Implement data policy management and middleware ([`8a1c8cd`](https://github.com/OpenG2P/iam/commit/8a1c8cdca49d67828304428cd64f38da89570977))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Enhance application management with Keycloak integration ([`d7b1c7f`](https://github.com/OpenG2P/iam/commit/d7b1c7f348009636a95db8db1d0fd2c060250b12))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor UI components for consistency: update styles, improve accessibility, and enhance user experience across error, button, input, and modal components ([`0c1d936`](https://github.com/OpenG2P/iam/commit/0c1d93694207a526adc4162de79743275c451bde))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Add reusable UI components, improve modal styling, and refactor application and login provider pages ([`12956d8`](https://github.com/OpenG2P/iam/commit/12956d893015c299b7f4057572f7bd9b6f33c6f0))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor application and login provider components ([`b582d6f`](https://github.com/OpenG2P/iam/commit/b582d6fcd7a74a1202f7a642e1fa410c093301ed))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Add Roles, Permissions, and Role-Permissions management tabs with reusable modals, enhanced tables, login provider improvements, and loading skeletons ([`e70231c`](https://github.com/OpenG2P/iam/commit/e70231c8b56f1b0c908f5075025dbc038dc69abf))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor authentication and RBAC contexts, introduce reusable hooks/components, and add typed application and login provider data management ([`7ff270c`](https://github.com/OpenG2P/iam/commit/7ff270cb101d0861b808be879b220880a3c8e5c9))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Refactor ApplicationAccess, Applications, and LoginProviders controllers to use strongly typed response models ([`ab5686d`](https://github.com/OpenG2P/iam/commit/ab5686dd272343ca932825f65a8acbc83da3cbfe))
- [G2P-5431](https://openg2p.atlassian.net/browse/G2P-5431) Implement Application Management module in IAM Staff UI ([`235f138`](https://github.com/OpenG2P/iam/commit/235f138d8a691ee6efb123d4791238748ec74a8e))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Fix chart-image-paths to .iamStaffPortalApi.image.tag (chart shipped unpinned) ([`947f58f`](https://github.com/OpenG2P/iam/commit/947f58f1b04920854189aa65c8b9c99ff708da39))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) New CI implemented ([`8109437`](https://github.com/OpenG2P/iam/commit/810943725a2040fadbf4c18868471f205daa930c))
- 0.0.0-develop.N versioning implemented. ([`a1579ba`](https://github.com/OpenG2P/iam/commit/a1579ba229373a333ceb75797685e3a086d2b9d8))
- [G2P-5313](https://openg2p.atlassian.net/browse/G2P-5313) Add unit tests for IAM staff portal API components ([`8670822`](https://github.com/OpenG2P/iam/commit/867082285f362b88550be7ba2a265621eb0b8a4d))
- [G2P-5313](https://openg2p.atlassian.net/browse/G2P-5313) Improve unit test coverage for core IAM functionality ([`c762c7b`](https://github.com/OpenG2P/iam/commit/c762c7b741a5c9d19bbd30b6875daacbd5d88717))

# Develop builds

<a id="v-0-0-0-develop-181"></a>

## iam — develop 0.0.0-develop.181 (2026-12-13 <span class="time">01:44 UTC</span>)

_commit `e2b8d0c` · changes since 0.0.0-develop.180_
<!-- build:0.0.0-develop.181 revision:e2b8d0ca91367f6a6f852a16391fd744de2f1f4e ts:1797125921 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.181](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.181.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Pin FastAPI Common 1.4.0 and Keycloak Init 1.3.0 (were develop) for the Agri Stack 1.0.0 release ([`e2b8d0c`](https://github.com/OpenG2P/iam/commit/e2b8d0ca91367f6a6f852a16391fd744de2f1f4e))

<a id="v-0-0-0-develop-180"></a>

## iam — develop 0.0.0-develop.180 (2026-12-10 <span class="time">10:33 UTC</span>)

_commit `6414c29` · changes since 0.0.0-develop.179_
<!-- build:0.0.0-develop.180 revision:6414c2992b3f83c54d353e1a25a3ec7eb4430338 ts:1796898595 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.180](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.180.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff realm admin (the super admin) gets IAM_ADMIN, so the Staff Portal's IAM tile opens for it, as every other service grants admin its role ([`6414c29`](https://github.com/OpenG2P/iam/commit/6414c2992b3f83c54d353e1a25a3ec7eb4430338))

<a id="v-0-0-0-develop-179"></a>

## iam — develop 0.0.0-develop.179 (2026-12-10 <span class="time">08:07 UTC</span>)

_commit `2e3d7d3` · changes since 0.0.0-develop.178_
<!-- build:0.0.0-develop.179 revision:2e3d7d3a3bf3b28184f880ab2f9023ce75b78c79 ts:1796889317 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.179](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.179.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) keycloak-init develop.62 (was 1.2.0): iam-provision, defined in both the staff and agent realms, gets one Secret and one Job volume instead of failing the install ([`2e3d7d3`](https://github.com/OpenG2P/iam/commit/2e3d7d3a3bf3b28184f880ab2f9023ce75b78c79))

<a id="v-0-0-0-develop-178"></a>

## iam — develop 0.0.0-develop.178 (2026-12-10 <span class="time">04:52 UTC</span>)

_commit `3bb50e5` · changes since 0.0.0-develop.177_
<!-- build:0.0.0-develop.178 revision:3bb50e55382367b2c025d6c991f9559c149f7cc7 ts:1796878177 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.178](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.178.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) CI builds the iam-celery image (the chart's Celery worker and beat had no published image) and sets its tag in the chart on each build ([`3bb50e5`](https://github.com/OpenG2P/iam/commit/3bb50e55382367b2c025d6c991f9559c149f7cc7))

<a id="v-0-0-0-develop-177"></a>

## iam — develop 0.0.0-develop.177 (2026-12-10)

_commit `4b6338f` · changes since 0.0.0-develop.175_
<!-- build:0.0.0-develop.177 revision:4b6338f656ec4633f23b6254431969564304389b ts:1796866102 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.177](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.177.tgz)

### Summary

- **Major:** Database initialization improvement: IAM services now create and seed their tables sequentially at startup using a Postgres advisory lock, preventing "duplicate key" errors during concurrent service starts.
- Configuration updates: Dockerfiles now build with `openg2p-fastapi-common` set to the latest development version by default, enhancing CI consistency.
- Security enhancement: The staff API no longer exposes the database URL with its password in logs, improving sensitive data protection.
- Chart rendering fixes: The agent realm's redirect URIs now correctly reference hostnames from new global variables, ensuring proper functionality.
- Testing adjustments: Tests have been updated to reflect the recent renaming of components and configurations, aligning with the new structure in `pytest.ini`.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Dockerfiles build with openg2p-fastapi-common develop by default (was 1.3), as CI does ([`4b6338f`](https://github.com/OpenG2P/iam/commit/4b6338f656ec4633f23b6254431969564304389b))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) IAM services create and seed their tables one at a time at start-up (a Postgres advisory lock in iam-core shared by the staff, agent and bene APIs; replicas, workers and services starting together no longer fail with "duplicate key ... pg_type_typname_nsp_index" and leave the database half created); the staff API no longer prints the database URL with its password; chart renders again: the agent realm's redirect URIs read the agent API and IAM agent UI hostnames from new globals (agentPortalApiHostname, iamAgentUiHostname), as the keycloak-init subchart sees only globals; tests updated for the 1.5 rename (iam_staff_api, applications.json, new controllers and the data policy middleware) and pytest.ini points at the renamed test folders ([`623c49c`](https://github.com/OpenG2P/iam/commit/623c49c5a6b78259d9fc6af043de042211e9d8be))

<a id="v-0-0-0-develop-175"></a>

## iam — develop 0.0.0-develop.175 (2026-12-09)

_commit `95e6db1` · changes since 0.0.0-develop.161_
<!-- build:0.0.0-develop.175 revision:95e6db18b163e3288b79e9e03b99e20a8dc349e4 ts:1796803745 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.175](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.175.tgz)

### Summary

- **Major:** Refactor of login provider key from `user_type` to `application_type`, impacting data handling in DataLoader and UI components.
- Enhanced IAM functionality: added registry application support to data policies and middleware, improved application management with registry support, and implemented soft delete for applications, roles, permissions, and data policies.
- Improved user management: introduced pagination and partner API enhancements, along with restrictions on application and permission management in the staff UI.
- Refined agent portal API configuration and import structure, enhancing the agent UI experience.
- Added comprehensive testing for identity, authentication, and user access, focusing on agency and admin management UI.

### Changes

- [G2P-6013](https://openg2p.atlassian.net/browse/G2P-6013) Refactor login provider key from user_type to application_type and update related data handling in DataLoader and UI components ([`6816083`](https://github.com/OpenG2P/iam/commit/68160833a984242533d8d39be8f916a6e94d554f))
- Update IAM registration job to support new API URLs ([`0a711d7`](https://github.com/OpenG2P/iam/commit/0a711d7f0efe811647acc63ccf72e22fcbcbd931))
- Add registry application support to data policies and middleware ([`838942f`](https://github.com/OpenG2P/iam/commit/838942f4a983d135ab9720c5356250f28a2ba2d4))
-  Enhance application management with registry support ([`291487c`](https://github.com/OpenG2P/iam/commit/291487c964116cc7b5ceb5f7f65df38156f0aba7))
- Refactor IAM agent portal API configuration and improve import structure in agent UI ([`5c92b4e`](https://github.com/OpenG2P/iam/commit/5c92b4e37e5b1d178c581fe192bab9e1567edf31))
-  Restrict application and permission management in staff UI; enhance agency management ([`d09ce8b`](https://github.com/OpenG2P/iam/commit/d09ce8b41b619367f468ae55020423e1507f46b5))
- Enhance IAM user management with pagination and partner API improvements ([`f2ce7f5`](https://github.com/OpenG2P/iam/commit/f2ce7f53722c631c52475f7d4acfaf461f4a6663))
- Implement soft delete functionality for applications, roles, permissions, and data policies; update user and agency role management logic ([`08fd369`](https://github.com/OpenG2P/iam/commit/08fd369440f5a72af1c886dd533f6636f3245eca))
- Enhance application management with agent support, status labels, improved data policy UX, and toast notifications ([`8d294e8`](https://github.com/OpenG2P/iam/commit/8d294e814922ddc68946dba8e9f1460954986fc0))
- Add identity, auth, and user access tests with agency and admin management UI ([`e7cf65d`](https://github.com/OpenG2P/iam/commit/e7cf65d834ab6f709e6d7a5d6593cc9a7cbc3dd6))
- [G2P-5963](https://openg2p.atlassian.net/browse/G2P-5963) IAM user provisioning through Celery, with agency API and renamed access tables ([`0e06a0e`](https://github.com/OpenG2P/iam/commit/0e06a0e4e0ae4fd2f85f5c9b4ff2adbcdab53a2f))

<a id="v-0-0-0-develop-161"></a>

## iam — develop 0.0.0-develop.161 (2026-12-07)

_commit `ffa6641` · changes since 0.0.0-develop.160_
<!-- build:0.0.0-develop.161 revision:ffa6641b7132987b9ff9bdd2066c566d2bd5e246 ts:1796619258 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.161](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.161.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal: built-in tiles of applications not installed (IAM_STAFF_DATA_APPLICATIONS_NOT_INSTALLED, e.g. openg2p-superset) not added and switched off where seeded, back on once installed; tests ([`ffa6641`](https://github.com/OpenG2P/iam/commit/ffa6641b7132987b9ff9bdd2066c566d2bd5e246))

<a id="v-0-0-0-develop-160"></a>

## iam — develop 0.0.0-develop.160 (2026-11-30)

_commit `b2c6275` · changes since 0.0.0-develop.159_
<!-- build:0.0.0-develop.160 revision:b2c6275938dde64de3f691cb1c637a6efb7592ce ts:1796056276 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.160](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.160.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Staff Portal: MinIO tile removed (replaced by Garage, which has no web console) and switched off where an earlier version seeded it; tests ([`b2c6275`](https://github.com/OpenG2P/iam/commit/b2c6275938dde64de3f691cb1c637a6efb7592ce))

<a id="v-0-0-0-develop-159"></a>

## iam — develop 0.0.0-develop.159 (2026-11-27)

_commit `ab6a1f8` · changes since 0.0.0-develop.158_
<!-- build:0.0.0-develop.159 revision:ab6a1f801880534ef1c706edea858bc24b02a9da ts:1795763026 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.159](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.159.tgz)

### Changes

- Just to trigger a build ([`ab6a1f8`](https://github.com/OpenG2P/iam/commit/ab6a1f801880534ef1c706edea858bc24b02a9da))

<a id="v-0-0-0-develop-158"></a>

## iam — develop 0.0.0-develop.158 (2026-11-20)

_commit `3f1c5bf` · changes since 0.0.0-develop.150_
<!-- build:0.0.0-develop.158 revision:3f1c5bf2839ce97913fb7cf91cb60a240da725c5 ts:1795161128 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.158](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.158.tgz)

### Summary

- **Major:** Refactor of authentication: removed partner_auth module, updated JWT validation imports, and enhanced OIDC client ID and secret handling.
- Session management improvements: updated session cookie handling to refresh max age and aligned refresh token TTL with Keycloak configuration.
- Caching enhancements: improved logic in provider repository to handle None values in the issuer cache. 
- Updated dependencies: FASTAPI_COMMON_REF upgraded to version 1.3 in portal API Dockerfiles.

### Changes

- update FASTAPI_COMMON_REF to version 1.3 in portal API Dockerfiles ([`74030da`](https://github.com/OpenG2P/iam/commit/74030da55fee6fb715f5dbe566fb6d2f5eb9ce59))
- [G2P-5956](https://openg2p.atlassian.net/browse/G2P-5956) refactor(auth): remove partner_auth module and update imports for JWT validation ([`1ce19e2`](https://github.com/OpenG2P/iam/commit/1ce19e2411f7f2a8ba4a56f08c0f1d8af9872c19))
- fix(cookie_helper): update session cookie handling to slide max age on refresh ([`5696f75`](https://github.com/OpenG2P/iam/commit/5696f75347e2e884d4e50a197c711bf701ff7c15))
- fix(values.yaml): update refresh token TTL to match Keycloak configuration and adjust cookie max age ([`4127cc5`](https://github.com/OpenG2P/iam/commit/4127cc56615103c992f6b24e411fc49a88ca35a5))
- feat(auth): add OIDC client ID configuration and refactor token client ID retrieval ([`6ccc38f`](https://github.com/OpenG2P/iam/commit/6ccc38f74b1342a30d8aae9f7b0a474808fd904b))
- fix(provider_repository): improve caching logic and handle None values in issuer cache ([`b3e4125`](https://github.com/OpenG2P/iam/commit/b3e4125e8dfadd08db2bf115dbe7323b0fe51d79))
- [G2P-5948](https://openg2p.atlassian.net/browse/G2P-5948) Feat(auth): update OIDC client secret handling and remove client_secret from provider payload ([`4bba418`](https://github.com/OpenG2P/iam/commit/4bba418957734122a5bdfa0bedbd89cf2051df4a))

<a id="v-0-0-0-develop-150"></a>

## iam — develop 0.0.0-develop.150 (2026-11-17)

_commit `11efc2a` · changes since 0.0.0-develop.147_
<!-- build:0.0.0-develop.150 revision:11efc2a04227e00a5fdd7620c505d51f3d4529cd ts:1794904582 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.150](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.150.tgz)

### Changes

- fix(values.yaml): update iamStaffUiApplicationUrl to use templated hostname ([`22a6801`](https://github.com/OpenG2P/iam/commit/22a680174771a2f316165ace43bb00e600c59b4a))

<a id="v-0-0-0-develop-147"></a>

## iam — develop 0.0.0-develop.147 (2026-11-06)

_commit `8f02f18` · changes since 0.0.0-develop.102_
<!-- build:0.0.0-develop.147 revision:8f02f18d4eec60949d204d37c74d1e03808e737c ts:1793961442 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.147](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.147.tgz)

### Summary

- **Major:** CI transition to GitLab, removing GitHub Actions for build and publish processes.
- Security enhancements: fixed JWT decryption for eSignet userinfo, updated CSRF cookie settings for session persistence.
- Dependency updates: bumped FASTAPI_COMMON_REF to version 1.2.1 and removed openg2p-fastapi-common from project dependencies.
- Caching improvements: implemented caching for JWKS, OIDC metadata, and role permissions resolution.
- Refactoring efforts: standardized database session management across services and improved GeoLocationPickerModal state management.
- UI consistency: added missing translations and updated translation keys, along with a layout refactor for DataPoliciesTab.
- Documentation updates: cleaned up SSO login flow documentation and fixed templating for Keycloak base URL in APIs.
- Miscellaneous fixes: addressed unit test failures and refined IAM admin user settings in configuration.

### Changes

- [G2P-5900](https://openg2p.atlassian.net/browse/G2P-5900) Fix(csrf): remove Max-Age and Expires from CSRF cookie to ensure persistence until logout ([`6f320a8`](https://github.com/OpenG2P/iam/commit/6f320a8f3fc6f8902ea3ef696c4f8b3b9986b85a))
- fix(iam-core): decrypt eSignet encrypted userinfo JWT ([`3b1fb5a`](https://github.com/OpenG2P/iam/commit/3b1fb5a1c530c8fd0552b9474350dbe382609876))
- Add nameOverride for keycloak-init in values.yaml becuase it was conflicting with commons-services keycloak-init job. ([`3e6b362`](https://github.com/OpenG2P/iam/commit/3e6b362b0f971632518db54e10c0e8582e2d6c94))
- Update FASTAPI_COMMON_REF to version 1.2 in Dockerfiles and workflow ([`3c5a49d`](https://github.com/OpenG2P/iam/commit/3c5a49d5d9fb3607d60674899745f385906daf1a))
- Clean up staff portal SSO login flow documentation ([`a1e1156`](https://github.com/OpenG2P/iam/commit/a1e115645c0cccc27ef01f93a93f8212cc76abe6))
- Update keycloak-init redirect URI in values.yaml to use global application URL ([`fac8a03`](https://github.com/OpenG2P/iam/commit/fac8a03a5a69a4a90feb1e239e8ab9ddb45aae7a))
- [G2P-5703](https://openg2p.atlassian.net/browse/G2P-5703) Add keycloak-init configuration and IAM admin user settings to values.yaml ([`273c34b`](https://github.com/OpenG2P/iam/commit/273c34b5a20c40d886a92aceeff9744c2ddba229))
- [G2P-5699](https://openg2p.atlassian.net/browse/G2P-5699) Add missing translations and update translation keys for UI consistency ([`67ac82a`](https://github.com/OpenG2P/iam/commit/67ac82a825983347aabf35f78b1d39aa70ef96a0))
- Bump FASTAPI_COMMON_REF to 1.2.1 and update version numbers to 1.4.2 across multiple files ([`a60d876`](https://github.com/OpenG2P/iam/commit/a60d8761f44e0ffa56011676cecd901a15481250))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`13c0691`](https://github.com/OpenG2P/iam/commit/13c06911830c98ba542d37e9ef52df89cd8dd90d))
- Remove openg2p-fastapi-common dependency from pyproject.toml ([`e65e4ac`](https://github.com/OpenG2P/iam/commit/e65e4ac4786482ed60dcc60568c9a64ba8ed845a))
- [G2P-5647](https://openg2p.atlassian.net/browse/G2P-5647) Implement caching for JWKS and OIDC metadata ([`4c1888b`](https://github.com/OpenG2P/iam/commit/4c1888b5225dacca0f76c302c6ea2158aa157844))
- Update fastapi-common version from 1.1 to develop ([`7a23b8c`](https://github.com/OpenG2P/iam/commit/7a23b8c7acb07b8b479bc49793f27d01e9bf42a1))
- Fix unit tests ([`fd581c1`](https://github.com/OpenG2P/iam/commit/fd581c112bec4a8cd496ea0c99816413507eb1d3))
- updated fastapi-commons to 1.2.0 ([`ebafe2e`](https://github.com/OpenG2P/iam/commit/ebafe2eaeea1e3d69e1760bf60624f76d5162c2a))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Refactor database session management to use get_async_session_maker across services ([`64b5920`](https://github.com/OpenG2P/iam/commit/64b59207abdced4ac19fcf48eadcaa3b81586d84))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Restore the role-permission caching work dropped by the merge ([`ef8d34b`](https://github.com/OpenG2P/iam/commit/ef8d34b9e26cdfe77832b552bcc1449499ecb3a4))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the performance-test branch with GitHub ([`7bfd957`](https://github.com/OpenG2P/iam/commit/7bfd95706afb7913699ac988818267c28a2bec1f))
- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Align the 1.4 release line with GitHub ([`f8bccfe`](https://github.com/OpenG2P/iam/commit/f8bccfe85f60a9793ff290a785f58e37e0a95927))
- [G2P-5592](https://openg2p.atlassian.net/browse/G2P-5592) Update Redis token TTLs and cache expiration for improved session management ([`1a1ca2b`](https://github.com/OpenG2P/iam/commit/1a1ca2b68810120c30d6f13a2a494b880a2b6dc9))
- [G2P-5587](https://openg2p.atlassian.net/browse/G2P-5587) Refactor GeoLocationPickerModal to use new utility functions for fetching geo levels and improve state management ([`b69ebd6`](https://github.com/OpenG2P/iam/commit/b69ebd628df3aeffa811d8acd0775b73a109adfb))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Update FastAPI common library reference to version 1.2 and add Keycloak initialization configuration ([`bd43783`](https://github.com/OpenG2P/iam/commit/bd43783f8be1d179c58a24aecc47a3a8a2f3babf))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) Refactor JWT validation to use CryptoFactory and update tests for component registration ([`9d4d3c1`](https://github.com/OpenG2P/iam/commit/9d4d3c1ce970aca4b51d144ffb9470eb95906a75))
- [G2P-5578](https://openg2p.atlassian.net/browse/G2P-5578) Add registration for mds, awe, partner api ([`22af5d6`](https://github.com/OpenG2P/iam/commit/22af5d687c5ff99f03a6adf5ea97e6037b51c04e))
- [G2P-5576](https://openg2p.atlassian.net/browse/G2P-5576) Refactor DataPoliciesTab layout and comment out IconBase64Field in LoginProviderForm ([`6495993`](https://github.com/OpenG2P/iam/commit/649599302609de1af0604741c6fa5a74fe6f8e48))
- Remove include_domains from request payload in attribute API calls ([`dafa801`](https://github.com/OpenG2P/iam/commit/dafa801754b76a0e4591e48da0f47029c4ea4296))
- Fix templating for Keycloak base URL in IAM Staff and Agent APIs ([`ed5741a`](https://github.com/OpenG2P/iam/commit/ed5741a4cac7edafecf79d6f0b132869a605dd18))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`895fcc1`](https://github.com/OpenG2P/iam/commit/895fcc1c6086e9ebe81915f9481f8881b21b7599))
- [G2P-5515](https://openg2p.atlassian.net/browse/G2P-5515) Add fastapi-cache dependency and implement caching for role permissions resolution ([`fe6d788`](https://github.com/OpenG2P/iam/commit/fe6d788cdb84ab07fdd510fb76a4b14ce7fdd6b0))

<a id="v-0-0-0-develop-102"></a>

## iam — develop 0.0.0-develop.102 (2026-10-12)

_commit `509f7ec` · changes since 0.0.0-develop.101_
<!-- build:0.0.0-develop.102 revision:509f7ecd435839d8609736f25d40c5c9e8fc5b4c ts:1791783024 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.102](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.102.tgz)

### Changes

- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Verify signed userinfo responses and require their subject to match the ID token ([`509f7ec`](https://github.com/OpenG2P/iam/commit/509f7ecd435839d8609736f25d40c5c9e8fc5b4c))

<a id="v-0-0-0-develop-101"></a>

## iam — develop 0.0.0-develop.101 (2026-10-08)

_commit `e421fb3` · changes since 0.0.0-develop.99_
<!-- build:0.0.0-develop.101 revision:e421fb33660d5d4b178c15a127dc7f428ee1d095 ts:1791424668 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.101](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.101.tgz)

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) IAM APIs: pin sqlalchemy[asyncio] &gt;=2.0,&lt;2.1 so greenlet is installed (SQLAlchemy 2.1 no longer pulls it in, and the APIs crash on start) ([`125fbe9`](https://github.com/OpenG2P/iam/commit/125fbe94a708d764626c918e13a706d1d940d904))

<a id="v-0-0-0-develop-99"></a>

## iam — develop 0.0.0-develop.99 (2026-10-07)

_commit `c63bb04` · changes since 0.0.0-develop.98_
<!-- build:0.0.0-develop.99 revision:c63bb04fab000ef6a970df304471e858aa3ebba1 ts:1791384314 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.99](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.99.tgz)

### Changes

- Update staff-portal-sso-login-flow.md ([`c63bb04`](https://github.com/OpenG2P/iam/commit/c63bb04fab000ef6a970df304471e858aa3ebba1))

<a id="v-0-0-0-develop-98"></a>

## iam — develop 0.0.0-develop.98 (2026-09-02)

_commit `6ebcbf3` · changes since 0.0.0-develop.97_
<!-- build:0.0.0-develop.98 revision:6ebcbf3b1b7d03dfa21016e8a47eb611c751ac40 ts:1788254954 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.98](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.98.tgz)

### Changes

- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Render the Keycloak base URL and point the agent app at the agent portal ([`6ebcbf3`](https://github.com/OpenG2P/iam/commit/6ebcbf3b1b7d03dfa21016e8a47eb611c751ac40))

<a id="v-0-0-0-develop-97"></a>

## iam — develop 0.0.0-develop.97 (2026-08-28)

_commit `8682df5` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.97 revision:8682df599b0dc919606c8e9f77387d09d0479829 ts:1787883007 -->

**Chart:** [openg2p-iam-service 0.0.0-develop.97](https://openg2p.github.io/openg2p-helm/openg2p-iam-service-0.0.0-develop.97.tgz)

### Summary

- **Major:** CI transition: switched from GitHub Actions to GitLab CI, completing migration by porting workflows and dropping unused scripts.
- Security enhancements: separated agent and staff auth cookies, enforced 401 responses on unverifiable tokens, and seeded the agent realm's login provider for token validation.
- API updates: matched the staff portal's auth surface in the agent portal API and enabled the agent portal API by default with fixed conditions.
- Build improvements: added iam-staff-ui to the build pipeline, updated image tags, and applied black formatting across the repository.
- Dependency management: bumped version to 1.4.0 and enhanced values.yaml with backend API URLs and updated login provider IDs.
- Code cleanup: removed unused SQL seed scripts and login providers JSON, and refactored components to eliminate unused directives.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Build and publish on GitHub ([`8682df5`](https://github.com/OpenG2P/iam/commit/8682df599b0dc919606c8e9f77387d09d0479829))
- [G2P-5575](https://openg2p.atlassian.net/browse/G2P-5575) applied the platform-service group change on iam service ([`0d0ba76`](https://github.com/OpenG2P/iam/commit/0d0ba7675231135ba843f99eaa598bab9dfdf60a))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Run pre-commit as a single looping job without a runner-local cache ([`4c9d599`](https://github.com/OpenG2P/iam/commit/4c9d599acd40e81a8620243632ea80a86a3b0bd4))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Match the staff portal's auth surface in the agent portal API ([`31250d7`](https://github.com/OpenG2P/iam/commit/31250d7f4207e9d946c1986fa0ea3311d8dbfcce))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Keep agent and staff auth cookies apart and 401 on unverifiable tokens ([`2c74a91`](https://github.com/OpenG2P/iam/commit/2c74a91033590b4355e9d0ce1898adbe900edd14))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Apply black formatting at the repo's 110-column line length ([`29983b7`](https://github.com/OpenG2P/iam/commit/29983b7ccd0e6a9d4ab68ca61e642e13efc129ad))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Seed the agent realm's login provider so agent tokens validate ([`d6ecd80`](https://github.com/OpenG2P/iam/commit/d6ecd80f634a0306d02458a9474144abc24b324f))
- [G2P-5572](https://openg2p.atlassian.net/browse/G2P-5572) Bump version to 1.4.0 and update image tags in values.yaml ([`1eb3a25`](https://github.com/OpenG2P/iam/commit/1eb3a250b00aefbec03aaadf96e2516f4bc07756))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Add iam-staff-ui to the build/publish pipeline and pin its chart image tag ([`d7fdd9c`](https://github.com/OpenG2P/iam/commit/d7fdd9c233643770a9f132d96649ec0ee76f5248))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Fix pre-commit ([`a2157ea`](https://github.com/OpenG2P/iam/commit/a2157eaed5056c130daac1cf760b0e63a8af78fe))
- [G2P-5552](https://openg2p.atlassian.net/browse/G2P-5552) Remove registry API URL from env and add API URL to staff portal application ([`69495bf`](https://github.com/OpenG2P/iam/commit/69495bf53b3fb5b2ef72d4ecf3772017c6d8d3d2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Enable the agent portal API by default and fix show_if conditions ([`da9db90`](https://github.com/OpenG2P/iam/commit/da9db90f1c0dd7702b650d205c8535b819a4d6a8))
- [G2P-5537](https://openg2p.atlassian.net/browse/G2P-5537) Port attribute-management API routes and hooks from upstream develop; drop wrongly-ported role-permission caching ([`74c5879`](https://github.com/OpenG2P/iam/commit/74c587992636e1c4fa913457035817272c3e573e))
- [G2P-5348](https://openg2p.atlassian.net/browse/G2P-5348) Complete GitLab migration: port GitHub workflows to CI guards, drop .github, and port pending upstream commits ([`e04966e`](https://github.com/OpenG2P/iam/commit/e04966ec74808402fc600f9f1e936a5c8351595f))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Switch CI to GitLab (.gitlab-ci.yml); drop GitHub Actions build/publish ([`3ed9ea0`](https://github.com/OpenG2P/iam/commit/3ed9ea066ce582c301e59ef4fc01d4b083b42fe2))
- [G2P-4929](https://openg2p.atlassian.net/browse/G2P-4929) Wire iam-agent-portal-api into the IAM chart behind a disabled-by-default switch ([`9de210b`](https://github.com/OpenG2P/iam/commit/9de210b49892450a651173bdd85538db21e692b9))
- Remove unused SQL seed script and login providers JSON; update IAM_STAFF_UI_PERMISSIONS to include delete permissions ([`1c5a6a6`](https://github.com/OpenG2P/iam/commit/1c5a6a633a477e72d5d16ff6e67fd97fc0fd39eb))
- Enhance values.yaml: Add backend API URLs for iam-staff-ui and update login provider ID ([`6d1d4f9`](https://github.com/OpenG2P/iam/commit/6d1d4f9d7708a7484dbff19db6fc89ab2cbfac34))
- Refactor: Remove unused use client directives and implement ApplicationsPageClient component ([`a694c5d`](https://github.com/OpenG2P/iam/commit/a694c5d11faf44ea65ea3197bc173ec56486d6f4))
- [G2P-5485](https://openg2p.atlassian.net/browse/G2P-5485) Enhance IconBase64Field with MIME type detection ([`2556ffa`](https://github.com/OpenG2P/iam/commit/2556ffa32f5137038cffca59e9e5deb91e5a82af))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
