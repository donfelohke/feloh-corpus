# Master Topic Registry — Operating Model and Enrichment Standard

**Record ID:** FELOH-TOPIC-REGISTRY-OPERATING-MODEL-2026-12-12  
**Version:** 1.0  
**Status:** PROPOSED / REGISTRY GOVERNANCE SPECIFICATION  
**Created:** 12 December 2026  
**Authority:** Subordinate to the [Master Topic Register](MASTER-TOPIC-REGISTER.md), [Master Research Programme Register](MASTER-RESEARCH-PROGRAMME-REGISTER-2026-12-06.md), [FELOH Research & Documentation Programme Master](FELOH-RESEARCH-AND-DOCUMENTATION-PROGRAMME-MASTER-2026-12-06.md), and [Corpus Manifest](corpus-manifest.yml).  
**Machine-readable field contract:** [topic-registry-record-contract.yml](topic-registry-record-contract.yml)  
**Discovery coverage:** [Expanded Cross-Disciplinary Subject Atlas](EXPANDED-CROSS-DISCIPLINARY-SUBJECT-ATLAS-2026-12-12.md) and [expanded-subject-atlas.yml](expanded-subject-atlas.yml).

> ONE AUTHORITATIVE TAXONOMY · MANY DISCOVERY VIEWS · TRACEABLE EVIDENCE

## 1. Purpose

This operating model turns the existing FELOH topic taxonomy into a maintainable registry with consistent record fields, source requirements, document routing, dependencies, cross-references and review controls.

It does not create a new taxonomy or renumber existing records.

## 2. Canonical identity and scope

The current canonical identifiers remain:

| Record class | Canonical range | Count | Authority |
|---|---:|---:|---|
| Research topics | T-01–T-48 | 48 | Master Topic Register v2 |
| Named dossiers | D-49–D-75 | 27 | Master Topic Register v2 |
| Programme domains | I–XII | 12 | Programme Master |
| Practice domains | NAKEBUSEN, WARENA, IKAI, GENJE | 4 | Corpus constitution and practice records |
| Discovery domains | 01–77 | 77 | Subject Atlas; navigation labels only |

The 77 atlas numbers are not topic IDs. They must never be cited as canonical T/D identifiers. The atlas provides many-to-many discovery routes into existing T/D records. The current machine-readable topic register is the source for the 48 topic titles, 27 dossier titles, programme assignments and current lifecycle values; the human-readable index and atlas must be checked against it.

**Authorship is not a practice domain.** FELOH / F3L0H is the authorial identity. The four practice domains remain distinct. **ONLY NAKEBUSEN TRANSACTS.**

## 3. Authority order

When records disagree, apply this order:

1. Corpus constitution and dated, approved decisions for identity, authority and boundaries.
2. Master Research Programme Register and Programme Master for programme ownership, research priorities and methodology.
3. Master Topic Register and its machine-readable companion for canonical T/D identifiers and subject definitions.
4. Specialist repository records for detailed operational, engineering, creative, research or asset facts within their assigned authority.
5. Subject Atlas for discovery, coverage prompts and many-to-many routing; it does not override a canonical T/D definition.
6. Research notes, drafts and conversation-derived leads as unverified inputs until reconciled.

A newer file does not automatically supersede an older authoritative decision. Record explicit supersession and preserve lineage.

## 4. Registry record contract

Every T/D record should progressively carry the following fields. The field contract in the companion YAML is the machine-readable definition.

