# g2p-advisor

_Published automatically._

**Repository:** [github.com/OpenG2P/g2p-advisor](https://github.com/OpenG2P/g2p-advisor) · **Container images:** [Container Registry](https://hub.docker.com/r/openg2p/openg2p-mcp-server)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.54`](#v-0-0-0-develop-54) | 2026-12-25 <span class="time">00:36</span> | develop |  |
| [`0.0.0-develop.53`](#v-0-0-0-develop-53) | 2026-12-24 <span class="time">00:41</span> | develop |  |
| [`0.0.0-develop.51`](#v-0-0-0-develop-51) | 2026-12-22 <span class="time">01:11</span> | develop |  |

# Develop builds

<a id="v-0-0-0-develop-54"></a>

## g2p-advisor — develop 0.0.0-develop.54 (2026-12-25 <span class="time">00:36 UTC</span>)

_commit `4581a73` · changes since 0.0.0-develop.53_
<!-- build:0.0.0-develop.54 revision:4581a737d9a72ea9c9fb99e3b396b1cb07641c5c ts:1798158787 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.54](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.54.tgz)

### Changes

- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: tell clients never to build GitHub links or guess branches; keep code links out of search ranking and never cut them in excerpts ([`4581a73`](https://github.com/OpenG2P/g2p-advisor/commit/4581a737d9a72ea9c9fb99e3b396b1cb07641c5c))

<a id="v-0-0-0-develop-53"></a>

## g2p-advisor — develop 0.0.0-develop.53 (2026-12-24 <span class="time">00:41 UTC</span>)

_commit `b70cd51` · changes since 0.0.0-develop.51_
<!-- build:0.0.0-develop.53 revision:b70cd51be641f44ea3cb504194a5f2dd784f9582 ts:1798072692 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.53](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.53.tgz)

### Summary

- **Major:** MCP server enhancements: all workflows are now listed in the get_workflow description, facilitating automatic workflow selection for clients, with training, requirements, and customization requests directed accordingly.
- CI/build improvements: migrated to a centralized openg2p-packaging CI, aligned the Helm chart with AWE conventions, and tightened OAuth redirect URIs for the partner Keycloak realm.
- Clean-up: removed macOS metadata files to streamline the project structure.

### Changes

- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: list all workflows in the get_workflow description and direct training, requirements and customisation requests to it before search, so clients pick workflows automatically ([`b70cd51`](https://github.com/OpenG2P/g2p-advisor/commit/b70cd51be641f44ea3cb504194a5f2dd784f9582))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: move to central openg2p-packaging CI, align Helm chart with AWE conventions, partner Keycloak realm, tighten OAuth redirect URIs; ignore macOS metadata files ([`b326003`](https://github.com/OpenG2P/g2p-advisor/commit/b326003053230b1a9f59f6e4225806add662865d))

<a id="v-0-0-0-develop-51"></a>

## g2p-advisor — develop 0.0.0-develop.51 (2026-12-22 <span class="time">01:11 UTC</span>)

_commit `e25b91b` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.51 revision:e25b91b1e8df57cdf039f5bd098a0a6c9412e118 ts:1797901680 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.51](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.51.tgz)

### Summary

- **Major:** Migration to central openg2p-packaging CI for the MCP server, aligning Helm chart with AWE conventions and implementing OAuth redirect URI tightening.
- New features: Introduction of a public tier for the MCP server with wiki search/read capabilities, and an API-key subscriber tier enabling workflows and prompts; added support for per-key rate limits and login-only partner access.
- Enhancements to feedback mechanisms: Added answer feedback UI, gap capture, and auto-fetch for top wiki hits; introduced a table for capturing per-answer ratings and retrieval traces.
- Source rule enforcement: OpenG2P now answers only from wiki tools, with clear labeling for outside knowledge and authoritative search_wiki designation.
- Environment variable updates: Renamed ANTHROPIC_* variables to ADVISOR_ANTHROPIC_* and streamlined CLI invocation for persona critic.
- Bug fixes and improvements: Resolved reporting number issues, updated evaluator JSON, and added persona cost instrumentation with iteration cap and incremental persistence.

### Changes

- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: move to central openg2p-packaging CI, align Helm chart with AWE conventions, partner Keycloak realm, tighten OAuth redirect URIs ([`e25b91b`](https://github.com/OpenG2P/g2p-advisor/commit/e25b91b1e8df57cdf039f5bd098a0a6c9412e118))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server deployable: Dockerfile (model baked in, wiki mounted at runtime), GitHub image workflow, openg2p-mcp-server Helm chart (wiki content init container, nightly wiki refresh CronJob, data PVC, Istio, keycloak-init realm/client/role/tenant mapper); Keycloak JWT auth with RFC 9728 discovery, per-user limits and per-tenant overrides; API keys optional ([`774dbc9`](https://github.com/OpenG2P/g2p-advisor/commit/774dbc94bb1f0313d6be13832867c33bc132ce1e))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: login-only partner access (MCP_PUBLIC_ACCESS=1 re-opens public tier), per-key rate limits (30/min, 1000/day; mcp:key limits to override), source rule and authoritative search_wiki, summary pages cited as wiki summaries, submit_feedback origin/category with tooling issues routed to data/mcp-tooling-issues.md ([`ca9c3a1`](https://github.com/OpenG2P/g2p-advisor/commit/ca9c3a189c300b92370e7d04e40c144283825fb2))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: source rule (OpenG2P answers only from wiki tools, outside knowledge labelled, say when not covered), search_wiki marked authoritative, login message for workflow prompts without a key, summary pages cited as wiki summaries of their sources; submit_feedback gains origin (user/agent) and category (content/tooling) and the AI reports problems it notices itself; export:gaps sends tooling issues to data/mcp-tooling-issues.md instead of wiki triage ([`95ffd9c`](https://github.com/OpenG2P/g2p-advisor/commit/95ffd9c8975af232e48fb941a9c5984c156e22d7))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) MCP server: source rule (OpenG2P answers only from wiki tools; outside knowledge labelled separately; say when the wiki doesn't cover it), search_wiki marked authoritative, workflow prompts return a login-required message without a key ([`86d4389`](https://github.com/OpenG2P/g2p-advisor/commit/86d438970c20834e3132ec85aafae698a103242a))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Prototype OpenG2P MCP server (npm run mcp): public tier (wiki search/read, playbooks, report_gap, submit_feedback) and API-key subscriber tier (workflows + prompts), tenant-tagged logs, embedded public-URL citations, search-quality logging; mcp:key to create/list/revoke keys; export:gaps turns chat feedback, MCP feedback/gap reports and search struggles into GapRecords ([`4e07cb3`](https://github.com/OpenG2P/g2p-advisor/commit/4e07cb37c9bd7455cd5cb7bb309587a4fb27dfe5))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Prototype OpenG2P MCP server (npm run mcp): wiki tools with public URLs, playbook phases, workflows, report_gap, submit_feedback, search-quality logging; export:gaps turns chat feedback, MCP feedback/gap reports and search struggles into GapRecords ([`a275a54`](https://github.com/OpenG2P/g2p-advisor/commit/a275a5404b1d244468502386cbfd8f2f7dbd25ac))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Rename ANTHROPIC_* env vars to ADVISOR_ANTHROPIC_*; lean claude CLI invocation for persona critic ([`ddede4c`](https://github.com/OpenG2P/g2p-advisor/commit/ddede4c37b2798d06b5af7aa26cfd394ac0c4324))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Rename package to g2p-advisor and declare MPL-2.0 licence ([`2a29f07`](https://github.com/OpenG2P/g2p-advisor/commit/2a29f073fa6541f7bad2a0e24d49119bb88c084c))
- Bug in reporting numbers fixed. ([`28a77d7`](https://github.com/OpenG2P/g2p-advisor/commit/28a77d7e0dad2f18d14dfbdfcfb5abe015a209ae))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add Anthropic-native tool loop with prompt caching (~90% of input tokens now cache reads) ([`0eabfce`](https://github.com/OpenG2P/g2p-advisor/commit/0eabfce9c096fa69758775da7a716944c74d6254))
- Evaluator updated. ([`8a87bcd`](https://github.com/OpenG2P/g2p-advisor/commit/8a87bcd999f093d99174d94314757289982e8a4a))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add persona cost instrumentation, iteration cap, regression mode, and incremental persistence ([`deba5d7`](https://github.com/OpenG2P/g2p-advisor/commit/deba5d7a20edd7073e7afa4f152f96cc112c0e0b))
- Evaluator json updated. ([`045bd95`](https://github.com/OpenG2P/g2p-advisor/commit/045bd95957143b31f7260b01978b56dcf610ccc7))
- Updated ([`dff39ad`](https://github.com/OpenG2P/g2p-advisor/commit/dff39add0388d9fbd5e2d207b3a05167245d615a))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add answer feedback UI + gap capture, clear-chat, and auto-fetch top wiki hit in chat retrieval ([`55e32f3`](https://github.com/OpenG2P/g2p-advisor/commit/55e32f34c6b2ad93cc4d07dca2e57f0b8d9359fa))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Improvements ([`3285123`](https://github.com/OpenG2P/g2p-advisor/commit/32851238da7cd83d2c158f60d36ed64ad306393c))
-  [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Feature updates. thumbs up/down feature added in UI. ([`d295988`](https://github.com/OpenG2P/g2p-advisor/commit/d295988b521b4a8224766fdac47364628cacf9af))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add persona harness (real-advisor eval → gap records) with Claude-CLI critic + answer_feedback capture ([`bc9921f`](https://github.com/OpenG2P/g2p-advisor/commit/bc9921f23167ef8a449f24d7a9404ad5c233171e))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add answer_feedback table capturing per-answer rating + retrieval trace (substrate for the gap pipeline) ([`0632ace`](https://github.com/OpenG2P/g2p-advisor/commit/0632ace004ddab91d5c93ea3e22c0e1a5be14c80))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
