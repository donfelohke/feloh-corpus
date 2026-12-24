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


## Africa justice, sovereignty and self-determination — 13 December 2026

## Africa: justice, sovereignty and self-determination — claim set (13 December 2026)

### CLM-AFR-20261213-001 — African Charter Articles 19–24 provide a peoples-centred rights framework
- **Claim:** The African Charter addresses equality of peoples, self-determination, free disposal of wealth and natural resources, development, peace/security and a satisfactory environment in Articles 19–24.
- **Sources:** SRC-AFR-20261213-001.
- **Source type:** Primary regional treaty.
- **Editorial status:** VERIFIED AT TREATY-TEXT LEVEL.
- **Scope/limits:** Legal application requires interpretation, state-specific status and relevant jurisprudence; this is not legal advice.

### CLM-AFR-20261213-002 — UNGA adopted A/RES/80/250 by 123–3–52 on 25 March 2026
- **Claim:** The UN Digital Library records adoption of A/RES/80/250 by 123 votes in favour, 3 against and 52 abstentions.
- **Sources:** SRC-AFR-20261213-004.
- **Source type:** Primary UN resolution and vote record.
- **Editorial status:** VERIFIED AT OFFICIAL RECORD LEVEL.
- **Scope/limits:** The resolution is not an international court judgment, treaty or quantified compensation award.

### CLM-AFR-20261213-003 — AU reparations decade and expert machinery are active, but a final common position is still in process
- **Claim:** The AU identifies 2026–2035 as the Decade of Justice for Africans and People of African Descent through Reparations; its December 2026 joint expert meeting was working towards a Common African Position and Programme of Action.
- **Sources:** SRC-AFR-20261213-006.
- **Source type:** Official AU event record.
- **Editorial status:** VERIFIED AS AU-REPORTED INSTITUTIONAL PROCESS.
- **Scope/limits:** Do not claim a completed global fund, compensation settlement or delivered restitution programme without separate evidence.

### CLM-AFR-20261213-004 — African sovereign interest payments absorbed 24.9% of government revenue in 2024
- **Claim:** AUC/OECD reports interest payments on total sovereign debt absorbed 24.9% of African government revenue in 2024, compared with about 9.2% in 2010.
- **Sources:** SRC-AFR-20261213-007.
- **Source type:** Institutional statistical analysis.
- **Editorial status:** VERIFIED AT REPORT-SUMMARY LEVEL.
- **Scope/limits:** Continental aggregate; use country-level debt profiles for country conclusions.

### CLM-AFR-20261213-005 — UNCTAD's US$88.6bn estimate refers to capital flight in 2013–2015
- **Claim:** UNCTAD's 2020 policy brief estimated capital flight from Africa at US$88.6bn per year over 2013–2015, equivalent to 3.7% of continental GDP.
- **Sources:** SRC-AFR-20261213-008.
- **Source type:** Institutional policy brief.
- **Editorial status:** VERIFIED AS A HISTORICAL ESTIMATE.
- **Scope/limits:** It is not a measured 2026 annual illicit-financial-flow total; capital flight and IFF are not interchangeable in every context.

### CLM-AFR-20261213-006 — Africa manufacturing value added rose to US$351bn in 2025 while global shares remained small
- **Claim:** AfDB's Africa Industrialisation Index 2025 reports manufacturing value added of US$351bn in 2025, less than 2% of global manufacturing output and 1.4% of global manufacturing exports.
- **Sources:** SRC-AFR-20261213-010.
- **Source type:** Institutional report.
- **Editorial status:** VERIFIED AT REPORT-SUMMARY LEVEL.
- **Scope/limits:** Inspect underlying methodology and country tables before country-level comparison; value added growth does not establish broad-based industrial transformation.

### CLM-AFR-20261213-007 — AfCFTA entry-into-force metadata contains a date discrepancy; 50 ratification deposits were reported in September 2026
- **Claim:** The AU Assembly's 2019 operational-phase decision and WTO RTA database identify 30 May 2019 as the entry-into-force date; the current AU treaty metadata page displays 22 May 2019. The treaty provides for entry into force 30 days after the twenty-second instrument of ratification. tralac's 7 September 2026 tracker reported 50 deposits as at 4 September 2026.
- **Sources:** SRC-AFR-20261213-013; SRC-AFR-20261213-014; SRC-AFR-20261213-026; SRC-AFR-20261213-027.
- **Source type:** Primary AU treaty and Assembly decision, WTO notification record, and dated secondary tracker.
- **Editorial status:** VERIFIED DATE CONFLICT; 30 MAY 2019 SUPPORTED BY AU ASSEMBLY DECISION AND WTO RECORD.
- **Scope/limits:** Keep the AU metadata discrepancy visible until the depositary record is independently reconciled. Ratification is not implementation, preference utilisation or demonstrated impact.

