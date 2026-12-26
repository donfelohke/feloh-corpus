# FELOH Corpus — Documentation and Repository Map

**Status:** Current documentation and repository map · reviewed 2026-12-12  
**Authority:** [FELOH Canonical Research Synthesis](docs/FELOH-CANONICAL-RESEARCH-SYNTHESIS-2026-11-27.md)  
**Rule:** One source of truth per fact · ONE CORPUS · MANY VIEWS · ONE PRACTICE.

## 1. Architecture

FELOH / Don Feloh is the human authorship identity and decision-maker. WARENA is a distinct CAPABILITY practice. There are **four practice domains**:

| Domain | Role | Specialist repository |
|---|---|---|
| NAKEBUSEN | ROOT | [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) |
| IKAI | MIRROR | [Ikai](https://github.com/donfelohke/Ikai) |
| GENJE | EXPRESSION | [Genje](https://github.com/donfelohke/Genje) |
| WARENA | CAPABILITY | [WARENA](https://github.com/donfelohke/WARENA) |

GENJE is a distinct EXPRESSION practice. “GENJE ZA WARENA” denotes creative/technical collaboration, not ownership, subsidiary status or a product relationship. Gallery, website, profile and supporting forks are repository roles, not additional domains.

## 2. Canonical document ownership

- **Documentation entry points:** `docs/README.md` is the concise start page; `docs/REFERENCE-INDEX.md` is the comprehensive research/document inventory.

- **Master identity, domain relationships, constitutional principles:** `docs/FELOH-CANONICAL-RESEARCH-SYNTHESIS-2026-11-27.md` and `docs/README.md`.
- **Technology policy:** `docs/technology-policy-2026-11-17.md`; specialist technical decisions remain in WARENA.
- **Shared terminology and routing:** `docs/glossary.md`, `docs/domain-map.md`.
- **Research programme classification:** `docs/MASTER-TOPIC-REGISTER.md` and programme-specific research documents.
- **Evidence and provenance:** `EVIDENCE-AND-EDITORIAL-STANDARDS.md`, `EVIDENCE-AND-PROVENANCE-METHOD.md`, `docs/source-register.md`.
- **Decision history:** `docs/decision-provenance.md` and dated decision records.
- **Specialist implementation and research:** each domain's own repository.
- **Asset rights and publication approvals:** Gallery.
- **Shared communication and design doctrine:** `docs/FELOH-COMMUNICATION-AND-DESIGN-DOCTRINE-2026-12-27.md`; active public editorial baseline and specialist standards retain their explicitly stated status. The doctrine does not replace specialist facts or implementation records.
- **Public copy, browser behaviour, accessibility and deployment:** website repository.

## 3. Repository register

| Repository | Responsibility | Maturity boundary |
|---|---|---|
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | Shared constitution, governance, evidence and indexes | Documentation source of record |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | ROOT practice, service catalogue, customer operations | Commercial facts must be current and owner-approved |
| [Ikai](https://github.com/donfelohke/Ikai) | MIRROR research, privacy and experiments | Research; no released product claim |
| [Genje](https://github.com/donfelohke/Genje) | EXPRESSION, movement, livecoding and performance | Research / creative practice; no automated capability claim |
| [WARENA](https://github.com/donfelohke/WARENA) | CAPABILITY, systems architecture, stack and runbooks | Research/configuration records; host deployment needs evidence |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset source, provenance, rights and approval | Unapproved assets are not publishable |
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | Public website and release evidence | Website deployment must be verified separately |
| [donfelohke](https://github.com/donfelohke/donfelohke) | Public author profile | Public identity/navigation |
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) | External WARENA compositor reference | External project ownership; reference does not imply integration or deployment |
| [home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | External Guix Home integration project | External project; no ownership or deployment claim |

## 4. Domain facts and precedence

| Fact | Canonical record |
|---|---|
| Four practice domains and identity hierarchy | Master Corpus |
| ONLY NAKEBUSEN TRANSACTS | Master Corpus + NAKEBUSEN operating records |
| Service names, scope and approved public prices | NAKEBUSEN service catalogue |
| Publicly approved payment and location facts | Website Public Facts Register |
| WARENA/IKAI technology constraints | Technology Constitution + WARENA decisions |
| Desktop implementation choices | WARENA desktop architecture and decision records |
| IKAI research status and protocols | IKAI specialist repository |
| GENJE creative and movement research | GENJE specialist repository |
| Asset rights and approval | Gallery asset manifest and workflow |
| Public rendered copy and deployment status | Website repository and verification records |

NAKEBUSEN is a specialist loc-care enterprise, not a general-purpose umbrella or a public DIGITAL marketplace. WARENA is a distinct engineering/infrastructure practice. Current approved Eldoret public prices: Retouch & Styling KES 700; Sisterlocs Retie KES 1,500; Artificial Locs Installation KES 3,500. All are fixed for their listed scopes. Any additional scope must be discussed and agreed directly. Enquiry is not booking. Do not duplicate payment identifiers in the Corpus; no unverified Till or merchant ID may be published.

## 5. Technology policy summary

Native-first, libre-first, local-first. JavaScript and web technologies are prohibited as WARENA/IKAI application/runtime architecture; static publication and documentation are distinct. Desktop research is X11-first: X.Org initial compatibility, XLibre experiment, Gershwin case study, Guile-WM / WM-NG research. Wayland/dwl-guile remains secondary/experimental; Sway is comparison/recovery baseline.

## 6. Research programmes are not practice domains

The [Twelve Research Areas programme](research/PROGRAMME-12-RESEARCH-AREAS-2026-10-30.md) is a source-discovery and work-planning taxonomy. It is not an organizational hierarchy and does not alter the four practice domains.

Before Africa, BLACKS: THE DOCS & DATA, Sages & Knowledge Traditions, Peoples, Lands & Civilisations and programme topic taxonomies belong in research indexes. They do not create new practice domains.

## 7. Evidence and maturity

### #NotYetUhuru research programme

- Index: [docs/not-yet-uhuru/README.md](docs/not-yet-uhuru/README.md)
- Dossier: [RESEARCH-DOSSIER-2026-11-24.md](docs/not-yet-uhuru/RESEARCH-DOSSIER-2026-11-24.md)
- Source register: [SOURCE-REGISTER.md](docs/not-yet-uhuru/SOURCE-REGISTER.md)
- Editorial and visual system: [EDITORIAL-AND-VISUAL-SYSTEM-2026-11-24.md](docs/not-yet-uhuru/EDITORIAL-AND-VISUAL-SYSTEM-2026-11-24.md)
- Status: RESEARCH; not a political party, campaign or endorsement.

Claim labels: VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, PROPOSAL.  
Maturity labels: LIVE, PROTOTYPE, RESEARCH, CONCEPT, HISTORICAL, SUPERSEDED, UNKNOWN.

A repository file is not evidence of a running system. A commit is not a deployment. Mark unknowns rather than infer status.

## 8. Change control

Update shared constitutional records first, then dependent summaries. Preserve historical records with dated supersession notes. Do not duplicate specialist documents. Every implementation claim must identify the exact host/configuration, verification date, test/observation and recovery path where applicable.

## 9. Audit limitations

This map is a routing and ownership register, not a complete line-by-line audit or release certification. On 12 December 2026, the ten-repository portfolio front doors, selected documentation workflows and open-PR state were reviewed. Full recursive file inventories, branch protections, all workflow internals, browser accessibility, deployed state, hardware and physical prototypes still require separate verification. Unverified claims remain UNKNOWN.


## 10. Spatial/XR/AI research records — 2026-11-20

- Canonical infrastructure specification: [WARENA Spatial Computing, Immersive XR & Opt-in Intelligence Architecture](https://github.com/donfelohke/WARENA/blob/main/docs/SPATIAL-COMPUTING-XR-AI-ARCHITECTURE-2026-11-20.md).
- Shared domain boundaries: [Spatial/XR/AI Cross-Project Alignment](docs/SPATIAL-XR-AI-CROSS-PROJECT-ALIGNMENT-2026-11-20.md).
- IKAI participant-facing research: [IKAI spatial-computing research](https://github.com/donfelohke/Ikai/blob/main/docs/IKAI-MIRROR-SPATIAL-RESEARCH-2026-11-14.md).
- GENJE embodied practice: [GENJE embodied spatial interaction research](https://github.com/donfelohke/Genje/blob/main/docs/EMBODIED-SPATIAL-INTERACTION-RESEARCH-2026-11-14.md).

GNU/MAVERIK and DEVA3 are historical research foundations. OpenXR/Monado are evaluation candidates. AI is disabled by default and opt-in. These records do not establish implementation or deployment.


## 11. Network, storage, payments and GNU Hurd research — 2026-11-20

- Canonical network/federation/payment specification: [WARENA Network, Federation and Payment Architecture](https://github.com/donfelohke/WARENA/blob/main/docs/NETWORK-FEDERATION-AND-PAYMENT-ARCHITECTURE-2026-11-20.md).
- Distributed storage comparison: [WARENA Distributed Storage and AFS Comparison](https://github.com/donfelohke/WARENA/blob/main/docs/DISTRIBUTED-STORAGE-AFS-COMPARISON-2026-11-20.md).
- GNU Hurd/Guix current status and Nix comparison: [WARENA GNU Hurd research](https://github.com/donfelohke/WARENA/blob/main/docs/research/gnu-hurd-nix-compatibility-and-cross-build-2026-11.md).
- Consolidated cross-project status: [Research Ecosystem Update — 2026-11-20](docs/RESEARCH-ECOSYSTEM-UPDATE-2026-11-20.md).

GNUnet, Reticulum, Pubstrate, Goblins/OCapN, GNU Taler, Kenyan mobile-money APIs, OpenAFS and alternatives remain research candidates. No production deployment, financial integration or payment automation is implied.


## 12. Before Africa research records — 2026-11-21

- [Before Africa master dossier](docs/before-africa-research-dossier-2026-11-07.md) — conceptual and methodological source of record, with dated population-genetics qualifications.
- [Continental atlas and populations brief](docs/research-briefs/continental-atlas-and-populations-2026-11.md) — regional synthesis and sample-scope safeguards.
- [Before Africa source catalogue](docs/research-briefs/before-africa-source-catalogue-2026-11.md) — annotated primary studies, DOI links, supplementary-data and materials-acquisition guidance.

All remain RESEARCH. A source catalogue is not proof that every item has been read in full or every dataset acquired.


## 13. BLACK HINTERLAND — BEFORE AFRICA (2026-11-22)

- Canonical integrated framework: [BLACK HINTERLAND master dossier](docs/BLACK-HINTERLAND-BEFORE-AFRICA-MASTER-DOSSIER-2026-11-22.md).
- Supporting evidence: [Before Africa source catalogue](docs/research-briefs/before-africa-source-catalogue-2026-11.md), [Continental atlas and populations](docs/research-briefs/continental-atlas-and-populations-2026-11.md), and [UNESCO General History of Africa source note](docs/research-briefs/unesco-general-history-of-africa-2026-11.md).
- Specialist interpretations: WARENA (technology and infrastructure), IKAI (existence and knowledge governance), GENJE (embodied and cultural knowledge), NAKEBUSEN (heritage and representation), Gallery (asset provenance).
- The profile and public website may link to the dossier; neither replaces the Corpus as source of record.
- Supporting compositor/service forks remain technical repositories and are not historical research repositories.

All material remains RESEARCH unless a specific claim or deliverable has its own evidence and maturity record.


## 14. African intellectual history and deep-time evidence — 2 December 2026

- Oruka Sage Philosophy: primary texts, project method, critical debates, gender representation and translation.
- Women and epistemic authority: feminist critique, recognition, archival gaps and situated knowledge.
- Kenyan intellectual traditions: academic philosophy, religious thought, literary and language work, political and ecological reasoning, institutions and canon formation.
- Research method: oral history, consent, translation, attribution, preservation, access and Indigenous data governance.
- Turkana intellectual history: oral memory, pastoral reasoning, ecological knowledge, language, institutions and community-governed research.
- African deep-time population evidence: Takarkori and southern African ancient genomes, with sample limits and strict separation of genetic ancestry from present-day identity.
- Specialist interpretation: IKAI links participant authority and knowledge governance; GENJE links oral/cultural memory to contemporary creative provenance. WARENA is not assigned ownership of this historical research.
- Status: literature synthesis / RESEARCH. No new fieldwork, interviews, community archive, genomic analysis or deployment is claimed.

- Canonical source of record: FELOH Corpus research dossiers under `docs/research/`.

## 8. Technology Atlas and pursuit-to-capability architecture — 2026-12-06

- **Canonical cross-pursuit atlas:** [FELOH Technology Atlas](docs/FELOH-TECHNOLOGY-ATLAS-2026-12-06.md) — pursuit register, capability register, stable IDs, shared capabilities, evidence vocabulary and execution programme.
- **WARENA technical foundation:** [WARENA Capability & Technology Audit](https://github.com/donfelohke/WARENA/blob/main/docs/WARENA-CAPABILITY-AND-TECHNOLOGY-AUDIT-2026-12-06.md) — exact reference-hardware inventory protocol, GNU/Linux/Guix foundation, firmware/kernel/driver, storage, network/security, desktop and operations requirements.

Ownership: FELOH Corpus governs shared pursuit definitions, IDs, provenance and cross-project navigation. WARENA owns technical implementation specifications. NAKEBUSEN, IKAI and GENJE retain their specialist requirements and evidence. This is RESEARCH / NOT EXECUTED; it does not authorize installation, firmware changes, partitioning or deployment.

## Technology and tooling programme · 6 December 2026

- [FELOH Technology & Tooling Execution Register](docs/FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md) — cross-pursuit capability inventory, technology candidates, repository ownership, adoption gates, evidence and priorities.
- [WARENA Desktop and Packaging Candidate Reconciliation](https://github.com/donfelohke/WARENA/blob/main/docs/WARENA-DESKTOP-AND-PACKAGING-CANDIDATE-RECONCILIATION-2026-12-06.md) — Guix/Nonguix/RDE, Nix/NixOS, X.Org/XLibre, Gershwin, Guile-WM, Niri and Noctalia.

## Portfolio technology coordination · 6 December 2026
- [FELOH Technology & Tooling Execution Register](docs/FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md) — shared pursuit/activity/capability/tool method, cross-project technology inventory, ownership boundaries, adoption states and next evidence gates. Specialist repositories retain implementation authority.


## 15. Research and programme additions · 12 December 2026

The following current records extend the research map. Their status is stated in each document; a link or programme entry is not evidence that the work is complete.

### Shared FELOH Corpus
- [Expanded Cross-Disciplinary Subject Atlas](docs/EXPANDED-CROSS-DISCIPLINARY-SUBJECT-ATLAS-2026-12-12.md) — 77-domain discovery and coverage map.
- [WARENA GNU Guix Foundation, Security, Configuration and Extensibility Research](docs/research/WARENA-GUIX-FOUNDATION-SECURITY-CONFIGURATION-EXTENSIBILITY-RESEARCH-2026-12-12.md) — source-backed working research; no host migration or deployment claimed.
- [World & Africa Today — Geopolitics, Diplomacy and Global Africa](docs/WORLD-AFRICA-GEOPOLITICS-AND-GLOBAL-AFRICA-RESEARCH-EXPANSION-2026-12-11.md) — cross-cutting programme expansion, not a verified daily news digest.
- [NAKEBUSEN — Name, Meaning & Turkana Evidence](docs/research-briefs/nakebusen-name-exploration-2026-11.md) — historical and contemporary written attestations; exact morphology, pronunciation and speaker validation remain open.
- [African Economic Sovereignty Comparative Assessment](docs/research/african-economic-sovereignty/AFRICAN-ECONOMIC-SOVEREIGNTY-COMPARATIVE-ASSESSMENT-2026-12-06.md) — comparative research baseline, not a completed continent-wide implementation assessment.
- [The Land Before Kenya — Master Synthesis](docs/THE-LAND-BEFORE-KENYA-MASTER-SYNTHESIS-2026-12-11.md) — living historical research framework; evidence gaps and source validation remain explicit.

### Specialist repositories
- [WARENA Technology Qualification Matrix](https://github.com/donfelohke/WARENA/blob/main/docs/WARENA-TECHNOLOGY-QUALIFICATION-MATRIX-2026-12-06.md) — workload-based qualification and decision support; not an adoption record.
- [WARENA NeXTSTEP, GNUstep, DEVA3, GNU/MAVERIK and Native Spatial Computing Research](https://github.com/donfelohke/WARENA/blob/main/docs/research/WARENA-NEXT-GNUSTEP-DEVA-MAVERIK-DESKTOP-AND-SPATIAL-ARCHITECTURE-RESEARCH-2026-12-03.md) — historical and current architecture research.
- [NAKEBUSEN Brand Foundation Dossier](https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/NAKEBUSEN-BRAND-FOUNDATION-DOSSIER-2026-12-09.md) — business identity, evidence and verification register.
- [NAKEBUSEN Research and Quality Overhaul](https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/NAKEBUSEN-RESEARCH-AND-QUALITY-OVERHAUL-2026-12-12.md) — research and implementation specification; not an operational deployment claim.



## 16. AES Confederation and regional sovereignty research · 12 December 2026

- [AES Confederation, Sovereignty and Regional Integration Research Dossier](docs/AES-CONFEDERATION-RESEARCH-DOSSIER-2026-12-12.md) — legal formation, treaty, ECOWAS/WAEMU relations, security and human security, governance, public finance, minerals, agriculture, energy, trade corridors and external partnerships.
- Related chronology: [Africa’s Emerging Diplomatic Realignment](docs/AFRICA-EMERGING-DIPLOMATIC-REALIGNMENT-WEST-AFRICA-SAHEL-2026-12-11.md).
- Evidence: source IDs SRC-AES-20261212-001–009 and bounded claims CLM-AES-20261212-001–007.
- Status: RESEARCH / INITIAL EVIDENCE SYNTHESIS. Do not infer implementation or overall performance from treaty text, official statements or a single independent assessment.



## 17. Research atlas reconciliation · 21 December 2026

- [Research Atlas Reconciliation Register](docs/research/RESEARCH-ATLAS-RECONCILIATION-2026-12-21.md) — integration map for the Africa justice and sovereignty baseline, Land Before Kenya Volume III, Black International Solidarity, World History and African Heritage, and World Today / Africa Today.
- The integration accounts for every changed path from PRs #176, #154, #153, #148, #145 and #144: 85 source-PR file-path entries are represented in the 57-file integration diff. It retains 37 standalone research records and additively reconciles shared indexes.
- The newer #154 Land Before Kenya evidence refresh is preferred over the overlapping original #143 snapshot.
- Status: MERGED 21 December 2026. Current-head documentation validation and ecosystem link-integrity checks passed. The register audit added 45 source definitions and 28 claim definitions relative to the integration base, with no new duplicate definitions found. All 28 new claim-to-source references resolve. Current-head documentation and ecosystem link-integrity workflows must pass before merge.


## 18. FELOH ecosystem navigation and historical portfolio record · 21 December 2026

- `docs/EVERYTHING_THUS_FAR.md` — current canon and ecosystem navigation.
- `docs/FELOH-EVERYTHING-THUS-FAR-RESEARCH-AND-REPOSITORY-CONSOLIDATION-2026-12-06.md` — dated historical audit snapshot, not current repository/PR inventory.
- `docs/research/african-economic-sovereignty/README.md` and comparative assessment — African economic sovereignty research workstream.
- `research/bibliography/master-bibliography.md` — annotated bibliography, including the Africa justice / sovereignty source tranche.


## 19. Kenya–Africa power, people and sovereignty research · 23 December 2026

- [Kenya & Africa — Power, People and Sovereignty Research Update](docs/KENYA-AFRICA-POWER-PEOPLE-SOVEREIGNTY-RESEARCH-UPDATE-2026-12-23.md) — integrated research layer for Kenya, Raila Odinga / Second Liberation, state operations, public finance, civic power and 2027 electoral administration; Martin Kimani and Sudan; Mahama and Ghana; Traoré and Burkina Faso; AES; regional institutions and external relationships.
- Evidence records: `docs/source-register.md` SRC-POPSOV-20261223-001–014; `docs/claim-register.md` CLM-POPSOV-20261223-001–011.
- Existing specialist dossiers remain authoritative for their subjects. This synthesis adds navigation and bounded evidence; it does not replace the Kenya geopolitical atlas, AES dossier, African economic sovereignty assessment or World & Africa Today programme.
- Status: RESEARCH / INTEGRATED WORKING SYNTHESIS. No final country audit or leader performance verdict is claimed.


## 19. Regional integration and collective sovereignty · 23 December 2026

- [Regional Integration and Collective Sovereignty — Agenda 2063, Jumuiya and CARICOM](docs/research/REGIONAL-INTEGRATION-COLLECTIVE-SOVEREIGNTY-AGENDA-2063-EAC-CARICOM-2026-12-23.md) — D-57 comparative institutional baseline, including AU–REC architecture, EAC/Jumuiya treaty stages, CARICOM/CSME, regional courts, free movement, source register and bounded claim ledger.
- Topic authority: T-03, T-14, T-15, T-16, T-17 and T-36. D-57 remains the existing canonical dossier; no new topic ID, repository or practice domain is created.
- Evidence boundary: official instruments and institutional descriptions establish mandates and stated targets, not outcomes. EAC population figures remain unreconciled; CARICOM Enhanced Cooperation findings are limited to four participating states.


## 20. Africa 2026 — Continental Strategic Review · 24 December 2026

- [Africa 2026 — Continental Strategic Review](docs/world-africa-today/AFRICA-2026-CONTINENTAL-STRATEGIC-REVIEW-2026-12-24.md) — source-led year-end synthesis of continental governance, security, macroeconomics, finance, regional integration, water/climate, AI readiness, health security and East African priorities.
- Evidence records: SRC-AFR-20261224-001–014; CLM-AFR-20261224-001–013 in the shared source and claim registers.
- [Country and Continental Implementation Tracker](docs/world-africa-today/AFRICA-2026-COUNTRY-AND-IMPLEMENTATION-TRACKER.md) — country intake for all 55 AU Member States plus implementation tracking for Agenda 2063, NAFAD, water, AfCFTA, AI, peace/security and health.
- **Evidence boundary:** institutional targets and announcements are not treated as delivered outcomes; IMF and World Bank estimates are not collapsed into one figure; dated health and conflict reporting retains its reporting-period limits.
- Status: INITIAL YEAR-END SYNTHESIS; country audits and implementation tracking remain outstanding.
