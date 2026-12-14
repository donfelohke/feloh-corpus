# Initial Claim Register — Source-Page Facts

**Status:** INITIAL EXTRACTION / BOUNDED CLAIMS.  
**Reviewed:** 2026-10-26.  
**Scope:** These records capture a small number of claims visible on official project/standards/statistics landing pages. They do not constitute full-document review or a comprehensive literature review. Re-check the source before using a claim in a public-facing decision.

## CLM-0001 — Definition of a reproducible build

- **Claim:** The Reproducible Builds project defines a reproducible build in terms of the same source code, build environment, and instructions allowing another party to recreate bit-for-bit identical copies of the specified artefacts.
- **Source:** [Reproducible Builds — Definition](https://reproducible-builds.org/docs/definition/)
- **Source type:** Project technical documentation.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** This records the definition, not evidence that any WARENA build is reproducible. A project claim still needs a named artefact, pinned inputs, and independent output comparison.
- **Next check:** Apply the definition to one explicitly scoped build and record source revision, environment, instructions, artefact hash, and independent rebuild result.

## CLM-0002 — WCAG 2.2 publication status

- **Claim:** W3C identifies WCAG 2.2 as a W3C Recommendation dated 12 December 2024.
- **Source:** [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- **Source type:** Standards publication.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** Publication status does not establish that the NAKEBUSEN website or any other page conforms to WCAG. Conformance requires criterion-level evaluation of the relevant content and interactions.
- **Next check:** Choose a target conformance level and document keyboard, focus, contrast, responsive, and assistive-technology testing for the deployed site.

## CLM-0003 — NIST SSDF publication metadata

- **Claim:** NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1, is a recommendation framework for mitigating software vulnerability risk; the NIST publication page lists its publication date as February 2022.
- **Source:** [NIST SP 800-218 final publication](https://csrc.nist.gov/pubs/sp/800/218/final)
- **Source type:** Government technical publication.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** This does not prove that any repository follows SSDF or is secure. The framework must be mapped to project scope, and current revisions should be checked before formal adoption.
- **Next check:** Select applicable practices and link each to a real workflow, repository control, test, or documented gap.

## CLM-0004 — OWASP ASVS release metadata

- **Claim:** The OWASP ASVS project page lists version 5.0.0 as a stable release published on 30 May 2025.
- **Source:** [OWASP Application Security Verification Standard](https://asvs.owasp.org/)
- **Source type:** Community-maintained security verification standard.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** Version metadata is not an assessment of any application. Requirements must be selected and tested in the relevant threat model.
- **Next check:** Pin the version and map relevant requirements to the public site or any future application before claiming a security review.

## CLM-0005 — Kenya Economic Survey 2026: headline real GDP growth

- **Claim:** The KNBS 2026 Economic Survey landing page reports that Kenya's real GDP grew by 4.6% in 2025, compared with 4.7% in 2024.
- **Source:** [KNBS — 2026 Economic Survey](https://www.knbs.or.ke/reports/2026-economic-survey/)
- **Source type:** Official national statistical publication landing page.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL; TABLE-LEVEL REVIEW PENDING.
- **Scope/limits:** This is a national headline statistic, not a measure of the local beauty-services or small digital-services market in Eldoret or Lodwar. It must not be used as a proxy for local demand or TAM.
- **Next check:** Inspect the relevant report/table for definitions and revisions; seek local, sector-specific data and label any market-size assumptions separately.

## CLM-0006 — Kenya data-protection law exists as a statutory framework

- **Claim:** The Office of the Data Protection Commissioner lists the Data Protection Act, 2019, and related regulations among Kenya's data-protection legal instruments.
- **Source:** [ODPC — Data Protection Laws in Kenya](https://www.odpc.go.ke/data-protection-laws-kenya/)
- **Source type:** Official regulator index.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** The index is not a complete legal analysis. It does not by itself determine which duties apply to a specific operation, nor does it establish compliance.
- **Next check:** Review current legal texts and relevant regulations before making a compliance decision; document the actual data flow and purpose.

## CLM-0007 — IKAI's current documented agenda is a set of research questions

- **Claim:** The current IKAI research agenda labels its questions as candidate questions rather than completed research findings.
- **Source:** [IKAI research agenda](https://github.com/donfelohke/Ikai/blob/main/docs/research-agenda.md)
- **Source type:** First-party project documentation.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENT.
- **Scope/limits:** A repository's own statement is evidence of declared project status, not independent validation of its privacy or technical properties.
- **Next check:** Link any future claim about a prototype or experiment to a specific commit, protocol, observed test, and limitation record.

## CLM-0008 — Project documentation is not independent implementation evidence

- **Claim:** A README or proposed runbook establishes what a project documents or intends, but cannot alone establish that a capability has been deployed, tested, or independently reproduced.
- **Sources:** [WARENA architecture](https://github.com/donfelohke/WARENA/blob/main/docs/architecture.md); [Reproducible Builds definition](https://reproducible-builds.org/docs/definition/)
- **Source type:** Methodological rule derived from the corpus's evidence policy and reproducible-build definition.
- **Editorial status:** INTERPRETATION / GOVERNANCE RULE.
- **Rationale:** The first source describes an evidence discipline; the second defines a specific reproducibility test. The conclusion is a rule for how the corpus should evaluate claims, not a quotation from either source.
- **Scope/limits:** Different claims require different evidence. A file existence check, build, deployment, and recovery test establish different things.
- **Next check:** Apply a claim-specific evidence checklist in each specialist repository.

## Editorial rules for this register

- “Verified at source-page level” means the stated metadata or wording was visible on the cited page during this screening pass; it does not mean the full underlying document was read.
- Use the exact source version and date when a source is versioned or legally consequential.
- Keep source claims separate from local observations and recommendations.
- If a source changes, re-check the record and update the review date.
- Do not convert a source-page fact into an unsupported local-market, product-performance, legal-compliance, or implementation claim.


## CLM-0009 — Omarchy v4.5.0 release and project-reported activity
- **Claim:** Omarchy v4.5.0 was published on 2026-11-05. Its release notes report more than 740 merged pull requests from more than 180 contributors in twelve weeks, a traditional desktop mode alongside tiling, Apple Silicon support and 50 interface languages.
- **Source:** [Omarchy v4.5.0 release](https://github.com/omacom/omarchy/releases/tag/v4.5.0)
- **Source type:** Official software release and project-authored notes.
- **Editorial status:** VERIFIED (release metadata and release-note wording); PROJECT-REPORTED (activity metrics).
- **Scope/limits:** These metrics do not establish active users, retention, reliability, financial sustainability or a stable contributor base.
- **Next check:** Review subsequent releases and contributor/maintenance patterns over time; do not treat download or star counts as retained users.

## CLM-0010 — Omarchy Quattro consolidated desktop-shell functions
- **Claim:** Omarchy v4.0.0 describes a Quickshell-based shell consolidating multiple desktop-shell functions that were previously separate components.
- **Source:** [Omarchy v4.0.0 release](https://github.com/omacom/omarchy/releases/tag/v4.0.0)
- **Source type:** Official software release and project-authored architecture description.
- **Editorial status:** VERIFIED AS PROJECT-DOCUMENTED ARCHITECTURE.
- **Scope/limits:** The release description is not an independent benchmark of performance, fault isolation, security or maintainability.
- **Next check:** Inspect source and issue history before drawing implementation-level conclusions.

## CLM-0011 — Omaxian is an X11/XLibre and i3 port of the Omarchy shell
- **Claim:** Omaxian's official repository describes a Debian-family port using X11/XLibre and i3; the latest release endpoint checked returned v1.2.2, published 2026-11-16.
- **Source:** [Omaxian repository](https://github.com/aozora/omaxian); [v1.2.2 release](https://github.com/aozora/omaxian/releases/tag/v1.2.2)
- **Source type:** Official source repository and release metadata.
- **Editorial status:** VERIFIED (repository description and release metadata).
- **Scope/limits:** This establishes the project's declared scope and release, not WARENA compatibility, Guix packaging, hardware validation or equivalence with the original Omarchy implementation.
- **Next check:** Inspect the pinned source and file-level port notes for any implementation comparison.

## CLM-0012 — QML supports JavaScript expressions and methods
- **Claim:** Qt's QML documentation states that property bindings, signal handlers and methods can contain JavaScript expressions, with a JavaScript host environment provided by the QML engine.
- **Source:** [Qt — Integrating QML and JavaScript](https://doc.qt.io/qt-6/qtqml-javascript-topic.html)
- **Source type:** Official language/runtime documentation.
- **Editorial status:** VERIFIED AT DOCUMENTATION LEVEL.
- **Scope/limits:** QML is not equivalent to a browser-hosted web application. The claim is limited to QML's documented JavaScript integration and is used to assess WARENA's existing policy, not to make a general judgement about Qt.
- **Next check:** Evaluate the actual QML and runtime dependency graph of any candidate before proposing a policy exception.

## CLM-0013 — Guix documents system generations and rollback
- **Claim:** GNU Guix documents that system reconfiguration creates generations and that previous generations can be selected or restored; `guix describe` records Guix/channel revision information.
- **Source:** [GNU Guix manual](https://guix.gnu.org/manual/en/); [Using the Configuration System](https://guix.gnu.org/manual/en/html_node/Using-the-Configuration-System.html)
- **Source type:** Official technical manual.
- **Editorial status:** VERIFIED AT DOCUMENTATION LEVEL.
- **Scope/limits:** This does not prove that a WARENA host has been configured, rebuilt, booted or recovered. System generations do not replace backup of mutable user data or external state.
- **Next check:** Run a controlled VM reconfigure, inspect channel provenance, boot a prior generation and separately test user-data restoration before making a WARENA operational claim.


## CLM-0013 — Cooperative digital infrastructure research is not a deployment record

- **Claim:** The current cross-domain cooperative infrastructure dossier explicitly classifies the work as research and states that no network build, radio survey, benchmark, deployment, provider integration or legal review is claimed.
- **Sources:** [WARENA cooperative networking research](https://github.com/donfelohke/WARENA/blob/main/docs/research/cooperative-networking-and-self-hosted-services-2026-11-23.md); [FELOH Corpus cross-domain synthesis](https://github.com/donfelohke/feloh-corpus/blob/main/docs/research/COOPERATIVE-DIGITAL-INFRASTRUCTURE-CROSS-DOMAIN-UPDATE-2026-11-23.md).
- **Source type:** First-party project research records.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENTS.
- **Scope/limits:** This verifies what the documents declare, not the absence of unrecorded activity outside the repositories or the technical correctness of every cited external source.
- **Next check:** Record any later site survey, hardware selection, test protocol, observed result, provider agreement or legal review as a separate dated evidence record.

## CLM-0014 — Shared brand platform assigns specialist domain authority

- **Claim:** The canonical FELOH brand platform assigns customer-facing service facts to NAKEBUSEN, technical implementation evidence to WARENA, creative-work provenance to GENJE, reflective-computing and participant safeguards to IKAI, asset-level rights to Gallery, and shared terminology/evidence to FELOH Corpus.
- **Source:** [NAKEBUSEN × WARENA Brand Platform & Narrative Constitution](https://github.com/donfelohke/feloh-corpus/blob/main/docs/NAKEBUSEN-WARENA-BRAND-PLATFORM-2026-11-24.md).
- **Source type:** Founder-approved first-party governance document.
- **Editorial status:** VERIFIED AS AN ADOPTED GOVERNANCE STATEMENT; NOT AN EXTERNAL FACT CLAIM.
- **Scope/limits:** This records the internal authority model. It does not establish legal incorporation, contractual rights or operational compliance.
- **Next check:** Reconcile specialist READMEs and operational records against the stated authority model during future audits.

## CLM-0015 — IKAI name attribution remains unverified

- **Claim:** IKAI's current public repository note labels the proposed Turkana female-name association with “home” as unverified pending language-variety, spelling, pronunciation, morphology and community consultation.
- **Source:** [IKAI ecosystem alignment record](https://github.com/donfelohke/Ikai/blob/main/docs/ECOSYSTEM-ALIGNMENT-2026-11-24.md).
- **Source type:** First-party project documentation.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENT.
- **Scope/limits:** This records the project's stated uncertainty; it does not verify the proposed etymology.
- **Next check:** Obtain competent Turkana linguistic review and attributed community testimony before presenting the meaning as established.


## AES bounded claims — 2026-12-12

### CLM-AES-20261212-001 — The AES Confederation Treaty names three member states
- **Claim:** Article 2 of the Treaty adopted on 6 July 2024 creates the Confederation of Sahel States between Burkina Faso, the Republic of Mali and the Republic of Niger.
- **Source:** [Confederation Treaty](https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf), Article 2; [Presidency of Faso adoption statement](https://www.presidencedufaso.bf/consolidation-de-laes-les-chefs-detat-adoptent-le-traite-portant-creation-de-la-confederation/).
- **Source type:** Primary legal instrument and official government communication.
- **Editorial status:** VERIFIED AT SOURCE-TEXT LEVEL.
- **Scope/limits:** Establishes treaty wording and named parties; it is not evidence of all subsequent implementation or performance.

### CLM-AES-20261212-002 — Treaty principles include sovereignty, solidarity and protection of populations
- **Claim:** Article 3 lists respect for sovereignty and territorial integrity, non-aggression, prohibition of coercive measures, solidarity and protection of populations' interests among the confederation's principles.
- **Source:** [Confederation Treaty](https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf), Article 3.
- **Source type:** Primary legal instrument.
- **Editorial status:** VERIFIED AT SOURCE-TEXT LEVEL.
- **Scope/limits:** A statement of treaty principles does not demonstrate that member governments or confederal institutions have fulfilled them in practice.

### CLM-AES-20261212-003 — ECOWAS declared the withdrawal effective on 29 January 2025 and set out transitional measures
- **Claim:** ECOWAS's 29 January 2025 statement says the withdrawal of Burkina Faso, Mali and Niger became effective that day and requests continued recognition of ECOWAS-branded national documents, ETLS treatment of goods and services, and visa-free movement, residence and establishment until further notice.
- **Source:** [ECOWAS Press Statement](https://www.ecowas.int/press-statement-2/).
- **Source type:** Official regional institutional statement.
- **Editorial status:** VERIFIED AS ECOWAS'S PUBLISHED POSITION.
- **Scope/limits:** Does not independently verify how every state or border authority applied the measures, or what later changes occurred.

### CLM-AES-20261212-004 — ECOWAS appointed Lansana Kouyaté to lead negotiations with AES states
- **Claim:** ECOWAS reported on 29 March 2026 that it had appointed former Guinean prime minister Lansana Kouyaté as chief negotiator, following an appointment approved on 23 March 2026.
- **Source:** [ECOWAS appointment statement](https://www.ecowas.int/ecowas-appoints-h-e-dr-lansana-kouyate-as-chief-negotiator-to-lead-negotiations-with-the-countries-of-the-sahel-states-alliance-aes/).
- **Source type:** Official regional institutional statement.
- **Editorial status:** VERIFIED AS AN OFFICIAL APPOINTMENT ANNOUNCEMENT.
- **Scope/limits:** Does not establish the conclusion, content or implementation of negotiations.

### CLM-AES-20261212-005 — An ISS analysis described the Unified Force as 6,000-strong in March 2026
- **Claim:** An ISS analysis dated 4 March 2026 described the AES Unified Force as 6,000-strong and headquartered in Niamey.
- **Source:** [ISS, “Will the AES Unified Force succeed where the G5 Sahel failed?”](https://issafrica.org/iss-today/will-the-aes-unified-force-succeed-where-the-g5-sahel-failed).
- **Source type:** Independent policy analysis.
- **Editorial status:** ATTRIBUTED / DATE-BOUNDED REPORT.
- **Scope/limits:** Not an official current personnel return, independently audited force register or evidence of operational effectiveness. Do not repeat the figure as a current total without newer corroboration.

### CLM-AES-20261212-006 — Burkina Faso's 11 December commemoration is distinct from its independence date
- **Claim:** The Republic of Upper Volta was proclaimed on 11 December 1958; independence was attained on 5 August 1960. The 66th anniversary of the republic proclamation fell on 11 December 2024; its 68th fell on 11 December 2026. The 66th anniversary of independence fell on 5 August 2026. Thus, describing 11 December 2026 as the 66th anniversary of independence conflates the date and milestone.
- **Sources:** [APRM Burkina Faso Country Review Report](https://pap.laws.africa/akn/aa-au/doc/report/2008-05-31/aprm-country-review-report-no-9-burkina-faso/eng@2008-05-31/source.pdf); [UN Treaty Series, Upper Volta declaration](https://treaties.un.org/doc/Publication/UNTS/Volume%20375/v375.pdf).
- **Source type:** African Union peer-review report and contemporaneous international record.
- **Editorial status:** CORROBORATED HISTORICAL CHRONOLOGY.
- **Scope/limits:** Distinguishes two milestones; the historical interpretation of the wider decolonisation process requires additional primary and scholarly sources.

### CLM-AES-20261212-007 — IMF's 2026 Burkina Faso assessment is country-specific
- **Claim:** The IMF's 2026 Burkina Faso report discusses the country's macroeconomic outlook, security and humanitarian constraints, public finance and transition-related policy changes.
- **Source:** [IMF Burkina Faso 2026 Article IV / programme review](https://www.elibrary.imf.org/view/journals/002/2026/207/article-A001-en.xml).
- **Source type:** International financial institution country report.
- **Editorial status:** VERIFIED AS REPORT CONTENT; individual figures require table- and passage-level extraction.
- **Scope/limits:** Applies to Burkina Faso and the report's stated review period; must not be generalised to Mali or Niger or treated as an independent political verdict.

The AES claim set is deliberately narrow. It records legal text, institutional announcements and attributed assessments, not a comprehensive judgement of the confederation's success or failure.


## Kenya local–regional–continental geopolitical atlas — 2026-12-14

### CLM-KRCLA-20261214-001 — Kenya's Constitution assigns distinct functions to national and county governments
- Claim: The Constitution assigns foreign affairs, foreign policy, international trade, national economic policy and defence to the national government, while county functions include agriculture, county health services and local trade development. Articles 186–189 provide for allocation, transfer and intergovernmental cooperation.
- Source: Constitution of Kenya, 2010, https://kenyalaw.org/akn/ke/act/2010/constitution
- Editorial status: VERIFIED AT SOURCE-TEXT LEVEL.
- Limits: Legal allocation is not evidence of actual funding, capacity or performance.

### CLM-KRCLA-20261214-002 — Nairobi accounted for 27.4% of national gross value added in 2024
- Claim: KNBS estimates Nairobi City County's contribution at 27.4% of national gross value added in 2024, with nominal GCP of KSh 4,105.6 billion.
- Source: KNBS, Gross County Product 2025, https://www.knbs.or.ke/wp-content/uploads/2025/12/2025-Gross-County-Product.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED ESTIMATE.
- Limits: GCP is not household welfare, county revenue, poverty or income distribution; series covers 2020–2024.

### CLM-KRCLA-20261214-003 — Kenya's 2025 merchandise trade deficit was KSh 1,653.5 billion
- Claim: KNBS reports 2025 merchandise exports of KSh 967.9 billion and imports of KSh 2,772.9 billion, producing a deficit of KSh 1,653.5 billion and export/import coverage of 40.4%.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED FIGURES.
- Limits: Merchandise trade only; not the full current account or domestic value-added balance.

### CLM-KRCLA-20261214-004 — China was Kenya's largest listed merchandise import source in the 2025 KNBS partner table
- Claim: KNBS reports imports from China of KSh 671.2 billion in 2025, compared with KSh 324.1 billion from the UAE and KSh 293.0 billion from India.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED FIGURES.
- Limits: Does not identify beneficial ownership, re-export content or county-level value retention.

### CLM-KRCLA-20261214-005 — The EAC comprises eight Partner States
- Claim: The EAC page lists Burundi, DRC, Kenya, Rwanda, Somalia, South Sudan, Uganda and Tanzania; the EAC states Somalia became a full member on 4 March 2024.
- Source: https://www.eac.int/eac-partner-states/
- Editorial status: VERIFIED AS EAC PUBLISHED MEMBERSHIP LIST AT ACCESS DATE.
- Limits: Use accession instruments for legal disputes.

### CLM-KRCLA-20261214-006 — The EAC reported intra-community trade at approximately 15% of total trade in February 2026
- Claim: The EAC's 19 February 2026 statement says intra-EAC trade remained approximately 15% of total trade for more than a decade and estimates potential at 30–50% or higher.
- Source: https://www.eac.int/press-releases/157-trade/3461-eac-convenes-regional-high-level-dialogue-to-address-trade-barriers-and-advance-regional-growth
- Editorial status: VERIFIED AS ATTRIBUTED EAC STATEMENT.
- Limits: Potential range is an institutional estimate, not an observed share or guaranteed forecast.

### CLM-KRCLA-20261214-007 — Mombasa handled approximately 45.488 million tonnes of cargo in 2025
- Claim: KNBS's Economic Survey 2026, using KPA data, reports provisional 2025 total port throughput of approximately 45.488 million metric tonnes and transit throughput of 15.8799 million tonnes; Uganda accounted for 68.7% of transit traffic.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS/KPA PUBLISHED PROVISIONAL DATA.
- Limits: Throughput and declared destination do not measure local value capture or household benefit.

### CLM-KRCLA-20261214-008 — Electricity imports supplied 12.19% of Kenya's total energy supplied in FY2025/26
- Claim: EPRA's Chapter 2 reports 1,913.66 GWh of electricity imports in FY2025/26 and gives components of 1,577.66 GWh from Ethiopia Electric Power, 322.06 GWh from Uganda, 6.53 GWh from Tanzania and 7.4 GWh from Ethiopian Electric Utility to Moyale (approximately 1,913.65 GWh combined). Chapter 4 of the same report instead states 1,931.72 GWh. Both passages report 12.19% of total energy supplied. The numerical discrepancy is unresolved; 1,913.66 GWh is consistent with the component breakdown, but neither figure should be treated as definitively reconciled without EPRA clarification.
- Source: EPRA, Energy & Petroleum Statistics Report 2026, https://epra.go.ke/sites/default/files/2026-09/Energy%20%26%20Petroleum%20Statistics%20Report%202026.pdf
- Editorial status: VERIFIED AS EPRA PUBLISHED STATISTICS.
- Limits: Distinguish share of total energy supplied from share of electricity imports. Cross-border supply is interdependence, not automatically vulnerability.

### CLM-KRCLA-20261214-009 — IGAD's 2026 institutional records require membership-status reconciliation
- Claim: An IGAD March 2026 strategy describes eight member states, while the September 2026 74th Extraordinary Council communiqué refers to seven member states, records Sudan's resumption of full membership in February 2026 and states five states had deposited ratifications of the 2023 Treaty, meeting the two-thirds threshold.
- Sources: https://igad.int/wp-content/uploads/2026/03/IGAD-SEP-for-AF-March-2026-Final.pdf ; https://igad.int/communique-of-the-74th-extraordinary-session-of-the-igad-council-of-ministers/ ; https://igad.int/treaty/
- Editorial status: VERIFIED THAT PUBLISHED RECORDS DIFFER; LEGAL RECONCILIATION PENDING.
- Limits: Do not choose a roster or infer effective date without authenticated treaty/depositary notice and subsequent membership instruments.

### CLM-KRCLA-20261214-010 — The African Union publishes a 55-member-state roster
- Claim: The AU's official Member States page lists 55 Member States.
- Source: https://au.int/en/AU_Member_States
- Editorial status: VERIFIED AS AU PUBLISHED MEMBERSHIP LIST AT ACCESS DATE.
- Limits: Membership, suspension, participation and recognition are distinct.

### CLM-KRCLA-20261214-011 — COMESA's 2025 Annual Report lists 21 member states
- Claim: COMESA's 2025 Annual Report describes the organisation as comprising 21 member states.
- Source: https://www.comesa.int/wp-content/uploads/2026/10/annual-report-2025-final_PRINTEC.pdf
- Editorial status: VERIFIED AS COMESA PUBLISHED ROSTER.
- Limits: Membership does not prove implementation or preference utilisation.
