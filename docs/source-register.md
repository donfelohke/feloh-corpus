# Source Register and Research Intake

**Status:** PROPOSAL — source-management baseline  
**Purpose:** Make cross-domain research traceable, reviewable, and useful in practice.

The register indexes sources and the claims they support. It is not a bibliography by itself and must not be used to imply that a source has been read or verified when it has not.

## Source record fields

Create one record per source or stable source collection. Include as many fields as apply:

- **Source ID:** stable ID such as SRC-0001
- **Title:**
- **Author / institution:**
- **Source type:** primary document, dataset, law/policy, academic article, book, technical documentation, interview/testimony, repository, media report, or other
- **Publication / version date:**
- **URL or repository path:**
- **Accessed / retrieved date:**
- **Original language:**
- **Domain and research question:**
- **Primary or secondary source:** explain where unclear
- **Claims supported:** link to claim records or exact document sections
- **Method / scope:**
- **Limitations / conflicts:**
- **Rights, licence, privacy, and consent:**
- **Editorial label:** VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, or PROPOSAL as appropriate
- **Review status:** unread, queued, read, extracted, checked, superseded
- **Notes / next action:**

Do not invent missing authors, dates, page numbers, URLs, or source characteristics. Use UNKNOWN where needed.

## Source quality checks

1. Prefer primary sources for direct claims about laws, policy, datasets, project behaviour, official specifications, and original testimony.
2. Use secondary sources to contextualise, interpret, or locate primary evidence.
3. Check publication date, version, scope, method, funding or conflicts where relevant, and whether the source is still current.
4. When multiple sources agree, check whether they are genuinely independent or repeat the same upstream claim.
5. Preserve credible disagreement and contradictory findings.
6. Distinguish what a source directly states from what the researcher infers.
7. Record the exact passage, table, dataset field, commit, test output, or observation that supports a material claim.
8. For web sources, record the access date because content can change.
9. For software, record version, commit, environment, commands, expected result, actual result, and limitations where relevant.
10. Review copyright, licence, privacy, consent, and publication suitability before copying or republishing material.

## Claim-to-source matrix

Use a matrix for research questions with multiple claims:

| Claim ID | Claim (concise) | Editorial label | Supporting sources | Contradicting sources | Method / rationale | Confidence and limits | Next check |
|---|---|---|---|---|---|---|---|
| CLM-0001 | Replace with a specific, testable claim | UNVERIFIED | SRC-0001 | UNKNOWN | State how claim will be checked | State limits | Name next action |

Do not leave example IDs in a published research report as if they were real findings.

## Research intake checklist

- [ ] State the question, scope, intended use, audience, and exclusions.
- [ ] Search existing corpus entries and specialist repositories.
- [ ] Find primary sources and reliable context sources.
- [ ] Record source metadata before summarising.
- [ ] Extract claims with precise citations.
- [ ] Label fact, interpretation, opinion, testimony, hypothesis, and proposal separately.
- [ ] Check contradictions, missing evidence, and source independence.
- [ ] Review privacy, consent, rights, and publication limits.
- [ ] Write a bounded conclusion with uncertainty and further work.
- [ ] Link resulting decisions, experiments, or implementations to evidence.
- [ ] Update the documentation index when the record is intended for ongoing use.

## Domain-specific notes

- **NAKEBUSEN LOCS:** distinguish owner-approved service facts and lived craft knowledge from general health/safety guidance or claims about outcomes. Do not invent client testimonials or credentials.
- **NAKEBUSEN DIGITAL / WARENA:** record exact versions, device/hardware assumptions, commands, network topology where safe, test outcomes, failure modes, and restoration evidence. Redact secrets and sensitive client details.
- **IKAI:** document research questions, consent, data minimisation, processing location, retention, evaluation criteria, and limitations before collecting data.
- **GENJE / FELOH:** record authorship, collaborators, cultural context, source files, licences, samples, and performance conditions.
- **History, politics, culture, and Black life documentation:** distinguish primary records, testimony, quantitative evidence, scholarly interpretation, and opinion. Preserve historical context and disagreement; avoid presenting one source or one voice as universal.

## Status

This register defines a proposed process. It does not assert that any complete source inventory or annotated bibliography has already been compiled.


## Technical sources — GNU/MAVERIK, DEVA3 and contemporary XR

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-MAVERIK-001 | Hubbold et al., “GNU/MAVERIK: A microkernel for large-scale virtual environments,” *Presence*, 10(1), 22–34 (2001), https://doi.org/10.1162/105474601750182298 | Historical MAVERIK architecture and application-data callback model | Historical paper; not evidence of current maintenance or modern compatibility |
| SRC-MAVERIK-002 | Howard, Hubbold & Murta, “MAVERIK: A Virtual Reality System for Research and Teaching,” GVE'99, https://diglib.eg.org/server/api/core/bitstreams/6dcfe6df-735f-4db6-96d3-66e37cdbdce9/content | Modular microkernel, spatial/display management, culling, interaction, navigation and device I/O | Historical research description; verify exact release/source separately |
| SRC-MAVERIK-003 | GNU archive index, https://ftp.gnu.org/gnu/maverik/ | Surviving historical release archives | Archive presence does not establish project activity, buildability or licence details of every file |
| SRC-DEVA3-001 | Pettifer, Cook, Marsh & West, “DEVA3: architecture for a large-scale distributed virtual reality system,” ACM VRST 2000, https://doi.org/10.1145/502393.502397 | Distributed VE, synchronization/subjectivity and object-behaviour model | Abstract and bibliographic record; detailed implementation claims require full paper/source |
| SRC-DEVA3-002 | DBLP bibliographic record, https://dblp.org/rec/conf/vrst/PettiferCMW00 | Authors, title, venue and publication metadata | Bibliographic corroboration, not full technical evidence |
| SRC-OPENXR-001 | Khronos OpenXR, https://www.khronos.org/openxr/ | Native XR API standard and ecosystem | API support is not proof of runtime/device/extension support |
| SRC-MONADO-001 | Monado project documentation, https://monado.freedesktop.org/ | Linux OpenXR runtime project and supported architecture | Hardware support is device/driver-specific; qualify exact target |
| SRC-MONADO-002 | Monado developer architecture, https://monado.pages.freedesktop.org/monado/index.html | Internal XRT interfaces and modular runtime components | Developer documentation can lag source; inspect pinned code |

These entries are research sources, not claims that every source has been fully extracted or independently corroborated. The WARENA architecture note records the current bounded synthesis and unresolved source-archaeology work.


## African Sage Philosophy and philosophic sagacity — 2026-11-20

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-SAGE-001 | Stanford Encyclopedia of Philosophy, “African Sage Philosophy,” archived Spring 2026 edition, https://plato.stanford.edu/archives/spr2026/entries/african-sage/ | Oruka project, oral reasoning, Eurocentric bias, literacy, four trends and philosophical criteria | Secondary reference; entry's substantive revision is dated 22 February 2016 |
| SRC-SAGE-002 | Internet Encyclopedia of Philosophy, “African Sage Philosophy,” https://iep.utm.edu/african-sage/ | Project history, Oruka's intellectual setting, folk/philosophic sage distinction, criticisms and later scholarship | Secondary reference; verify primary claims against Oruka's own publications |
| SRC-SAGE-003 | Oruka, H. Odera (ed.), *Sage Philosophy: Indigenous Thinkers and Modern Debate on African Philosophy* (1990) | Primary dialogues and Oruka's presentation of individual sages | Consult exact edition; verify page numbers and quotation context before reuse |
| SRC-SAGE-004 | Azenabor, Godwin, “Odera Oruka’s Philosophic Sagacity: Problems and Challenges of Conversation Method in African Philosophy,” *Thought and Practice* 1(1), 2009, pp. 69–86, https://www.ajol.info/index.php/tp/article/download/46307/32705/0 | Conversation method and methodological challenges | Critical secondary analysis; interpret within wider debate |
| SRC-SAGE-005 | Kazeem, Fayemi Ademola, “H. Odera Oruka and the Question of Methodology in African Philosophy: A Critique,” *Thought and Practice* 4(2), 2012, DOI 10.5840/tap20124211; https://www.ajol.info/index.php/tp/article/view/88147 | Methodological critique and scholarly reception | Secondary article; obtain full text for detailed claims |
| SRC-SAGE-006 | Mosima, Pius Maija, *Philosophic Sagacity and Intercultural Philosophy: Beyond Henry Odera Oruka*, African Studies Centre Leiden, 2016, https://www.ascleiden.nl/publications/philosophic-sagacity-and-intercultural-philosophy-beyond-henry-odera-oruka | Later comparative and intercultural scholarship | Book-level record and abstract; full text review required for detailed interpretation |

These sources are indexed for the Oruka research dossier. Indexing does not imply exhaustive reading of every primary text or complete verification of every claim. Preserve this distinction in future bibliography work.


## African Sage Philosophy and philosophic sagacity — 2026-11-20

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-SAGE-001 | Stanford Encyclopedia of Philosophy, “African Sage Philosophy,” archived Spring 2026 edition, https://plato.stanford.edu/archives/spr2026/entries/african-sage/ | Oruka project, oral reasoning, Eurocentric bias, literacy, four trends and philosophical criteria | Secondary reference; entry's substantive revision is dated 22 February 2016 |
| SRC-SAGE-002 | Internet Encyclopedia of Philosophy, “African Sage Philosophy,” https://iep.utm.edu/african-sage/ | Project history, Oruka's intellectual setting, folk/philosophic sage distinction, criticisms and later scholarship | Secondary reference; verify primary claims against Oruka's own publications |
| SRC-SAGE-003 | Oruka, H. Odera (ed.), *Sage Philosophy: Indigenous Thinkers and Modern Debate on African Philosophy* (1990) | Primary dialogues and Oruka's presentation of individual sages | Consult exact edition; verify page numbers and quotation context before reuse |
| SRC-SAGE-004 | Azenabor, Godwin, “Odera Oruka’s Philosophic Sagacity: Problems and Challenges of Conversation Method in African Philosophy,” *Thought and Practice* 1(1), 2009, pp. 69–86, https://www.ajol.info/index.php/tp/article/download/46307/32705/0 | Conversation method and methodological challenges | Critical secondary analysis; interpret within wider debate |
| SRC-SAGE-005 | Kazeem, Fayemi Ademola, “H. Odera Oruka and the Question of Methodology in African Philosophy: A Critique,” *Thought and Practice* 4(2), 2012, https://doi.org/10.5840/tap20124211 | Methodological critique and scholarly reception | Secondary article; obtain full text for detailed claims |
| SRC-SAGE-006 | Mosima, Pius Maija, *Philosophic Sagacity and Intercultural Philosophy: Beyond Henry Odera Oruka*, African Studies Centre Leiden, 2016, https://www.ascleiden.nl/publications/philosophic-sagacity-and-intercultural-philosophy-beyond-henry-odera-oruka | Later comparative and intercultural scholarship | Book-level record and abstract; full text review required for detailed interpretation |

These sources are indexed for the Oruka research dossier. Indexing does not imply exhaustive reading of every primary text or complete verification of every claim. Preserve this distinction in future bibliography work.

## Agentic operating systems and GNU Hurd — 2026-11-20

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-AGENTOS-001 | Zhao et al., “AgenticOS: An Intent-Oriented Secure Operating System Architecture for Autonomous AI Agents” (2026), https://arxiv.org/abs/2606.15419 | Intent-oriented security architecture proposal for autonomous agents | Research proposal; inspect full paper, threat model and evaluation before adopting mechanisms |
| SRC-AGENTOS-002 | Li et al., “Ring-0 by Default: Agents as Operating Systems (AaOS)” (2026), https://arxiv.org/abs/2610.23199 | Analysis of OS-like responsibilities and security gaps in agent systems | Source-specific taxonomy and counts; not a universal measurement or proof of all agents' behaviour |
| SRC-HURD-AGENT-001 | GNU Hurd project, https://www.gnu.org/software/hurd/ | Official project scope, architecture and development entry point | Project landing page; consult versioned manuals and source for mechanism-level claims |
| SRC-HURD-AGENT-002 | GNU Hurd documentation, https://www.gnu.org/software/hurd/doc/ | User-space servers, translators and system documentation | Documentation version and current implementation must be checked |
| SRC-MACH-AGENT-001 | GNU Mach documentation, https://www.gnu.org/software/hurd/microkernel/mach/ | Mach tasks, ports and IPC concepts | Do not infer a complete revocable object-capability model from port rights alone |
| SRC-GUIX-HURD-001 | GNU Guix, https://guix.gnu.org/ | Guix packaging and system-management project | Hurd support and package coverage are time-sensitive; record exact revision and current test output |

