# FELOH Technology & Systems Atlas

**Atlas ID:** FELOH-TECH-ATLAS-001  
**Version:** 0.2.0  
**Updated:** 24 December 2026  
**Status:** PROPOSED / RESEARCH REGISTER  
**Canonical data:** [`data/technology-atlas.yml`](../data/technology-atlas.yml)  
**Schema:** [`schemas/technology-atlas.schema.json`](../schemas/technology-atlas.schema.json)

## Purpose

A function-first, cross-pursuit register of technologies, systems, tools, frameworks, protocols, standards, hardware and methodologies. It is a discovery and architecture-routing instrument, not a declaration that every entry is adopted, installed, qualified or deployed.

## Authority and ownership

- **FELOH Corpus:** shared taxonomy, identity, cross-pursuit ownership and navigation.
- **WARENA:** systems engineering, operating systems, infrastructure, security, networking and component qualification.
- **IKAI:** reflective computing, spatial interfaces, perception and local inference research.
- **GENJE ZA WARENA:** audiovisual, music, livecoding and embodied/movement practice.
- **NAKEBUSEN:** customer communication, service operations and payments. It remains the sole commercial transaction interface.

Specialist repositories remain authoritative for domain-specific decisions and evidence. The Atlas does not replace WARENA's Stack Register, Technology Constitution or Qualification Matrix, nor the specialist IKAI/GENJE/NAKEBUSEN records.

## Functional taxonomy

1. System foundations and operating environments
2. Hardware, firmware and compute infrastructure
3. Desktop, graphical interfaces and display systems
4. Programming, scripting and application development
5. Compilers, interpreters and build engineering
6. Package management and reproducible environments
7. Development environments and source control
8. Containers, virtualisation and application isolation
9. Filesystems, storage and data integrity
10. Databases, indexing and knowledge systems
11. Networking and distributed communication
12. Security, identity and trust
13. Web, publishing and digital services
14. Automation, orchestration and operations
15. Research and scientific computing
16. Robotics, computer vision and spatial computing
17. Machine learning and local inference
18. Audio engineering, music production and livecoding
19. Audiovisual generation and 3D
20. Movement research, notation and computational choreography
21. Livestreaming, recording and real-time communication
22. Business operations, commerce and payments
23. Documentation, governance and archival standards

## Record semantics

- `adoption_status` describes the relationship to the architecture: reference, candidate, research, exception path, comparison, and so on.
- `maturity` describes demonstrated evidence: concept, research, specified, implemented, built, prototype, qualified, live or deployed.
- `evidence_status` describes the freshness and completeness of upstream evidence.
- Unknown values remain `unknown`; they are not silently filled by inference.
- An upstream release does not establish compatibility with WARENA.
- A successful build does not establish runtime qualification.
- A repository mention does not establish installation or deployment.
- Licence strings are provisional unless the exact upstream component and version were audited; transitive dependencies may have different licences.

## Data contract

Every record has a stable ID, canonical name, primary functional category, optional secondary functions, function statement, pursuit owner(s), technology type, adoption status, maturity, upstream URL, licence, evidence date/status, alternatives and caveats. Version, release date and source-level evidence fields are populated only where checked.

The YAML file is currently encoded as JSON-compatible YAML to keep parsing deterministic across common YAML 1.2 implementations. Validate it against the JSON Schema before accepting bulk changes. The schema supports optional upstream version/release date, evidence source records and secondary functional roles. The data file is the machine-readable source; this document is its human-readable guide.

## Current scope and limitations

This first pass includes 142 unique canonical technology records across 23 functional categories. Secondary functions are represented without duplicating technology identities. It consolidates established WARENA architecture and cross-pursuit tools, but is not yet a complete dependency/SBOM inventory. Some names are technologies or methodologies rather than software packages. Versions, exact licences, maintenance status, Guix package availability and host installation are intentionally left unknown where not revalidated.

Priority enrichment:
1. Validate canonical upstream locations and exact licences for each record.
2. Add version/tag/commit, release date and source-check date separately.
3. Link each record to the specialist repository's canonical document and evidence.
4. Add dependency relationships and workload-specific alternatives.
5. Add qualification test IDs and results only when actual tests exist.
6. Reconcile the Atlas against the WARENA Stack Register, Qualification Matrix, IKAI research protocol, GENJE creative-technology records and NAKEBUSEN operating records.
7. Add CSV export only as a derived view; do not maintain duplicate hand-edited inventories.

## Governance

Changes require a focused pull request, schema validation, duplicate-ID check, owner review and provenance for any changed status. A status promotion to QUALIFIED, LIVE or DEPLOYED must link to the relevant specialist evidence and decision authority.

**AI suggests. The human decides.**