### CLM-AFR-20261213-008 — World Bank's 60–64% services-trade figure is a modelled scenario
- **Claim:** The World Bank report estimates deeper services liberalisation could raise intra-AfCFTA services trade by approximately 60–64% by 2035.
- **Sources:** SRC-AFR-20261213-015.
- **Source type:** Institutional modelling and policy report.
- **Editorial status:** VERIFIED AS A MODELLED ESTIMATE.
- **Scope/limits:** Not an observed increase or guaranteed forecast; retain assumptions and model limits.

### CLM-AFR-20261213-009 — FAO estimates 309 million undernourished people in Africa in 2025
- **Claim:** FAO's SOFI 2026 statistics report 309 million undernourished people in Africa in 2025, approximately 20.0% of the population.
- **Sources:** SRC-AFR-20261213-016.
- **Source type:** Official statistical reporting.
- **Editorial status:** VERIFIED AT OFFICIAL STATISTICS SUMMARY LEVEL.
- **Scope/limits:** Undernourishment is distinct from moderate/severe food insecurity; retain the relevant indicator definition.

### CLM-AFR-20261213-010 — More than 560 million people in sub-Saharan Africa lacked electricity access in the 2026 SDG7 reporting
- **Claim:** The 2026 Tracking SDG 7 joint release reports more than 560 million people in sub-Saharan Africa without electricity and 970 million without clean cooking.
- **Sources:** SRC-AFR-20261213-017.
- **Source type:** Joint institutional statistical release.
- **Editorial status:** VERIFIED AT RELEASE LEVEL.
- **Scope/limits:** Sub-Saharan Africa scope; do not label these as all-Africa figures or conflate electricity with clean cooking.

### CLM-AFR-20261213-011 — AU AI and Data Policy frameworks establish policy direction, not proof of capability
- **Claim:** The AU published a Continental AI Strategy in August 2024 and a Data Policy Framework in July 2022.
- **Sources:** SRC-AFR-20261213-018; SRC-AFR-20261213-019.
- **Source type:** Official policy frameworks.
- **Editorial status:** VERIFIED AS POLICY PUBLICATION.
- **Scope/limits:** Publication does not establish domestic compute, data control, AI model ownership or operational capability.

### CLM-AFR-20261213-012 — Agenda 2063's 53% figure is a programme performance measure
- **Claim:** The AU Commission reported continental performance of 53% on the first Biennial Progress Report of the Second Ten-Year Implementation Plan in June 2026.
- **Sources:** SRC-AFR-20261213-020; SRC-AFR-20261213-021; SRC-AFR-20261213-022.
- **Source type:** Official plan, readout and decision record.
- **Editorial status:** VERIFIED AS AU-REPORTED PROGRAMME PERFORMANCE.
- **Scope/limits:** Not a score of sovereignty, democracy or overall development; inspect indicator definitions and country coverage.

### CLM-AFR-20261213-013 — AU's Security Council reform position calls for at least two permanent and five non-permanent African seats
- **Claim:** The AU continues to affirm the Ezulwini/Sirte Common African Position, including at least two permanent seats and five non-permanent seats.
- **Sources:** SRC-AFR-20261213-023.
- **Source type:** Official AU institutional position.
- **Editorial status:** VERIFIED AS POLICY POSITION.
- **Scope/limits:** A common position is not an adopted UN Charter amendment or a current permanent African seat.

### CLM-AFR-20261213-014 — Burkina Faso, Mali and Niger's ECOWAS withdrawal became effective on 29 January 2025
- **Claim:** ECOWAS stated that withdrawal took effect on 29 January 2025 and announced transitional arrangements for travel, trade and movement.
- **Sources:** SRC-AFR-20261213-024.
- **Source type:** Official regional organisation statement.
- **Editorial status:** VERIFIED AS ECOWAS-REPORTED LEGAL/ADMINISTRATIVE POSITION.
- **Scope/limits:** Does not by itself evaluate AES performance, the full legal consequences or subsequent bilateral/regional arrangements.

### CLM-AFR-20261213-015 — UN tax convention negotiations remained in progress after the Nairobi sixth session
- **Claim:** The sixth session ran from 30 November to 10 December 2026; stakeholder reporting records unresolved differences on selected provisions and no final convention adoption at that session.
- **Sources:** SRC-AFR-20261213-009; SRC-AFR-20261213-025.
- **Source type:** Official UN session record plus civil-society analysis.
- **Editorial status:** CORROBORATED WITH ATTRIBUTED ANALYSIS.
- **Scope/limits:** Use official revised drafts and chair/committee reports for the exact status of each article; do not present stakeholder characterisations as agreed text.