| Field | Meaning | Rule |
|---|---|---|
| `id` | Stable canonical identifier | Preserve existing T/D IDs; never recycle |
| `title` | Controlled display title | Keep aliases and historical titles separately |
| `record_type` | TOPIC or DOSSIER | Do not mix taxonomy levels |
| `parent_programmes` | One or more I–XII programme domains | Use existing programme IDs |
| `practice_owner` | NAKEBUSEN, WARENA, IKAI, GENJE or null | Use only where a practice has actual responsibility |
| `lifecycle_status` | Operational/research maturity | Use Corpus lifecycle vocabulary |
| `evidence_status` | Quality/state of evidence for defined claims | Use Corpus evidence vocabulary; not a topic-wide truth score |
| `coverage_state` | Mapping/review maturity | Use Atlas coverage vocabulary |
| `canonical_documents` | Exact repository paths and authority role | Never infer paths from titles |
| `source_requirements` | Evidence families needed for the scope | Identify source class and limitations |
| `dependencies` | Prerequisite records or research work | Use stable T/D IDs or explicit external dependency records |
| `cross_references` | Related T/D IDs and atlas headings | Explain relationship; avoid duplicate subjects |
| `owner_repository` | Repository responsible for detailed records | Corpus links; specialist repository owns its detail |
| `review` | Reviewer, date, cadence and review outcome | Unknown until recorded |
| `change_history` | Dated changes and supersession | Preserve provenance |

### 4.1 Three independent status dimensions

Do not collapse these fields:

- **Lifecycle:** preserve the canonical register's current values: LIVE, RESEARCH, PROPOSED, PLANNED, PROTOTYPE, HISTORICAL, DEPRECATED, UNKNOWN and DISPUTED. Do not add or silently substitute values. If the Atlas or a specialist register uses additional values (for example CONCEPT or SUPERSEDED), record an explicit crosswalk rather than changing the canonical register.
- **Evidence:** VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, PROPOSAL.
- **Coverage:** UNASSESSED, DISCOVERED, MAPPED, IN_RESEARCH, REVIEWED, MAINTAINED.

A topic can be RESEARCH while its coverage is MAPPED and a particular claim remains DISPUTED. A LIVE practice can still contain unverified historical or market claims. A registry row is not proof that research is complete.

## 5. Source requirements

Use source classes consistently:

| Class | Source family | Typical use |
|---|---|---|
| P1 | Primary records, original datasets, legislation, standards, source code, artefacts, direct measurements and first-hand testimony | Direct evidence and provenance |
| P2 | Peer-reviewed research, critical editions, scholarly books and systematic reviews | Interpretation and synthesis |
| P3 | Official statistics, public institutions, regulators, intergovernmental bodies and standards organisations | Institutional and population data |
| P4 | Community archives, practitioner records and oral testimony | Situated knowledge, with consent and attribution |
| P5 | Technical/vendor documentation, release notes, product specifications and company disclosures | Version-specific technical/commercial facts; disclose conflicts |
| P6 | Journalism, commentary and secondary media | Current context and leads; corroborate material claims |

A source class is not a truth ranking. Primary records can be partial, interested, mistranslated or misinterpreted. Each material source record should preserve creator, title, date, version, publisher/archive, exact locator, access date, rights, method and limitations.

### Minimum evidence plans by subject family

- **History / archaeology / population:** excavation context, dating method, stratigraphy, peer-reviewed interpretation, datasets, sampling limits, provenance and counterevidence.
- **Language / oral knowledge / heritage:** recorded language form, speaker/community attribution, dialect and context, consent, translation method, variants and limits on publication.
- **Politics / law / institutions:** statutes, treaties, official records, budgets, votes, court decisions, institutional reports and independent corroboration.
- **Economics / markets / finance:** defined units, dates, methodology, population/coverage, source datasets, price basis, uncertainty and comparability.
- **Science / health / beauty:** peer-reviewed evidence, standards, safety data, methods, population and applicability limits; do not turn cultural claims into clinical claims.
- **Software / AI / networks / hardware:** upstream source, exact version, licence, platform, threat model, dependencies, maintenance state, reproducible test evidence and hardware constraints.
- **Creative work / media / performance:** original artefacts, authorship, rights, consent, provenance, production files, context and distribution terms.
- **Enterprise / operations:** approved service catalogue, scope, dated price, operational records and customer-facing terms from the specialist business repository.
- **Identity / terminology:** dated decisions, founder-authored definitions, language evidence and explicit separation of self-description from external linguistic/historical claims.

## 6. Canonical document path rules

A path is canonical only when the file has been inspected and its authority is clear.

