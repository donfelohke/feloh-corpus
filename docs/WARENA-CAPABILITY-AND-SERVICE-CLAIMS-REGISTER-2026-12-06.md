# WARENA Capability & Service Claims Register — 6 December 2026

**Status:** RESEARCH / CLAIMS TRIAGE  
**Purpose:** Convert the imported technical-services catalogue into evidence-gated capability and claims records  
**Authority:** WARENA for engineering; FELOH Corpus for shared evidence/provenance; founder approval for strategic/public claims  
**Related:** [Imported report](FELOH-TECHNICAL-AND-COMMERCIAL-CHAT-IMPORT-2026-12-06.md) · [Import Reconciliation](FELOH-CHAT-IMPORT-RECONCILIATION-2026-12-06.md) · [Technology Atlas](FELOH-TECHNOLOGY-ATLAS-2026-12-06.md) · [Technology & Tooling Execution Register](FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md)

## 1. Purpose and boundary

The imported report proposes a broad catalogue of systems, networking, software and support services. This register does not approve that catalogue for sale.

**Current governing commercial boundary: ONLY NAKEBUSEN TRANSACTS.** WARENA is technical capability and engineering infrastructure, not an independent checkout or transaction-bearing practice. The entries below are research candidates and potential internal capability work packages only.

A future commercial proposal must first pass a separate founder decision, specialist capability review, legal and regulatory review, cost model, operational support plan and customer-protection review.

## 2. Status vocabulary

- **RESEARCH:** problem, standards, alternatives or feasibility are being examined.
- **PROPOSED:** a candidate scope or offer has been described but not approved.
- **PROTOTYPE:** a working artefact exists; acceptance and deployment remain separate.
- **IMPLEMENTED:** installed/configured in a defined environment with evidence.
- **VERIFIED:** repeatable tests and acceptance evidence support the bounded claim.
- **DEPLOYED:** accepted in a named environment with dated operational evidence.
- **UNKNOWN:** evidence is insufficient to determine status.
- **REJECTED WORDING:** claim is too absolute or misleading and must be replaced.

Evidence labels are separate: VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, PROPOSAL.

## 3. Capability workstream register

| Workstream | Imported scope | Initial disposition | Minimum evidence gate |
|---|---|---|---|
| Network engineering | Router setup, VLANs, QoS, multi-WAN failover, captive portal, WISP billing | PROPOSED / RESEARCH | Exact hardware and ISP topology; threat model; throughput/latency; failover and recovery tests; support plan |
| VPN and site connectivity | WireGuard, IPsec, remote access, site-to-site | RESEARCH | Key lifecycle, identity/access model, routing/firewall design, endpoint inventory, outage and revocation tests |
| Distributed/mesh networking | GNUnet and multi-site mesh concepts | RESEARCH | Use-case fit, peer discovery, trust model, NAT traversal, bandwidth, maintainability and interoperability tests |
| Offline caching | Squid, Unbound and local cache | RESEARCH | Workload/cacheability study, TLS/content limitations, privacy, storage policy and measured before/after usage |
| GNU/Linux deployment | Guix System, RDE, Debian, Armbian | RESEARCH / candidate choices | Hardware compatibility, firmware, service supervision, security updates, reproducible build and recovery tests |
| Desktop migration | Windows-to-Linux, Window Maker, GNUstep, Wayland/X11 | RESEARCH | Application/peripheral compatibility, accessibility, user acceptance, maintenance and support matrix |
| Diskless computing | PXE, shared images, 20–30 client concepts | PROPOSED | Server sizing, network boot reliability, concurrent workload, power, image updates, local data policy, failure-domain and restore tests |
| Backup and disaster recovery | Btrfs, Restic, rclone, PostgreSQL PITR | RESEARCH | RPO/RTO, encryption/key recovery, off-device/off-site copies, restore drills, integrity checks and documented exclusions |
| Database services | PostgreSQL HA/PITR, SQLite offline-first synchronisation | RESEARCH | Data model, conflict resolution, replication semantics, backup/restore, concurrency, integrity and application-level acceptance |
| Web and application engineering | HTMX, FastAPI, Flask, Nginx, Qt, static sites | RESEARCH | Fit-for-purpose architecture, threat model, accessibility, load tests, dependency maintenance, data export and exit plan |
| POS and regulatory integration | Offline POS, M-Pesa, KRA eTIMS | RESEARCH / HIGH REGULATORY GATE | Current KRA specifications, authorised integration route, merchant ownership, tax/accounting validation, reconciliation and failure handling |
| Monitoring and operations | Prometheus, Grafana, alerts | RESEARCH | Actionable service-level indicators, alert routing, retention, access control, false-positive tuning and incident runbooks |
| Local inference and automation | Ollama, n8n, code-review tools | RESEARCH | Hardware fit, model/tool licences, data boundaries, prompt/data security, reproducibility, cost and human oversight |
| Creative technology | SuperCollider, TidalCycles, movement analysis | GENJE SPECIALIST ROUTING | GENJE-owned research, performer consent, cultural rights, latency/reproducibility and publication approval |

