# Free Culture, LibreSource and Open Creative Practice — Research Map

**Date:** 2026-12-24  
**Status:** RESEARCH / ADOPTION MAP — not a new standard or adopted licensing policy  
**Authority:** FELOH Corpus for shared concepts, rights taxonomy, evidence and cross-project routing; WARENA and GENJE remain authoritative for specialist engineering and creative practice.

## 1. Executive finding

Do not create a new Free Culture definition, GNU coding standard, live-coding manifesto, event code of conduct, open-hardware definition, licensing taxonomy or community certification.

Reuse established work: GNU Project/FSF; Freedom Defined and Creative Commons; TOPLAP and Algorave; REUSE and SPDX; OSHWA and CERN OHL; Libre Graphics Meeting and Open Source Design; Local Contexts; and existing WARENA/GENJE/FELOH governance and provenance records.

The original contribution is an integration map and project-specific source/provenance workflow. Upstream frameworks remain upstream.

## 2. Distinguish the domains

| Domain | Primary question | Reference |
|---|---|---|
| Free software | Can users run, study, modify and share the program? | FSF / GNU |
| Open-source definition | Does the licence satisfy the OSI definition? | OSI |
| Free Culture | Can the work be used, studied, shared and remixed for any purpose? | Freedom Defined / CC |
| Open access | Can the public access a scholarly work? | Publisher, funder and repository policies |
| Open data | Can data be accessed and reused under clear rights and conditions? | Data-specific licence and governance |
| Open hardware | Are preferred editable design sources available under appropriate terms? | OSHWA |
| Live coding | Is code or algorithmic process part of the artistic practice? | TOPLAP and practitioners |
| Algorave | How does a local event participate in Algorave culture? | Community-sourced Algorave guidance |
| Cultural protocols | Who has authority to determine appropriate access and reuse? | Relevant communities; Local Contexts as a supporting tool |

Do not use “free”, “open”, “public domain”, “open access” and “available online” as synonyms.

## 3. GNU engineering and maintainer practice

### GNU Coding Standards

Official: https://www.gnu.org/prep/standards/  
PDF: https://www.gnu.org/prep/standards/standards.pdf

The official PDF records a last update of 5 July 2025. Its contents include keeping free software free, general program design, compatibility and portability, robust behaviour, interfaces, command-line conventions, C programming, documentation, build and distribution concerns.

**Disposition:** Adopt by reference where writing GNU-oriented software or contributing to GNU projects. For other upstream projects, follow their own contribution and style rules. Do not reduce the standards to indentation or impose them universally.

### GNU maintainer guidance

Official: https://www.gnu.org/prep/maintain/

The official document records a last update of 22 June 2025. It complements GNU Coding Standards and addresses maintaining software on behalf of GNU.

**Disposition:** Essential guidance for GNU maintainers; apply relevant good practice selectively to WARENA without claiming GNU maintainer status or affiliation.

### Adjacent engineering references

- GNU Guix manual — packages, build systems, channels, services and reproducible environments: https://guix.gnu.org/manual/
- GCC coding conventions — project-specific rules: https://gcc.gnu.org/codingconventions.html
- Debian documentation — distribution maintenance, packaging, release and policy: https://www.debian.org/doc/
- REUSE Specification 3.3 — file-level copyright and licensing metadata: https://reuse.software/spec/
- SPDX License List and expressions — canonical identifiers: https://spdx.org/licenses/
- OpenChain ISO/IEC 5230 — organisational licence-compliance programme: https://openchainproject.org/
- OpenSSF — secure development and supply-chain practices: https://openssf.org/

These instruments have different scopes. GNU Coding Standards do not replace licence compliance, an SBOM, secure development or release validation.

## 4. Free Culture and cultural works

Freedom Defined's Definition of Free Cultural Works 1.0 describes freedoms to use, study/apply, copy and modify/share. It also considers practical freedom: source data availability, free formats, absence of technical restrictions and absence of other restrictions that prevent essential freedoms.