### CLM-AFR-20261213-016 — AES founding charter and confederation treaty have distinct legal milestones
- **Claim:** UN document S/2023/695 reproduces the Liptako-Gourma Charter establishing the Alliance of Sahel States between Burkina Faso, Mali and Niger. The three heads of state subsequently adopted the Treaty establishing the Confederation of Sahel States at Niamey on 6 July 2024; Article 25 provides that it enters into force on the day the last instrument of ratification is deposited.
- **Sources:** SRC-AFR-20261213-028; SRC-AFR-20261213-029; SRC-AFR-20261213-030.
- **Source type:** Treaty text and official presidential announcement.
- **Editorial status:** VERIFIED AT TREATY-TEXT AND OFFICIAL-ANNOUNCEMENT LEVEL.
- **Scope/limits:** This record does not establish the current deposit date or complete ratification status of all three states. Do not describe the treaty as in force without depositary evidence.


## The Land Before Kenya — bounded source-page claims · 11 December 2026

### CLM-LBK-20261211-001 — Namorotukunan preserves multiple Pliocene archaeological horizons
- **Claim:** A 2025 study reports three archaeological horizons at Namorotukunan (FwJj 52) with age estimates around 2.75, 2.58 and 2.44 Ma and Oldowan artefacts.
- **Source:** Braun et al. (2025), https://doi.org/10.1038/s41467-025-64244-x
- **Evidence class:** Archaeology; lithic analysis; stratigraphy/tephrochronology.
- **Editorial status:** CORROBORATED AT THE PUBLISHED STUDY LEVEL.
- **Scope/limits:** Specific excavated locality and horizons. Does not identify a modern ethnic, linguistic or political community.

### CLM-LBK-20261211-002 — Paleolake Lorenyang had a dynamic margin during the Early Pleistocene
- **Claim:** A 2026 core-based study reconstructs a dynamic lacustrine margin in the Turkana Basin between approximately 1.9 and 1.4 Ma, with repeated transgression/regression.
- **Source:** Beck et al. (2026), https://doi.org/10.1016/j.quascirev.2026.110097
- **Evidence class:** Environmental science; sedimentology; palaeolimnology.
- **Editorial status:** CORROBORATED AS THE AUTHORS' RECONSTRUCTION.
- **Scope/limits:** Core-based and model-dependent; not a complete basin-wide shoreline chronology.

### CLM-LBK-20261211-003 — Omo catchment sediment contribution to the Turkana Depression
- **Claim:** A 2026 source-to-sink study estimates that the Omo catchment supplied approximately 82–100% of sediment accumulated in the Turkana Depression over the modelled 27 Ma interval.
- **Source:** Poirier et al. (2026), https://doi.org/10.1016/j.jafrearsci.2026.106271
- **Evidence class:** Geology; sedimentology; geomorphology; landscape modelling.
- **Editorial status:** INTERPRETATION / MODEL-DEPENDENT ESTIMATE.
- **Scope/limits:** Refers to sediment contribution, not water balance, and depends on source-to-sink reconstruction assumptions.

### CLM-LBK-20261211-004 — Early Turkana pastoralists retained dietary diversity
- **Claim:** A 2026 isotopic study reports dietary diversity among the earliest Turkana pastoralists and a later shift towards more specialised diets.
- **Source:** Chritz et al. (2026), https://doi.org/10.1073/pnas.2532741123
- **Evidence class:** Bioarchaeology; stable isotopes; environmental and residue proxies.
- **Editorial status:** CORROBORATED FOR THE SAMPLED INDIVIDUALS AND AUTHORS' ANALYSIS.
- **Scope/limits:** The study analyses 111 ancient individuals across Kenya and Tanzania; findings do not establish a uniform diet for all early herders.

### CLM-LBK-20261211-005 — Turkwel assemblages show regional variability
- **Claim:** A 2026 review identifies substantial local variability in Turkwel-associated ceramics, subsistence and sites across Kenya, Uganda, Ethiopia and South Sudan, and proposes revised phases/facies.
- **Source:** Petek-Sargeant (2026), https://doi.org/10.1007/s10437-026-09658-8
- **Evidence class:** Archaeology; ceramic analysis; regional synthesis.
- **Editorial status:** INTERPRETATION / REVIEW SYNTHESIS.
- **Scope/limits:** The proposed phases, facies and historical relationships are working hypotheses; ceramic style is not an ethnic or linguistic identifier.

