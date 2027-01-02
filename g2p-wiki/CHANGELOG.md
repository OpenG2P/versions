# g2p-wiki

_Published automatically._

**Repository:** [github.com/OpenG2P/g2p-wiki](https://github.com/OpenG2P/g2p-wiki) · **Container images:** [Container Registry](https://hub.docker.com/u/openg2p)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`0.0.0-develop.78`](#v-0-0-0-develop-78) | 2027-01-02 <span class="time">06:02</span> | develop |  |
| [`0.0.0-develop.76`](#v-0-0-0-develop-76) | 2026-12-28 <span class="time">11:30</span> | develop |  |
| [`0.0.0-develop.75`](#v-0-0-0-develop-75) | 2026-12-28 <span class="time">01:35</span> | develop |  |
| [`0.0.0-develop.74`](#v-0-0-0-develop-74) | 2026-12-27 <span class="time">16:16</span> | develop |  |
| [`0.0.0-develop.73`](#v-0-0-0-develop-73) | 2026-12-27 <span class="time">12:32</span> | develop |  |
| [`0.0.0-develop.72`](#v-0-0-0-develop-72) | 2026-12-27 <span class="time">01:17</span> | develop |  |
| [`0.0.0-develop.71`](#v-0-0-0-develop-71) | 2026-12-26 <span class="time">07:35</span> | develop |  |
| [`0.0.0-develop.69`](#v-0-0-0-develop-69) | 2026-12-25 <span class="time">02:06</span> | develop |  |
| [`0.0.0-develop.68`](#v-0-0-0-develop-68) | 2026-12-25 <span class="time">01:59</span> | develop |  |
| [`0.0.0-develop.66`](#v-0-0-0-develop-66) | 2026-12-24 <span class="time">00:51</span> | develop |  |
| [`0.0.0-develop.65`](#v-0-0-0-develop-65) | 2026-12-22 <span class="time">11:55</span> | develop |  |
| [`0.0.0-develop.63`](#v-0-0-0-develop-63) | 2026-12-22 <span class="time">01:26</span> | develop |  |

# Develop builds

<a id="v-0-0-0-develop-78"></a>

## g2p-wiki — develop 0.0.0-develop.78 (2027-01-02 <span class="time">06:02 UTC</span>)

_commit `887f573` · changes since 0.0.0-develop.76_
<!-- build:0.0.0-develop.78 revision:887f573ce7f0539cedffc780b8daf1109ab0a321 ts:1798869255 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.78](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.78.tgz)

### Summary

- Documentation updates: Added warnings for new public repositories not listed in the wiki and provided a list of intentionally excluded repositories; extensive documentation cleanup with 26 files modified or removed.
- Feature enhancements: Implemented anonymous user code for recording questions on the MCP server, introduced a questions report, and retained feedback tools while removing the elicitation components.
- Dependency management: Updated dependency manifests in `tools/package.json`, reflecting changes in project dependencies.
- Codebase maintenance: Significant reduction in codebase size with 17,587 deletions across various components, streamlining the project structure.

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Wiki update: warn about new public repositories that are not in the wiki; list the ones left out on purpose ([`887f573`](https://github.com/OpenG2P/g2p-wiki/commit/887f573ce7f0539cedffc780b8daf1109ab0a321))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP server: record users' questions with an anonymous user code; add a questions report; remove elicitation and keep the feedback tools in feedback/ ([`abce58d`](https://github.com/OpenG2P/g2p-wiki/commit/abce58d337336bef4b3986e73a9af057297d7659))

<a id="v-0-0-0-develop-76"></a>

## g2p-wiki — develop 0.0.0-develop.76 (2026-12-28 <span class="time">11:30 UTC</span>)

_commit `a77478a` · changes since 0.0.0-develop.75_
<!-- build:0.0.0-develop.76 revision:a77478a96a2a8fd76c856e394cb1481244bfad0c ts:1798457211 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.76](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.76.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Full wiki update; count API endpoints exactly from the specs; close four contradictions ([`a77478a`](https://github.com/OpenG2P/g2p-wiki/commit/a77478a96a2a8fd76c856e394cb1481244bfad0c))

<a id="v-0-0-0-develop-75"></a>

## g2p-wiki — develop 0.0.0-develop.75 (2026-12-28 <span class="time">01:35 UTC</span>)

_commit `d72c0d1` · changes since 0.0.0-develop.74_
<!-- build:0.0.0-develop.75 revision:d72c0d1bac40537adf9ed6c6a821c7a36325f06a ts:1798421164 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.75](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.75.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP server: autoscaling from 1 to 3 pods, 1 CPU limit, shared log volume with one log file per pod, updates without interruption, faster search ([`d72c0d1`](https://github.com/OpenG2P/g2p-wiki/commit/d72c0d1bac40537adf9ed6c6a821c7a36325f06a))

<a id="v-0-0-0-develop-74"></a>

## g2p-wiki — develop 0.0.0-develop.74 (2026-12-27 <span class="time">16:16 UTC</span>)

_commit `b4bbbec` · changes since 0.0.0-develop.73_
<!-- build:0.0.0-develop.74 revision:b4bbbecb115e28d4c51c8a5bc0a05bfdd8f3d641 ts:1798387404 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.74](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.74.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Remove the registry use case implementation playbook, its MCP tool and copy script; point workflows to "Building a Registry" ([`b4bbbec`](https://github.com/OpenG2P/g2p-wiki/commit/b4bbbecb115e28d4c51c8a5bc0a05bfdd8f3d641))

<a id="v-0-0-0-develop-73"></a>

## g2p-wiki — develop 0.0.0-develop.73 (2026-12-27 <span class="time">12:32 UTC</span>)

_commit `2b5be5a` · changes since 0.0.0-develop.72_
<!-- build:0.0.0-develop.73 revision:2b5be5a1d868870020d68ac56b84d884c4e20492 ts:1798374458 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.73](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.73.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP server: remind the AI to answer after it reports a problem; list linked pages; return more of the top result; search whole pages by meaning ([`2b5be5a`](https://github.com/OpenG2P/g2p-wiki/commit/2b5be5a1d868870020d68ac56b84d884c4e20492))

<a id="v-0-0-0-develop-72"></a>

## g2p-wiki — develop 0.0.0-develop.72 (2026-12-27 <span class="time">01:17 UTC</span>)

_commit `3a24246` · changes since 0.0.0-develop.71_
<!-- build:0.0.0-develop.72 revision:3a24246e989c6359f049cb3de62bcde8e2623e6b ts:1798333995 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.72](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.72.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP server: ask for feedback once per topic and at the end of workflows; report at most one documentation gap per task; shorten server instructions so that clients don't cut them off; leave closed gaps out of the triage report ([`3a24246`](https://github.com/OpenG2P/g2p-wiki/commit/3a24246e989c6359f049cb3de62bcde8e2623e6b))

<a id="v-0-0-0-develop-71"></a>

## g2p-wiki — develop 0.0.0-develop.71 (2026-12-26 <span class="time">07:35 UTC</span>)

_commit `014ff70` · changes since 0.0.0-develop.69_
<!-- build:0.0.0-develop.71 revision:014ff70a3eeae422b649faf72ab37c20fffa5ca1 ts:1798270322 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.71](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.71.tgz)

### Summary

- Workflow enhancements: added method notes to workflows for clarity and feedback solicitation.
- Keycloak updates: changed the realm display name to "MCP" for better identification.

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Workflows: end with a method note (workflow used, changes from the method, parts not from OpenG2P sources) and ask once for feedback ([`014ff70`](https://github.com/OpenG2P/g2p-wiki/commit/014ff70a3eeae422b649faf72ab37c20fffa5ca1))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP chart: change the Keycloak realm display name to "MCP" ([`58d8fad`](https://github.com/OpenG2P/g2p-wiki/commit/58d8fad4a0a2247e0b682f0d78af34b2a676ce44))

<a id="v-0-0-0-develop-69"></a>

## g2p-wiki — develop 0.0.0-develop.69 (2026-12-25 <span class="time">02:06 UTC</span>)

_commit `13a9f8c` · changes since 0.0.0-develop.68_
<!-- build:0.0.0-develop.69 revision:13a9f8cdd6899b931aa0cf0ea738b61430da163c ts:1798164121 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.69](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.69.tgz)

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) MCP chart: allow ChatGPT sign-in addresses by default; point tools README to the documentation ([`13a9f8c`](https://github.com/OpenG2P/g2p-wiki/commit/13a9f8cdd6899b931aa0cf0ea738b61430da163c))

<a id="v-0-0-0-develop-68"></a>

## g2p-wiki — develop 0.0.0-develop.68 (2026-12-25 <span class="time">01:59 UTC</span>)

_commit `ad0a268` · changes since 0.0.0-develop.66_
<!-- build:0.0.0-develop.68 revision:ad0a26800311e145b8ced2096ecd8b4a9497dad4 ts:1798163661 -->

**Chart:** [openg2p-mcp-server 0.0.0-develop.68](https://openg2p.github.io/openg2p-helm/openg2p-mcp-server-0.0.0-develop.68.tgz)

### Summary

- **Major:** Migration of the MCP server from g2p-advisor, including server code, Helm chart, and CI adjustments; now builds the wiki search index without the server image.
- Documentation overhaul: Updated wiki with precise GitHub and live docs links, included repositories in update scripts, and ensured playbook retention even when documentation pages are missing.
- Deployment correction: Adjusted AWE deployment to utilize a single shared instance per environment.

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Move the MCP server here from g2p-advisor: server code, Helm chart and CI; build the wiki search index without the server image; export MCP gaps from tools ([`ad0a268`](https://github.com/OpenG2P/g2p-wiki/commit/ad0a26800311e145b8ced2096ecd8b4a9497dad4))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Full wiki update; carry exact GitHub and live docs links into pages; include repos in update.sh; keep playbook when its docs page is missing; correct AWE deployment to one shared instance per environment ([`3f1fde7`](https://github.com/OpenG2P/g2p-wiki/commit/3f1fde7cf0eb0d8afe5cdbc69dd96f82c651ef0d))

<a id="v-0-0-0-develop-66"></a>

## g2p-wiki — develop 0.0.0-develop.66 (2026-12-24 <span class="time">00:51 UTC</span>)

_commit `09976e3` · changes since 0.0.0-develop.65_
<!-- build:0.0.0-develop.66 revision:09976e36e496ba14f2dc219cf85cd71c10789c8f ts:1798073256 -->

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Workflows: do what the user asks outside the method, but say what differs and what is not backed by OpenG2P sources; never invent facts, steps or commands ([`09976e3`](https://github.com/OpenG2P/g2p-wiki/commit/09976e36e496ba14f2dc219cf85cd71c10789c8f))

<a id="v-0-0-0-develop-65"></a>

## g2p-wiki — develop 0.0.0-develop.65 (2026-12-22 <span class="time">11:55 UTC</span>)

_commit `4529650` · changes since 0.0.0-develop.63_
<!-- build:0.0.0-develop.65 revision:452965045f71d4293432ddd71359ebe059ed2c2b ts:1797940296 -->

### Summary

- Dependency management: added `.github/dependabot.yml` for automated dependency updates.
- Documentation cleanup: removed the outdated advisor program plan file `G2P-ADVISOR-PROGRAM-PLAN.md`.
- Codebase maintenance: 19 lines added and 114 lines removed across various files, improving overall code quality.

### Changes

- Dependabot update. ([`4529650`](https://github.com/OpenG2P/g2p-wiki/commit/452965045f71d4293432ddd71359ebe059ed2c2b))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Remove outdated advisor program plan ([`9d1ebc5`](https://github.com/OpenG2P/g2p-wiki/commit/9d1ebc59958a318215179566dbc45179a55cd574))

<a id="v-0-0-0-develop-63"></a>

## g2p-wiki — develop 0.0.0-develop.63 (2026-12-22 <span class="time">01:26 UTC</span>)

_commit `fc8e809` · changes since the start (showing the latest 20 commits)_
<!-- build:0.0.0-develop.63 revision:fc8e809aa8e9151fe04c10ed0d10afe0bd16ed20 ts:1797902188 -->

### Summary

- **Major:** New MCP workflows introduced, including design-training-program and tutor, enhancing training capabilities with tailored programmes and interactive lessons.
- Enhancements to source synthesis: parallel processing with a bounded worker pool, usage logging, and a non-destructive JSON contradiction scan to improve efficiency and tracking.
- Expanded persona elicitation: added operator taxonomy and a comprehensive gap triage pipeline, alongside a shared GapRecord schema for better feedback and synthesis management.
- CLI improvements: reduced overhead in claude CLI calls, implemented a timeout feature, and disabled auto-update in update.sh for better control during execution.
- Integration updates: GitLab added as a repo source, allowing ingestion from both GitHub and GitLab, and pointing gitbook source to sibling documentation for streamlined access.
- Miscellaneous updates: MPL-2.0 license declared in package metadata, and various cleanups including removal of obsolete files and adjustments to logging and persistence behavior.

### Changes

- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Publish wiki content image for the MCP server through central openg2p-packaging CI; commit raw/ sources so the image can serve them; remove GitLab ingest, superseded backfill scripts and stray __MACOSX/root package files ([`fc8e809`](https://github.com/OpenG2P/g2p-wiki/commit/fc8e809aa8e9151fe04c10ed0d10afe0bd16ed20))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add MCP training workflows: design-training-program (tailored programmes with labs and assessments) and tutor (interactive lessons) ([`e5e41c8`](https://github.com/OpenG2P/g2p-wiki/commit/e5e41c8562b715ab77c7a0d3486e2b0e5f9b9849))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add MCP workflows (requirements-analysis, customise-registry) with public-URL citations; triage collects field gaps; add agent-report and retrieval-struggle gap sources ([`91418e3`](https://github.com/OpenG2P/g2p-wiki/commit/91418e37d310b82cdd40f340de2793a92415c795))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Lean claude CLI calls (37K→&lt;1K overhead/call); usage log (npm run usage) and CLI timeout; incremental entity synthesis; cross refresh pass; non-destructive JSON contradiction scan; drop retired docs anchor; disable CLI auto-update in update.sh; refresh concept pages ([`03fd9f3`](https://github.com/OpenG2P/g2p-wiki/commit/03fd9f305645e63de5e4f581ecf0b3922e3cb758))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add per-call usage log (npm run usage) and CLI timeout; skip unchanged repos in entity synthesis; add cross refresh pass for un-regenerated pages; make contradiction scan JSON and non-destructive; drop retired docs anchor; disable CLI auto-update in update.sh; refresh concept pages ([`5929998`](https://github.com/OpenG2P/g2p-wiki/commit/59299988ae3266ac088a9045e95b27d85c847abf))
- Updated. ([`797745c`](https://github.com/OpenG2P/g2p-wiki/commit/797745cf4362b0c17f9db67848aa1518eb5b4c29))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Point gitbook source at ../openg2p-documentation (sibling checkout) ([`93cd7f0`](https://github.com/OpenG2P/g2p-wiki/commit/93cd7f0562413c7b14415e6e2e12a3cdd0100657))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Declare MPL-2.0 licence in package metadata ([`5cf4c21`](https://github.com/OpenG2P/g2p-wiki/commit/5cf4c210d947450bfe997b2d0dd576ea6307b658))
- [G2P-4268](https://openg2p.atlassian.net/browse/G2P-4268) Add persona cost instrumentation, iteration cap, regression mode, and incremental persistence ([`9b01f7c`](https://github.com/OpenG2P/g2p-wiki/commit/9b01f7c95fdaece246db7d49ea410a364c0200e7))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Parallelise source synthesis with a bounded worker pool (SYNTH_CONCURRENCY, default 4). Pages updated. ([`63e235f`](https://github.com/OpenG2P/g2p-wiki/commit/63e235f9e6b4816ac56fe9369b0a4b6e5aa5fcb2))
- Updated ([`c3a2946`](https://github.com/OpenG2P/g2p-wiki/commit/c3a294613fee2fbe46c32db134b4a93a58ed6b04))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Guard cross synthesis stale-cleanup with a deletion threshold (LLM under-production was wiping established concept pages) ([`a76bf09`](https://github.com/OpenG2P/g2p-wiki/commit/a76bf0971c383f1ff8689b6ce61664b2d9546445))
- Updated. ([`0e25ae3`](https://github.com/OpenG2P/g2p-wiki/commit/0e25ae396668cf0fc9ab1143aa5e828f0edd39ee))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Broaden elicitation to all personas (evaluator/developer/operator taxonomy) + gap triage pipeline ([`2ad015f`](https://github.com/OpenG2P/g2p-wiki/commit/2ad015f9667d18ede3ecef2d52e9b80d63a9d6d1))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add persona-elicitation gap pipeline: operator taxonomy + persona-generate + triage (collect→classify→rollup) ([`e54eb3e`](https://github.com/OpenG2P/g2p-wiki/commit/e54eb3ea03891f4b47c46d0f302830b99d06af7a))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add shared GapRecord schema for the elicit gap pipeline (feedback + persona + taxonomy-scan → source-fix/synthesis-fix/lesson sinks) ([`9bacc36`](https://github.com/OpenG2P/g2p-wiki/commit/9bacc3660d1643f8d5ff2659337b7d403b560660))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Don't persist cross-state on 0-page runs (prevents skip-forever after a failed generation) ([`c9048c7`](https://github.com/OpenG2P/g2p-wiki/commit/c9048c7a8366d8dab77806c69f26fcb4d32239b5))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Exempt append-only log.md from lint frontmatter-completeness check ([`9fb7602`](https://github.com/OpenG2P/g2p-wiki/commit/9fb7602067440ee5668dbc90824796bbfefb9561))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Add GitLab as a repo source (gitlab_repos); ingest:repos now covers GitHub + GitLab ([`42859b4`](https://github.com/OpenG2P/g2p-wiki/commit/42859b4db934eafe0c49c02bf8cad93027a768a6))
- [G2P-4691](https://openg2p.atlassian.net/browse/G2P-4691) Restructuring for specifying sources at one place. ([`d405395`](https://github.com/OpenG2P/g2p-wiki/commit/d405395fbb9af36effbe0292d49dcad7639b4c41))

---

> **What's shown here.** This catalogue lists **every stable release**, plus
> the **latest 20 develop builds** and the **latest 10 release
> candidates** per release line -- candidates are KEPT after their release
> ships, as the audit trail of the release run. Older develop builds and
> release candidates are pruned as they are superseded. Those versions
> still exist in the container and Helm
> registries — they are simply not listed here. This page is generated
> automatically from commit history; do not edit it by hand.
