# Topic and Subject Atlas Reconciliation — Wave 0

**Record ID:** FELOH-TOPIC-ATLAS-RECONCILIATION-2026-12-12  
**Date:** 12 December 2026  
**Status:** RESEARCH / DOCUMENTATION CONTROL — WAVE 0 PASS  
**Authority:** [Master Topic Register](MASTER-TOPIC-REGISTER.md), [machine-readable register](master-topic-register.yml), [Master Taxonomy Reconciliation](MASTER-TAXONOMY-RECONCILIATION-2026-12-06.md), and [Corpus Manifest](corpus-manifest.yml).  
**Related standards:** [Registry Operating Model](MASTER-TOPIC-REGISTRY-OPERATING-MODEL-2026-12-12.md) · [Record Contract](topic-registry-record-contract.yml) · [Subject Atlas](EXPANDED-CROSS-DISCIPLINARY-SUBJECT-ATLAS-2026-12-12.md) · [machine-readable atlas](expanded-subject-atlas.yml)

## 1. Scope

Wave 0 checks taxonomy integrity and navigation consistency. It does not constitute a source review, evidence verification, topic-level literature review, or implementation audit.

## 2. Canonical inventory verified against the machine-readable register

| Record class | Verified inventory | Canonical identifiers |
|---|---:|---|
| Research topics | 48 | T-01–T-48 |
| Named dossiers | 27 | D-49–D-75 |
| Programme domains | 12 | I–XII |
| Practice domains | 4 | NAKEBUSEN, WARENA, IKAI, GENJE |
| Subject Atlas headings | 77 | 01–77 (discovery labels only) |

The machine-readable register contains 48 topic entries and 27 dossier entries. The atlas contains 77 domain entries. Atlas identifiers are not canonical topic/dossier IDs.

## 3. Discrepancy A — stale topic IDs in the human-readable programme map

The human-readable Master Topic Register's programme map contained references including T-49, T-50, T-51, T-52, T-53, T-55 and T-58. These are not valid topic IDs in the canonical register. The 48-topic/27-dossier reconciliation explicitly maps the topic range to T-01–T-48 and dossier range to D-49–D-75.

**Correction:** The programme map was regenerated from the `programme` assignments in `master-topic-register.yml`. Its twelve programme rows now reflect the machine-readable topic assignments. Kenya remains a cross-cutting national/regional subject under T-15; practice/technology/enterprise and meta-research groupings remain separately identified rather than being misrepresented as additional programme domains.

No canonical ID was renumbered or created.

## 4. Discrepancy B — four topics had no Subject Atlas route

Initial set comparison found that the Atlas routes covered all 27 dossier IDs but omitted four of the 48 canonical topic IDs:

- T-38 — FELOH authorship and personal identity.
- T-39 — GRACE · GRIT · GLORY.
- T-40 — WARENA brand and institutional identity.
- T-42 — IKAI and GENJE relationships.

**Correction:** Routes were added to existing, relevant Atlas headings; no new Atlas heading was created:

| Topic | Atlas heading(s) | Routing rationale |
|---|---|---|
| T-38 | 62 Communication, rhetoric and public discourse; 73 Technology and society | Authorship, identity and public/digital representation |
| T-39 | 20 Culture, folklore and living heritage; 62 Communication, rhetoric and public discourse | Values language, symbolism and public articulation |
| T-40 | 70 Institutions and organisational systems; 73 Technology and society | Institutional identity and technology ecosystem |
| T-42 | 68 Creative production and cultural industries; 73 Technology and society | Relationship between creative expression and reflective-computing practice |

These are discovery routes, not claims that the Atlas headings fully cover the topics. Topic definitions and practice boundaries remain governed by the canonical register and approved identity decisions.

## 5. Validation performed

- Counted 48 topic entries and 27 dossier entries in the machine-readable register.
- Confirmed the twelve programme domains and four practice domains in the machine-readable register.
- Counted 77 Atlas domain entries.
- Compared the canonical T/D identifier sets with the Atlas route set.
- Confirmed all 27 dossier IDs are routed in the Atlas.
- Identified and corrected the four missing topic routes.
- Regenerated the human-readable programme map from the machine-readable programme assignments.
- Added navigation to the registry operating model and record contract from the corpus documentation index, topic register, machine-readable authority metadata and corpus manifest.

**Validation boundary:** These checks were performed against repository file contents and simple identifier/count comparisons. A YAML parser, formal schema validator, link checker, CI test, and independent editorial review have not yet been run.

## 6. Outstanding work — not implied complete

1. Audit each T/D definition, scope boundary, exclusions and aliases.
2. Search the Corpus and all relevant specialist repositories for existing source documents.
3. Record exact, case-sensitive paths and classify each as CANONICAL, SUPPORTING, HISTORICAL, SPECIALIST or ARCHIVE.
4. Build the per-record source requirements and claim-level evidence links.
5. Establish real dependencies and cross-references, not speculative associations.
6. Record unresolved conflicts, missing evidence, failed searches and rights/consent constraints.
7. Assign accountable reviewers and maintenance cadence only when agreed.
8. Validate YAML syntax, schema constraints, internal links and ID references automatically.

Until those steps are complete, record-level coverage remains UNASSESSED, DISCOVERED or MAPPED only where the work is documented. No record should be marked REVIEWED or MAINTAINED on the strength of this inventory pass.

## 7. Governing result

**48 TOPICS · 27 DOSSIERS · 12 PROGRAMMES · 4 PRACTICES · 77 DISCOVERY HEADINGS**

One canonical taxonomy; no duplicate IDs; all canonical T/D IDs discoverable through the atlas; evidence and document coverage remain separately auditable.