### CLM-LBK-20261211-006 — Medieval Swahili coast individuals show intertwined African and Asian ancestry
- **Claim:** A 2023 ancient-DNA study reports African and Asian ancestry contributions among sampled individuals from six medieval/early modern coastal towns and one inland site.
- **Source:** Wang et al. (2023), https://doi.org/10.1038/s41586-023-05754-w
- **Evidence class:** Ancient DNA; archaeology; historical context.
- **Editorial status:** CORROBORATED FOR THE SAMPLED INDIVIDUALS AND PUBLISHED MODELS.
- **Scope/limits:** Eighty individuals from specified sites; results do not define all Swahili populations, languages, cultural practices or identities.

These claims are bounded to the cited publications and their stated samples, methods and models. They do not substitute for full-text, supplementary-data or specialist review.


## CLM-0016 — Holocene humid conditions supported occupation in parts of the Sahara

- **Claim:** Palaeoclimate and archaeological evidence support substantially wetter early-to-middle Holocene conditions and human occupation in multiple parts of the present-day Sahara.
- **Sources:** SRC-AHP-001; SRC-AHP-004; SRC-AHP-005; SRC-AHP-006; SRC-AHP-007.
- **Source type:** Peer-reviewed palaeoclimate and archaeological research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** This is a broad regional statement. It does not mean the entire Sahara was uniformly green, continuously wet or occupied at all times.
- **Next check:** Build a region-by-region proxy and site matrix; verify chronology and exact evidence in full texts.

## CLM-0017 — The African Humid Period had regional and temporal variability

- **Claim:** The AHP and its termination were not a single uniform climatic event; proxy records show regional differences and variability, including drought episodes within broader humid intervals.
- **Sources:** SRC-AHP-001; SRC-AHP-003; SRC-AHP-004; SRC-AHP-005.
- **Source type:** Peer-reviewed palaeoclimate and geoarchaeological research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** The timing and magnitude of events differ by basin, proxy, dating method and region; one record cannot establish continental synchrony.
- **Next check:** Compare calibrated chronologies and proxy resolution across a western-central-eastern Sahara transect.

## CLM-0018 — Takarkori preserves a local sequence of changing environments and lifeways

- **Claim:** Published geoarchaeological and pollen research at Takarkori documents Early and Middle Holocene environmental changes and occupation by hunter-gatherer groups followed by pastoral communities.
- **Sources:** SRC-AHP-005; SRC-AHP-002.
- **Source type:** Peer-reviewed geoarchaeology, archaeobotany and ancient-genomics research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** This is a site-level sequence, not a template for every Saharan region. The aDNA study concerns two individuals and cannot define the full population.
- **Next check:** Review stratigraphic units, dating, faunal assemblages, sample context and genomic methods in full.

## CLM-0019 — Gobero records distinct Holocene occupation phases and arid-period abandonment

- **Claim:** The published Gobero study identifies two major occupation phases associated with humid intervals, separated by an interval of severe aridity and abandonment.
- **Sources:** SRC-AHP-006.
- **Source type:** Peer-reviewed archaeological and bioarchaeological study.
- **Editorial status:** VERIFIED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** The claim concerns the Gobero site complex and the chronology proposed by that study; it does not establish a universal Saharan population replacement event.
- **Next check:** Review direct dates, site formation, burial chronology and subsequent scholarly reassessments.

## CLM-0020 — The Takarkori ancient-DNA evidence is geographically and numerically narrow

- **Claim:** The 2025 Takarkori study reports ancient genomic results from two approximately 7,000-year-old individuals, so its population-history conclusions must be bounded to the sampled context.
- **Sources:** SRC-AHP-002.
- **Source type:** Peer-reviewed ancient-genomics study.
- **Editorial status:** VERIFIED AT SOURCE-PAGE / ABSTRACT LEVEL.
- **Scope/limits:** The study does not provide a census of Green Sahara populations or establish language, ethnicity, cultural identity or modern racial classification.
- **Next check:** Review the full methods, supplementary data, ancestry models and comparative sample coverage.

## CLM-0021 — Reconstructed Saharan water networks are not proof of a specific human migration route

- **Claim:** Palaeohydrological reconstructions identify ancient watercourses and connected aquatic habitats, but archaeological corroboration is required before assigning a specific human route or migration.
- **Sources:** SRC-AHP-008.
- **Source type:** Peer-reviewed palaeohydrology and biogeography research.
- **Editorial status:** INTERPRETATION / METHOD CONTROL, grounded in the source's stated reconstruction.
- **Scope/limits:** Animal biogeography and water-network reconstruction are not direct evidence of a named human migration, language or ethnic group.
- **Next check:** Compare dated archaeological sites, mobility isotopes and route accessibility for each proposed corridor.


