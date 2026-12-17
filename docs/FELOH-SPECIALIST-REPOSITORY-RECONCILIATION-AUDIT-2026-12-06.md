# Specialist Repository Reconciliation Audit — FELOH Technical & Commercial Import

**Date:** 2026-12-06  
**Status:** AUDIT / DOCUMENTATION — findings from read-only review  
**Scope:** WARENA, IKAI, GENJE, NAKEBUSEN and FELOH Corpus  
**Input:** Two Business Assistant-generated reports dated 2026-12-06, attributed to a partial Meta AI history retrieval.  
**Authority:** Existing specialist repositories and the FELOH Corpus constitution.  
**Change boundary:** This audit does not alter specialist repositories, technical configurations, service offers, public prices, payment settings or websites.

## 1. Executive determination

The imported report is useful as a historical inventory of candidate tools, service ideas, pricing hypotheses and possible workflows. It is not a reliable current-state inventory, deployment record, approved service catalogue or binding architecture.

The specialist repositories already contain more precise authority for the domains in scope. Therefore:

1. Preserve the imported report as provenance-labelled historical material.
2. Do not create a parallel FELOH Technologies business or checkout.
3. Do not bulk-adopt its stack, services, prices, hardware assumptions or claims.
4. Route each technical component to its actual owning practice and assess it against the relevant policy and workload.
5. Keep unverified claims and historical prices out of public copy.
6. Record gaps as evidence work, not as implied implementation.

**Commercial invariant: ONLY NAKEBUSEN TRANSACTS.**

## 2. Repository review and authority map

