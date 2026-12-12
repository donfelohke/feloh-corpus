# Cross-Repository Source Inventory — Wave 1, Phase A

**Record ID:** FELOH-WAVE1-REPOSITORY-INVENTORY-2026-12-12  
**Date:** 12 December 2026  
**Status:** RESEARCH / DISCOVERY — PHASE A COMPLETE  
**Authority:** `docs/corpus-manifest.yml`, `docs/master-topic-register.yml`, and the Master Topic Registry Operating Model.  
**Scope:** Read-only inventory of the ten existing repositories and preliminary ownership/path discovery. This is not a claim that every topic or dossier has been fully mapped or that every listed document has been substantively reviewed.

## 1. Executive result

The authenticated GitHub inventory returned ten repositories under the existing account. Recursive Git tree inspection completed for all ten; none of the returned trees was marked truncated.

| Repository | Tree entries | Documentation-like files* | Primary role in the corpus |
|---|---:|---:|---|
| `feloh-corpus` | 234 | 201 | Canonical taxonomy, evidence standards, cross-domain research and programme governance |
| `donfelohke.github.io` | 129 | 111 | Public website, public copy, web implementation and website research |
| `WARENA` | 107 | 100 | Engineering, infrastructure, computing research and technical qualification |
| `Ikai` | 93 | 71 | Reflective-computing research, mirror systems, interaction and privacy boundaries |
| `NAKEBUSEN` | 55 | 51 | Specialist loc-care enterprise, service operations, customer and market research |
| `Genje` | 50 | 45 | Creative authorship, movement, sound, performance and content/experience research |
| `dwl-guile` | 45 | 13 | GNU Guile/dwl implementation and source-level engineering |
| `home-service-dwl-guile` | 31 | 11 | Guix Home service/configuration integration for dwl-guile |
| `Gallery` | 26 | 22 | Creative asset provenance, curation, rights, consent and publication governance |
| `donfelohke` | 16 | 13 | Public authorship and personal identity reference |

\* Counts include Markdown, Org, YAML, JSON, XML and similar text/document formats, including configuration and workflow files. They are inventory counts, not counts of research papers or independently reviewed documents.

## 2. Repository ownership rules

1. `feloh-corpus` remains the sole authority for the shared research taxonomy, canonical T/D identifiers, cross-domain programme register, evidence method and corpus-wide source/claim relationships.
2. Specialist repositories own their specialist technical, commercial, reflective-computing or creative detail. The Corpus should link to those records, not copy them into parallel master documents.
3. `Gallery` owns asset-level provenance and publication-control records; it does not become a general research taxonomy.
4. `donfelohke.github.io` is the public web implementation. It is not the authority for research claims or private operational records.
5. `dwl-guile` and `home-service-dwl-guile` remain separate technical implementation and integration repositories.
6. No new repository is proposed. No production, public-site, commercial-service or specialist-repository changes were made in this phase.

## 3. Verified discovery paths

The following paths were returned by recursive Git tree inspection. A path's presence proves discoverability, not the truth of its contents. Where marked **content inspected**, the file itself was fetched and read during this phase.

### Corpus authority and methods
- `docs/master-topic-register.yml` — canonical machine-readable topic/dossier inventory (**content inspected**).
- `docs/MASTER-TOPIC-REGISTER.md` — human-readable topic register (**content inspected**).
- `docs/FELOH-DOCUMENTATION-REGISTER-2026-12-03.md` — existing documentation register (path discovered; content review remains to be completed).
- `EVIDENCE-AND-PROVENANCE-METHOD.md` — evidence and provenance method (path discovered; content review remains to be completed).
- `EVIDENCE-AND-EDITORIAL-STANDARDS.md` — editorial/evidence standard (path discovered; content review remains to be completed).
- `docs/MASTER-RESEARCH-PROGRAMME-REGISTER-2026-12-06.md` — programme-level research register (path discovered; content review remains to be completed).
- `docs/EXPANDED-CROSS-DISCIPLINARY-SUBJECT-ATLAS-2026-12-12.md` — subject discovery atlas.
- `docs/AFRICAN-TECHNOLOGY-SOVEREIGNTY-AND-INDUSTRIAL-CAPACITY-PROGRAMME-2026-12-12.md` — technology sovereignty programme.
- `docs/AES-CONFEDERATION-RESEARCH-DOSSIER-2026-12-12.md` — AES/confederation research dossier.
- `docs/BEAUTY-MOVEMENT-ECOSYSTEM-ARCHITECTURE-2026-12-02.md` — beauty/movement cross-domain architecture.