## Kenya–Africa Power, People and Sovereignty claims · 23 December 2026

These claims are bounded to the source passages and records listed. They do not constitute full policy, country or programme evaluations.

### CLM-POPSOV-20261223-001 — Martin Kimani's UN appointment and Sudan briefing

- **Claim:** The UN announced Martin Kimani's appointment as Assistant Secretary-General for Africa in September 2026; the UN published his open Security Council remarks on Sudan dated 21 December 2026.
- **Sources:** SRC-POPSOV-20261223-001; SRC-POPSOV-20261223-002.
- **Editorial status:** VERIFIED AT OFFICIAL SOURCE LEVEL.
- **Scope/limits:** Establishes appointment and publication of remarks, not policy effectiveness or conflict-party compliance.
- **Next check:** Compare subsequent UN reporting, Security Council products and implementation of mediation proposals.

### CLM-POPSOV-20261223-002 — UN and IGAD mediation coordination on Sudan

- **Claim:** IGAD reported convening a Third Forum of Special Envoys on 21 July 2026, involving the Quintet and other mediation actors to harmonise Sudan peace efforts.
- **Sources:** SRC-POPSOV-20261223-004.
- **Editorial status:** VERIFIED AS AN OFFICIAL INSTITUTIONAL REPORT.
- **Scope/limits:** The forum's occurrence and stated purpose do not prove that mediation became coherent or effective.
- **Next check:** Acquire meeting outcomes, follow-up records and Sudanese civilian stakeholder assessments.

### CLM-POPSOV-20261223-003 — Kenya's registered-voter baseline

- **Claim:** IEBC reported 25,442,749 registered voters as at 8 December 2026 and 3,322,291 registrations since 29 September 2025.
- **Sources:** SRC-POPSOV-20261223-007.
- **Editorial status:** VERIFIED AS IEBC-REPORTED ADMINISTRATIVE FIGURES.
- **Scope/limits:** Register totals are not turnout forecasts, party preferences or a complete assessment of registration quality.
- **Next check:** Extract county and constituency tables and compare with subsequent IEBC releases.

### CLM-POPSOV-20261223-004 — IEBC second review of party nomination rules

- **Claim:** IEBC announced on 18 December 2026 that all 105 political parties that submitted nomination rules had met the applicable requirements following its second review.
- **Sources:** SRC-POPSOV-20261223-008.
- **Editorial status:** VERIFIED AS IEBC'S REPORTED PROCEDURAL DETERMINATION.
- **Scope/limits:** Does not establish popularity, internal democratic practice, candidate eligibility or electoral success.
- **Next check:** Archive the full notice and the underlying party-specific compliance records.

### CLM-POPSOV-20261223-005 — Ghana–Burkina Faso railway and Paga inland-port proposal

- **Claim:** Ghana's Information Services Department reported that Ghana and Burkina Faso agreed to pursue a railway connection and inland port at Paga, with a letter of intent for the inland-port project.
- **Sources:** SRC-POPSOV-20261223-006.
- **Editorial status:** VERIFIED AS A GOVERNMENT ANNOUNCEMENT.
- **Scope/limits:** Does not establish completed feasibility, financing, procurement, construction or operation.
- **Next check:** Obtain signed instruments, feasibility studies, financing and procurement records.

### CLM-POPSOV-20261223-006 — Mahama's stated economic-sovereignty position

- **Claim:** Ghana's official account of Mahama's 11 December 2026 address records his call for African economic sovereignty, value addition and stronger regional industrial and infrastructure cooperation.
- **Sources:** SRC-POPSOV-20261223-005.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED SPEECH REPORT.
- **Scope/limits:** Verifies the stated position, not its implementation or economic results.
- **Next check:** Compare with budget allocations, industrial output, trade composition and programme delivery.

### CLM-POPSOV-20261223-007 — Raffinor-BF inauguration and stated capacity

- **Claim:** Raffinor-BF and Associated Press report the inauguration of Burkina Faso's first national gold refinery in September 2026 and an initial stated capacity of approximately 164 tonnes per year.
- **Sources:** SRC-POPSOV-20261223-012; SRC-POPSOV-20261223-013.
- **Editorial status:** CORROBORATED AT INAUGURATION / SPECIFICATION LEVEL.
- **Scope/limits:** Capacity is not actual throughput, certified output, net state revenue or household benefit.
- **Next check:** Obtain operating, ownership, feedstock, assay, export, tax and audit records.