Reference: https://freedomdefined.org/Definition/En

Creative Commons explains that CC BY and CC BY-SA are approved for Free Cultural Works under this definition. CC BY-NC and CC BY-ND variants do not qualify because they restrict commercial reuse or derivatives. CC0/public-domain material can qualify where the rights status is valid.

Reference: https://creativecommons.org/public-domain/freeworks/

This is a classification of freedoms, not a universal instruction to license every cultural work openly.

### Source data matters

| Work | Useful source material, where rights and safety permit |
|---|---|
| Music | Score, editable composition data, stems, patches, session structure and sound-source provenance |
| Live-coded performance | Source code, exact commit, runtime versions, libraries, patterns, routing and performance notes |
| Visual / generative art | Editable project, source code, geometry, procedural parameters, fonts, textures and linked assets |
| 3D scene | Native editable scene, models, materials, textures, rigging, scripts and asset manifest |
| Movement / choreography | Score or notation, event/temporal representation, method, metadata and transformation notes |
| Research | Methods, instruments, data dictionary, code, analysis scripts and shareable data |
| Hardware | Editable CAD/schematic/PCB files, bill of materials, firmware, assembly and test documentation |

A flattened export is a publication artefact, not necessarily the editable source.

### Licence selection

Use the existing FELOH Software Freedom and GPL Governance Decision for software. Do not extend GPL to unrelated media by assumption.

- Documentation, educational resources and suitable cultural works: consider CC BY or CC BY-SA.
- Public-domain dedication: consider CC0 only where the rights holder has authority and legal effect is understood.
- Software: use an established free-software licence, with the existing GPL decision as ecosystem default for original software under project control.
- Hardware design: evaluate CERN OHL or another suitable hardware licence; assess hardware, firmware and documentation separately.
- Data: assess rights, privacy, database rights where applicable, consent, confidentiality and community authority.
- Trademarks, names, logos, personality/publicity rights and cultural protocols are not automatically licensed by copyright.

A licence cannot grant rights the licensor does not hold. Public availability is not permission. Consent to record is not necessarily consent to publish, redistribute or commercially reuse.

## 5. LibreSource: concept and operational meaning

“LibreSource” is used here as a FELOH working concept for practical availability of the sources needed to understand, modify, maintain, reproduce, perform, preserve and continue a work.

It is not presented as an established international standard or as the historical LibreSource collaborative-software platform.

Test a LibreSource claim against four questions:

1. **Rights:** Are relevant permissions granted by actual rights holders?
2. **Materials:** Are preferred editable sources and dependencies available?
3. **Usability:** Can another person obtain, inspect and work with those sources using documented tools?
4. **Continuity:** Are provenance, versions, instructions and preservation needs recorded?

This must not become a demand to disclose restricted knowledge, private information, credentials, sensitive datasets or community-held knowledge without authority.

A medium-neutral work package may include identity, creators, contributors, context, rights by component, editable source files where shareable, third-party asset provenance, toolchain, dependencies, build/edit/performance instructions, outputs, transformations, checksums, version identifiers, consent, access protocols and known omissions. It is a record model, not a new file format or mandatory directory layout.

## 6. TOPLAP, live coding and Algorave

### TOPLAP

The TOPLAP Read_me paper, *Live Algorithm Programming and a Temporary Organisation for its Promotion*, is a foundational historical text. It describes live coding as writing or modifying a program while it runs, connecting algorithmic causality, code, sound, visuals, improvisation and audience experience.

https://toplap.org/wiki/Read_me_paper.html

Read the Lubeck04 manifesto as a historically situated artistic provocation, not a mandatory specification. Its ideas about visible code, programming as performance and algorithmic understanding should be read in context. TOPLAP also recognises varied practices, including work not performed publicly.

Community:
- https://toplap.org/
- https://toplap.org/nodes/
- https://forum.toplap.org/
- https://github.com/toplap/awesome-livecoding