### WARENA — engineering and infrastructure
- `docs/knowledge-base-index.md`
- `docs/CAPABILITY-MAP.md`
- `docs/EVIDENCE-STATUS.md`
- `docs/FEASIBILITY-INDEX.md`
- `docs/ELITEBOOK-835-G8-SOVEREIGN-WORKSTATION.md`
- `docs/IKAI-MIRROR-COMPUTE-ARCHITECTURE-2026-11-14.md`
- `docs/GENJE-CREATIVE-TECHNOLOGY-REFERENCE-ARCHITECTURE-2026-11-30.md`
- `docs/KENYA-TELECOMMUNICATIONS-LICENSING-AND-COMMUNITY-NETWORK-RESEARCH-2026-11-29.md`

### IKAI — reflective computing
- `docs/knowledge-base-index.md`
- `docs/IKAI-REFLECTIVE-COMPUTING-MASTER-DOSSIER-2026-11-21.md`
- `docs/IKAI-MIRROR-TECHNOLOGY-AND-SCHOLARLY-RESEARCH-2026-11-18.md`
- `docs/IKAI-MIRROR-M1-ENGINEERING-VALIDATION-2026-11-18.md`
- `docs/IKAI-REFLECTIVE-SURFACES-WATER-MIRRORS-AND-PORTAL-METAPHORS-2026-12-12.md` (**content inspected**)
- `docs/research-evidence-and-release-criteria.md`
- `docs/privacy-model.md`

### GENJE — creative practice and production
- `docs/knowledge-base-index.md`
- `docs/GENJE-BEAUTY-CONTENT-AND-EXPERIENCE-PROGRAMME-2026-12-12.md` (**content inspected**)
- `docs/GENJE-SOURCE-REGISTER-AND-WORK-RECORD-TEMPLATES-2026-11-21.md`
- `docs/GENJE-MOVEMENT-NOTATION-AND-INTEROPERABILITY-VALIDATION-2026-11-24.md`
- `docs/creative-practice-and-provenance.md`
- `docs/performance-record.md`

### NAKEBUSEN — commercial and loc-care operations
- `docs/knowledge-base-index.md`
- `docs/BRAND-PLATFORM-AND-MESSAGING-2026-12-12.md` (**content inspected**)
- `docs/NAKEBUSEN-RESEARCH-AND-QUALITY-OVERHAUL-2026-12-12.md`
- `docs/NAKEBUSEN-LOC-CARE-EXPERIENCE-AND-HYBRID-ACCESS-RESEARCH-2026-12-12.md`
- `docs/ELDORET-LOC-CARE-CUSTOMER-AND-UNIT-ECONOMICS-RESEARCH-2026-12-02.md`
- `docs/ELDORET-LOC-CARE-OPERATIONS-AND-REGULATORY-VERIFICATION-2026-11-24.md`
- `docs/LOCALITY-LANGUAGE-AND-MARKET-INTELLIGENCE-2026-12-09.md`

### Asset governance, public identity and web
- Gallery: `ASSET-MANIFEST.md`, `ASSET-APPROVAL-WORKFLOW.md`, `CURATION-QUEUE.md`, `docs/CURATION-POLICY.md`, `docs/UPLOAD-ARCHIVE-REGISTER-2026-11-24.md`.
- Public identity: `donfelohke/FELOH-CANONICAL-IDENTITY-2026-11-27.md`, `donfelohke/PORTFOLIO-IDENTITY-2026-10-31.md`.
- Website: `donfelohke.github.io/NAKEBUSEN-MASTER-IMPLEMENTATION-BRIEF.md`, `docs/BRAND-CANON.md`, `docs/BRAND-RESEARCH-VALIDATION.md`, `docs/ARCHITECTURE.md`, `docs/CONTENT-GOVERNANCE.md`, `docs/BEAUTY-TECH-RESEARCH.md`.
- Technical implementations: `dwl-guile/README.md`, `dwl-guile/guix.scm`, `dwl-guile/Makefile`, `home-service-dwl-guile/README.md`, `home-service-dwl-guile/MAINTENANCE-PLAN-2026-11-21.org`.

## 4. Preliminary topic ownership map

This is a routing proposal based on repository purpose and discovered paths. It is not a final 48-topic/27-dossier path map.