## 4. Claims ledger

| ID | Imported claim | Status | What would make it defensible |
|---|---|---|---|
| WC-001 | 47+ sites served/fixed in Rift Valley | UNVERIFIED | Dated site register, unique-site counting method, project scope, customer acceptance and disclosure consent |
| WC-002 | Rollback in 8 seconds | UNVERIFIED | Precisely define rollback target and operation; baseline hardware/software; repeatable timed tests; percentile/range; logs; failure cases |
| WC-003 | 70% bundle savings | UNVERIFIED | Metered baseline and post-installation data under comparable traffic, duration, user count, cache-hit ratio and exclusions |
| WC-004 | Ransomware-proof Linux | REJECTED WORDING | Replace with threat-specific controls and tested recovery claims; explicitly state residual risks |
| WC-005 | “No virus” / “Linux that never dies” | REJECTED WORDING | Remove absolutes; document patching, least privilege, isolation, detection, backup and recovery controls |
| WC-006 | 30 PCs / one server, diskless | UNVERIFIED | Actual deployment record, topology, hardware list, concurrency tests, boot storm results and acceptance |
| WC-007 | No HDD to steal | CONDITIONAL | Describe only absence of local fixed disks in a defined client configuration; disclose server/network/backup risks |
| WC-008 | POS stores sales offline and submits eTIMS later | UNVERIFIED / REGULATORY REVIEW | Current KRA requirements, queue semantics, retry/idempotency, audit trail, reconciliation and authorised testing |
| WC-009 | eTIMS fines stopped | UNVERIFIED | Customer-authorised evidence and a defensible causal link; do not imply regulatory guarantee |
| WC-010 | KES 28,000 saved on Windows licences | UNVERIFIED | Licence invoices/baseline, actual migration cost, period and customer permission |
| WC-011 | “Works in Turkana with no internet” | UNVERIFIED / SCOPE REQUIRED | Define which functions remain available, offline data boundaries, dependencies and synchronisation behaviour |
| WC-012 | “No foreign cloud” | PROPOSAL / SCOPE REQUIRED | Inventory all dependencies, telemetry, hosted APIs, DNS, certificates, package sources, messaging and update infrastructure |
| WC-013 | “Client owns code, config and data” | PROPOSAL / CONTRACT REQUIRED | Ownership/licence schedule, third-party exceptions, source delivery, credentials, export, backup and exit clauses |

## 5. Historical price proposals — archive only

All amounts below were copied from the imported assistant-generated report. They are not approved quotations, validated cost estimates or public prices. They must not be represented as current offers.

### 5.1 Network and infrastructure proposals

| Proposed item | Historical amount (KES) |
|---|---:|
| H68K / N5105 router setup | From 12,000 |
| Multi-WAN failover | 15,000 |
| VLAN and office segmentation | 12,000 |
| M-Pesa hotspot/captive portal | 18,000 + 2,500/month |
| WireGuard/IPsec site-to-site | 10,000/site |
| GNUnet mesh for three sites | 25,000 |
| WISP billing setup | 60,000 |

### 5.2 System administration and migration proposals

| Proposed item | Historical amount (KES) |
|---|---:|
| GNU Guix / RDE installation | 15,000 |
| Debian hardening | 8,000 |
| Diskless lab, 30 PCs / one server | 85,000 |
| Squid + Unbound cache | 15,000 |
| Encrypted backup / DR | 10,000 + 3,500/month |
| Monitoring and alerts | 10,000 + 5,000/month |
| Windows-to-Linux migration | 2,500/PC |
| Office/school migration | 65,000–165,000 |
| LibreOffice training | 1,500/user |

### 5.3 Database, web and application proposals

