# openg2p-fastapi-common

_Published automatically._

**Repository:** [github.com/OpenG2P/openg2p-fastapi-common](https://github.com/OpenG2P/openg2p-fastapi-common)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.4.0`](#v-1-4-0) | 2026-12-13 <span class="time">01:25</span> | release |  |

# Releases

<a id="v-1-4-0"></a>

## openg2p-fastapi-common 1.4.0 — 2026-12-13 <span class="time">01:25 UTC</span>

<!-- build:1.4.0 revision:54c541345e866b884be5525b243bf96527acb150 ts:1797124605 -->

_commit `54c5413` · changes since release 1.3.0_

### Release notes

FastAPI Common 1.4.0 (Agri Stack 1.0.0)

JWT validation helpers (JWTValidationHelper, JWTSignatureValidator) in openg2p_fastapi_common.crypto, used by iam-core.

### Summary

- **Major:** Release of Agri Stack 1.0.0 (Version 1.4.0) with a shift to version history on tags only, now published to the OpenG2P versions catalogue.
- New features: Introduction of JWTValidationHelper and JWTSignatureValidator classes in the openg2p_fastapi_common.crypto module, enhancing JWT signature validation capabilities.
- CI improvements: Cleanup of CI processes and implementation of cache warming to optimize build performance.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Version 1.4.0 (Agri Stack 1.0.0 release) ([`54c5413`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/54c541345e866b884be5525b243bf96527acb150))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Version history on tags only, published to the OpenG2P versions catalogue (was every develop push, to the old openg2p-packaging gh-pages catalogue) ([`60cb8e4`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/60cb8e4a2d5b172a98f07bcba0a565edd2a4e8fa))
- [G2P-5956](https://openg2p.atlassian.net/browse/G2P-5956) JWTValidationHelper and JWTSignatureValidator in openg2p_fastapi_common.crypto (from 1.3): iam-core develop imports them since partner_auth moved here ([`8279414`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/82794142d1e8702225e5201fa47e6d55a74f589c))
- Add JWT signature validation classes and update imports ([`e50c3d9`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/e50c3d9928b62f26c0ef1eadc57e4789c6e84d16))
- ci: cleanup ([`9445ac6`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/9445ac64f82e0e26716d7fefc6fd0703c7de2be2))
- ci: warm cache ([`dda1be2`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/dda1be2f39bea87be74c4ba79f8d0aeabb948c5f))

---

> **What's shown here.** This is a **library**, consumed directly by git
> reference (a branch, tag, or commit) — there is no image or chart. Each
> **tagged version** is listed in full; each tracked **branch** shows its
> current state and its **last 5 commits**. Pin a **tag** (or a commit)
> for a fixed version, or a **branch** to track the latest. This page is
> generated automatically from commit history; do not edit it by hand.