| Canonical subject area | Primary owner repository | Cross-repository support |
|---|---|---|
| T-01–T-21: history, heritage, philosophy, politics, society, land and development | `feloh-corpus` | Specialist source records where present; no single specialist repo presumed authoritative |
| T-22–T-27: digital sovereignty, WARENA, software, AI/ML, networks, hardware | `WARENA` | `feloh-corpus` for programme/evidence synthesis; `dwl-guile` and `home-service-dwl-guile` for implementation evidence |
| T-28 and D-70: IKAI / reflective computing | `Ikai` | `WARENA` for compute/optics integration; `feloh-corpus` for cross-domain synthesis |
| T-29–T-32, D-69, D-71, D-72: GENJE, movement, sound and creative economies | `Genje` | `Gallery` for assets/rights; `WARENA` for technical systems; `feloh-corpus` for research synthesis |
| T-34, T-35, T-41: NAKEBUSEN loc care, customer experience and brand | `NAKEBUSEN` | `feloh-corpus` for shared methodology; website repository for public implementation only |
| T-33, T-36–T-48: enterprise, governance, identity and research/documentation systems | Shared Corpus authority; route by actual subject | Relevant specialist repository only where it owns the implementation or operational record |
| D-62–D-67, D-73: technology sovereignty and technical systems | `WARENA` | `feloh-corpus`; implementation repositories as applicable |
| D-68: Industry Intelligence Atlas | `feloh-corpus` pending owner decision | Specialist repositories supply sector-specific evidence |
| D-74, D-75: research programme and repository audit | `feloh-corpus` | All ten repositories are evidence inputs to D-75 |

**Important:** Topic ranges above are broad routing groups. A T/D record may cite multiple repositories. The corpus remains the shared authority for IDs, source IDs, claim IDs, conflicts and cross-domain dependencies.

## 5. Evidence and documentation controls to apply in Phase B

- Preserve the Corpus evidence labels: VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY and PROPOSAL.
- Keep evidence status separate from lifecycle status and document-path status.
- Assign a stable source ID to each distinct source; do not treat a bibliography entry as proof of every claim in a document.
- Assign claim IDs at the smallest useful factual unit. Connect each claim to exact source locations (page, section, table, dataset field, commit, code line or timestamp).
- Record source author/issuer, title, publication date, version, URL or repository path, access date, source class, method, geographic/time scope, rights and limitations.
- Preserve contradictory sources and competing interpretations in a conflict register; do not flatten them into a single narrative.
- Distinguish original/primary material, scholarly analysis, official statistics, community knowledge, vendor documentation and journalism.
- Oral and community knowledge requires provenance, consent, attribution and access controls. Do not expose restricted knowledge merely to make a registry appear complete.
- Exact paths are case-sensitive. Record the inspected commit when a path has been substantively reviewed.
- Do not mark a topic REVIEWED or MAINTAINED merely because a candidate file exists.

## 6. Findings and gaps

1. The ten-repository architecture is coherent enough to support the current corpus; no new repository is justified by this inventory.
2. Several specialist repositories already contain dedicated knowledge indexes, evidence/quality documents, source templates and research protocols. Phase B must inspect these before creating shared equivalents.
3. The Corpus already contains an evidence/provenance method, editorial standards, a documentation register and a master programme register. Their actual rules must be reconciled before any replacement or duplicate registry is proposed.
4. Cross-repository identity/alignment files are numerous. They should be treated as historical or alignment records unless the governing manifest designates them as current authority.
5. Some recently created research documents are discoverable and some have been read, but their individual claims have not yet been source-verified by this inventory.
6. The current GitHub repository inventory does not establish source quality, correctness, completeness, rights status or operational deployment.

## 7. Validation performed and limitations

- Listed all ten repositories accessible under the account.
- Retrieved recursive Git trees for all ten default branches.
- All ten tree responses reported `truncated: false`.
- Counted total tree entries and documentation-like text/configuration files.
- Identified candidate paths in each specialist repository.
- Fetched and inspected the canonical machine-readable topic register, human-readable topic register, the NAKEBUSEN brand platform, the IKAI reflective-surfaces dossier and the GENJE beauty content/experience programme.
- Created this inventory on a new branch from the current `main`.

Not performed in this phase: full contents review of every candidate file; complete record-level path mapping for all 48 topics and 27 dossiers; source-to-claim verification; YAML parsing/schema validation; automated link checks; formal dependency graph; independent review; assignment of human owners or review cadence.

## 8. Next phase — Wave 1B

1. Inspect the existing documentation register, programme register, evidence method and editorial standards in full.
2. Inspect each specialist repository's knowledge index, research protocol, source register and quality/assurance files.
3. Extract candidate canonical/supporting/historical/specialist paths without copying documents.
4. Map all 48 T records and 27 D records to exact paths, using `UNMAPPED` where no verified path exists.
5. Reconcile existing source registers and source IDs before creating any new source inventory.
6. Define a claim-level evidence table and contradiction/conflict register, reusing current structures where suitable.
7. Build dependencies only where a documented prerequisite exists.
8. Add automated YAML, identifier, path and internal-link checks after the data model is reconciled.

**Wave 1A result:** TEN REPOSITORIES INVENTORIED · OWNERSHIP BOUNDARIES PROPOSED · EXISTING EVIDENCE SYSTEMS IDENTIFIED · FULL RECORD-LEVEL MAPPING STILL OPEN.