| Proposed item | Historical amount (KES) |
|---|---:|
| PostgreSQL HA/PITR | 18,000 |
| SQLite offline-first sync | 12,000 |
| Automated encrypted backup | 8,000 |
| Custom web application | From 35,000 |
| E-commerce with M-Pesa STK | 45,000 |
| Nginx reverse proxy + TLS | 8,000 |
| Forgejo self-hosted Git | 12,000 |
| Offline-first Android app | From 65,000 |
| Offline POS + M-Pesa + eTIMS | 40,000 + 3,500/month |
| Offline school management | 85,000 |
| Church/SACCO media cache | 55,000 |

### 5.4 Bundles, support and freelance proposals

| Proposed item | Historical amount (KES) |
|---|---:|
| Cyber Sovereign bundle | 42,000 + 4,500/month |
| School Lab bundle | 165,000–250,000 + 12,000/month |
| SME Sovereign bundle | 140,000 + 9,500/month |
| NGO branch, three sites | 65,000 |
| Bronze maintenance | 850/month |
| Silver maintenance | 4,500/month |
| Gold maintenance | 9,500–15,000/month |
| Junior support | 1,200/hour |
| Standard support | 2,500/hour |
| Emergency support | 6,000/hour |
| Upwork/Fiverr target | USD 150–800 per gig |

**Pricing caveats:** the source contains inconsistent amounts across its one-off and bundle sections, undefined hardware inclusion, unclear tax treatment, ambiguous response-time commitments, and recurring costs without a full cost model. The source's “20 Silver retainers = KES 90,000/month” is arithmetic, not a validated revenue forecast. Its WISP profit claim is not supported by a unit-economics model.

## 6. Pre-offer engineering and business gates

No candidate service should be quoted or published until the relevant gates are complete.

### A. Problem and scope
- Define customer, site, users, business process and failure mode.
- Record site survey, constraints, dependencies and exclusions.
- Define measurable acceptance criteria and handover deliverables.

### B. Architecture and security
- Produce topology, data-flow and trust-boundary diagrams.
- Threat-model remote access, credentials, customer data and supply chain.
- Define least privilege, patching, secrets, encryption, logging and incident response.
- Document third-party components, licences, hosted services and support lifetimes.

### C. Reliability and offline behaviour
- Define what must work offline and for how long.
- Define queues, conflict resolution, retries, idempotency and reconciliation.
- Test power loss, network loss, disk failure, server failure and restore.
- State RPO/RTO only after timed restore drills.

### D. Cost and delivery
- Verify exact hardware model, availability and procurement cost.
- Include installation labour, travel, connectivity, power, spares, taxes and contingency.
- Model recurring support, monitoring, backups, software updates and replacement.
- Define warranty, response windows, exclusions and escalation.

### E. Acceptance and customer rights
- Provide source/configuration and documentation as agreed.
- Hand over credentials securely; do not embed secrets in repositories.
- Demonstrate backup restoration and data export.
- Document customer ownership, third-party licence conditions and exit assistance.
- Obtain signed acceptance and permission for any public case study or testimonial.

## 7. Priority order for internal research

This is a proposed sequence for engineering diligence, not a commercial launch plan:

1. **Foundational workstation and system reproducibility:** exact hardware inventory, Guix/RDE configuration, build provenance, recovery semantics and tested restore.
2. **Backup and disaster recovery:** encryption, independent copies, key recovery, RPO/RTO and repeatable restore drills.
3. **Network fundamentals:** firewall, segmentation, WireGuard, DNS, monitoring and failure testing.
4. **Offline application/data architecture:** SQLite/PostgreSQL boundaries, sync conflicts, queue semantics and data export.
5. **Diskless lab feasibility:** server sizing, PXE reliability, concurrency, power and failure domains.
6. **Caching economics:** local traffic measurement and transparent savings calculation.
7. **Regulated integrations:** current KRA and M-Pesa requirements, only after the operational and legal path is verified.
8. **Advanced mesh and local AI:** only where a real use case justifies additional complexity.

## 8. Review and update rules

- Keep this register as a dated claims snapshot; append evidence and status changes with source links.
- Never upgrade a claim because it appears in several assistant-generated summaries.
- Preserve unsuccessful tests and contrary evidence.
- Separate engineering validation from legal/regulatory approval and commercial authorisation.
- A verified capability still does not create an independent WARENA transaction channel.