### CLM-POPSOV-20261223-008 — Dissolution of political parties in Burkina Faso

- **Claim:** Reuters reported that Burkina Faso's military government approved a decree dissolving political parties on 29 January 2026; Human Rights Watch documented broader concerns about political and civic restrictions.
- **Sources:** SRC-POPSOV-20261223-010; SRC-POPSOV-20261223-011.
- **Editorial status:** CORROBORATED; legal and rights implications require continued review.
- **Scope/limits:** Attribute human-rights findings and government justifications; do not infer every reported allegation is judicially established.
- **Next check:** Obtain the decree, subsequent legislation, court records and responses from affected organisations and authorities.

### CLM-POPSOV-20261223-009 — Kenya public-debt audit source availability

- **Claim:** The Office of the Auditor-General maintains an index of public-debt audits covering domestic debt, Eurobond proceeds, commercial loans, debt servicing and external-loan contracting.
- **Sources:** SRC-POPSOV-20261223-009.
- **Editorial status:** VERIFIED AT INDEX LEVEL.
- **Scope/limits:** No audit finding is established by the index page alone.
- **Next check:** Acquire and analyse each relevant report, recommendation, management response and parliamentary follow-up.

### CLM-POPSOV-20261223-010 — Linda Mwananchi nomination-rule compliance report

- **Claim:** Capital FM reported that Linda Mwananchi Movement received IEBC compliance certification for its nomination rules ahead of the 2027 election.
- **Sources:** SRC-POPSOV-20261223-014.
- **Editorial status:** UNVERIFIED PENDING PRIMARY CERTIFICATE.
- **Scope/limits:** Secondary report only; nomination-rule compliance is not a measure of electoral support or candidate eligibility.
- **Next check:** Obtain the certificate and verify the party's legal identity and records with IEBC and the Registrar of Political Parties.



### CLM-POPSOV-20261223-011 — UN humanitarian briefing describes escalating civilian and infrastructure harm in Sudan

- **Claim:** In its 21 December 2026 Security Council briefing, OCHA reported that drone warfare was extending civilian harm beyond front lines and affecting civilian locations, essential infrastructure and humanitarian operations.
- **Sources:** SRC-POPSOV-20261223-003.
- **Editorial status:** VERIFIED AS A DESCRIPTION OF THE UN HUMANITARIAN BRIEFING; underlying incident-level attribution remains subject to verification.
- **Scope/limits:** This records what OCHA reported, not an independent adjudication of every incident or responsibility for individual attacks.
- **Next check:** Acquire linked OHCHR incident reporting, humanitarian situation reports and corroborating field documentation.


## Africa 2026 — continental strategic review claims · 24 December 2026

### CLM-AFR-20261224-001 — IMF and World Bank publish distinct 2026 Sub-Saharan Africa growth estimates
- **Claim:** The IMF October 2026 REO projects 4.5% growth for Sub-Saharan Africa in 2026; the World Bank October 2026 Africa Economic Update projects 4.3%.
- **Sources:** SRC-AFR-20261224-002; SRC-AFR-20261224-003.
- **Editorial status:** VERIFIED AS INSTITUTIONAL FORECASTS.
- **Scope/limits:** Forecasts, not actual national accounts. Preserve source, vintage, geography and assumptions; do not collapse them into a single estimate.

### CLM-AFR-20261224-002 — IMF identifies inflation and constrained fiscal buffers as material regional risks
- **Claim:** The IMF projects median inflation of 4.3% in 2026 and 5.0% in 2027, and identifies high interest burdens, low reserves in many countries and falling aid as constraints.
- **Sources:** SRC-AFR-20261224-002.
- **Editorial status:** VERIFIED AS IMF FORECAST AND RISK ASSESSMENT.
- **Scope/limits:** Regional median and institutional analysis; not a country-by-country inflation or fiscal assessment.

### CLM-AFR-20261224-003 — AfDB identifies NAFAD and a large African institutional-investor asset base
- **Claim:** The AfDB's 2026 year-end review cites approximately US$4 trillion in African institutional-investor assets and an annual development-financing gap exceeding US$400 billion; it identifies NAFAD as a principal initiative.
- **Sources:** SRC-AFR-20261224-001.
- **Editorial status:** VERIFIED AS AfDB-REPORTED ESTIMATES AND INSTITUTIONAL PROGRAMME DESCRIPTION.
- **Scope/limits:** Assets are not automatically deployable capital; financing gap is an estimate; NAFAD announcements are not proof of capital mobilisation or disbursement.