Each document link should be represented as:
- repository full name;
- exact path, case-sensitive;
- document role: CANONICAL, SUPPORTING, HISTORICAL, SPECIALIST or ARCHIVE;
- current lifecycle status;
- last inspected commit or review date;
- relationship to the T/D record.

Use the following path states:

- **VERIFIED_PATH** — exact file inspected in the named repository.
- **PATH_REPORTED** — path cited by an existing authoritative document but not independently inspected in this pass.
- **UNMAPPED** — no exact path established.
- **SUPERSEDED_PATH** — historical path retained for lineage, not current authority.

Do not invent a file path, assume a similarly named file is canonical, or duplicate a specialist record inside the Corpus. Where a record is not yet mapped, state UNMAPPED and create a research task.

## 7. Dependencies and cross-references

Dependencies describe a real prerequisite, not merely a related topic. Record the dependency type:

- DEFINITIONS — shared terms or scope must be settled first.
- EVIDENCE — another source or evidence record is required.
- METHOD — method, chronology, measurement or validation prerequisite.
- TECHNICAL — software, hardware, interface or infrastructure prerequisite.
- RIGHTS — consent, licensing, privacy or authority prerequisite.
- GOVERNANCE — decision or ownership prerequisite.

Cross-references are many-to-many. Use a relation label such as SUPPORTS, OVERLAPS, CONTRASTS, IMPLEMENTS, PROVIDES_CONTEXT_FOR or DEPENDS_ON. Explain the link briefly. Do not clone content to make a cross-reference.

## 8. Existing canonical routes and source locations

The first implementation pass must reconcile against these known records before adding anything:

| Record | Current authoritative or discovery path | Role |
|---|---|---|
| T/D register | `docs/MASTER-TOPIC-REGISTER.md` | Canonical human-readable T/D index |
| T/D data | `docs/master-topic-register.yml` | Current machine-readable T/D index |
| Programme master | `docs/FELOH-RESEARCH-AND-DOCUMENTATION-PROGRAMME-MASTER-2026-12-06.md` | Twelve-domain programme architecture |
| Programme register | `docs/MASTER-RESEARCH-PROGRAMME-REGISTER-2026-12-06.md` | Programme status and work routing |
| Taxonomy reconciliation | `docs/MASTER-TAXONOMY-RECONCILIATION-2026-12-06.md` | Historical taxonomy reconciliation |
| Source snapshot | `docs/archive/MASTER-TOPIC-TAXONOMY-SOURCE-2026-12-06.md` | Preserved source taxonomy |
| Subject Atlas | `docs/EXPANDED-CROSS-DISCIPLINARY-SUBJECT-ATLAS-2026-12-12.md` | 77 discovery domains and coverage criteria |
| Atlas data | `docs/expanded-subject-atlas.yml` | Machine-readable 77-domain routing |
| Wave 0 reconciliation | `docs/TOPIC-ATLAS-RECONCILIATION-2026-12-12.md` | Recorded count, programme-map and route-set reconciliation |
| Corpus manifest | `docs/corpus-manifest.yml` | Repository inventory and governance metadata |
| Documentation index | `docs/README.md` | Navigation, not a competing authority |

The Subject Atlas currently routes each of its 77 discovery headings to existing T/D IDs and specifies evidence families, completion criteria, shared entity registers, prioritisation and implementation sequence. Those routes are initial discovery mappings, not a completed topic-by-topic document audit.

Specialist paths must be inspected in their owning repositories. Examples include NAKEBUSEN service and operating records, WARENA technical research, IKAI research protocols, GENJE creative provenance and Gallery asset-rights records. Do not copy their operational content into this registry.

## 9. Enrichment workflow

For each T/D record, complete the following in order:

1. Confirm identifier and title against the canonical register.
2. Confirm parent programme domain(s); do not invent a thirteenth programme.
3. Confirm practice ownership, or explicitly set null.
4. Read the current topic/dossier definition and identify scope boundaries.
5. Search the Corpus and relevant specialist repositories for existing documents.
6. Inspect each candidate file and record exact path, role, status and version.
7. Map relevant Subject Atlas headings and explain the cross-reference.
8. Set coverage state from evidence of work actually completed.
9. Define research questions, source requirements and evidence gaps.
10. Record genuine dependencies and unresolved conflicts.
11. Add reviewer, review date and maintenance cadence when established.
12. Validate links, IDs, controlled values and cross-references before merge.

