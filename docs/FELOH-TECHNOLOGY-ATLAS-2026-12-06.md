# FELOH Technology Atlas — Pursuit, Capability and Tool Architecture

**Document ID:** FELOH-TECH-ATLAS-2026-12-06  
**Edition:** Working Edition 1 · Foundation tranche  
**Status:** RESEARCH ARCHITECTURE / NOT AN IMPLEMENTATION CLAIM  
**Authority:** FELOH Corpus for shared pursuit definitions, domain boundaries, evidence and provenance; specialist repositories for technical implementation.  
**Principle:** The pursuits determine the tools; the tools do not determine the pursuits.

## 1. Purpose

The Technology Atlas translates the actual work of the FELOH practice into a traceable technology architecture. It does not turn every named identity, cultural practice or research theme into a software project.

It distinguishes:

- **Pursuit:** the practice or undertaking.
- **Activity:** work performed within the pursuit.
- **Capability:** a functional or non-functional ability required.
- **Tool:** an existing system, standard, device, framework or service that may provide the capability.
- **Adoption decision:** whether the tool belongs in shared infrastructure, a specialist environment, a research track, or nowhere.
- **Evidence:** source, version, licence, package/build/host/test status, provenance and known limitations.

## 2. Constitutional domain map

| Authority / practice | Responsibility | Canonical repository |
|---|---|---|
| FELOH | Human authorship, research, knowledge, documentation and governance | [feloh-corpus](https://github.com/donfelohke/feloh-corpus) |
| WARENA | Engineering, computing and infrastructure | [WARENA](https://github.com/donfelohke/WARENA) |
| NAKEBUSEN | Commercial enterprise and the only transaction point | [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) |
| IKAI | Reflective, embodied and spatial-computing research | [Ikai](https://github.com/donfelohke/Ikai) |
| GENJE ZA WARENA | Creative, cultural, audiovisual and embodied practice | [Genje](https://github.com/donfelohke/Genje) |

FELOH is not an additional practice domain or a second commercial unit. WARENA enables. GENJE embodies. IKAI investigates reflective interaction. NAKEBUSEN transacts. Each practice retains its own specialist tools, evidence and boundaries.

## 3. Pursuit register

| ID | Pursuit | Scope | Canonical owner | Atlas state |
|---|---|---|---|---|
| P-WAR-001 | WARENA — Engineering and infrastructure | Systems, operating systems, hardware, networks, reproducibility, security and operations | WARENA | Stage A–B foundation audit underway |
| P-NAK-001 | NAKEBUSEN — Commercial enterprise | Loc-care services, customer relations, scheduling, finance, payments and business continuity | NAKEBUSEN | Working pursuit specification; no new business platform authorized |
| P-IKA-001 | IKAI — Reflective computing | Reflective interfaces, embodied HCI, spatial interaction, local sensing and research ethics | IKAI | Working research specification; no biometric authority |
| P-GEN-001 | GENJE ZA WARENA — Creative and embodied practice | Music, livecoding, sound, movement, choreography, audiovisuals and cultural production | GENJE | Working specialist environment specification |
| P-FEL-001 | FELOH — Research and authorship | Scholarship, history, archaeology, linguistics, philosophy, political economy, documentation and archives | FELOH Corpus | Research architecture and evidence method |

## 4. Register model and stable identifiers

Every record must have a stable ID and a canonical owner. Initial record families:

- `ACT-WAR-###` — activity.
- `CAP-WAR-###` — capability.
- `TOOL-WAR-###` — tool or technology.
- `ALT-WAR-###` — alternative.
- `ARCH-WAR-###` — architecture decision.
- `DEP-WAR-###` — dependency.
- `EXP-WAR-###` — experiment.
- `DEC-WAR-###` — adoption decision.
- `RSK-WAR-###` — risk.
- `SRC-WAR-###` — source/provenance record.

Equivalent prefixes apply to NAK, IKA, GEN and FEL. Shared cross-pursuit records use `CAP-SHR`, `TOOL-SHR`, `ARCH-SHR`, `EXP-SHR`, `DEC-SHR` and `RSK-SHR`.

An ID is never recycled. If a record is superseded, preserve the old record and link its successor.

## 5. Capability classification

Every capability must be classified as one or more of:

- **Functional:** what the system must do.
- **Non-functional:** performance, reliability, accessibility, security, privacy, maintainability, interoperability, energy use or offline behaviour.
- **Operational:** deployment, monitoring, backup, restore, update, incident response and retirement.
- **Governance:** authority, consent, rights, provenance, retention and human approval.

A tool is not justified by a name or popularity. It must map to a specific capability and acceptance test.

## 6. Shared capability register — initial framework

| ID | Shared capability | Required outcomes | Pursuits |
|---|---|---|---|
| CAP-SHR-001 | Identity and access | Least privilege, authentication, recovery, access review | All |
| CAP-SHR-002 | Data governance | Classification, consent, retention, deletion and portability | All |
| CAP-SHR-003 | Version control | Change history, review, branches and reproducible references | All |
| CAP-SHR-004 | Reproducibility | Declared inputs, pinned sources, build records and verification | WAR, IKA, GEN, FEL |
| CAP-SHR-005 | Security | Threat modelling, encryption, patching, vulnerability response | All |
| CAP-SHR-006 | Backup and recovery | Independent copies, integrity checks and verified restore | All |
| CAP-SHR-007 | Synchronisation | Conflict-aware transfer and explicit offline behaviour | WAR, IKA, GEN, FEL |
| CAP-SHR-008 | Provenance | Creator, source, date, transformation, licence and permissions | All |
| CAP-SHR-009 | Documentation | Operating procedures, decisions, architecture and evidence | All |
| CAP-SHR-010 | Publishing | Accessible, portable and maintainable outputs | NAK, GEN, FEL |
| CAP-SHR-011 | Testing and quality | Functional, performance, accessibility and security acceptance | All |
| CAP-SHR-012 | Archival preservation | Checksums, metadata, durable formats and migration planning | GEN, FEL, NAK |

The shared register describes requirements, not a mandate to use one application or database for every pursuit.

## 7. WARENA foundation tranche

The first detailed specialist audit is [WARENA Capability & Technology Audit — Reference Workstation and GNU/Linux Foundation](https://github.com/donfelohke/WARENA/blob/main/docs/WARENA-CAPABILITY-AND-TECHNOLOGY-AUDIT-2026-12-06.md).

Its first reference platform is HP EliteBook 835 G8 / AMD Ryzen 5 PRO 5650U. Exact SKU, RAM, NVMe, wireless device, BIOS/UEFI, battery and host state remain unknown until read-only inventory. The audit begins with identification and recovery readiness, not installation.

Current WARENA foundation direction:
- GNU Guix System as reference foundation; Gate A not executed.
- Guix Home + RDE as configuration research layer.
- GNU Shepherd for system service supervision.
- Separate Linux-Libre and conventional Linux/firmware qualification profiles.
- Kernel amdgpu + Mesa as the expected Cezanne graphics path, subject to hardware verification.
- X11-first desktop policy: X.Org compatibility baseline; XLibre experiment; Gershwin and Guile-WM/WM-NG research tracks.
- Wayland secondary/experimental; dwl-guile research, Sway comparator/recovery.
- Nix/NixOS comparison only; no migration approved.
- Niri + Noctalia retained as historical comparator, not current default.
- Btrfs research candidate plus independent backup and verified restore.

No host installation, firmware update, partition change, service activation or deployment is authorized by this Atlas.

## 8. Specialist pursuit architecture — initial boundaries

### NAKEBUSEN

Keep business technology proportionate to the actual operation:
- existing static HTML/CSS public site and Git;
- direct enquiry/contact channels;
- lightweight calendar and appointment confirmation workflow;
- structured spreadsheet for bookkeeping and cash reconciliation;
- M-PESA transaction records and reconciliation;
- minimal access-controlled customer records;
- encrypted backup and tested continuity procedure.

Do not introduce a full ERP, complex CRM, customer-tracking platform, custom mobile application or payment gateway without a demonstrated requirement. Enquiry is not booking; payment is not confirmed until reconciled against the actual transaction record. Preserve the approved service scope and prices in NAKEBUSEN's own canonical records.

### IKAI

Research reflective and embodied interaction through:
- optical/display design and calibration;
- local sensor and device interfaces;
- native rendering and input;
- OpenCV or scikit-image for bounded image-processing experiments;
- pose/motion estimation only when necessary and purpose-limited;
- local state and user-controlled retention;
- latency, accuracy, accessibility and fail-safe testing.

IKAI is not a biometric authority. No face identification, emotion inference, beauty scoring, covert profiling or default continuous recording. A tracking pipeline is not automatically a person-identification system.

### GENJE ZA WARENA

Build a specialist creative environment around actual workflows:
- SuperCollider, TidalCycles and/or Strudel for algorithmic music, subject to the JavaScript prohibition for WARENA/IKAI application/runtime architecture; Strudel's browser/JavaScript implementation is not an approved WARENA/IKAI system dependency and requires separate GENJE policy review.
- Ardour for multitrack recording and production; Audacity for simpler editing.
- Pure Data / Csound as synthesis alternatives.
- Hydra and browser-dependent visual systems require policy review; prefer native visual systems such as Processing/openFrameworks or a native graphics path where compatible with project policy.
- Blender for 3D and animation.
- Video annotation and Laban-informed movement analysis, with Laban treated as a framework, not a software product.
- MIDI/OSC, audio routing, timing, rights and project-file preservation.

GENJE's creative practice is not reducible to its workstation or software.

### FELOH research and authorship

Use a source-critical research environment:
- Zotero/JabRef for bibliographic control;
- Org/Markdown and Git for notes, dossiers and change history;
- Pandoc for document conversion;
- QGIS/GRASS for spatial research;
- DuckDB/SQLite and Python/R/Julia for bounded analysis;
- CLDF-compatible language data where suitable;
- BagIt/checksums and archival metadata for preservation.

Keep primary sources, secondary scholarship, reference works, interpretations, hypotheses, testimony and disputed claims distinct. Preserve provenance and the reasoning chain rather than flattening all materials into one bibliography.

## 9. Shared-tool discipline

Version control, synchronisation, replication, backup, archival preservation and provenance are distinct capabilities. A single tool rarely provides all six adequately.

Likewise:
- identity is not access control;
- encryption is not backup;
- a checksum is not completeness;
- a package definition is not a build;
- a build is not a runtime test;
- a runtime test is not an operational service;
- a snapshot is not an independent recovery copy;
- a model response is not an authorization.

## 10. Adoption status vocabulary

Use the following controlled terms:
- RETAINED — existing or established choice.
- ADOPTED — approved for a bounded workload.
- CONDITIONAL — only when a stated requirement is present.
- PROPOSED — recommended but not yet validated.
- RESEARCH — investigation or comparison.
- PROTOTYPE — runnable implementation with recorded scope.
- DEFERRED — not currently required.
- REJECTED — explicitly declined with rationale.
- UNKNOWN — insufficient evidence.

Record installation, verification and operation as separate fields. A technology may be ADOPTED as a policy choice while its host installation remains UNKNOWN.

## 11. Execution programme

| Stage | Work | Output |
|---|---|---|
| A | Pursuit inventory | Domain, activities, subfields and boundaries |
| B | Capability inventory | Functional and non-functional requirements |
| C | Tool discovery and comparison | Evidence-backed tool and alternative records |
| D | Architecture | Shared foundation and specialist environments |
| E | Experiments and verification | Test plans, logs, failures and measured results |
| F | Adoption and maintenance | Decisions, upgrade, backup and retirement records |

### Priority sequence

1. WARENA hardware, firmware, GNU/Linux and recovery foundation.
2. FELOH research, knowledge and archival systems.
3. WARENA toolchain, networking, security and reproducibility.
4. GENJE audio, movement, visual and performance technology.
5. IKAI sensors, optics, computer vision and spatial interaction.
6. NAKEBUSEN proportionate business operations and digital systems.
7. Cross-pursuit integration and maintenance.

## 12. Provenance and change control

- FELOH Corpus owns this Atlas, shared IDs, domain boundaries and cross-pursuit governance.
- WARENA owns detailed operating-system, hardware, networking, security and infrastructure specifications.
- NAKEBUSEN, IKAI and GENJE own their specialist requirements and implementation evidence.
- Public website and profile are views, not technical sources of truth.
- Every material claim must cite an upstream source or identify itself as owner-provided, inferred, proposed or unknown.
- Preserve historical decision records; supersede with dated notices rather than silently rewriting history.

**Next tranche:** complete the read-only EliteBook inventory, then advance WARENA networking, identity, firmware lifecycle, software supply-chain security and disaster-recovery capabilities from research questions into testable requirements.