| Repository | Authority reviewed | Audit result |
|---|---|---|
| [WARENA](https://github.com/donfelohke/WARENA) | README, `docs/STACK-REGISTER.md`, `docs/CAPABILITY-MAP.md`, `docs/TECHNOLOGY-CONSTITUTION-2026-11-17.md`, `docs/architecture.md`, `docs/VALIDATION.md` | Existing architecture, stack maturity and capability boundaries supersede the imported generic stack/service pitch. |
| [IKAI](https://github.com/donfelohke/Ikai) | README, `docs/research-agenda.md`, `docs/privacy-model.md`, `docs/research-evidence-and-release-criteria.md` | Existing research and privacy governance supersede the imported narrow “Ollama edge AI” description. |
| [GENJE](https://github.com/donfelohke/Genje) | README and linked movement/interoperability/livecoding research | Existing creative-practice and provenance distinctions supersede the imported compressed “music and movement tooling” summary. |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | README, `docs/service-catalogue.md`, `docs/digital-service-playbook.md` | Existing service catalogue, price authority, enquiry/acceptance workflow and transaction boundary supersede the imported commercial catalogue. |
| [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) | README, shared architecture, technology/tooling registers and governance records | Shared canon, terminology, provenance and cross-project navigation remain here. |

The review is documentation-level. It does not constitute a full source-code, workflow, dependency, host or deployment audit.

## 3. WARENA — engineering and infrastructure

### Existing authority

- `docs/TECHNOLOGY-CONSTITUTION-2026-11-17.md` defines native-first, libre-first, local-first, inspectable, reproducible and user-controlled computing.
- JavaScript and web technologies are prohibited as WARENA/IKAI application architecture or runtime dependencies. Static publication is a separate category.
- `docs/STACK-REGISTER.md` explicitly separates upstream existence, package availability, installation, prototype, live host and deployment evidence.
- `docs/CAPABILITY-MAP.md` is a capability orientation, not a live service menu. Potential customer engagements must be scoped and transacted through NAKEBUSEN.
- `docs/architecture.md` defines host inventory, environment definition, service/network configuration, validation, operations and evidence.
- `docs/VALIDATION.md` sets minimum evidence for live hosts, backups and network changes.

### Imported inventory disposition

| Imported item | Disposition |
|---|---|
| GNU Guix / RDE / Guile / Emacs | Retain as WARENA research and configuration direction, subject to pinned versions, Guix package evidence, host evidence and workload qualification. Do not infer an installed or deployed stack. |
| Debian / Armbian | Evaluate as workload- and hardware-specific alternatives or compatibility targets; not automatic defaults. Record why a non-Guix choice is fit for purpose. |
| dwl-guile / Window Maker / GNUstep | Keep within the existing desktop architecture and compatibility research. Do not claim a single universal desktop stack. |
| HTMX / Bulma / FastAPI / Flask / Node.js | Do not adopt as WARENA or IKAI application architecture. They conflict with the existing web-technology and JavaScript prohibition. A historical mention does not approve an exception. |
| PostgreSQL / SQLite | Candidate data technologies only. Select by workload, local/offline behaviour, integrity, migration, backup/restore and operational burden. |
| nftables / WireGuard / OPNsense / IPsec | Candidate networking components. Require threat model, topology, hardware, ruleset, configuration and tested recovery evidence. |
| GNUnet / Squid / Unbound / PXE / VLAN / multi-WAN | Research or candidate capabilities; no deployment, savings or coverage claim follows from their listing. Validate legal, operational and hardware constraints. |
| Prometheus / Grafana / WhatsApp alerts | Monitoring candidates. External messaging adds privacy, connectivity and third-party dependency considerations; not a default requirement. |
| Podman / direnv / build and lint tools | Developer-tool candidates; justify per project and pin versions in the relevant environment. |
| Ollama / edge AI / HPC | Workload-specific research. Do not treat hardware compatibility, useful inference performance or privacy as established without benchmarks and data-flow review. |

### Claims requiring correction or evidence

- **“8-second rollback”** is not a generic property of Guix, RDE, Btrfs or Linux. A system-generation switch, filesystem snapshot restore, boot recovery and service recovery are different operations. Any public timing claim requires a named host, exact recovery mechanism, start/end definition, repeated trials, failure cases and measured results.
- **“Ransomware-proof”** is an absolute security claim and must not be used. Describe bounded controls such as immutable or offline backups, least privilege, isolation, tested restore and rollback only when implemented and verified. Rollback does not prevent data exfiltration, credential theft or damage to connected systems.
- **“Works offline”** must name the specific function that remains available, what data is local, what queues, what synchronizes later and what cannot work without connectivity.
- **“Save 70% bundles”** requires a baseline, observation period, cache-hit ratio, traffic accounting, comparable workload and independent calculation.
- **H68K hardware identity** is inconsistent in the imported report (RK3328 in one place; RK3568 elsewhere). Do not quote a chipset, port count or price until the exact board revision, SoC, NIC topology, firmware and supplier quote are confirmed.
- The imported `guix time-machine` line is not itself a rollback command or proof of a timed recovery.
- A Guix package being available does not prove the software is installed, operational, supported on a target or deployed.

### WARENA decision

Use the existing Technology Atlas, Technology & Tooling Execution Register, Stack Register, Constitution and workload-specific research as the sources of technical truth. Do not create a second stack master from the imported list.

## 4. IKAI — reflective and embodied computing research

### Existing authority

IKAI is **RESEARCH / WORK IN PROGRESS**, not a released product. Its founder-directed proposition is **IKAI = NAKEBUSEN + WARENA**. The mirror is an initial research embodiment, not the full project definition.

The existing agenda, privacy model and release criteria already require:
- a defined research question and intended benefit;
- explicit data inventory, processing location, access, persistence, export and deletion;
- consent and withdrawal where participants are involved;
- local processing, data minimisation and short retention by default;
- documented external data flows before any transmission;
- no face identification, biometric identity matching, diagnosis, person scoring, hidden profiling or covert surveillance;
- measured implementation and limitations before public capability claims.

### Imported inventory disposition

Ollama, RK3568/N5105, HP EliteBook, local inference and HPC may be investigated as components of a specific research workload. They are not IKAI's identity, product definition or an approved compute architecture. Selection requires model licence/freedom review, hardware and memory qualification, latency/quality measurements, energy/thermal constraints, data-flow analysis, retention/deletion behaviour and participant-control tests.

### IKAI decision

Do not create an “IKAI AI product” from the imported report. Preserve the wider reflective/embodied research remit and require an experiment record for every proposed implementation.

## 5. GENJE — creative and embodied authorship

### Existing authority

GENJE is the GLORY / EXPRESSION practice: Genge-rooted sound, E-Genge, livecoding, music, movement, choreography, performance and authored expression. WARENA MOVEMENT develops enabling technical and operational systems; GENJE retains cultural, artistic, choreographic and expressive authorship.

The existing documentation distinguishes:
1. human-authored choreography or score;
2. notation transcription and notator;
3. observed performance and context;
4. calibrated sensor measurement and uncertainty;
5. digital skeleton or animation representation;
6. musical/event timeline;
7. researcher interpretation.

Labanotation/Kinetography Laban, Benesh, Motif, C3D, BVH, FBX, OSC and MIDI are not interchangeable. Transformations require adapters, provenance, coordinate/timebase metadata and disclosure of information loss.

### Imported inventory disposition

- SuperCollider and TidalCycles remain candidates within the existing livecoding research and proposed component topology; the report does not prove an integrated rig or live performance system.
- Laban movement analysis and Bartenieff Fundamentals are frameworks requiring accurate attribution and contextual use, not software packages or generic sensor schemas.
- “Movement to code” must not collapse embodied practice into a single sensor stream, score or supposedly neutral motion representation.
- Performance, choreography, notation, recordings and derived datasets require rights, consent, credit and publication review.

### GENJE decision

Do not turn GENJE into a software SKU, technical department or commercial checkout. Continue through its specialist creative-practice, movement-interoperability, provenance and livecoding records.

## 6. NAKEBUSEN — sole enterprise and transaction interface

### Existing authority

The NAKEBUSEN README and `docs/service-catalogue.md` define the current public loc-care offer and prices:

| Service | Approved fixed price |
|---|---:|
| Retouch & Styling | KES 700 |
| Sisterlocs Retie | KES 1,500 |
| Artificial Locs Installation | KES 3,500 |

These prices apply to the listed service scopes. Extra work must be explained and agreed separately. Braiding and nail care remain private on-demand enquiries, not public offers or public prices. Other beauty extras require readiness confirmation. An enquiry is not a booking.

NAKEBUSEN DIGITAL's `docs/digital-service-playbook.md` is explicitly **PROPOSAL**. It defines discovery, permission, scoping, quote, data protection, backup, change, test, recovery, handover and acceptance. It does not establish a price or make every candidate service live.

### Imported commercial catalogue disposition

All imported networking, sysadmin, migration, database, web, POS, school, NGO, WISP, maintenance and bundle prices are **HISTORICAL / UNAPPROVED PROPOSALS**. None should be published or quoted as an approved NAKEBUSEN offer solely because it appears in the imported report.

Before any DIGITAL offer becomes public, require:
- practitioner capability and capacity confirmation;
- exact customer problem, supported environment and scope;
- hardware, software, licensing and third-party cost;
- regulatory and security assessment where applicable;
- documented deliverables, acceptance tests and exclusions;
- price/cost model and owner approval;
- support hours, response commitment and recurring obligations;
- privacy, data-handling, backup, rollback and handover controls;
- an updated authoritative catalogue and publication review.

### Specific high-risk claims and integrations

- **KRA eTIMS:** do not promise offline auto-submission, automatic night submission, compliance or avoidance of fines without authoritative KRA technical/regulatory verification and tested integration evidence. Offline queueing is not equivalent to a compliant fiscal submission.
- **M-Pesa STK / Till / B2C:** the existence of Daraja APIs does not prove an integration, merchant approval, reconciliation, security review or successful transaction flow. Existing NAKEBUSEN payment safeguards remain authoritative.
- **Cyber/school diskless systems:** require site survey, power/network design, server sizing, client hardware compatibility, licensing/content rights, load/failure testing and recovery procedures.
- **Internet cache “savings”:** caching cannot eliminate traffic for uncached, encrypted, dynamic or policy-restricted content. Savings must be measured for the actual workload.
- **GNUnet mesh / WISP / telecom services:** require architecture, coverage, operational model and current Kenyan regulatory/licensing review before any service promise.
- **24-hour response, on-site coverage and monthly support tiers:** require actual capacity, service-level definitions, exclusions and escalation arrangements before advertising.

### NAKEBUSEN decision

Preserve the existing catalogue as sole public commercial authority. Treat the imported catalogue as an idea backlog only. Do not copy its proposed prices, service guarantees, testimonials, M-Pesa automation or separate FELOH Technologies branding into public materials.

## 7. Shared evidence and maturity rules

Apply the existing Corpus vocabulary consistently:

- Evidence: VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, PROPOSAL.
- Maturity: LIVE, PROTOTYPE, RESEARCH, CONCEPT, HISTORICAL, SUPERSEDED, UNKNOWN.

Minimum evidence for a capability claim:
- exact repository and commit/source revision;
- exact component, version and licence;
- hardware/host and environment;
- configuration inputs and dependencies;
- reproducible commands and test conditions;
- expected and actual results;
- failure cases, limitations and recovery;
- dated observation and evidence location.

A source file is not a deployment. A package is not an installation. A build is not runtime validation. A prototype is not a supported service. A service description is not customer acceptance.

## 8. Claim ledger from the imported report

| Claim | Current classification | Evidence required before reuse |
|---|---|---|
| “47+ sites fixed” | UNVERIFIED | Dated, permissioned project register; deduplicated sites; scope and outcome evidence |
| “8-second rollback” | UNVERIFIED / OVERBROAD | Named host, exact operation, repeated timed recovery tests and limitations |
| “70% bundle savings” | UNVERIFIED | Baseline and post-change traffic measurements, workload and period |
| Testimonials about KES 28k savings, 30 PCs and eTIMS fines | TESTIMONY / UNVERIFIED | Original customer, written permission, context and substantiation |
| Router hardware prices/specifications | UNVERIFIED | Exact model/revision, supplier, date, stock and landed cost |
| All service and bundle prices | HISTORICAL / UNAPPROVED | Cost model, scope, capacity, risk, support obligations and owner approval |
| “Ransomware-proof” | REJECT AS ABSOLUTE CLAIM | Replace with precise verified controls; no system is categorically immune |
| “No foreign cloud” | PROPOSAL / CONTEXT-DEPENDENT | Dependency and data-flow inventory, including messaging, APIs, DNS, updates and external services |
| “No licenses” | OVERBROAD | Per-component licence, firmware, content and third-party service review |

## 9. Work programme and ownership

| Priority | Work item | Owner | Gate |
|---|---|---|---|
| P0 | Keep imported prices and claims out of public copy | NAKEBUSEN + Corpus | Immediate |
| P0 | Maintain canonical technology register; do not fork a second stack master | WARENA | Documentation control |
| P1 | Map every imported tool to workload, policy, maturity, owner and evidence | WARENA + Corpus | Technology adoption review |
| P1 | Qualify actual reference hardware and correct H68K/RK3328/RK3568 ambiguity | WARENA | Physical inventory and vendor evidence |
| P1 | Define recovery test protocol and remove unsupported “8-second” guarantee | WARENA | Repeatable measured test |
| P1 | Define DIGITAL pilot candidates and quote gates without publishing prices | NAKEBUSEN + WARENA | Owner-approved pilot scope |
| P1 | Review eTIMS/M-Pesa feasibility and regulatory constraints before proposing integration | NAKEBUSEN | Authoritative source and test evidence |
| P2 | Select one bounded IKAI experiment with data/consent/retention controls | IKAI | Research protocol |
| P2 | Select one GENJE livecoding or movement interoperability pilot | GENJE | Rights, reproducibility and acceptance tests |
| P2 | Reconcile any newly verified results back to the shared Corpus | Corpus | Provenance and source links |

## 10. Repository change decision

This pass is a read-only specialist audit plus a shared Corpus report. The specialist repositories already contain the governing records. No speculative edits are required in WARENA, IKAI, GENJE or NAKEBUSEN merely to repeat their current rules.

If later work identifies a genuine defect, update the owning specialist repository in a separate branch and pull request. Do not edit specialist defaults or merge changes without review.

## 11. Review limitations

- This review used the current repository READMEs and selected authoritative documents named above.
- It did not exhaustively inspect every file, workflow, issue, release, dependency, branch, commit, deployed host or private customer record.
- It does not independently verify the imported chat history or its claims.
- No hardware, benchmark, service delivery, customer testimonial, regulatory approval or live deployment was tested in this pass.

**Conclusion:** The imported report expands the backlog, not the constitution. Keep one shared Corpus, specialist source ownership, explicit evidence boundaries and the sole NAKEBUSEN transaction interface.
