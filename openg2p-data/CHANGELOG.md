# openg2p-data

_Published automatically._

**Repository:** [github.com/OpenG2P/openg2p-data](https://github.com/OpenG2P/openg2p-data)

| Version | Published (UTC) | Type | Notes |
| --- | --- | --- | --- |
| [`1.0.0`](#v-1-0-0) | 2026-12-13 <span class="time">01:25</span> | release |  |

# Releases

<a id="v-1-0-0"></a>

## openg2p-data 1.0.0 — 2026-12-13 <span class="time">01:25 UTC</span>

<!-- build:1.0.0 revision:61ae3f3f766421bd88719e1d213b9edea494cd2a ts:1797041773 -->

_commit `61ae3f3` · first release_

### Release notes

OpenG2P Data 1.0.0 (Agri Stack 1.0.0)

First tagged release of the reference data: country packs with geography, lists and sample data, including the Livestock Registry lists and sample animals.

### Summary

- **Major:** Enhanced data integrity: updated seeding process for Kamuntu, ensuring consistency across registries and validating sample data against defined attributes.
- New features: introduced library-mode workflow for version history, added JSON files for currency and financial services, and expanded ETH agriculture domain with new crop-season code lists and detailed crop data.
- Data validation improvements: implemented checks in validate_pack.py for sample agents, vets, and attributes, ensuring compliance with updated standards and correcting inconsistencies in demographic data.
- Standardization efforts: improved naming conventions in agriculture domain JSON files for crops and livestock, and removed whitespace in national IDs for cleaner data representation.
- Completed ETH pack: integrated comprehensive code lists and sample individuals, aligning with real geographical data and ensuring internal consistency across records.

### Changes

- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Version history: library-mode workflow on tags, publishing each release to the OpenG2P versions catalogue ([`61ae3f3`](https://github.com/OpenG2P/openg2p-data/commit/61ae3f3f766421bd88719e1d213b9edea494cd2a))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) ETH sample animals (samples/animals.json), one file for the Livestock Registry's animals and the Farmer Registry's herds; validate_pack checks owners, codes, numbering and dams ([`a6b4235`](https://github.com/OpenG2P/openg2p-data/commit/a6b423599fa7b538d3b10e552b2d80443a3f24b9))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Livestock Registry lists (LIVESTOCK_SEX, _ACQUISITION, _VACCINE, _DISEASE, _TREATMENT, _BUYER_TYPE, _DEATH_CAUSE, _VET_CADRE, _VET_EMPLOYER) in the ETH and XKM agriculture domains; ETH sample vets; validate_pack.py checks sample vets ([`642f7a1`](https://github.com/OpenG2P/openg2p-data/commit/642f7a1c70ef8264cd3130d320bc8a64e61cdcca))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Agents Registry lists (AGENT_*) in the ETH and XKM agriculture domains, ETH sample agents (24 Development Agents), validate_pack.py checks sample agents ([`302ac29`](https://github.com/OpenG2P/openg2p-data/commit/302ac29c91c87b32ceb80d6da1e04043cbc82d92))
- Add new JSON files for currency, financial address types, financial service providers, and ID types ([`9f7cfe7`](https://github.com/OpenG2P/openg2p-data/commit/9f7cfe7d4b695f866db915766640492edee1642e))
- [G2P-5944](https://openg2p.atlassian.net/browse/G2P-5944) Add IFSC directory JSON files for multiple banks in XKM pack ([`f9ae193`](https://github.com/OpenG2P/openg2p-data/commit/f9ae1937ef7eef7d8641c8b7c26e3dde8a6bd779))
- Standardize display names in agriculture domain JSON files for crops, livestock breeds, means of acquisition, and water sources to use proper capitalization. ([`24840a4`](https://github.com/OpenG2P/openg2p-data/commit/24840a4b19087f7f3107a5e8ac697ea53e522206))
- [G2P-5813](https://openg2p.atlassian.net/browse/G2P-5813) Update seeding process to enhance data consistency and integrity for Kamuntu ([`ab23601`](https://github.com/OpenG2P/openg2p-data/commit/ab23601470a2357f899d816b331de7cc97f9a526))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) ETH pack: CONSENT_PURPOSE and SUBJECT_ID_TYPE code lists (partner access policy dropdowns) ([`03033a0`](https://github.com/OpenG2P/openg2p-data/commit/03033a06c003dee2ce161c7ca4472df474697911))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) roles.json: docs link to MDS Country Packs (semantic roles) ([`c4aafbd`](https://github.com/OpenG2P/openg2p-data/commit/c4aafbdb413fab3f46797b48ec32ab0e2d091d6f))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) ETH agriculture: CROP_CATEGORY (MoA categories + Other); CROP_COMMODITY aligned to the MoA crop list (121 crops, Amharic labels, category and scientific_name; CROP_WHEAT retired for CROP_BREAD_WHEAT and CROP_DURUM_WHEAT); SEED_VARIETY linked to its crop with MoA release details; validate_pack checks typed attributes and references ([`458996d`](https://github.com/OpenG2P/openg2p-data/commit/458996d0b9f20718785b4035c11c20e84493e494))
- [G2P-5776](https://openg2p.atlassian.net/browse/G2P-5776) seeding has been updated ([`e043ffc`](https://github.com/OpenG2P/openg2p-data/commit/e043ffcce4fd433d529c50f8b8822b2fc1d031d6))
- [G2P-5719](https://openg2p.atlassian.net/browse/G2P-5719) Add crop-season code lists to the ETH agriculture domain; Meher/Belg/Irrigation seasons; more crops; validate domain lists ([`746bb57`](https://github.com/OpenG2P/openg2p-data/commit/746bb5746e6b065b4eb5dcbefb6ad713ba66f8e6))
- Whitespaces removed in national id. ([`cc305c7`](https://github.com/OpenG2P/openg2p-data/commit/cc305c7cd5136847f3f593c930adec49a4041cf6))
- [G2P-5554](https://openg2p.atlassian.net/browse/G2P-5554) Give sample individuals a full birth date instead of only a year. Every registry loader was fabricating one — all of them 1 January — so each country's sample people shared a birthday and any chart binned by month showed a single spike; the day and month are derived from the individual's id so a regenerated pack is byte-identical, and the validator now fails a birth_date that disagrees with its own birth_year or age. ([`87fb64b`](https://github.com/OpenG2P/openg2p-data/commit/87fb64b0a468f0345f896efbc5982d30357ce5f1))
- [G2P-4804](https://openg2p.atlassian.net/browse/G2P-4804) Reassign the demography fixture's geography to real Kamuntu pack chains. Its wards and villages were invented independently of the pack, so a record's place did not exist and could not resolve to an id — the records loaded fine and simply never appeared on a map. Coordinates now sit inside the assigned village's own boundary, and geo.csv is regenerated as a projection of the same pack so the legacy loader stays coherent with it. ([`fda5590`](https://github.com/OpenG2P/openg2p-data/commit/fda5590e77836ef935c780edf4d8e12041165d52))
- git add -A &amp;&amp; git commit -m '[G2P-4804](https://openg2p.atlassian.net/browse/G2P-4804) Split addresses from geography in country packs. The P-code already resolves the whole administrative chain, so address.json declares only what is written below the lowest level — kebele and house number for Ethiopia — plus whether the country uses postal codes or street names at all. Drops the flat "Tahtay Adiyabo, North Western, Tigray" strings from the samples: derivable from geo_pcode, and the copy that rots when a woreda is renamed. Samples gain address_parts and a point inside their own woreda. Validator gains seven checks, including one that fails when a sample coordinates and its P-code disagree about where it is.' ([`0211486`](https://github.com/OpenG2P/openg2p-data/commit/0211486755dc014d00c9e1b95bcf5aead94d76fe))
- [G2P-4804](https://openg2p.atlassian.net/browse/G2P-4804) Complete the ETH pack: 34 code lists, the agriculture domain subtree (crops and livestock vary by domain as well as country), and 21 sample people in 6 households on real Tigray woredas, following Ethiopian given-name/father's-name convention. validate_pack.py now checks samples are placeable, coded from the pack's own lists, and internally consistent — each check verified by breaking it. ([`bcad7ae`](https://github.com/OpenG2P/openg2p-data/commit/bcad7aeec207f9a04e0f9993b5dd0596ab6e9d20))
- [G2P-4804](https://openg2p.atlassian.net/browse/G2P-4804) Complete the ETH pack's code lists — 34 lists from NSR's 31 enums plus gender, marital status and education level, which existed only as UI arrays. All eight roles in roles.json are held. Enums taken as authoritative over the UI arrays, which offer OTHER for relationship_to_head (rejected by the API) and omit SELF entirely, and disagree with themselves on gender OTHER/OTHERS. ([`5767354`](https://github.com/OpenG2P/openg2p-data/commit/5767354a847bae19bcf3cae0b84ad694e4386ab1))
- [G2P-4804](https://openg2p.atlassian.net/browse/G2P-4804) Make the role vocabulary data (packs/roles.json) rather than a markdown table that validate_pack.py duplicated as a dict — two copies of one contract is the drift this exists to prevent. Prose folded into the design note; ROLES.md removed. ([`09e7fee`](https://github.com/OpenG2P/openg2p-data/commit/09e7feed7b29beb669c0842d3e37d56c16e22710))

---

> **What's shown here.** This is a **library**, consumed directly by git
> reference (a branch, tag, or commit) — there is no image or chart. Each
> **tagged version** is listed in full; each tracked **branch** shows its
> current state and its **last 5 commits**. Pin a **tag** (or a commit)
> for a fixed version, or a **branch** to track the latest. This page is
> generated automatically from commit history; do not edit it by hand.