### Algorave community guidance

The Algorave General Guidelines are community-sourced recommendations, not a formal standard or proprietary brand franchise. They encourage algorithmic generation of music/visuals, diversity, local community involvement and safe/accessibly organised events. They do not require every performer to live-code or project a screen.

https://github.com/Algorave/guidelines/blob/master/README_en.md

The Algorave organisation also publishes an event code of conduct:
https://github.com/Algorave/algoraveconduct

Check current content and licence before adapting wording. The public organisation page reported the guidelines repository updated 24 August 2025 and the conduct repository updated 15 February 2025 at this research check.

## 7. Libre graphics, open design and open hardware

- **Libre Graphics Meeting:** annual meeting connecting developers, artists and professionals who use and improve libre graphics software. It is a community/practitioner reference, not a technical standard. https://libregraphicsmeeting.org/
- **Open Source Design:** community connecting designers and open-source projects. https://opensourcedesign.net/
- **OSHWA:** its definition requires preferred-format design sources and freedoms to study, modify, distribute, make and sell. Its guidance distinguishes hardware, firmware/software, documentation and branding. https://oshwa.org/definition/ and https://certification.oshwa.org/basics.html
- **CERN OHL v2:** candidate family for hardware-design licensing. https://ohwr.org/cern_ohl

Do not apply software GPL to physical designs by default. Do not claim OSHWA certification unless the applicable process has been completed. Branding and trademarks remain distinct.

## 8. Cultural knowledge, community authority and consent

Free Culture must not be used as a shortcut around the authority of people and communities whose knowledge, performances, images, language or cultural expressions are being documented.

Local Contexts TK and Biocultural Labels help Indigenous communities and local organisations express provenance, protocols and permissions in digital circulation:
- https://localcontexts.org/labels/about-the-labels/
- https://localcontexts.org/labels/traditional-knowledge-labels/

They are not copyright licences, do not themselves establish legal ownership, and do not replace direct consultation, consent or applicable law.

For Kenyan and Turkana-related research, distinguish public material with a clear rights basis, individual testimony and authored work, community-held knowledge, restricted or protocol-bound material, personal data, and researcher interpretation. Do not assume an individual contributor can license all community-held material.

## 9. Cross-project ownership and adoption map

| Subject | Canonical project | Existing authority |
|---|---|---|
| Shared definitions, rights taxonomy and cross-project provenance | FELOH Corpus | This research map and existing GPL governance decision |
| GNU Coding Standards, Guix, reproducible engineering | WARENA | Technology Constitution, Quality & Assurance, Evidence Status, Guix research |
| Algorave and live coding | GENJE | Existing Algorave reference and creative provenance records |
| Music, movement and performance source records | GENJE | Work-record templates, performance record, Kinetography Lab |
| Asset-level rights and publication approvals | Gallery / FELOH Corpus | Asset-specific rights and consent records |
| Reflective-computing participant data | IKAI | Existing human-authority and privacy boundaries |
| Commercial customer transactions | NAKEBUSEN | Sole transaction authority |

## 10. Adoption register

| Reference | Disposition | Boundary |
|---|---|---|
| GNU Coding Standards | Adopt by reference where applicable | GNU-oriented work; project rules govern elsewhere |
| GNU Maintainer Information | Adopt for GNU maintenance; adapt selectively elsewhere | No GNU affiliation implied |
| GNU Guix manual | Primary upstream authority for Guix work | Do not duplicate its specifications |
| REUSE 3.3 | Evaluate for staged adoption | No mass conversion implied |
| SPDX | Adopt identifiers/expressions as vocabulary | No parallel licence identifier system |
| OpenChain ISO/IEC 5230 | Reference for compliance design | Citation is not compliance |
| Free Cultural Works 1.0 | Adopt as analytical definition | Not a licence; source/format conditions matter |
| CC BY / CC BY-SA | Eligible options for suitable cultural works | Rights-holder authority and fit required |
| TOPLAP Read_me / manifesto | Historical and artistic reference | Not a universal live-coding test |
| Algorave guidelines | Adopt by reference for relevant event practice | Community-sourced, contextual guidance |
| Algorave code of conduct | Reference/adapt only after current licence check | Local event governance remains necessary |
| Libre Graphics Meeting | Community reference | Not a technical standard |
| Open Source Design | Community reference | No certification or universal workflow |
| OSHWA Definition | Adopt by reference for open-hardware claims | Hardware-specific source requirements |
| CERN OHL | Evaluate per hardware project | Separate design from software/documentation rights |
| Local Contexts TK/BC Labels | Consider with relevant community authority | Not licences or substitutes for consent/law |