### CLM-AFR-20261224-004 — AU adopted a 2026 water and sanitation policy priority
- **Claim:** The AU designated 2026 as its Theme of the Year on sustainable water availability and safe sanitation; the Africa Water Vision 2063 and Policy provides the continental policy framework.
- **Sources:** SRC-AFR-20261224-004; SRC-AFR-20261224-005.
- **Editorial status:** VERIFIED AS OFFICIAL POLICY AND THEME.
- **Scope/limits:** Adoption and publication do not establish country implementation or service-delivery outcomes.

### CLM-AFR-20261224-005 — AU Executive Council records major water and sanitation access gaps and a financing objective
- **Claim:** EX.CL/Dec.1353(XLIX) records more than 400 million people without safe drinking water and more than 800 million without safely managed sanitation, and calls for efforts towards US$30 billion annually in climate-resilient water investment by 2030.
- **Sources:** SRC-AFR-20261224-006.
- **Editorial status:** VERIFIED AS OFFICIAL DECISION TEXT.
- **Scope/limits:** Preserve the decision's terminology and reference context. The annual financing figure is an objective, not evidence of funding mobilised.

### CLM-AFR-20261224-006 — Africa's 2026 SDG report identifies uneven and insufficient progress
- **Claim:** The 2026 Africa Sustainable Development Report focuses on SDGs 6, 7, 9, 11 and 17 and states that progress remains uneven and below the pace required to meet 2030 targets.
- **Sources:** SRC-AFR-20261224-007.
- **Editorial status:** VERIFIED AS JOINT REPORT FINDING.
- **Scope/limits:** Use underlying indicator definitions, country coverage and data vintage before reproducing numerical performance claims.

### CLM-AFR-20261224-007 — IISS reports regionalised conflicts and political-security instability
- **Claim:** The IISS 2026 regional analysis describes persistent conflict dynamics in the Great Lakes and Horn, insurgent pressure in the Sahel, and election-related instability, repression and coup events during its reporting period.
- **Sources:** SRC-AFR-20261224-008.
- **Editorial status:** VERIFIED AS ATTRIBUTED SPECIALIST ASSESSMENT.
- **Scope/limits:** Not a complete continent-wide political audit; incident-level attribution and legal status require primary corroboration.

### CLM-AFR-20261224-008 — AfDB reports an AI investment initiative and projected job potential
- **Claim:** The AfDB 2026 year-end review describes a “$10 Billion for AI” initiative, with an intended mobilisation of US$1 billion annually over ten years, deployment beginning in five countries and an expansion target of twenty countries by end-2027; it cites a potential 25 million jobs by 2035.
- **Sources:** SRC-AFR-20261224-001.
- **Editorial status:** VERIFIED AS INSTITUTIONAL PROGRAMME DESCRIPTION AND PROJECTION.
- **Scope/limits:** Do not state that the full amount has been raised, deployed or that projected jobs have been created. Verify country-level commitments, disbursements and outputs.

### CLM-AFR-20261224-009 — Bundibugyo outbreak reporting requires strict date and geography controls
- **Claim:** Africa CDC's November 2026 continental response plan and WHO's 23 October 2026 report document a Bundibugyo outbreak centred in the DRC and cases reported in other countries, including Kenya and Nigeria, at their respective reporting cut-offs.
- **Sources:** SRC-AFR-20261224-009; SRC-AFR-20261224-010.
- **Editorial status:** VERIFIED AS DATED OFFICIAL SITUATION REPORTING.
- **Scope/limits:** Does not establish each country's outbreak status on 24 December 2026. Later national Ministry of Health or Africa CDC closure notices are required before asserting outbreak termination.


### CLM-AFR-20261224-010 — Agenda 2063 first biennial STYIP report records 53% continental performance
- **Claim:** AU Executive Council EX.CL/Dec.1360(XLIX) takes note of an overall 53% performance score for the first STYIP reporting cycle and records participation by 44 Member States and five RECs.
- **Sources:** SRC-AFR-20261224-011.
- **Editorial status:** VERIFIED IN OFFICIAL AU DECISION.
- **Scope/limits:** First reporting cycle for STYIP 2024–2033; not a 2026 country score, not a uniform result across states and not a household-outcome measure. The decision also records varied progress and reporting/data limitations.

### CLM-AFR-20261224-011 — AU leadership reports partner financing of approximately 81% of programme budget
- **Claim:** The AU Commission Chairperson's 4 December 2026 PRC opening readout states that approximately 81% of the AU programme budget continues to be financed by international partners.
- **Sources:** SRC-AFR-20261224-012.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED OFFICIAL LEADERSHIP STATEMENT.
- **Scope/limits:** Not independently reconciled here to audited financial statements, budget execution, arrears, assessed contributions or earmarked funding. Do not describe as an audited ratio without that reconciliation.