The WARENA [Agentic Operating Environment & GNU Hurd Research specification](https://github.com/donfelohke/WARENA/blob/main/docs/AGENTIC-OPERATING-ENVIRONMENT-GNU-HURD-RESEARCH-2026-11-20.md) is the current synthesis. These entries are source pointers; each technical claim still requires exact version, passage, experiment or source inspection before being marked VERIFIED.
## Movement notation and reflective-computing sources — 2026-11-09

### SRC-REFLECT-2026-001 — Reflective Computing
- **Author:** Md Haseen Akhtar
- **Title:** *Reflective Computing* (subtitle: *Seven Dimensions from the Gaps in 134 Interactive Systems, 1996–2026*)
- **Type:** Research preprint / critical review
- **Identifier:** arXiv:2610.35696v1 [cs.HC]
- **Submitted:** 2026-10-26
- **URL:** https://arxiv.org/abs/2610.35696
- **PDF:** https://arxiv.org/pdf/2610.35696
- **Accessed:** 2026-11-09
- **Review:** Full 54-page PDF inspected. No independent replication or supplementary-data audit claimed.
- **Use:** IKAI reflective-compute design research; seven dimensions: tempo agency, invitational form, interpretive openness, reflective depth, temporal span, protected idleness and ethical non-extraction.
- **Limitations:** Purposive exemplar set of 134 ACM interactive systems, not an exhaustive census. Reported results are the paper's findings, not independently reproduced facts. Peer-review/publication status is not established by this record.
- **Editorial label:** VERIFIED (bibliographic metadata and paper text inspected); INTERPRETATION (IKAI application); PROPOSAL (prototype/evaluation work).
- **Canonical note:** [Labanotation and Reflective Computing research brief](research/labanotation-and-reflective-computing-2026-11.md).

### SRC-LABAN-WIKI-2026-001 — Labanotation overview
- **Title:** Labanotation
- **Author:** Wikipedia contributors; individual authorship is revision-based
- **Type:** Tertiary encyclopedia / discovery source
- **URL:** https://en.wikipedia.org/wiki/Labanotation
- **Accessed:** 2026-11-09
- **Use:** Initial orientation to historical development and basic notation concepts.
- **Limitations:** Not a primary source or specialist teaching authority. Follow the article's citations and use institutional and specialist sources for technical claims.
- **Editorial label:** DISCOVERY ONLY.
- **Corroboration:** Ohio State University Department of Dance resource page: https://dance.osu.edu/research/dnb/resources

### SRC-LABAN-OSU-2026-001 — Ohio State University Dance Notation resources
- **Institution:** The Ohio State University, Department of Dance
- **Type:** Institutional educational/resource page
- **URL:** https://dance.osu.edu/research/dnb/resources
- **Accessed:** 2026-11-09
- **Use:** Institutional orientation to Labanotation/Kinetography Laban, Motif Description and Laban Movement Analysis; links to specialist bodies and tutorials.
- **Limitations:** Resource overview, not a full notation textbook or independent validation of all applications.
- **Editorial label:** VERIFIED (institutional page inspected); detailed instruction requires specialist sources.

**Terminology caution:** Labanotation/Kinetography Laban, Motif notation, Laban Movement Analysis and Bartenieff Fundamentals are related but distinct. Do not use these names as synonyms.

 
## African movement documentation and further critical sources — 2026-11-09

### SRC-OSEI-2020-001 — Documenting Ghanaian dances through Labanotation
- **Author:** Latipher Amma Osei
- **Year:** 2020
- **Publication:** *African Research Review: An International Multidisciplinary Journal*, 14(2), 112–120
- **DOI:** https://doi.org/10.4314/afrrev.v14i2.11
- **Institutional record:** https://www.uew.edu.gh/theatre-arts/staff/laosei/publications/29001/detail
- **Type:** Scholarly article; institutional publication record and abstract reviewed
- **Use:** Ghanaian dance documentation; challenges of Labanotation; proposed complementarity with cinematography and existing oral/aural/observational practices.
- **Limitations:** Ghana-specific; full article not reviewed in this intake. Do not generalise to all African dance.
- **Editorial label:** CORROBORATED (bibliographic record and abstract); full argument requires article review.

### SRC-AKINSIPE-2015-001 — Development of 'Stick Figure' Notation for African Dances
- **Author:** Felix Akinsipe
- **Year:** 2015
- **Repository:** University of Ilorin Institutional Repository
- **URL:** https://uilspace.unilorin.edu.ng/items/6416499b-c0df-4d9b-91e5-3a7bf42e18f8
- **Type:** Scholarly repository record; abstract reviewed
- **Use:** Alternative notation proposal; timing and direction identified in the abstract as challenges.
- **Limitations:** The abstract is an author's argument, not proof that established notation systems are universally inadequate. Full text has not been critically reviewed; repository lists a very large RTF file.
- **Editorial label:** CORROBORATED (metadata and abstract); PROPOSAL (author's suggested system).

### SRC-BLUM-DNB-2026-001 — Odette Blum, African Dances and Games archive note
- **Contributor:** Mei-Chen Lu, Dance Notation Bureau Theory Bulletin Board
- **Page date:** 2026-09-23
- **URL:** https://www.dancenotation.org/theory-bulletin-board/african-dances-and-games/
- **Type:** Specialist archive / collection note
- **Use:** Discovery of historical Ghanaian dance films and Labanotation records made after Blum's 1966–1968 teaching period at the University of Ghana; examples include Ghana and one Nigerian dance, Agide.
- **Rights:** DNB states the PDF is supplied for educational and research purposes only and may not be shared, reproduced or sold without prior permission from Odette Blum.
- **Limitations:** Archive description, not independent historical verification of every record. Do not republish its PDF, scores or images without permission.
- **Editorial label:** VERIFIED (archive note and stated restriction); historical details should be corroborated with the publication and archive records.

### SRC-GRIM-WONG-2015-001 — Movement Notation and the Analysis of Embodied Knowledge
- **Authors:** Kate Grim-Feinberg and Monica FA Wong Santos
- **Publication:** *Journal for the Anthropological Study of Human Movement*, 22(2)
- **URL:** https://jashm.press.uillinois.edu/22.2/grim-feinberg.html
- **Type:** Scholarly ethnographic methods article; full article reviewed online
- **Use:** Three examples: Lahu Na Shehleh New Year dance, Philippine ballet practice and children's spatial/social practices in Peru. Shows collaborative correction of scores by a Lahu dancer, importance of direct contextual inquiry, and use of video/audio alongside notation.
- **Limitations:** Case studies are not a universal validation of Labanotation; authors describe limitations in their own video-only initial analysis and the need for community expertise.
- **Editorial label:** REVIEWED (full article); case-specific findings only.

### SRC-ICKL-TEXTBOOKS-001 — ICKL bibliography of textbooks
- **Institution:** International Council of Kinetography Laban
- **URL:** https://ickl.org/resources/textbooks/
- **Type:** Specialist bibliography; page states list is in progress
- **Use:** Locate Ann Hutchinson Guest's *Labanotation: The System of Analyzing and Recording Movement* (4th ed., 2005), Albrecht Knust's *A Dictionary of Kinetography Laban* (1997), and other language-specific teaching texts.
- **Limitations:** Bibliography is incomplete and not a substitute for checking editions, availability or rights.
- **Editorial label:** VERIFIED (bibliographic listing); books not yet read.


## UNESCO General History of Africa — 2026-11-21

### SRC-UNESCO-GHA-2026-001 — General History of Africa
- **Institution:** UNESCO
- **Type:** Institutional scholarly collection / research and educational resource
- **URL:** https://www.unesco.org/en/general-history-africa
- **Initiative launched:** 1964
- **Collection:** Volumes I–XI; UNESCO's current collection page describes collaboration among more than 550 historians and specialists and an International Scientific Committee with two-thirds African membership.
- **Accessed:** 2026-11-21
- **Use:** Continental historiography, source discovery, research methodology and curriculum design for BEFORE AFRICA.
- **Limitations:** A continental synthesis does not settle local Turkana, Ateker, linguistic, archaeological or oral-history questions. Inspect individual volumes and chapters; corroborate claims with specialist and community-grounded sources.
- **Rights:** Link to official records; check item-level terms before reproducing chapters, illustrations, maps or teaching materials.
- **Editorial label:** VERIFIED (institutional collection metadata); chapter-level claims require direct reading and claim-specific citations.



## BLACK HINTERLAND — BEFORE AFRICA and contemporary Africa baseline — 2026-11-22

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-BH-UNESCO-001 | UNESCO, General History of Africa, Volumes I–XI: https://www.unesco.org/en/general-history-africa | African historiography, prehistory, ancient and modern regional histories, Global Africa and diaspora | Collection-level source; cite individual volume/chapter/page for substantive claims. |
| SRC-BH-WPP-001 | UN DESA Population Division, World Population Prospects 2024: https://population.un.org/wpp/ | Official population estimates and projections to 2100 | State release, geography, scenario and reference year; projections are not census counts. |
| SRC-BH-AFDB-001 | African Development Bank, Africa’s Macroeconomic Performance and Outlook, November 2026: https://www.afdb.org/en/documents/africas-macroeconomic-performance-outlook-november-98553 | Latest dated continental macroeconomic forecast; November update projects 4.6% growth in 2026 and 4.5% in 2027 | Forecast, not final outturn; country and regional outcomes differ. Prefer this revision over May 2026 forecast. |
| SRC-BH-ITU-001 | ITU, Facts and Figures 2026: https://www.itu.int/itu-d/reports/statistics/facts-figures-2026/ | Internet use and digital development indicators; 2026 regional figure for Africa is 42% | ITU region definitions; distinguish use, coverage, affordability, quality and access. |
| SRC-BH-AU-001 | African Union, official portal: https://au.int/ | AU institutions, policy and continental governance | Official institutional source; policy statements do not prove implementation. |
| SRC-BH-A2063-001 | AU/AUDA-NEPAD, Agenda 2063 Second Ten-Year Implementation Plan 2024–2033: https://a2063.africa/publications/second-ten-year-implementation-plan-2024-to-2033 | Current Agenda 2063 delivery framework and seven Moonshots | Aspirations and implementation framework; evaluate outcomes independently. |
| SRC-BH-KEN-001 | Constitution of Kenya (2010), Parliament-hosted PDF: https://www.parliament.go.ke/sites/default/files/2017-05/The_Constitution_of_Kenya_2010.pdf | Constitutional text on sovereignty, language, culture, land, community land, rights and devolution | Primary legal text; interpret with case law, legislation and current institutional practice. |
| SRC-BH-KNBS-001 | Kenya National Bureau of Statistics: https://www.knbs.or.ke/ | Kenyan census, labour, economic and social statistics | Use the specific release, table, reference period and definitions. |
| SRC-BH-MAGICALKENYA-001 | Magical Kenya: https://magicalkenya.com/ | Official tourism-facing heritage and national representation | Promotional source; not independent historical or archaeological authority. |
| SRC-BH-WIKI-001 | Wikipedia, Kenya: https://en.wikipedia.org/wiki/Kenya | Preliminary orientation and bibliography discovery | Tertiary source only; verify substantive claims against primary and specialist sources. |

The canonical research framework is [BLACK HINTERLAND — BEFORE AFRICA](BLACK-HINTERLAND-BEFORE-AFRICA-MASTER-DOSSIER-2026-11-22.md). These entries identify sources for use; they do not claim exhaustive reading, independent replication or community approval. For current indicators, capture the source file, table number, download/access date and exact geography before publishing a number.


## Omarchy, Quickshell, Omaxian and Guix desktop architecture — 2026-11-22

### SRC-OMARCHY-RELEASE-2026-001 — Omarchy v4.5.0 release
- **Project:** Omarchy / omacom
- **Release:** v4.5.0, published 2026-11-05
- **URL:** https://github.com/omacom/omarchy/releases/tag/v4.5.0
- **Type:** Official software release and project-authored release notes
- **Use:** Establishes the release version and the project's reported scope: more than 740 merged pull requests, more than 180 contributors in twelve weeks, traditional desktop mode alongside tiling, Apple Silicon support and 50 interface languages.
- **Limitations:** Contributor and PR figures are project-reported release metrics; they do not establish active users, retention, revenue, reliability or long-term sustainability.
- **Editorial label:** VERIFIED (release metadata and wording); metrics remain project-reported.

### SRC-OMARCHY-QUATTRO-2026-001 — Omarchy v4.0.0 / Quattro
- **Project:** Omarchy / omacom
- **Release:** v4.0.0, published 2026-08-14
- **URL:** https://github.com/omacom/omarchy/releases/tag/v4.0.0
- **Type:** Official software release and project-authored release notes
- **Use:** Documents the move to a Quickshell-based desktop shell consolidating the bar, launcher, menus, notifications, OSD, control panels, lock screen and authentication agent.
- **Limitations:** Release notes establish the project's described architecture, not independent performance or reliability measurements.
- **Editorial label:** VERIFIED (release metadata and documented design); impact assessment is INTERPRETATION.

### SRC-QUICKSHELL-ABOUT-2026-001 — Quickshell official architecture overview
- **Project:** Quickshell
- **URL:** https://quickshell.org/about/
- **Type:** Official project documentation
- **Use:** Describes Quickshell as a desktop-shell toolkit based on QtQuick and QML, and lists integrations for windowing, compositor workspaces, PipeWire, BlueZ, authentication, power and media.
- **Limitations:** The list of integrations is not proof that every integration works identically across all compositors or distributions.
- **Editorial label:** VERIFIED (project description); compatibility must be tested per target.

### SRC-QT-QML-JS-2026-001 — Qt QML and JavaScript integration
- **Institution/project:** Qt Project
- **URL:** https://doc.qt.io/qt-6/qtqml-javascript-topic.html
- **Type:** Official language/runtime documentation
- **Use:** Documents that QML property bindings, signal handlers and methods can contain JavaScript expressions and that the QML engine provides a JavaScript host environment.
- **Limitations:** QML is not simply a browser application or ordinary JavaScript file; assess the actual QML/Qt runtime and code path rather than collapsing all Qt technology into web technology.
- **Editorial label:** VERIFIED (official language documentation). WARENA's policy disposition is a separate owner-directed decision.

### SRC-OMAXIAN-RELEASE-2026-001 — Omaxian v1.2.2
- **Project:** Omaxian / aozora
- **Release:** v1.2.2, published 2026-11-16
- **URL:** https://github.com/aozora/omaxian/releases/tag/v1.2.2
- **Repository:** https://github.com/aozora/omaxian
- **Type:** Official software release, repository metadata and README
- **Use:** Establishes the current release checked for the study and the project's stated purpose as an Omarchy-shell port for Debian-family systems using X11/XLibre and i3, without requiring Wayland, Hyprland or a specific init system.
- **Limitations:** A release and repository description do not prove compatibility with WARENA, Guix packaging, hardware support or independent validation of all listed features.
- **Editorial label:** VERIFIED (release metadata and repository description); WARENA suitability remains RESEARCH.

### SRC-GUIX-MANUAL-DESKTOP-2026-001 — GNU Guix configuration and generations
- **Project:** GNU Guix
- **URL:** https://guix.gnu.org/manual/en/
- **Configuration guide:** https://guix.gnu.org/manual/en/html_node/Using-the-Configuration-System.html
- **Type:** Official technical manual
- **Use:** Documents declarative system configuration, reconfiguration, system generations and rollback. The manual also documents `guix describe` for recording Guix/channel revisions.
- **Limitations:** These facilities do not automatically back up mutable user data, firmware, external services or every hardware-specific state. Documentation does not prove a WARENA host has been rebuilt or recovered.
- **Editorial label:** VERIFIED (documented Guix behaviour); WARENA host operation remains UNKNOWN until tested.

### SRC-RDE-UPSTREAM-2026-001 — RDE upstream repository
- **Project:** RDE / abcdw
- **URL:** https://github.com/abcdw/rde
- **Type:** Upstream source repository and project description
- **Use:** Identifies RDE as a Scheme-based framework for managing reproducible development environments and provides the upstream source of record.
- **Limitations:** Repository metadata is time-sensitive. A source repository or historical push date does not establish current maintenance activity, a pinned WARENA channel, Guix package availability or a successful local build.
- **Editorial label:** VERIFIED (repository identity and project description); current compatibility and maintenance status require a fresh review.


## FELOH ecosystem alignment and cooperative infrastructure records — 2026-11-24

The following are first-party project records. They establish the projects' documented positions and research status; they are not independent evidence that a technical capability is deployed or that every underlying external claim has been verified.

| Source ID | Source | Type / supports | Limits / review status |
|---|---|---|---|
| SRC-FELOH-ECOSYSTEM-001 | [NAKEBUSEN × WARENA Brand Platform & Narrative Constitution](https://github.com/donfelohke/feloh-corpus/blob/main/docs/NAKEBUSEN-WARENA-BRAND-PLATFORM-2026-11-24.md) | Founder-approved governance record for shared identity, narrative, domain authority, evidence and maturity controls | First-party policy; not legal incorporation or external etymological proof. Read and indexed 2026-11-24. |
| SRC-FELOH-ECOSYSTEM-002 | [FELOH Corpus Ecosystem Alignment](https://github.com/donfelohke/feloh-corpus/blob/main/docs/ECOSYSTEM-ALIGNMENT-2026-11-24.md) | Repository roles, documentation boundaries, cross-project evidence rules and website exclusion | First-party alignment record; does not certify full repository audit or CI status. Read and indexed 2026-11-24. |
| SRC-WARENA-NET-001 | [WARENA Cooperative Networking, Federation and Self-Hosted Services](https://github.com/donfelohke/WARENA/blob/main/docs/research/cooperative-networking-and-self-hosted-services-2026-11-23.md) | Research map for community access networking, GNUnet, Tor, federation, self-hosting, databases, USSD and GNU Taler | Research only; source-page statements and compatibility claims require independent review before implementation. Read and indexed 2026-11-24. |
| SRC-GENJE-NET-001 | [GENJE Cooperative Networks and Embodied Media](https://github.com/donfelohke/Genje/blob/main/docs/research/GENJE-COOPERATIVE-NETWORKS-AND-EMBODIED-MEDIA-2026-11-23.md) | Creator-controlled exchange, embodied media, consent, rights and cooperative archive questions | Research only; no network or archive implementation claimed. Read and indexed 2026-11-24. |
| SRC-FELOH-NET-001 | [Cooperative Digital Infrastructure — Cross-Domain Research Update](https://github.com/donfelohke/feloh-corpus/blob/main/docs/research/COOPERATIVE-DIGITAL-INFRASTRUCTURE-CROSS-DOMAIN-UPDATE-2026-11-23.md) | Cross-domain routing and conceptual distinctions between networking, federation, privacy, self-hosting and governance | First-party synthesis; external technical claims must be checked against the linked primary sources before adoption. Read and indexed 2026-11-24. |
| SRC-IKAI-NAME-001 | [IKAI Ecosystem Alignment](https://github.com/donfelohke/Ikai/blob/main/docs/ECOSYSTEM-ALIGNMENT-2026-11-24.md) | Current attribution and uncertainty status of the proposed IKAI name association | First-party statement of uncertainty, not etymological evidence. Read and indexed 2026-11-24. |

Do not count these records as independent sources when they repeat one another. For external technical standards and project documentation cited inside the specialist dossiers, create separate source records only after checking the exact source page, version, publication date and relevant passage.


## Cross-repository standards and Kenya evidence intake — 2026-11-24

These records were checked against the linked institutional, standards-body or publication pages on 2026-11-24. “Checked” here means the source identity, metadata and cited summary/passage were inspected; it does not imply a full clause-by-clause standards audit, complete paper review or independent replication.

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-ISO-25010-2023 | ISO/IEC 25010:2023, Product quality model, https://www.iso.org/standard/78176.html | Nine-characteristic ICT/software product-quality model for specification and evaluation | Standard abstract/page inspected; full text may require purchase. Use as an evaluation model, not certification evidence. |
| SRC-ISO-9241-210-2019 | ISO 9241-210:2019, Human-centred design for interactive systems, https://www.iso.org/standard/77520.html | Human-centred design principles and activities through interactive-system lifecycle | ISO page states confirmed current in 2025. Full normative text not reproduced here. |
| SRC-ISO-27001-2022 | ISO/IEC 27001:2022, Information security management systems, https://www.iso.org/standard/27001 | Requirements for an organisational information-security management system | Standard overview inspected; not a certification claim for any FELOH repository or business. |
| SRC-NIST-SSDF-001 | NIST SP 800-218, SSDF v1.1 (February 2022), https://csrc.nist.gov/pubs/sp/800/218/final | Secure software development practices across lifecycle | NIST publication abstract inspected; assess applicability and map actual controls. |
| SRC-SLSA-1.2-001 | SLSA v1.2 specification, https://slsa.dev/spec/v1.2/ | Source/build supply-chain security tracks and attestation formats | Approved specification pages inspected. A CI workflow alone does not establish a SLSA level. |
| SRC-SLSA-PROV-001 | SLSA Build Provenance v1.2, https://slsa.dev/spec/v1.2/build-provenance | Verifiable description of where, when and how build artefacts were produced | Specification page inspected; implementation and authenticity require actual attestations and verification. |
| SRC-SPDX-ISO-001 | ISO/IEC 5962:2021 / SPDX 2.2.1, https://www.iso.org/standard/81870.html | Standardised software package/component metadata exchange | ISO page inspected; SPDX metadata is not by itself a complete security or licence audit. |
| SRC-RB-DOCS-001 | Reproducible Builds documentation, https://reproducible-builds.org/docs/ | Deterministic build practices, build-environment recording and independent verification | Project documentation inspected; use pinned toolchain/source and independent rebuild logs for claims. |
| SRC-WCAG-22-001 | W3C WCAG 2.2, https://www.w3.org/TR/wcag/ | Testable web accessibility success criteria | W3C Recommendation; page inspected. Conformance requires criterion-by-criterion testing of the actual content and interaction states. |
| SRC-ISO-40500-2025 | W3C notice, “WCAG 2.2 Approved as an ISO Standard”, 2025-10-21, https://www.w3.org/WAI/news/2025-10-21/wcag22-iso/ | WCAG 2.2 approval as ISO/IEC 40500:2025 | Announcement inspected; consult ISO's publication for formal standard metadata and requirements. |
| SRC-OPENXR-REG-001 | Khronos OpenXR Registry, https://registry.khronos.org/OpenXR/ | OpenXR 1.1 API specifications, reference material, extensions and conformance test resources | Registry inspected; exact runtime, device, extension and driver support must be tested. |
| SRC-FAIR-2016-001 | Wilkinson et al., “The FAIR Guiding Principles for scientific data management and stewardship,” Scientific Data 3, 160018 (2016), https://doi.org/10.1038/sdata.2016.18 | Findable, Accessible, Interoperable and Reusable research data principles | Abstract/metadata inspected; FAIR does not confer consent or community authority. |
| SRC-CARE-2020-001 | Carroll et al., “The CARE Principles for Indigenous Data Governance,” Data Science Journal 19(1), 43 (2020), https://doi.org/10.5334/dsj-2020-043 | Collective Benefit, Authority to Control, Responsibility and Ethics; people- and purpose-oriented data governance | Peer-reviewed article metadata and abstract inspected; apply with relevant peoples/communities, not as a substitute for their authority. |
| SRC-UNESCO-ICH-2003-001 | UNESCO, Convention for the Safeguarding of the Intangible Cultural Heritage (2003), https://www.unesco.org/en/legal-affairs/convention-safeguarding-intangible-cultural-heritage | Convention scope and community-recognised intangible heritage | Official Convention text; legal applicability and national implementation require separate review. |
| SRC-UNESCO-ICH-ETHICS-2015-001 | UNESCO Ethical Principles for Safeguarding Intangible Cultural Heritage, https://ich.unesco.org/en/ethics-and-ich-00866 | Community primary role, transparent collaboration and free, prior, sustained and informed consent | Ethical principles are normative guidance within UNESCO's framework; adapt with local law and community authority. |
| SRC-CA-STAT-Q3-2025-26 | Communications Authority of Kenya, Third Quarter Sector Statistics Report FY2025/26 (1 Jan–31 Mar 2026), https://ca.go.ke/sites/default/files/2026-06/Sector%20Statistics%20Report%20Quarter%203%20%20FY%202025-2026.pdf | Active SIM subscriptions, mobile-data subscriptions, prepaid share, device counts and PAYG tariff tables | Operator-return statistics; CA states figures depend on provider returns. Active SIMs are not unique people. Cite exact table/page and reporting period. |
| SRC-CA-STAT-INDEX-001 | Communications Authority of Kenya, Statistics index, https://ca.go.ke/statistics | Quarterly sector-report update point | Index inspected; always select latest completed report and record its period, not the page crawl date. |
| SRC-KNBS-ECON-2026 | Kenya National Bureau of Statistics, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf | 2025 employment estimates: 21.6 million recorded jobs, estimated 18.1 million informal-sector employment and 822,100 new jobs; 87.2% of new jobs in informal sector | National aggregate; excludes rural small-scale agriculture and pastoral activities. Informal-sector count is estimated; not a local beauty-market estimate. |
| SRC-UASIN-GISHU-CRR-2025 | Uasin Gishu County Review Report 2025, https://nepadaprmkenya.go.ke/wp-content/uploads/2025/07/UASIN-GISHU-County-Review-Report-FINAL-Annual-report-2025-V2-print.pdf | County-reported MSME finance and capacity-building programme outputs | County report; reported outputs are not independent causal or impact evaluation. Attribute figures to the county. |
| SRC-UASIN-GISHU-CIDP-2023-27 | County Government of Uasin Gishu, CIDP 2023–2027, repository record https://repository.kippra.or.ke/items/4441f0be-b136-4021-a21c-8603f5969f54 | County planning priorities, targets and programme context | Planning document, not proof targets were achieved. Check relevant programme tables and subsequent performance reports. |
| SRC-EPRA-ENERGY-2025-26 | EPRA, Biannual Energy & Petroleum Statistics Report FY2025/26, https://epra.go.ke/sites/default/files/2026-03/Biannual%20Statistics%20Report%202025-2026.pdf | Electricity generation/supply, reliability indices, pricing and renewable-energy statistics | Extract exact indices, tariff class and period before local system sizing; national generation mix is not local outage reliability. |
| SRC-KEN-ICT-POLICY-INDEX-001 | Ministry of ICT, Policy Documents index, https://ict.go.ke/policy-documents | Entry point to Kenya Cloud Policy, Kenya AI Strategy 2025–2030 and implementation roadmap, draft National Broadband Strategy 2025–2030 and related policy | Index includes drafts and published instruments. Record each document's status; do not cite a draft as enacted policy. |
| SRC-KEN-AI-STRATEGY-2025 | Republic of Kenya, Kenya Artificial Intelligence Strategy 2025–2030 (March 2025), https://www.ict.go.ke/sites/default/files/2025-06/National-AI-Strategy_IMPLEMENTATION.pdf | National AI policy context, local-language research, local context and data-governance priorities | Strategy, not an AI statute or proof of implementation. Read the specific section/table for each claim. |
| SRC-ODPC-KEN-LAW-001 | Office of the Data Protection Commissioner, Kenya data-protection laws index, https://www.odpc.go.ke/data-protection-laws-kenya/ | Data Protection Act 2019 and 2021 General, Registration, and Complaints Handling and Enforcement Regulations | Official entry point; read current legal text and applicable guidance before operational decisions. |
| SRC-NACOSTI-NSERS-001 | NACOSTI National Scientific and Ethics Review System, Guidelines & SOPs, https://nsers.nacosti.go.ke/guidelines-sops/ | Research licensing, ethics review, research quality and relevant STI Act / 2014 regulations | Official index; applicability depends on activity and researcher/institution status. Seek NACOSTI/ethics-body guidance where uncertain. |
| SRC-AAD-TRACTION-001 | American Academy of Dermatology, “Hairstyles that pull can lead to hair loss”, https://www.aad.org/public/diseases/hair-loss/causes/hairstyles | Public dermatology guidance on traction alopecia risk from tight styles, including locs | Professional public guidance, not a diagnosis or Kenya-specific clinical protocol. Do not turn it into a blanket claim that locs cause hair loss. |
| SRC-TRACTION-ALOPECIA-2008 | “Determinants of marginal traction alopecia in African girls and women,” PubMed record, https://pubmed.ncbi.nlm.nih.gov/18694677/ | Observational research on hairstyle-related symptoms and traction alopecia risk | Study population, design and limitations matter; do not generalise beyond the studied population or claim causation from association alone. |
| SRC-KEN-OSH-2007 | Kenya Ministry of Labour, Occupational Safety and Health Act 2007 entry, https://www.labour.go.ke/laws-regulations | Official access point for workplace safety legislation | Read the Act and relevant regulations; this record does not establish a salon-specific licence or complete premises checklist. |
| SRC-KEN-PH-1986-2020 | Kenya Public Health Act, Cap. 242 (revised 2020 copy), https://extranet.who.int/cpcd/sites/default/files/public_file_repository/KEN_Kenya_Public-Health-Act_1986asof2020.pdf | Public-health and sanitation statutory framework | Secondary-hosted copy of Kenyan legislation; verify current legal text through Kenya Law / official gazette before compliance advice. |

### Evidence-derived local design questions

- CA's Q3 FY2025/26 prepaid share and mobile-device mix justify testing low-data, interruptible and device-diverse experiences; they do not establish an individual customer's connectivity or affordability.
- KNBS and Uasin Gishu reports justify studying informal and micro-enterprise operating conditions; they do not establish demand, pricing power or revenue for NAKEBUSEN.
- EPRA data should be used to derive realistic power assumptions only after the relevant tariff and reliability tables are extracted for the intended location.
- Kenya's Data Protection Act, ODPC regulations and NACOSTI framework require an applicability assessment before identifiable participant, client, image, voice, movement or location data is collected.
- CARE and UNESCO principles add authority, benefit, consent and ethical obligations that a simple open-data or public GitHub licence cannot replace.



## Specialist source extraction — optical systems, movement notation and local operations — 2026-11-24

The following sources were inspected for a first specialist extraction pass. The linked project documents are research addenda and proposed validation protocols, not evidence that the proposed tests or compliance actions have been completed.

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-GUIX-MANUAL-REPL-2026-001 | GNU Guix Reference Manual, [PDF](https://guix.gnu.org/manual/en/guix.pdf) | Channel pinning, `guix describe`, replication using saved channel commits and `guix time-machine` | Manual version must match the tested Guix revision; reproducible user-space packages do not reproduce firmware, mutable data or all hardware state. |
| SRC-OPENXR-REGISTRY-2026-001 | Khronos, [OpenXR Registry](https://registry.khronos.org/OpenXR/) | OpenXR 1.1 specifications, API references, extensions and conformance resources | Runtime/device/extension support must be checked on the actual target. Registry presence does not prove a WARENA or IKAI integration. |
| SRC-OPENXR-TIMING-2026-001 | Khronos, [OpenXR API reference — xrEndFrame](https://registry.khronos.org/OpenXR/specs/1.1/man/html/openxr.html) | Predicted display-time semantics and their relevance to motion judder/reprojection | XR frame timing is not a substitute for measuring physical camera-to-panel glass-to-glass latency. |
| SRC-ISO-3664-2025 | ISO, [ISO 3664:2025 — Viewing conditions](https://www.iso.org/standard/83759.html) | Controlled viewing conditions for reflective/transmissive image media | The 2025 edition supersedes 2009; its scope is not a mirror-display acceptance standard and it does not validate human appearance assessment. |
| SRC-ASTM-D1003-2021 | ASTM International, [ASTM D1003-21](https://store.astm.org/standards/d1003) | Haze and luminous transmittance measurement for transparent plastics | Plastic-specific scope; do not apply as a glass mirror test without a justified method and material match. Full standard may require purchase. |
| SRC-EN410-2026-001 | EN 410-1:2026, [standard catalogue record](https://standards.iteh.ai/catalog/standards/cen/a3922bba-1e6d-4625-a9c0-32d431c2160a/en-410-1-2026) | Glazing spectral transmittance/reflectance and luminous characteristics | Catalogue/preview source; confirm the current normative text and applicability to the selected mirror construction. |
| SRC-CIE-COLORIMETRY-001 | CIE, [Colorimetry, 4th Edition](https://cie.co.at/publications/colorimetry-4th-edition) | Colorimetric measurement framework | Use the correct edition, observer, illuminant, geometry and instrument; a colour-difference threshold alone is not an acceptance method. |
| SRC-LOC-DANCE-NOTATION-001 | Library of Congress, [Dance Notation Collection finding aid](https://findingaids.loc.gov/) (legacy PDF path returned 404; exact collection record not yet re-identified) | Archival existence and distinct use of Benesh and Labanotation scores | Finding aid, not a complete technical manual for either notation system; access/reuse rights must be separately assessed. |
| SRC-HARVARD-DANCE-NOTATION-001 | Harvard Library, [Primary Sources for Performing Arts Research: Dance Notation](https://guides.library.harvard.edu/c.php?g=1294023&p=9509243) | Research pathways and distinction among movement-notation systems | Library research guide; use original manuals and specialist training for technical transcription. |
| SRC-OSU-DANCE-NOTATION-001 | Ohio State University Department of Dance, [Research and notation resources](https://dance.osu.edu/research/dnb/resources) | Labanotation, Motif and movement-analysis research resources | Institutional resource index; inspect original works for exact method and terminology. |
| SRC-WATTS-BENESH-LABAN-2015 | Victoria J. Watts, “Benesh Movement Notation and Labanotation: From Inception to Establishment (1919–1977),” *Dance Chronicle* 38(3), 2015, [DOI](https://doi.org/10.1080/01472526.2015.1085227) | Comparative history and distinct development of Benesh and Labanotation | Scholarly article; not a substitute for notation manuals or practitioner authority. |
| SRC-UG-REVENUE-PORTAL-001 | Uasin Gishu County, [County Revenue Management Self Service Portal](https://revenue.uasingishu.go.ke/) | County service categories and official revenue workflow entry point | Portal categories do not determine NAKEBUSEN's legal classification or confirm its permit status. |
| SRC-UG-SBP-EPROC-2024 | Government of Kenya eProcedures, [Uasin Gishu single business permit procedure](https://eprocedures.investkenya.go.ke/procedure/378/step/2038?embed=true&includeSearch=true&l=en) | Published application route, calendar-year validity and stated applicant information | Procedure page last modified 2024; verify current fee schedule and requirements with the County. Historic estimated fees are not current quotations. |
| SRC-ELDORET-BUSINESS-PERMIT-001 | City of Eldoret, [Apply for business permit](https://eldoretcity.go.ke/services/apply-for-business-permit-eldoret) | Current City service guidance to confirm activity category and fee through County workflow | Does not confirm a specific business's permit status, classification or fee. |
| SRC-KEN-COUNTY-LICENSING-ACT-2024 | Republic of Kenya, [County Licensing (Uniform Procedures) Act, 2024](https://new.kenyalaw.org/akn/ke/act/2024/8/eng%402024-12-28/publication) | Uniform procedural principles for county licensing | Read with current regulations and county legislation; does not set an individual business's category or prove a licence has been issued. |
| SRC-KEN-COUNTY-LICENSING-REGS-2025 | Republic of Kenya, [County Licensing (Uniform Procedures) Regulations, 2025, Legal Notice 91](https://new.kenyalaw.org/akn/ke/act/ln/2025/91/eng%402025-05-30/source) | Regulations associated with county licensing procedures | Verify current consolidated text and relevant procedural provisions before legal reliance. |
| SRC-KEN-PUBLIC-HEALTH-CAP242-2022 | Republic of Kenya, [Public Health Act, Cap. 242](https://new.kenyalaw.org/akn/ke/act/1921/38/eng%402022-12-31) | National public-health statutory framework | Use current Kenyan text and relevant county rules. Do not substitute an unrelated “Public Health Act 2009” source with salon-specific provisions. |
| SRC-AAD-TRACTION-001 | American Academy of Dermatology, [Hairstyles that pull can lead to hair loss](https://www.aad.org/public/diseases/hair-loss/causes/hairstyles) | Professional public guidance on traction risk | General professional guidance, not a diagnosis, Kenya-specific clinical protocol or proof that all locs cause hair loss. |
| SRC-TRACTION-ALOPECIA-2008 | “Determinants of marginal traction alopecia in African girls and women,” [PubMed record](https://pubmed.ncbi.nlm.nih.gov/18694677/) | Study-specific research on marginal traction alopecia | Study population/design must be reviewed; do not generalise beyond the evidence or infer diagnosis. |

### Specialist research outputs linked to this intake

- [WARENA — Reproducible Systems and Real-Time I/O Validation](https://github.com/donfelohke/WARENA/blob/main/docs/REPRODUCIBLE-SYSTEMS-AND-REALTIME-IO-VALIDATION-2026-11-24.md) — proposed Guix reproducibility, supply-chain and native media benchmark protocol.
- [IKAI — M1 Optical and Display Bench Addendum](https://github.com/donfelohke/Ikai/blob/main/docs/IKAI-M1-OPTICAL-AND-DISPLAY-BENCH-ADDENDUM-2026-11-24.md) — scope-aware optical standards and test matrix.
- [GENJE — Movement Notation and Interoperability Validation](https://github.com/donfelohke/Genje/blob/main/docs/GENJE-MOVEMENT-NOTATION-AND-INTEROPERABILITY-VALIDATION-2026-11-24.md) — notation provenance and round-trip validation.
- [NAKEBUSEN — Eldoret Loc-Care Operations and Regulatory Verification](https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/ELDORET-LOC-CARE-OPERATIONS-AND-REGULATORY-VERIFICATION-2026-11-24.md) — county permit verification, hygiene controls and legal-status caveats.

These entries were checked for source identity, scope and the specific propositions summarised above on 2026-11-24. They do not imply complete reading of every full standard or law, independent field verification, completed testing or legal advice.


## NAKEBUSEN loc-care addendum — 27 November 2026

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-NAKEBUSEN-AAD-2026 | American Academy of Dermatology Association, [Hairstyles that pull can lead to hair loss](https://www.aad.org/public/diseases/hair-loss/causes/hairstyles) | Public clinical guidance on traction alopecia and tight hairstyles, including locs | Risk awareness only; not diagnosis, treatment or a service protocol. |
| SRC-NAKEBUSEN-BHP-2022 | “Historicizing black hair politics: A framework for contextualizing race politics,” *Sociology Compass*, [DOI](https://doi.org/10.1111/soc4.13015) | Scholarly framework for Black hair, power, racialisation and resistance | Review focused on Black women's hair politics in the Americas; do not generalise wholesale to Kenya. |
| SRC-NAKEBUSEN-KNBS-2026 | Kenya National Bureau of Statistics, [2026 Economic Survey](https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf) | National informal-sector estimates and broad economic context | Not a count of beauty workers, loc practitioners, salon customers or NAKEBUSEN market size. |

These sources support bounded risk-awareness and market-context statements in the addendum. They do not establish local Eldoret demand, a medical protocol or an addressable market estimate.


## GENJE livecoding, audiovisual and movement research — 27 November 2026

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-GENJE-TIDAL-DOCS | TidalCycles, [Documentation Reference](https://tidalcycles.org/docs/) and [Start Tidal](https://tidalcycles.org/docs/getting-started/tidal_start/) | Pattern language, Haskell embedding, editor/interpreter/audio-engine separation, SuperDirt and OSC/MIDI control | Upstream documentation; record exact installed version and tested integration before implementation claims. |
| SRC-GENJE-SUPERCOLLIDER | SuperCollider, [upstream repository](https://github.com/supercollider/supercollider) and [online documentation](https://doc.sccode.org/) | Audio server, language and IDE component roles; scsynth, supernova, sclang and scide | Upstream project description; validate version, build dependencies, platform support and actual audio-device behaviour. |
| SRC-GENJE-LMA | Laban/Bartenieff and Somatic Studies International, [Movement Analysis](https://labaninternational.org/scope-of-practice/movement-analysis/) | LMA/LBMS description and Body, Effort, Shape and Space framing | Institutional overview, not a substitute for primary Laban/Bartenieff texts or practitioner training; preserve context and observer subjectivity. |
| SRC-IKAI-RTABMAP | RTAB-Map / IntRoLab, [project overview](https://introlab.github.io/rtabmap/) and [C++ API](https://introlab.github.io/rtabmap/api/latest/) | RGB-D, stereo and lidar graph-based SLAM, loop closure and map processing | Project documentation; benchmark on target sensors and hardware; does not validate IKAI distributed-map reconciliation. |
| SRC-IKAI-ORBSLAM3 | UZ-SLAMLab, [ORB-SLAM3 upstream repository](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Visual, visual-inertial and multi-map SLAM across monocular, stereo and RGB-D inputs | Upstream project and GPLv3 licence require review; not evidence of suitability for a specific IKAI device. |

These sources support the bounded statements in the GENJE livecoding research and the IKAI technical comparison. They do not establish a tested GENJE performance rig, validated IKAI integration, measured performance or completed field research.


## African intellectual history, Turkana knowledge and research governance — 2026-12-02

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-SAGE-007 | Oruka, H. Odera, *Sage Philosophy: Indigenous Thinkers and Modern Debate on African Philosophy* (1990), Brill record: https://www.degruyterbrill.com/document/isbn/9789004452268/html | Primary interview collection, Oruka's method and debate structure | Verify exact edition, page and wording before quotation; publisher record is not the book text |
| SRC-SAGE-008 | Presbey, Gail M. (1997), “Who Counts as a Sage? Problems in the Further Implementation of Sage Philosophy,” *Quest: Philosophical Discussions* 11(1–2):53–65, https://philpapers.org/rec/PREWCA | Criteria, implementation and extension debates | Secondary philosophical critique; examine full text |
| SRC-SAGE-009 | Presbey, Gail M. (2007), “Sage Philosophy: Criteria that Distinguish It from Ethnophilosophy and Make It a Unique Approach within African Philosophy,” *Philosophia Africana* 10(2):127–160, https://www.africabib.org/rec.php?RID=306107848 | Criteria and distinctions between sage philosophy and ethnophilosophy | Bibliographic record and abstract; obtain full article |
| SRC-SAGE-010 | Presbey, Gail M. (2002), “African Sage Philosophy and Socrates,” *International Philosophical Quarterly* 42(2):177–192, DOI https://doi.org/10.5840/ipq20024223 | Interviewer role and dialogue-method comparison | Secondary article; use as interpretation, not Oruka's own account |
| SRC-SAGE-011 | Okeregbe, Anthony & Falaiye, Muyiwa, “Women Sages in Male Epistemic Spaces,” Brill chapter, DOI https://doi.org/10.1163/9789004701441_011 | Gendered epistemic authority and critique of the sage project | Critical interpretation; preserve competing readings and source counts |
| SRC-SAGE-012 | Angelo, Anaïs (2022), “Women in African Philosophy,” Oxford Research Encyclopedia, DOI https://doi.org/10.1093/acrefore/9780190277734.013.500 | Women's professional status, feminist philosophy and canon formation | Reference article; access and scope limitations apply |
| SRC-KENYA-001 | Nyarwath, Oriare (2012), “H. Odera Oruka: a biographical sketch,” University of Nairobi repository: https://erepository.uonbi.ac.ke/items/cc6d8d12-c5f0-4575-993c-82cfd94ebd95 | Oruka biography, institutional history and bibliography | Secondary biography; verify claims against cited primary records |
| SRC-KENYA-002 | Masolo, D. A. (1994), *African Philosophy in Search of Identity*, Indiana University Press: https://iupress.org/9780253207753/african-philosophy-in-search-of-identity/ | History and debates in African philosophy | Publisher catalogue; consult the book for argument and page references |
| SRC-KENYA-003 | Mbaya, Henri & Cezula, Ntozakhe (2019), “Contribution of John S Mbiti to the study of African religions and African theology and philosophy,” DOI https://doi.org/10.17570/stj.2019.v5n3.a20 | Scholarly reception of Mbiti's work | Secondary article; distinguish theology, religious studies and philosophy |
| SRC-KENYA-004 | “Questions of Canon Formation and the Future of the History of Philosophy in Africa” (2015), https://scielo.org.za/scielo.php?pid=S1561-40182015000200005&script=sci_arttext | Canon formation and historiography debates | Secondary article; not a complete map of Kenyan thought |
| SRC-TURKANA-001 | Lamphear, John, “The People of the Grey Bull: The Origin and Expansion of the Turkana,” *Journal of African History*: https://www.cambridge.org/core/journals/journal-of-african-history/article/abs/people-of-the-grey-bull-the-origin-and-expansion-of-the-turkana/9C79C2441CF752EA7B9403621133FF49 | Oral traditions and Turkana historical reconstruction | Specific traditions and author's analysis; not a universal account |
| SRC-TURKANA-002 | Opiyo et al. (2015), “Drought Adaptation and Coping Strategies Among the Turkana Pastoralists of Northern Kenya,” DOI https://doi.org/10.1007/s13753-015-0063-4 | Household strategies, mobility and drought adaptation | Defined sample, region and period; avoid generalising to all Turkana |
| SRC-TURKANA-003 | Derbyshire et al. (2021), “Divining the Future: Making Sense of Ecological Uncertainty in Turkana, Northern Kenya,” https://www.mdpi.com/2073-445X/10/9/885 | Ethnographic analysis of ecological uncertainty and livelihood change | Fieldwork-specific interpretation; consult full methods |
| SRC-TURKANA-004 | “Diversity and utilization of indigenous wild edible plants and their contribution to food security in Turkana County, Kenya” (2023), https://doi.org/10.3389/fsufs.2023.1113771 | Participant-reported wild edible plant knowledge | Participant and botanical identification limits; gender/livelihood differences need contextual analysis |
| SRC-TURKANA-005 | Situma, Martin (2024), “A Pragmatic Analysis of the Significance of Turkana Proverbs,” https://doi.org/10.47772/IJRISS.2024.801190 | Contextual/pragmatic interpretation of Turkana proverbs | One study; not a comprehensive corpus |
| SRC-METHOD-001 | Oral History Association, “Principles and Best Practices”: https://oralhistory.org/principles-and-best-practices-revised-2018/ | Consent, collaboration, preparation, preservation and access | Professional guidance; not Kenyan law or ethics approval |
| SRC-METHOD-002 | UNESCO, “Ethics and Intangible Cultural Heritage”: https://ich.unesco.org/en/sustainable-development-and-ich-00866 | Community role, free prior sustained informed consent, customary access and benefit | Ethical framework; adapt to local law and community protocol |
| SRC-METHOD-003 | Global Indigenous Data Alliance / Research Data Alliance, “CARE Principles for Indigenous Data Governance”: https://www.rd-alliance.org/app/uploads/2024/04/CARE20Principles20for20Indigenous20Data%20Governance_FINAL_Sept2006202019.pdf | Collective Benefit, Authority to Control, Responsibility and Ethics | Governance framework; does not replace community-specific rights or law |
| SRC-DNA-001 | Salem et al. (2025), “Ancient DNA from the Green Sahara reveals ancestral North African lineage,” *Nature* 641:144–150, DOI https://doi.org/10.1038/s41586-025-08793-7 | Genome-wide results from two Takarkori individuals | Two individuals and one site; model-dependent; no modern ethnic identity inference |
| SRC-DNA-002 | Jakobsson et al. (2026), “Homo sapiens-specific evolution unveiled by ancient southern African genomes,” *Nature* 650:156–163, DOI https://doi.org/10.1038/s41586-025-09811-4 | 28 ancient southern African genomes and population-history analyses | Sample and coverage are uneven; not a census of southern Africa or an ethnic map |

These entries provide stable discovery and citation routes. They do not certify that every full text, dataset, supplementary file or archival record has been acquired and exhaustively reviewed. Research dossiers must continue to state their review depth and limitations.


## AES confederation and regional sovereignty sources — 2026-12-12

### SRC-AES-20261212-001 — Treaty establishing the Confederation of Sahel States
- **Date/adoption:** 6 July 2024, Niamey.
- **Issuing parties:** Burkina Faso, Mali and Niger.
- **Type:** Primary legal instrument; official PDF hosted by Burkina Faso's national broadcaster.
- **URL:** https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf
- **Use:** Membership, principles, organs, competencies, dispute settlement, ratification and entry-into-force provisions.
- **Limitations:** Legal interpretation requires full article-level review, authenticated ratification/depositary records and all additional protocols. Treaty text does not prove implementation.
- **Review status:** PRIMARY SOURCE IDENTIFIED; full legal review pending.

### SRC-AES-20261212-002 — Presidency of Faso, adoption statement
- **Title:** “Consolidation de l’AES : les Chefs d’Etat adoptent le traité portant création de la confédération”.
- **Date:** 7 July 2024.
- **Type:** Official presidential communication.
- **URL:** https://www.presidencedufaso.bf/consolidation-de-laes-les-chefs-detat-adoptent-le-traite-portant-creation-de-la-confederation/
- **Use:** Contemporaneous official account of the Niamey summit and confederal treaty adoption.
- **Limitations:** Government account; not independent implementation assessment.
- **Review status:** SOURCE PAGE REVIEWED.

### SRC-AES-20261212-003 — Burkina Faso Transitional Legislative Assembly treaty approval
- **Date:** 27 March 2025.
- **Type:** Official legislative institutional report.
- **URL:** https://www.assembleenationale.bf/144
- **Use:** Burkina Faso's approval process and the institution's explanation of treaty Article 25 and ratification.
- **Limitations:** One member state's legislative record; does not replace depositary confirmation for all three states.
- **Review status:** SOURCE PAGE REVIEWED.

### SRC-AES-20261212-004 — ECOWAS withdrawal statement
- **Date:** 29 January 2025.
- **Type:** Official regional institutional statement.
- **URL:** https://www.ecowas.int/press-statement-2/
- **Use:** Effective date of withdrawal and ECOWAS-requested transitional treatment of identity documents, trade and visa-free movement.
- **Limitations:** Records ECOWAS's stated measures at publication; subsequent practice and legal changes require fresh verification.
- **Review status:** SOURCE PAGE REVIEWED.

### SRC-AES-20261212-005 — ECOWAS chief negotiator appointment
- **Date:** 29 March 2026; appointment dated 23 March 2026.
- **Type:** Official ECOWAS institutional statement.
- **URL:** https://www.ecowas.int/ecowas-appoints-h-e-dr-lansana-kouyate-as-chief-negotiator-to-lead-negotiations-with-the-countries-of-the-sahel-states-alliance-aes/
- **Use:** Evidence of an ECOWAS negotiation channel with AES states.
- **Limitations:** Appointment and mandate do not establish a concluded agreement or restored membership.
- **Review status:** SOURCE PAGE REVIEWED.

### SRC-AES-20261212-006 — ISS analysis of the AES Unified Force
- **Authors:** Leylatou Saïdou Daoura and Rahinatou Leïla Salia.
- **Title:** “Will the AES Unified Force succeed where the G5 Sahel failed?”
- **Date:** 4 March 2026.
- **Type:** Independent policy analysis, Institute for Security Studies.
- **URL:** https://issafrica.org/iss-today/will-the-aes-unified-force-succeed-where-the-g5-sahel-failed
- **Use:** Institutional context and external analysis of the Unified Force; the reported 6,000-person figure is date-bound and attributed to the article.
- **Limitations:** Not an official force register, independently audited operational assessment or current order of battle.
- **Review status:** SOURCE PAGE REVIEWED.

### SRC-AES-20261212-007 — IMF Burkina Faso 2026 Article IV / programme review
- **Type:** IMF country report and programme review.
- **URL:** https://www.elibrary.imf.org/view/journals/002/2026/207/article-A001-en.xml
- **Use:** Burkina Faso-specific macroeconomic, fiscal, security, humanitarian and political-transition context reported by IMF staff and authorities.
- **Limitations:** Country-specific; projections, staff assessments and authorities' targets must remain separately attributed. Does not represent Mali or Niger.
- **Review status:** REPORT PAGE AND EXTRACTED PASSAGES REVIEWED; full annex and table audit pending.

### SRC-AES-20261212-008 — African Peer Review Mechanism, Burkina Faso Country Review Report No. 9
- **Type:** African Union / APRM country review report.
- **URL:** https://pap.laws.africa/akn/aa-au/doc/report/2008-05-31/aprm-country-review-report-no-9-burkina-faso/eng@2008-05-31/source.pdf
- **Use:** Historical chronology distinguishing the 11 December 1958 proclamation of the Republic of Upper Volta from independence on 5 August 1960.
- **Limitations:** Historical report, not current country-status evidence.
- **Review status:** SOURCE PAGE AND CHRONOLOGY EXTRACT REVIEWED.

### SRC-AES-20261212-009 — United Nations Treaty Series, Upper Volta independence declaration
- **Date:** 1960.
- **Type:** Contemporaneous international treaty-series record.
- **URL:** https://treaties.un.org/doc/Publication/UNTS/Volume%20375/v375.pdf
- **Use:** Upper Volta's declaration that it acceded to full independence on 5 August 1960.
- **Limitations:** Historical legal record; does not explain all domestic political developments surrounding independence.
- **Review status:** SOURCE PAGE REVIEWED.

These sources support an initial legal, institutional, regional and historical baseline. They do not establish the confederation's overall performance or the full implementation of its treaty.


## Kenya local–regional–continental geopolitical atlas — 2026-12-14

### SRC-KRCLA-20261214-001 — Constitution of Kenya, 2010
- Institution: Republic of Kenya; primary legal instrument.
- URL: https://kenyalaw.org/akn/ke/act/2010/constitution
- Accessed: 2026-12-14.
- Use: Articles 6, 174–189 and Fourth Schedule; devolution, allocation of national/county functions and intergovernmental cooperation.
- Limits: Legal allocation does not prove adequate funding or implementation.
- Review: Official legal text identified; detailed article-level review remains open.

### SRC-KRCLA-20261214-002 — KNBS, Gross County Product 2025
- Institution: Kenya National Bureau of Statistics; official statistical publication; reference period 2020–2024.
- URL: https://www.knbs.or.ke/wp-content/uploads/2025/12/2025-Gross-County-Product.pdf
- Accessed: 2026-12-14.
- Use: County economic output, sector structure and geographic concentration.
- Limits: GCP is not household welfare, county revenue, distribution or a complete measure of informal activity.
- Review: Published summary reviewed; full 47-county table extraction pending.

### SRC-KRCLA-20261214-003 — KNBS, Economic Survey 2026
- Institution: Kenya National Bureau of Statistics; official statistical publication; principally 2025 data.
- URL: https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Accessed: 2026-12-14.
- Use: National merchandise trade, partner-country trade and KPA port/transit statistics.
- Limits: National totals do not identify county origin, ownership or domestic value retained; port figures may be provisional.
- Review: Published table extracts reviewed; complete workbook reconciliation pending.

### SRC-KRCLA-20261214-004 — KNBS, Leading Economic Indicators, July 2026
- Institution: Kenya National Bureau of Statistics; official monthly statistical release.
- URL: https://www.knbs.or.ke/wp-content/uploads/2026/09/Kenya-Leading-Economic-Indicators-July-2026.pdf
- Accessed: 2026-12-14.
- Use: Monthly merchandise trade and partner-country snapshot.
- Limits: A single month is not an annual trend.
- Review: Summary extract reviewed.

### SRC-KRCLA-20261214-005 — EAC Partner States
- Institution: East African Community; official membership page.
- URL: https://www.eac.int/eac-partner-states/
- Accessed: 2026-12-14.
- Use: Published list of eight Partner States.
- Limits: Mutable webpage; verify legal status against Treaty/accession instruments when required.
- Review: Official page reviewed.

### SRC-KRCLA-20261214-006 — EAC Regional High-Level Dialogue on Trade Barriers
- Institution: East African Community; 19 February 2026; official institutional statement.
- URL: https://www.eac.int/press-releases/157-trade/3461-eac-convenes-regional-high-level-dialogue-to-address-trade-barriers-and-advance-regional-growth
- Accessed: 2026-12-14.
- Use: EAC statement that intra-EAC trade remained approximately 15% of total trade and estimated potential was 30–50% or higher.
- Limits: Potential range is an institutional estimate, not an observed share or guaranteed forecast.
- Review: Official statement reviewed.

### SRC-KRCLA-20261214-007 — Seventh EAC Development Strategy, 2026/27–2030/31
- Institution: East African Community; official regional strategy.
- URL: https://www.eac.int/documents?Itemid=297&controller=download&file=7df2702b-e3bd-4a6f-8418-8974a3f5a76b&name=7th+EAC+Development+Strategy+300326+Abridged+Version+e-1.pdf.pdf&task=download.file
- Accessed: 2026-12-14.
- Use: Current five-year strategy, integration pillars and development priorities.
- Limits: Targets are planning statements, not completed outcomes.
- Review: Abridged strategy identified; full indicator extraction pending.

### SRC-KRCLA-20261214-008 — IGAD 74th Extraordinary Council of Ministers communiqué
- Institution: Intergovernmental Authority on Development; September 2026; official communiqué.
- URL: https://igad.int/communique-of-the-74th-extraordinary-session-of-the-igad-council-of-ministers/
- Accessed: 2026-12-14.
- Use: Sudan's resumption of full membership in February 2026; communiqué references seven member states; records five 2023 Treaty ratification/deposit states and the two-thirds threshold.
- Limits: Read with treaty text, depositary notices and subsequent membership decisions. Do not silently reconcile seven-state wording with older eight-state publications.
- Review: Official communiqué reviewed; legal status and effective-date notice require separate verification.

### SRC-KRCLA-20261214-009 — IGAD Treaty, 2023
- Institution: Intergovernmental Authority on Development; official treaty explainer.
- URL: https://igad.int/treaty/
- Accessed: 2026-12-14.
- Use: Treaty areas of cooperation, ratification threshold and published entry-into-force explanation.
- Limits: Explainer is not a substitute for authenticated treaty text and depositary instruments.
- Review: Official explainer reviewed.

### SRC-KRCLA-20261214-010 — African Union Member States
- Institution: African Union; official membership page.
- URL: https://au.int/en/AU_Member_States
- Accessed: 2026-12-14.
- Use: AU's published list of 55 Member States and accession chronology.
- Limits: Membership, participation, suspension and recognition are distinct.
- Review: Official page reviewed.

### SRC-KRCLA-20261214-011 — COMESA Annual Report 2025
- Institution: Common Market for Eastern and Southern Africa; official annual report.
- URL: https://www.comesa.int/wp-content/uploads/2026/10/annual-report-2025-final_PRINTEC.pdf
- Accessed: 2026-12-14.
- Use: Published 21-member-state roster and institutional activity.
- Limits: Membership does not prove uniform implementation or preference utilisation.
- Review: Summary reviewed; programme/performance tables require extraction.

### SRC-KRCLA-20261214-012 — EPRA Energy and Petroleum Statistics Report, year ended 30 June 2026
- Institution: Energy and Petroleum Regulatory Authority, Kenya; official regulatory statistical report.
- URL: https://epra.go.ke/sites/default/files/2026-09/Energy%20%26%20Petroleum%20Statistics%20Report%202026.pdf
- Accessed: 2026-12-14.
- Use: Electricity imports, source-country breakdown and share of total energy supplied.
- Limits: Preserve GWh, fiscal-year period and denominator. The report contains an internal discrepancy: Chapter 2 states 1,913.66 GWh and provides source-country components summing to approximately that total; Chapter 4 states 1,931.72 GWh. Both passages report 12.19% of total energy supplied. Reconcile with EPRA before using one total as definitive. Imports alone do not establish vulnerability.
- Review: Published extract reviewed; tariff and contract analysis pending.

These sources establish an initial legal, statistical and institutional baseline. They do not constitute a complete county panel, corridor audit, bilateral-agreement inventory, GIS layer or community-impact study.


## Africa justice, sovereignty and self-determination — source set

The following source records support the dated research baseline at [Africa: Justice, Sovereignty and Self-Determination](research/africa-justice-sovereignty/AFRICA-JUSTICE-SOVEREIGNTY-RESEARCH-BASELINE-2026-12-13.md). Retrieval date for this batch: 13 December 2026. Page screening is not equivalent to full-text extraction or claim verification.

| Source ID | Source / date | Type | Use and limitation |
|---|---|---|---|
| SRC-AFR-20261213-001 | African Charter on Human and Peoples' Rights (1981; in force 1986), https://achpr.au.int/index.php/en/charter/african-charter-human-and-peoples-rights | Primary regional treaty | Articles 19–24; interpret with treaty status and jurisprudence. |
| SRC-AFR-20261213-002 | ICCPR, https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-civil-and-political-rights | Primary UN treaty | Article 1 self-determination; not a case-specific legal opinion. |
| SRC-AFR-20261213-003 | ICESCR, https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-economic-social-and-cultural-rights | Primary UN treaty | Article 1 and resource/development language. |
| SRC-AFR-20261213-004 | UNGA A/RES/80/250 (25 March 2026), https://digitallibrary.un.org/record/4107547 | Primary resolution / vote record | Resolution and 123–3–52 vote; not a court judgment or quantified award. |
| SRC-AFR-20261213-005 | CERD General Recommendation No. 40, CERD/C/GC/40 (August 2026), https://www.ohchr.org/en/documents/general-comments-and-recommendations/general-recommendation-no40-reparatory-justice-harms | UN treaty-body guidance | Reparatory justice interpretation; advance unedited version and not a court judgment. |
| SRC-AFR-20261213-006 | AU AUCER/AULER Fourth Joint Meeting (10–11 December 2026), https://au.int/en/newsevents/20261210/fourth-joint-meeting-african-union-committee-experts-reparations-aucer-and | Official AU event record | Institutional process and next steps; does not prove final CAP or remedy delivery. |
| SRC-AFR-20261213-007 | AUC/OECD, Africa's Development Dynamics 2026, https://www.oecd.org/en/publications/2026/11/africa-s-development-dynamics-2026_9d129033/full-report/overview_1ff5513b.html | Institutional report | Debt and fiscal aggregates; country variation and methods must be retained. |
| SRC-AFR-20261213-008 | UNCTAD Policy Brief No. 82 (28 September 2020), https://unctad.org/publication/curbing-illicit-financial-flows-finance-sustainable-development-africa | Institutional policy brief | US$88.6bn capital-flight estimate for 2013–2015; not a 2026 IFF total. |
| SRC-AFR-20261213-009 | UN INC sixth session (30 November–10 December 2026), https://indico.un.org/event/1026153/overview | Official UN session record | Negotiation schedule and session materials; not proof of a final convention. |
| SRC-AFR-20261213-010 | AfDB, Africa Industrialisation Index 2025 (24 May 2026), https://www.afdb.org/en/documents/africa-industrialisation-index-2025 | Institutional report | Manufacturing value-added and global-share indicators; inspect methodology and country tables. |
| SRC-AFR-20261213-011 | AU, Africa Mining Vision, https://www.au.int/en/ti/amv/about | Official policy framework | Developmental mining approach; adoption is not implementation evidence. |
| SRC-AFR-20261213-012 | AU, Africa's Green Minerals Strategy (18 March 2025), https://www.au.int/en/documents/20250318/africas-green-minerals-strategy-agms | Official policy framework | Value addition and regional industrialisation objectives; outcomes remain to be measured. |
| SRC-AFR-20261213-013 | AU AfCFTA Agreement, https://au.int/en/treaties/agreement-establishing-african-continental-free-trade-area | Primary treaty / status list | Adoption and treaty text; current treaty metadata page displays 22 May 2019, which conflicts with AU's 2019 operational-phase decision and WTO record showing 30 May 2019. Preserve the discrepancy and consult Article 23/depositary chronology. |
| SRC-AFR-20261213-014 | tralac AfCFTA ratification snapshot (7 September 2026), https://www.tralac.org/resources/infographic/13795-status-of-afcfta-ratification.html | Secondary dated legal-status tracker | 50 deposits reported as at 4 September 2026; not preference utilisation. |
| SRC-AFR-20261213-015 | World Bank, Integrating Africa: From Threads to Hubs (August 2026), https://www.worldbank.org/en/news/press-release/2026/08/28/whats-next-for-africas-integration-agenda | Institutional report | Regional production and modelled services-trade scenario; scenario is not observed impact. |
| SRC-AFR-20261213-016 | FAO, The State of Food Security and Nutrition in the World 2026, https://www.fao.org/publications/fao-flagship-publications/the-state-of-food-security-and-nutrition-in-the-world/2026/en | Official report and SDG 2.1.1 indicator data | 2025 hunger and food-insecurity estimates; distinguish undernourishment from moderate/severe food insecurity. |
| SRC-AFR-20261213-017 | Tracking SDG 7: The Energy Progress Report 2026, https://trackingsdg7.esmap.org/downloads | Joint SDG 7 agency report and data portal | Sub-Saharan Africa electricity and clean-cooking access; corroborating joint release dated 24 June 2026: https://www.who.int/news/item/24-06-2026-655-million-people-still-living-without-electricity-underscore-urgent-need-to-deliver-on-universal-energy-access-target. |
| SRC-AFR-20261213-018 | AU Continental AI Strategy (published 9 August 2024), https://au.int/en/documents/20240809/continental-artificial-intelligence-strategy | Official policy framework | Strategy and policy intent; not evidence of national capability. |
| SRC-AFR-20261213-019 | AU Data Policy Framework (28 July 2022), https://au.int/en/documents/20220728/au-data-policy-framework | Official policy framework | Data governance and shared data-space objectives; not proof of control of digital infrastructure. |
| SRC-AFR-20261213-020 | AU Agenda 2063 Second Ten-Year Implementation Plan (2024–2033), https://a2063.africa/publications/second-ten-year-implementation-plan-2024-to-2033 | Official plan | Seven Moonshots and delivery framework. |
| SRC-AFR-20261213-021 | AU Commission Agenda 2063 progress readout (18 June 2026), https://www.au.int/pt/node/46540 | Official institutional readout | 53% reported programme performance; not a sovereignty or development score. |
| SRC-AFR-20261213-022 | AU Executive Council Decision EX.CL/Dec.1360(XLIX) (29 July 2026), https://africanlii.org/en/akn/aa-au/doc/decision/2026-07-29/1360/eng%402026-07-29 | Official decision reproduced by AfricanLII | First biennial progress report decision; verify against AU source archive where available. |
| SRC-AFR-20261213-023 | AU Security Council reform readout (11 May 2026), https://au.int/en/pressreleases/20260511/auc-chairperson-reaffirmed-africas-position-un-security-council-reform | Official AU position | Ezulwini/Sirte common position; does not establish UN reform adoption. |
| SRC-AFR-20261213-024 | ECOWAS withdrawal statement (29 January 2025), https://www.ecowas.int/press-statement-2/ | Official regional organisation statement | Withdrawal effective date and transitional arrangements. |
| SRC-AFR-20261213-025 | CESR sixth UN tax session tracker (December 2026), https://www.cesr.org/tracking-the-un-tax-convention-updates-from-the-sixth-negotiating-session/ | Civil-society analysis | Stakeholder and negotiation analysis; not an official agreed outcome. |


### SRC-AFR-20261213-026 — African Union Assembly, Decision on launch of AfCFTA operational phase (July 2019)
- **Type:** Primary AU Assembly decision.
- **URL:** https://au.int/sites/default/files/decisions/37553-ext_assembly_au_dec_1-3_xii_e.pdf
- **Use:** Records the twenty-second instrument deposit on 29 April 2019 and states that the Agreement entered into force on 30 May 2019.
- **Limitations:** Official decision; retain the conflicting date displayed on the current AU treaty metadata page as a source-metadata discrepancy.
- **Review status:** OFFICIAL DECISION PAGE SCREENED; exact paragraph 2–3 checked.

### SRC-AFR-20261213-027 — World Trade Organization, Regional Trade Agreements database — AfCFTA
- **Type:** WTO notification record.
- **URL:** https://rtais.wto.org/UI/PublicShowRTAIDCard.aspx?rtaid=1086
- **Use:** Lists entry into force as 30 May 2019.
- **Limitations:** WTO notification record; not the AU depositary's original notice.
- **Review status:** SOURCE-PAGE METADATA SCREENED.


### SRC-AFR-20261213-028 — Treaty establishing the Confederation of Sahel States (AES), adopted at Niamey 6 July 2024
- **Type:** Treaty text, hosted by Radiodiffusion Télévision du Burkina (RTB).
- **URL:** https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf
- **Use:** Article 2 establishes the confederation between Burkina Faso, Mali and Niger; Article 25 provides that the treaty enters into force on deposit of the last instrument of ratification; signature page records adoption at Niamey on 6 July 2024.
- **Limitations:** Treaty text is not itself proof that all ratification instruments were deposited. Verify depositary notices and each state's constitutional process.
- **Review status:** PDF source text screened; Article 2, Article 25 and signature page checked.

### SRC-AFR-20261213-029 — Presidency of Faso, “Consolidation de l’AES : les Chefs d’Etat adoptent le traité portant création de la confédération” (7 July 2024)
- **Type:** Official presidential announcement.
- **URL:** https://www.presidencedufaso.bf/consolidation-de-laes-les-chefs-detat-adoptent-le-traite-portant-creation-de-la-confederation/
- **Use:** Confirms the 6 July 2024 Niamey summit and adoption of the confederation treaty by the three heads of state.
- **Limitations:** Official government account; treaty wording and entry-into-force conditions must be taken from the treaty text.
- **Review status:** Official page screened.


### SRC-AFR-20261213-030 — United Nations Security Council document S/2023/695, Liptako-Gourma Charter
- **Date:** 2023.
- **Type:** UN document reproducing the charter establishing the Alliance of Sahel States between Burkina Faso, Mali and Niger.
- **URL:** https://digitallibrary.un.org/record/4023359/files/S_2023_695-EN.pdf
- **Use:** Primary documentary record for the charter and the three contracting parties.
- **Limitations:** Charter text establishes the founding agreement and stated purposes, not subsequent performance or current security outcomes.
- **Review status:** DOCUMENT AND ENCLOSURE SCREENED.


## The Land Before Kenya — evidence refresh · 11 December 2026

### SRC-LBK-20261211-001 — Namorotukunan and early Oldowan technology

Braun, D. R., Palcu Rolier, D. V., Advokaat, E. L., Archer, W., Baraki, N. G., et al. (2025). “Early Oldowan technology thrived during Pliocene environmental change in the Turkana Basin, Kenya.” *Nature Communications*, 16, 9401. DOI: https://doi.org/10.1038/s41467-025-64244-x  
**Use:** Three archaeological horizons at Namorotukunan (FwJj 52), c. 2.75, 2.58 and 2.44 Ma; Oldowan lithics and faunal evidence.  
**Limits:** Site-specific; no language, ethnicity or modern continuity inference.

### SRC-LBK-20261211-002 — Pleistocene lacustrine-margin dynamics

Beck, C. C., Feibel, C. S., van der Lubbe, J., Lupien, R., Alexander, E., Campisano, C. J., & Cohen, A. S. (2026). “Pleistocene record of a dynamic, fluctuating lacustrine margin from the Turkana Basin, Kenya.” *Quaternary Science Reviews*, 389, 110097. DOI: https://doi.org/10.1016/j.quascirev.2026.110097  
**Use:** Core-based reconstruction of Paleolake Lorenyang and lacustrine-margin fluctuation c. 1.9–1.4 Ma.  
**Limits:** Sampled-core and reconstruction scope; not a complete shoreline map or deterministic behavioural explanation.

### SRC-LBK-20261211-003 — Omo source-to-sink sediment contribution

Poirier, P., Nutz, A., Godard, V., Ragon, T., Gassier, G., & Schuster, M. (2026). “27 million years of sediment production in the Omo River catchment and contribution to the sedimentation in the Turkana Depression (EARS, Kenya/Ethiopia).” *Journal of African Earth Sciences*, 243, 106271. DOI: https://doi.org/10.1016/j.jafrearsci.2026.106271  
**Use:** Source-to-sink mass-balance and landscape-evolution estimates for sediment production and basin infill.  
**Limits:** Model-dependent estimates; sediment contribution is not water contribution.

### SRC-LBK-20261211-004 — Early pastoralist dietary variability

Chritz, K. L., Sawchuk, E. A., Prendergast, M. E., et al. (2026). “Isotopic evidence for dietary variability among eastern Africa's first pastoralists.” *Proceedings of the National Academy of Sciences*, 123(22), e2532741123. DOI: https://doi.org/10.1073/pnas.2532741123  
**Use:** Stable-isotope and contextual proxy study of 111 ancient foragers/herders from Kenya and Tanzania, c. 9,500–230 BP.  
**Limits:** Sample- and baseline-dependent; do not generalise to all early pastoralists.

### SRC-LBK-20261211-005 — Turkwel tradition review

Petek-Sargeant, N. (2026). “A Review of the Turkwel Tradition: Cultural Variability and Social Change in the First Millennium CE East Africa.” *African Archaeological Review*, 43, 367–402. DOI: https://doi.org/10.1007/s10437-026-09658-8  
**Use:** Regional synthesis of Turkwel-associated ceramics and sites across Kenya, Uganda, Ethiopia and South Sudan.  
**Limits:** Review identifies uneven coverage, problematic dates and tentative phase/facies hypotheses; not direct proof of an ethnic or linguistic group.

### SRC-LBK-20261211-006 — Swahili coast ancient DNA

Wang, K., et al. (2023). “Entwined African and Asian genetic roots of medieval peoples of the Swahili coast.” *Nature*, 615, 866–873. DOI: https://doi.org/10.1038/s41586-023-05754-w  
**Use:** Ancient DNA from 80 individuals at six medieval/early modern coastal towns and one inland site, c. 1250–1800 CE for the coastal samples.  
**Limits:** Sampled individuals and sites only; genetic ancestry does not define Swahili language, culture, identity or every coastal community.

These records index source identity and bounded relevance. They do not certify full supplementary-data reanalysis or complete literature coverage.


## Green Sahara / African Humid Period source intake — 6 December 2026

These records were discovered and checked at the source-page/abstract level during the initial GAP-01 synthesis. Unless a record explicitly states otherwise, full-text and supplementary-data review remains pending. They are discovery and citation records, not proof that every result has been independently reproduced.

| Source ID | Source | Type / research use | Limitations / review status |
|---|---|---|---|
| SRC-AHP-001 | Trauth et al. (2024), “Early warning signals of the termination of the African Humid Period(s),” *Nature Communications*. https://doi.org/10.1038/s41467-024-47921-1 | Peer-reviewed research article; Chew Bahir basin record, transition variability and possible early-warning signals | Regional record from the southern Ethiopian Rift, not a direct proxy for the whole Sahara; abstract/source-page checked, full-text extraction pending |
| SRC-AHP-002 | Salem et al. (2025), “Ancient DNA from the Green Sahara reveals ancestral North African lineage,” *Nature* 641:144–150. https://doi.org/10.1038/s41586-025-08793-7 | Peer-reviewed ancient-genomics study; two approximately 7,000-year-old Takarkori individuals | Very small sample from one locality; cannot define all Saharan populations or modern identities; source page/abstract checked; methods and supplements require review |
| SRC-AHP-003 | Sylvestre et al. (2026), “Decadal-scale droughts disrupted the African Humid Period in the Sahara,” *Nature*. https://doi.org/10.1038/s41586-026-10336-7 | Peer-reviewed palaeoclimate study; Lake Yoa varved sediment and multiproxy drought evidence | One lake archive with regional reach and proxy-specific limits; source page/abstract checked; full article and data review pending |
| SRC-AHP-004 | “Early Holocene greening of the Sahara requires Mediterranean winter rainfall” (2021), *Proceedings of the National Academy of Sciences*. https://doi.org/10.1073/pnas.2024898118 | Peer-reviewed palaeoclimate study; Lake Tislit pollen and leaf-wax record, northern moisture-source complexity | One northwestern Saharan/Moroccan record; not a substitute for monsoon-zone transects; abstract checked, full-text/data review pending |
| SRC-AHP-005 | Cremaschi et al. (2014), “Takarkori rock shelter (SW Libya): an archive of Holocene climate and environmental changes in the central Sahara,” *Quaternary Science Reviews*. https://doi.org/10.1016/j.quascirev.2014.07.004 | Peer-reviewed geoarchaeology and archaeobotany; local occupation and environmental sequence | Site-formation processes and differences between inner/outer sequences matter; abstract checked, full-text and stratigraphic review pending |
| SRC-AHP-006 | Sereno et al. (2008), “Lakeside Cemeteries in the Sahara: 5000 Years of Holocene Population and Environmental Change,” *PLoS ONE*. https://doi.org/10.1371/journal.pone.0002995 | Peer-reviewed Gobero archaeological study; burials, direct dating and occupational phases | Site-specific; craniometric categories must not be converted into modern racial identities; article page/abstract checked, methods and later reassessments pending |
| SRC-AHP-007 | Kuper and Kröpelin (2006), “Climate-Controlled Holocene Occupation in the Sahara: Motor of Africa’s Evolution,” *Science*. https://doi.org/10.1126/science.1130989 | Peer-reviewed regional synthesis connecting climate and Saharan occupation | Foundational synthesis; assess against newer regional records and critiques; bibliographic record identified, full-text review pending |
| SRC-AHP-008 | Drake et al. (2011), “Ancient watercourses and biogeography of the Sahara explain the peopling of the desert,” *Proceedings of the National Academy of Sciences*. https://doi.org/10.1073/pnas.1012231108 | Peer-reviewed palaeohydrology/biogeography study; reconstructed water networks and possible corridors | Reconstructed corridors do not independently prove human routes; abstract checked, model assumptions and archaeological corroboration pending |
| SRC-AHP-009 | Wendorf and Schild (1998), “Nabta Playa and Its Role in Northeastern African Prehistory,” *Journal of Anthropological Archaeology*. https://doi.org/10.1006/jaar.1998.0319 | Peer-reviewed site synthesis; eastern Saharan settlement and human-livestock relationships | Site-specific and older; domestication and social interpretations require reassessment against later work; abstract checked, full-text review pending |

**Next action:** obtain and review full texts, excavation reports and supplementary datasets; record exact page/table/figure support and any contradictory findings before upgrading review status.


## Kenya–Africa Power, People and Sovereignty source intake · 23 December 2026

These records support the integrated research update [Kenya & Africa — Power, People and Sovereignty](KENYA-AFRICA-POWER-PEOPLE-SOVEREIGNTY-RESEARCH-UPDATE-2026-12-23.md). Sources were checked on 23 December 2026 at the level stated below. The source records do not imply full audit, legal or dataset review.

| Source ID | Source | Type / use | Limitations / review status |
|---|---|---|---|
| SRC-POPSOV-20261223-001 | UN DPPA, Martin Kimani appointment, 14 Sep 2026. https://dppa.un.org/en/news/secretary-general-appoints-martin-kimani-as-assistant-secretary-general-for-africa | Primary institutional appointment and biography | Appointment record checked; no performance assessment |
| SRC-POPSOV-20261223-002 | UN DPPA, Kimani's Sudan Security Council remarks, 21 Dec 2026. https://dppa.un.org/en/news/remarks-by-the-assistant-secretary-general-to-the-security-council-on-sudan-as-delivered | Primary transcript; conflict, civilian protection and mediation priorities | Transcript checked; underlying reports and party responses require review |
| SRC-POPSOV-20261223-003 | UN OCHA, Sudan humanitarian briefing, 21 Dec 2026. https://www.unocha.org/news/sudans-people-cannot-afford-another-year-war-un-deputy-relief-chief-tells-security-council | Primary UN humanitarian briefing | Briefing checked; incident attribution and aggregate methods require underlying reports |
| SRC-POPSOV-20261223-004 | IGAD, Third Forum of Special Envoys on Sudan, 21 Jul 2026. https://igad.int/igad-convenes-third-forum-of-special-envoys-to-harmonise-mediation-efforts-for-sudan/ | Primary regional institutional release; Quintet and mediation coordination | Official account; implementation and Sudanese stakeholder perspectives pending |
| SRC-POPSOV-20261223-005 | Ghana ISD, Mahama address to Burkina Faso's Legislative Assembly, 11 Dec 2026. https://www.isd.gov.gh/president-mahama-addresses-burkina-fasos-legislative-assembly-calls-for-stronger-african-unity/ | Primary government account of a presidential speech | Attributed positions checked; outcome claims require independent data |
| SRC-POPSOV-20261223-006 | Ghana ISD, Ghana–Burkina railway and Paga inland-port announcement, 11 Dec 2026. https://www.isd.gov.gh/ghana-burkina-faso-agree-to-develop-railway-link-and-inland-port-at-paga/ | Primary government release; proposed infrastructure and letter of intent | Announcement checked; signed instruments, feasibility and financing pending |
| SRC-POPSOV-20261223-007 | IEBC, voter registration statistics to 8 Dec 2026. https://www.iebc.or.ke/uploads/resources/5b068272ae82138e.pdf | Primary electoral report and statistics | Headline figures checked; county/constituency tables and subsequent updates pending |
| SRC-POPSOV-20261223-008 | IEBC, second review of party nomination rules, 18 Dec 2026. https://iebc.or.ke/news/?Press_Release_-_IEBC_Completes_Second_Review_of_Political_Parties_Nomination_Rules_for_the_2027_General_Election= | Primary electoral notice | Notice checked; procedural compliance does not establish popularity or candidate eligibility |
| SRC-POPSOV-20261223-009 | Office of the Auditor-General, Public Debt Audit Reports. https://www.oagkenya.go.ke/public-debt-audit-reports/ | Primary audit-document index | Index checked; individual reports must be acquired and reviewed before citing findings |
| SRC-POPSOV-20261223-010 | Reuters, Burkina Faso dissolves political parties, 29 Jan 2026. https://www.reuters.com/world/africa/burkina-faso-military-government-dissolves-political-parties-2026-01-29/ | Independent reporting on decree and government explanation | Obtain decree and subsequent legal instruments |
| SRC-POPSOV-20261223-011 | Human Rights Watch, Burkina Faso's junta and political life, 4 Feb 2026. https://www.hrw.org/news/2026/02/05/burkina-fasos-junta-pulls-plug-on-political-life | Human-rights reporting on civic and political restrictions | Attribute findings; seek case records, official responses and corroboration |
| SRC-POPSOV-20261223-012 | Raffinor-BF, official refinery inauguration release, 28 Sep 2026. https://www.raffinor-bf.com/actualites/inauguration-raffinor-bf | Primary operator release; facility description and stated capacity | Operator claims; actual throughput, ownership, certification and public returns pending |
| SRC-POPSOV-20261223-013 | Associated Press, Burkina Faso's first gold refinery, 29 Sep 2026. https://apnews.com/article/f39f714232e1784bb5051cdf44f0b992 | Independent reporting on refinery inauguration and context | Not an operational, financial or environmental audit |
| SRC-POPSOV-20261223-014 | Capital FM, Linda Mwananchi nomination-rules certification, 22 Dec 2026. https://capitalfm.africa/iebc-certifies-linda-mwananchi-movements-nomination-rules-ahead-of-2027-elections/ | Secondary reporting on compliance certificate | Obtain certificate and direct IEBC/Registrar records |



## Africa 2026 — continental strategic review · 24 December 2026

| ID | Source / URL | Source type and use | Limitations / next verification |
|---|---|---|---|
| SRC-AFR-20261224-001 | African Development Bank Group, “2026 in Review,” updated 23 Dec 2026. https://www.afdb.org/en/section/2026-review-99578 | Official institutional year-end account; NAFAD, institutional assets, financing gap, approvals, AI programme and partnerships | Institutional self-report; verify capital mobilised vs approved vs disbursed and project outcomes |
| SRC-AFR-20261224-002 | IMF, *October 2026 Regional Economic Outlook Update for Sub-Saharan Africa*. https://www.imf.org/-/media/files/publications/reo/afr/2026/october/english/text.pdf | Official regional forecast, inflation outlook, fiscal buffers and downside risks | Forecast, not actual outcome; retain regional and country-group coverage |
| SRC-AFR-20261224-003 | World Bank, *Africa Economic Update, October 2026: Building AI-Readiness*. https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099805410062611671 | Official regional growth assessment and AI-readiness analysis | Forecast/analysis; distinguish from IMF estimate and country-level data |
| SRC-AFR-20261224-004 | African Union, 2026 Theme of the Year. https://au.int/en/theme-year/theme-year-2026-assuring-sustainable-water-availability-and-safe-sanitation-systems | Official AU theme and policy framing | Theme and stated priorities do not establish implementation |
| SRC-AFR-20261224-005 | AMCOW / AUC, *Africa Water Vision 2063 and Policy* (2026). https://www.afdb.org/sites/default/files/documents/publications/en-africa_water_vision_2063_and_policy.pdf | Continental water and sanitation policy publication | Policy framework; implementation, financing and country uptake require separate evidence |
| SRC-AFR-20261224-006 | AU Executive Council, EX.CL/Dec.1353(XLIX), 29 Jul 2026. https://africanlii.org/en/akn/aa-au/doc/decision/2026-07-29/1353/eng%402026-07-29 | Official decision on progress report and implementation of AU 2026 water theme | Records institutional position, reported gaps and financing objective; not proof of funds raised |
| SRC-AFR-20261224-007 | AfDB, *2026 Africa Sustainable Development Report*, 7 Aug 2026. https://www.afdb.org/en/documents/2026-africa-sustainable-development-report | Joint AUC, UNECA, AfDB and UNDP assessment of SDGs 6, 7, 9, 11 and 17 | Use indicator definitions, country coverage and data vintage in any quantitative reuse |
| SRC-AFR-20261224-008 | IISS, *Armed Conflict Survey 2026: Sub-Saharan Africa*. https://www.iiss.org/publications/armed-conflict-survey/2026/armed-conflict-survey-2026/regional-sections-sub-saharan-africa/ | Specialist regional security assessment | Defined reporting period and analytical perspective; verify incident-level claims against primary records |
| SRC-AFR-20261224-009 | Africa CDC, *Bundibugyo Virus Continental Preparedness and Response Plan, November 2026–May 2027*. https://africacdc.org/download/bundibugyo-virus-continental-preparedness-and-response-plan-november-2026-may-2027/ | Official continental preparedness and response framework | Epidemiological cut-off applies; not a live country-status feed |
| SRC-AFR-20261224-010 | WHO, “Ebola disease caused by Bundibugyo virus, DRC, Kenya and Nigeria,” 23 Oct 2026. https://www.who.int/southeastasia/outbreaks-and-emergencies/disease-outbreak-news/item/2026-DON622 | Official dated outbreak situation report | Does not establish national outbreak status on 24 Dec 2026; acquire later national/Africa CDC closure notice |


| SRC-AFR-20261224-011 | AU Executive Council, EX.CL/Dec.1360(XLIX), 29 Jul 2026. https://africanlii.org/en/akn/aa-au/doc/decision/2026-07-29/1360/eng%402026-07-29 | Official decision adopting first biennial report on Agenda 2063 STYIP (2024–2033); records 53% overall performance, 44 Member States and five RECs reporting, implementation weaknesses and next reporting cycle | 53% is a first-cycle aggregate, not a 2026 result or per-country score; use country annexes and indicator definitions before comparison |
| SRC-AFR-20261224-012 | African Union, “African Permanent Representatives’ Committee Opens 53rd Ordinary Session Ahead of the 2027 Summit,” 4 Dec 2026. https://au.int/en/pressreleases/20261204/african-union-permanent-representatives-committee-opens-53rd-ordinary | Official AUC Chairperson readout; repeats Agenda 2063 53% and states approximately 81% of AU programme budget financed by international partners | Attribute the 81% figure to the Chairperson's readout; reconcile with audited budgets, arrears, receipts and programme execution before treating as an audited financing ratio |
| SRC-AFR-20261224-013 | AfDB, “Africa’s growth holds firm amid global turbulence, says 2026 African Economic Outlook,” 26 May 2026. https://www.afdb.org/en/news-and-events/press-releases/africas-growth-holds-firm-amid-global-turbulence-says-2026-african-economic-outlook-93626 | Official AfDB summary; projects continental GDP growth of 4.2% for 2026 | Continental Africa forecast from May; do not compare as if identical in geography/vintage to October IMF/World Bank Sub-Saharan Africa forecasts |
| SRC-AFR-20261224-014 | IMF, AFR Regional Economic Outlook Data Mapper, October 2026. https://www.imf.org/external/datamapper/datasets/AFRREO | IMF dataset of 26 macro series, 45 countries in IMF African Department; projections based on country-desk information as of 1 Oct 2026 | Not all 55 AU Member States; country definitions and data quality may affect comparability; IMF staff projections are not national outturns |


## Africa 2026 — East Africa country evidence batch — 2026-12-24

| Source ID | Source | Supports | Limits / use |
|---|---|---|---|
| SRC-AFR-20261224-015 | African Development Bank, “Regional Economic Outlook 2026: New report shows East Africa can sustain strong regional growth through smarter financing, bold reforms,” 30 July 2026, https://www.afdb.org/en/news-and-events/regional-economic-outlook-2026-new-report-shows-east-africa-can-sustain-strong-regional-growth-through-smarter-financing-bold-reforms-95923 | AfDB regional estimate of 6.6% growth in 2025 and 5.9% forecast for 2026; Kenya Country Focus Report financing-needs estimate | Regional forecast and financing-gap estimates are attributed to AfDB; not actual 2026 outcome or funds mobilised. Geography/underlying tables require full report review. |
| SRC-AFR-20261224-016 | IMF, Uganda: 2026 Article IV Consultation, Staff Report and related material, July/August 2026, https://www.elibrary.imf.org/view/journals/002/2026/215/article-A001-en.xml and https://www.elibrary.imf.org/view/journals/002/2026/215/article-A000-en.xml | Uganda FY2025/26 growth, inflation, debt and fiscal-risk statements | Fiscal-year and calendar-year figures are not interchangeable; distinguish staff assessment, observed data and projections. |
| SRC-AFR-20261224-017 | UNECA, “Macroeconomic and social developments in Eastern Africa in 2026,” 2026, https://www.uneca.org/sites/default/files/icsoe/sa-ea-icsoe2026/macroeconomic_social_overview_2026_ea.pdf | September 2026 inflation comparisons and six-month maize-price movements across selected Eastern African states | Regional synthesis; country values must be checked against national statistical releases before policy use. |
| SRC-AFR-20261224-018 | IGAD / ICPAC, “More than 40 million people in six IGAD Member States face high levels of acute food insecurity in 2026,” 24 September 2026, https://www.icpac.net/news/more-than-40-million-people-in-six-igad-member-states-face-high-levels-of-acute-food-insecurity-in-2026/ | 40.3m people / 34% of population analysed in Djibouti, Kenya, Somalia, South Sudan, Sudan and Uganda; 2026 food insecurity context | Six-country IGAD scope only; not all IGAD members, not all Eastern Africa, and not an AU-wide total. IPC period and population analysed must accompany reuse. |
| SRC-AFR-20261224-019 | EAC Secretariat, “Message from the Secretary General of the East African Community on EAC Day, 2026,” 30 November 2026, https://www.eac.int/statements/3637-message-from-the-secretary-general-of-the-east-african-community-on-eac-day%2C-2027 | EAC Secretariat-reported trade estimates, intra-EAC trade, NTB resolution, and 7th EAC Development Strategy | Institution-reported figures; validate against EAC statistical annexes and partner-state customs data. Target of 50% intra-EAC trade share is a future goal, not achieved outcome. |
| SRC-AFR-20261224-020 | EAC Secretariat, 48th Sectoral Council on Trade, Industry, Finance and Investment press release, 7 June 2026, https://www.eac.int/press-releases/142-customs/3544-eac-ministers-adopt-measures-to-strengthen-regional-trade-and-industrialization | Adopted customs, trade facilitation and industrialisation measures with implementation deadlines | Adoption and deadlines do not prove gazettement, implementation or measured trade impact. |
| SRC-AFR-20261224-021 | OCHA, “Eastern Africa: Humanitarian Snapshot (As of October 2026),” https://www.unocha.org/publications/report/sudan/eastern-africa-humanitarian-snapshot-october-2026 | Regional humanitarian conditions, food insecurity, displacement, malnutrition and funding coverage | Regional aggregation; not a country-level substitute. Do not combine with IGAD figures without reconciling country coverage, reference period and methodology. |
| SRC-AFR-20261224-022 | IGAD, “Communique of the 74th Extraordinary Session of the IGAD Council of Ministers,” 2026, https://igad.int/communique-of-the-74th-extraordinary-session-of-the-igad-council-of-ministers/ | IGAD Treaty ratification threshold, Sudan membership, regional security, South Sudan and Sudan diplomatic positions, climate outlook | Communiqué records institutional positions and decisions, not independent outcome verification. |