## 11. Evidence and maturity controls

Record exact source, version/date, access date, scope and what it supports. Separate upstream specifications, community recommendations, practitioner testimony, independent scholarship, local policy and implemented practice.

Maturity labels:
- **RESEARCH:** source review and analysis.
- **PROPOSED:** local change suggested but not adopted.
- **ADOPTED:** authorised policy or reference selection.
- **IMPLEMENTED:** change exists in a named repository/system.
- **VERIFIED:** defined checks passed and evidence retained.
- **SUPERSEDED:** replaced by a dated record.

A cited framework is not evidence of compliance. A checklist is not a test result. A repository document is not proof of a live performance, reproducible build, event, certification or deployment.

## 12. Research gaps

1. Complete source-by-source audit of current FSF campaign pages and relevant GNU policy documents.
2. Compare GNU Coding Standards with actual WARENA C/Guile/Ada/Rust and packaging practices; upstream rules take precedence.
3. Review the complete Algorave conduct document and current licence before adaptation.
4. Build a practitioner and scholarly bibliography for live coding, algorithmic music, club culture and African electronic music.
5. Assess REUSE/SPDX applicability to the multi-repository portfolio before any rollout.
6. Map CC licensing and source availability to music, movement notation, visual art and research outputs.
7. Evaluate archival practices for audiovisual, movement and computational works; do not invent a universal bundle format.
8. Develop any cultural-knowledge protocol with the relevant community; do not publish or label material without authority.
9. Audit rights across Gallery assets, samples, fonts, recordings, performance footage and third-party media.
10. Record adoption decisions in the existing FELOH decision system.

## 13. Primary references

- GNU Coding Standards: https://www.gnu.org/prep/standards/
- GNU Information for Maintainers: https://www.gnu.org/prep/maintain/
- GNU Guix manual: https://guix.gnu.org/manual/
- REUSE Specification 3.3: https://reuse.software/spec/
- SPDX License List: https://spdx.org/licenses/
- Free Cultural Works definition: https://freedomdefined.org/Definition/En
- Creative Commons — Understanding Free Cultural Works: https://creativecommons.org/public-domain/freeworks/
- TOPLAP Read_me paper: https://toplap.org/wiki/Read_me_paper.html
- Algorave general guidelines: https://github.com/Algorave/guidelines/blob/master/README_en.md
- Algorave code of conduct: https://github.com/Algorave/algoraveconduct
- Libre Graphics Meeting: https://libregraphicsmeeting.org/
- Open Source Design: https://opensourcedesign.net/
- OSHWA Definition: https://oshwa.org/definition/
- CERN Open Hardware Licence: https://ohwr.org/cern_ohl
- Local Contexts Labels: https://localcontexts.org/labels/about-the-labels/

**Boundary:** This is a research and adoption map. It creates no new licence, standard, certification, institutional affiliation, cultural authority or permission to disclose material.

## 14. Campaigns, organisations and community initiatives

### Free software campaigns and institutions

The FSF campaigns page is a useful primary-source map of advocacy themes: https://www.fsf.org/campaigns/