### CLM-AFR-20261224-012 — AfDB's May 2026 African Economic Outlook projects 4.2% continental growth
- **Claim:** AfDB's May 2026 African Economic Outlook projects Africa-wide growth of 4.2% in 2026.
- **Sources:** SRC-AFR-20261224-013.
- **Editorial status:** VERIFIED AS AN INSTITUTIONAL FORECAST.
- **Scope/limits:** Continental coverage and May forecast vintage; distinct from October IMF/World Bank Sub-Saharan Africa forecasts.

### CLM-AFR-20261224-013 — IMF AFRREO database covers 45 African Department countries
- **Claim:** The IMF October 2026 AFRREO data mapper describes 26 macroeconomic series and coverage of 45 countries in the IMF African Department, with projections based on information available to country desks as of 1 October 2026.
- **Sources:** SRC-AFR-20261224-014.
- **Editorial status:** VERIFIED AS DATASET METADATA.
- **Scope/limits:** Not a complete 55-member AU dataset; variable definitions and country data quality may not be fully comparable.


## CLM-AFR-20261224-014 — AfDB East Africa growth estimate
- **Claim:** AfDB estimated East African growth at 6.6% in 2025 and forecast 5.9% for 2026 in its July 2026 regional outlook.
- **Source:** SRC-AFR-20261224-015.
- **Status:** SOURCE-VERIFIED / FORECAST.
- **Limits:** Do not report the 2026 forecast as an actual outcome or compare it directly with Africa-wide or Sub-Saharan Africa forecasts without geography and vintage labels.

## CLM-AFR-20261224-015 — Uganda growth and fiscal divergence
- **Claim:** IMF's 2026 Uganda Article IV materials report growth momentum around 6%, FY2025/26 growth of 6.3% in Q1–Q3 in the front matter, and a marked deterioration in fiscal outcomes; the staff report states public debt exceeded 50% of GDP at end-2025.
- **Source:** SRC-AFR-20261224-016.
- **Status:** SOURCE-VERIFIED AT IMF STAFF-REPORT LEVEL.
- **Limits:** Keep the specific fiscal-year period and report vintage attached. These are not a final outturn for the full fiscal year.

## CLM-AFR-20261224-016 — Eastern Africa inflation divergence
- **Claim:** UNECA reports September 2026 headline inflation of 6.8% in Kenya, 4.6% in Uganda, 4.3% in Tanzania, 15.1% in Ethiopia, 17.2% in Rwanda and 7.4% in Burundi.
- **Source:** SRC-AFR-20261224-017.
- **Status:** SOURCE-VERIFIED / REGIONAL SECONDARY COMPILATION.
- **Limits:** Validate against each national statistical office and central bank before detailed country analysis; do not interpret the cross-country comparison as harmonised without checking definitions.

## CLM-AFR-20261224-017 — Six-country IGAD acute food insecurity
- **Claim:** IGAD/ICPAC reports 40.3 million people, 34% of the population analysed, facing high levels of acute food insecurity in six Member States in 2026: Djibouti, Kenya, Somalia, South Sudan, Sudan and Uganda.
- **Source:** SRC-AFR-20261224-018.
- **Status:** SOURCE-VERIFIED / REGIONAL HUMANITARIAN ESTIMATE.
- **Limits:** Six-country coverage only; do not generalise to all Eastern Africa or all IGAD states.

## CLM-AFR-20261224-018 — EAC Secretariat trade series and future target
- **Claim:** The EAC Secretary General's 30 November 2026 statement reports total EAC trade at approximately USD 156.6bn in 2025 and intra-EAC trade at USD 19.52bn in 2025; the 7th EAC Development Strategy sets a future goal of raising intra-EAC trade share from 22.6% to at least 50% over five years.
- **Source:** SRC-AFR-20261224-019.
- **Status:** INSTITUTION-REPORTED; TARGET CLEARLY LABELLED.
- **Limits:** Secretariat figures and targets require statistical-annex validation; the target is not an achieved result.

## CLM-AFR-20261224-019 — OCHA Eastern Africa humanitarian snapshot
- **Claim:** OCHA's October 2026 snapshot reports nearly 41 million people in Eastern Africa facing IPC Phase 3 or worse, alongside extensive displacement and major nutrition needs.
- **Source:** SRC-AFR-20261224-021.
- **Status:** SOURCE-VERIFIED / REGIONAL HUMANITARIAN SNAPSHOT.
- **Limits:** Use the snapshot's own geography and reporting period; do not add this number to the IGAD six-country estimate.