### Acceptance criteria for a MAPPED record

A record is MAPPED only when it has:
- a bounded definition and exclusions;
- parent programme and practice ownership resolved;
- canonical T/D and atlas routes;
- existing documents searched and exact paths classified;
- source plan and evidence requirements;
- key questions and dependencies;
- known gaps and contradictions;
- rights, privacy, consent and licence considerations where applicable.

### Acceptance criteria for a REVIEWED record

A record is REVIEWED only when the defined scope has been assessed against its source plan, material claims are traceable, counterevidence and limitations are recorded, and an appropriate editorial, scholarly, technical, legal, cultural or operational review is documented.

### Acceptance criteria for a MAINTAINED record

A record is MAINTAINED only when an accountable owner, review interval, change log and preservation route exist. Recurring topics require a dated update cycle. A research topic does not become LIVE merely because it has a maintenance owner.

## 10. Priority and implementation waves

Priority labels apply to work items, not to the value of a discipline or community:

- **P0 — Governance blocker:** authority, provenance, rights, privacy or canonical conflict.
- **P1 — Foundational dependency:** definitions, chronology, source discovery, baseline data or methods used across programmes.
- **P2 — High-value research:** important, answerable question with feasible evidence.
- **P3 — Exploratory:** emerging or speculative lead; preserve as a question.
- **P4 — Maintenance:** periodic refresh, link check, correction or version update.

Implementation order:

1. **Wave 0 — Registry integrity:** reconcile T/D IDs, twelve programme domains, four practices, 77 atlas routes and all known canonical files.
2. **Wave 1 — Foundational evidence:** chronology, geography, language, people, places, events, source and claim provenance.
3. **Wave 2 — Society and institutions:** philosophy, political economy, governance, law, education and human development.
4. **Wave 3 — Science and technology:** mathematics, sciences, computing, AI, networks, infrastructure and security.
5. **Wave 4 — Creative and enterprise practice:** culture, beauty, NAKEBUSEN, IKAI, GENJE, media and creative industries.
6. **Wave 5 — Global comparison and synthesis:** comparative coverage, futures, integrated analysis and publication.

## 11. Known limitations and non-claims

At the Wave 0 reconciliation pass, the canonical machine-readable register contains 48 topics (T-01–T-48), 27 dossiers (D-49–D-75), twelve programme domains and four practice domains. The atlas contains 77 discovery headings. Initial comparison found stale programme-map references in the human-readable register and four topics without atlas routes (T-38, T-39, T-40 and T-42); these are recorded for correction in the Wave 0 reconciliation. The full topic-by-topic exact-path audit, complete per-record dependency graph, evidence assessment for every claim, specialist-repository source audit and recurring owner/cadence assignment are **not yet complete**.

This operating model does not assert:
- that all topics have been researched;
- that every cited or linked document has been independently re-read;
- that all source families are available or sufficient;
- that community consultation or fieldwork has occurred;
- that a system, website, workflow or service has been deployed or validated;
- that every historical or linguistic interpretation is settled.

The next work is record-by-record enrichment and review, not creation of new topic IDs.

## 12. Change control

Any change to canonical identifiers, parent programmes, practice boundaries or dossier identity requires an explicit rationale and traceable decision. New subtopics should normally be represented as scoped child records or atlas coverage notes under an existing T/D record. New canonical IDs require a documented gap analysis and confirmation that no existing record can own the subject.

Preserve archived taxonomies and prior decisions. Do not silently merge, split, rename, renumber or delete records. Keep human-readable and machine-readable views consistent.

**Governing rule: ONE CANONICAL REGISTER · EXACT PATHS · EXPLICIT UNKNOWNS · NO DUPLICATE TAXONOMIES.**