Its page is labelled “Current campaigns” but carries an original publication date of 25 January 2013 and includes a mixture of current-facing and historical campaign material. Treat it as a campaign catalogue, not proof that every listed campaign is currently staffed, funded or active. Verify each campaign's current status, recent activity, maintainers and action routes before including it in a live directory.

The page's themes include:
- User freedom and migration pathways (Freedom Ladder, Upgrade from Windows).
- Mobile and firmware freedom (Librephone, Free BIOS).
- Repairability and control of software-dependent hardware (Fight to Repair).
- Free software-friendly web delivery (Free JavaScript).
- Hardware that supports free software and restricted-boot concerns.
- Surveillance and decentralised communications.
- DRM and cultural access (Defective by Design).
- Free formats and document interoperability (OpenDocument, PlayOgg).
- High-priority free software projects and software-patent policy.

These themes map to WARENA's hardware, firmware, operating-system, formats, networking and repair research. The Free JavaScript campaign is an FSF campaign position; WARENA's separate native-first / no-JavaScript policy remains its own project decision.

Related organisations have distinct mandates:
- **FSFE:** public awareness, policy advocacy and legal support for software freedom in Europe; not a branch of the FSF. https://fsfe.org/about/ourwork.html
- **Software Freedom Conservancy:** fiscal sponsorship and support for free/open-source software projects; https://sfconservancy.org/
- **Electronic Frontier Foundation:** digital civil liberties, privacy and freedom of expression; https://www.eff.org/
- **Open Source Initiative:** stewardship and advocacy for the Open Source Definition and related ecosystem; https://opensource.org/
- **Creative Commons:** legal tools and community infrastructure for sharing knowledge and culture; https://creativecommons.org/what-we-do/ and https://creativecommons.org/community/
- **Open Knowledge Foundation:** open knowledge and data commons; https://okfn.org/

Do not collapse these organisations into one movement hierarchy. Compare mandate, governance, geographic scope, funding, current programmes and actual outcomes.

### Free Culture and Open Culture initiatives

- **Creative Commons Open Culture:** cultural heritage, GLAM institutions, public-domain preservation and reuse; https://creativecommons.org/course/cc-cert-edu/unit-1-what-is-creative-commons/1-3-creative-commons-and-open-culture/
- **Libre Graphics Meeting:** developer/artist/practitioner exchange around libre graphics; https://libregraphicsmeeting.org/
- **Open Source Design:** design collaboration with open-source projects; https://opensourcedesign.net/
- **Free Music Archive:** catalogue/discovery model for independently published music; assess licence metadata and actual rights per track; https://freemusicarchive.org/
- **Freesound:** community sound library; check each sound's licence and attribution conditions; https://freesound.org/
- **Wikimedia Commons:** freely reusable media repository with per-file licensing and provenance; https://commons.wikimedia.org/
- **Openverse:** discovery across openly licensed and public-domain media; verify the source item's licence and provenance rather than relying only on search metadata; https://openverse.org/
- **Public Lab:** community science and open environmental research tools; https://publiclab.org/

These are not interchangeable. Some are advocacy organisations, some standards or licensing bodies, some repositories, and some communities. A repository of media does not itself grant blanket rights to all items, and a community platform does not guarantee that every uploaded work meets a Free Culture definition.

### LibreSource platform: disambiguation

The historical LibreSource software project describes itself as a collaborative web portal for software development, groupware, community management, archiving and web publishing. Its documentation describes a Java/J2EE application, JOnAS application server, PostgreSQL and Subversion integrations. The project site shows content last edited on 14 September 2012.

References:
- https://dev.libresource.org/home/overview.html
- https://dev.libresource.org/

The historical platform is not the source of the FELOH concept defined in this document. Given the age of its public documentation, do not recommend it for current deployment without a fresh source, security, dependency, licence and maintenance audit.

**Terminology rule:** use “LibreSource (FELOH concept)” when referring to the working concept of practical source availability and continuity; use “LibreSource platform” only when referring to the historical collaborative software project.
