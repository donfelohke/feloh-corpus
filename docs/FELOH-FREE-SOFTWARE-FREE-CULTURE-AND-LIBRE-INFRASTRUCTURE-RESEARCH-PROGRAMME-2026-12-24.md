# FELOH — Free Software, Free Culture and Libre Infrastructure Research Programme

**Programme ID:** FELOH-FREEDOM-001  
**Date:** 24 December 2026  
**Status:** RESEARCH PROGRAMME / PROPOSED CHARTER FOR REVIEW  
**Research authority:** FELOH Corpus coordinates shared principles and evidence; WARENA owns systems engineering; GENJE owns creative and embodied practice.  
**Scope:** Software freedom, copyleft and licensing, GNU engineering practice, free culture, algorithmic art/livecoding, collaborative infrastructure and African application.  
**Maturity:** This is a source-led programme specification and initial synthesis, not a legal opinion, adopted institutional charter, campaign launch or implementation report.

## 1. Purpose

Develop a coherent freedom framework across software, creative works, knowledge, tools, infrastructure and community practice. Reuse existing movements, standards, licences, campaign methods and technical platforms. Do not recreate a campaign, code of conduct, licence, forge or governance model where an appropriate upstream initiative already exists.

The programme distinguishes:
- **Free software:** user freedoms over software and the systems that execute it.
- **Free culture:** conditions for lawful access, reuse, remix, attribution and participation in cultural production.
- **Open standards and interoperability:** practical ability to exchange, inspect and preserve information.
- **Libre infrastructure:** user/community control of hosting, identity, communication, storage, distribution and governance.
- **Community practice:** the social conditions that make contribution, learning, performance and maintenance sustainable.

These domains reinforce each other but are not interchangeable. A public source repository is not automatically free software; a free software licence does not automatically grant rights to music, images, performances, datasets, cultural knowledge or trademarks.

## 2. Foundational principles

### 2.1 Four software freedoms

The GNU definition describes four essential freedoms:
1. Run the program for any purpose.
2. Study how it works and adapt it; source access is a precondition.
3. Redistribute copies.
4. Distribute modified versions so the community can benefit.

The definition concerns liberty, not zero price. “Libre” may be used to disambiguate this meaning. See the [GNU Free Software Definition](https://www.gnu.org/philosophy/free-sw.html) and the [FSF overview in Free Software, Free Society](https://www.gnu.org/doc/Press-use/fsfs3.pdf).

### 2.2 Copyleft and the GPL family

The GNU GPL is a copyright licence that grants permissions subject to conditions intended to preserve recipients' freedoms. It does not prohibit commercial use or charging money. GPLv3 addresses, among other things, anti-circumvention/DRM issues, patent arrangements and certain device-installation restrictions. Exact obligations depend on the work, distribution model, licence version, exceptions and applicable law.

Do not reduce licensing review to “GPL or not GPL”. Compare:
- GPL-2.0-only / GPL-2.0-or-later;
- GPL-3.0-only / GPL-3.0-or-later;
- LGPL for defined library-linking contexts;
- AGPL for network interaction scenarios;
- GNU FDL for manuals and documentation where suitable;
- permissive free-software licences;
- CC licences for cultural/educational works, with care around NC/ND conditions;
- public-domain dedication tools such as CC0, subject to local legal effect.

The GPL is for software. The GNU FDL is a documentation licence. Creative Commons licences are not a generic replacement for software licences. Select a licence based on artefact type, contributor rights, desired reciprocity, dependencies and jurisdiction. Obtain qualified legal review for material licensing decisions.

### 2.3 Freedom beyond code

A free program may still depend on proprietary firmware, locked boot chains, inaccessible services, patent-encumbered formats or cloud accounts. A free culture work may still be inaccessible because of DRM, restrictive contracts, platform terms or lack of accessible formats.

Evaluate the whole user capability:
- acquire and inspect;
- run, read, listen, view or perform;
- modify, repair, adapt and recombine;
- export and migrate;
- share and redistribute;
- maintain and govern;
- leave a platform without losing the work or community.

## 3. Campaign and institutional landscape

### 3.1 Free Software Foundation

The FSF combines licensing stewardship, GNU infrastructure, education, advocacy and campaigns. Its campaigns provide reusable methods for issue framing, public education, coalition-building, policy engagement and practical user action.

Initial campaign families to map include:
- **Fight to Repair:** control and repairability of software-driven devices.
- **Defective by Design:** opposition to Digital Restrictions Management and restrictions on cultural participation.
- **End Software Patents:** policy and legal advocacy around software patents.
- **Free JavaScript:** reducing compulsory execution of nonfree JavaScript and supporting user control.
- **GNU and free operating systems:** advancing complete systems that respect software freedom.
- **Working Together for Free Software:** practical support and project participation.

The FSF campaign portfolio changes over time. Treat the campaign page as a dated source, verify campaign status and avoid presenting an old campaign archive as a current active campaign list. Start with [FSF campaigns](https://www.fsf.org/campaigns), [GNU licensing resources](https://www.gnu.org/licenses/), and the [GNU project](https://www.gnu.org/).

### 3.2 Free Software Foundation Europe and allied initiatives

FSFE's public-awareness and policy work is a useful comparator for education, public procurement, public-code advocacy and community participation. Map organisations by legal identity, geographic remit, governance, funding, campaigns and actual deliverables. Do not imply that FSF and FSFE are one organisation.

### 3.3 GNU standards and maintainer practice

The [GNU Coding Standards](https://www.gnu.org/prep/standards/) are a maintained reference for robust, portable, consistent GNU software. The source PDF reports a last update of 5 July 2025 at the time of this research. It covers coding conventions and broader package behaviour; it is not a substitute for project-specific architecture, security, testing or user documentation.

For official GNU packages, also examine [Information for GNU Maintainers](https://www.gnu.org/prep/maintain/), GNU package evaluation and submission guidance, licence compatibility and project-specific maintainer policies. Do not apply GNU package requirements mechanically to every FELOH repository. WARENA may adopt relevant conventions where technically appropriate while documenting justified exceptions.

### 3.4 Free Culture and Creative Commons

Lawrence Lessig's *Free Culture* (2004) frames the relationship between creativity, copyright, technological controls and the public domain. It is a foundational argument, not a substitute for current copyright law or the terms of any particular licence. The [author's resource page](https://lessig.org/product/free-culture/) and [Library of Congress catalogue record](https://www.loc.gov/item/2019666613/) provide bibliographic and access context.

Creative Commons provides differentiated licences and public-domain tools. The CC BY 4.0 deed permits sharing and adaptation, including commercial use, subject to attribution and related conditions. Other CC variants have different terms. In particular, NC and ND conditions materially restrict reuse and should not be casually described as fully free culture. Consult the [Creative Commons licence chooser](https://creativecommons.org/chooser/) and the actual legal code, not only a badge or summary.

### 3.5 Algorave, TOPLAP and livecoding culture

The [Algorave community guidelines](https://github.com/Algorave/guidelines/blob/master/README_en.md) are community-sourced recommendations, not a protected brand licence or universal legal standard. They encourage visible algorithmic processes, experimentation, diversity, less hierarchical lineups, affordability, local and online community-building, and safe accessible events. The associated [Algorave code of conduct](https://github.com/Algorave/algoraveconduct) is a reusable upstream resource; its repository identifies CC0-1.0.

Treat these materials as living community guidance. Preserve attribution, check current revisions and adapt through community consultation rather than copying them as if they were authored locally. Connect the work with TOPLAP's livecoding manifesto, community resources and relevant local scenes.

GENJE should develop an authored Genge-rooted livecoding practice in dialogue with these communities, not claim ownership of Algorave or the broader livecoding movement. The programme should document performance practice, visible code, audience accessibility, event safety, artist remuneration, local language, cultural context and creative provenance.

### 3.6 LibreSource: historical platform, not a current recommendation

The name **LibreSource** also identifies a historical collaborative platform/forge for software development, groupware, community management, e-archiving and web publishing. Its own project material describes a modular Java/J2EE platform with repositories, forums, wikis, trackers, access control and collaboration resources. The surviving overview records historical development and is dated/edited in 2008; a community page shows 2012 activity.

This is useful as a historical case study in integrated collaborative infrastructure, not evidence of a maintained or secure platform today. Do not confuse the product name LibreSource with the broader idea of libre resources or community-owned digital commons. Any revival or adoption would require source, licence, dependency, security, maintenance and deployment verification.

Compare the historical design lessons with maintained collaborative infrastructure and forges such as Forgejo, Gitea, GitLab, SourceHut, Savannah, Codeberg and federated/decentralised approaches. Selection must follow workload, governance, portability, accessibility, maintenance and threat model.

## 4. Proposed FELOH Free Software & Free Culture Charter

The following is a working charter for discussion, not an adopted policy.

1. **Freedom before fashion:** assess whether people can use, understand, adapt, repair and share the systems on which they depend.
2. **Source and means:** source code alone is insufficient if build instructions, toolchains, data formats, keys, firmware or essential services remain inaccessible.
3. **Interoperability:** prefer documented, implementable and testable standards; provide export and migration paths.
4. **Repair and longevity:** favour maintainable, repairable and replaceable components; document end-of-life and recovery.
5. **Copyleft with purpose:** choose reciprocal or permissive licences intentionally; explain the trade-off and preserve notices.
6. **Culture and context:** recognise that software licensing does not settle performer consent, cultural authority, archival rights or community protocols.
7. **Attribution and provenance:** credit creators, contributors, performers, notators, maintainers, translators and source communities.
8. **Access and participation:** design for local language, disability access, low bandwidth, intermittent power/connectivity and different levels of technical confidence.
9. **Community governance:** avoid extractive participation, opaque moderation, unilateral appropriation and platform lock-in.
10. **Economic sustainability:** value maintenance, documentation, repair, teaching, performance and stewardship; freedom does not mean labour must be unpaid.
11. **Security without handcuffs:** pursue security through inspectable design, updates, repair and accountable threat models rather than owner-disempowering restrictions.
12. **Human authority:** AI and automation may assist; people and communities retain authorship, consent and decision rights.

## 5. Portfolio application and authority

| Domain | Responsibility | Specialist authority |
|---|---|---|
| Shared charter, evidence, attribution and cross-project policy | Coordination and governance | FELOH Corpus |
| GNU systems, software licensing practice, build/reproducibility and libre infrastructure | Engineering and technical qualification | WARENA |
| Livecoding, Algorave participation, music, movement and cultural practice | Creative authorship and embodied practice | GENJE |
| Reflective computing and participant-data safeguards | Human interaction, consent and privacy | IKAI |
| Customer-facing enterprise and commercial activity | Service delivery and transactions | NAKEBUSEN |
| Asset permissions and publication | Rights, consent, provenance and release approval | Gallery |

The Corpus should link to specialist policies, not replace them. **ONLY NAKEBUSEN TRANSACTS.** Creative publication remains subject to Gallery's asset-specific approval and GENJE's authorship/provenance requirements.

## 6. Research and implementation work packages

| ID | Work package | Deliverable | Gate |
|---|---|---|---|
| FFC-01 | Campaign and movement map | Dated FSF/FSFE/related initiative register, scope and status | Primary-source review |
| FFC-02 | Software freedom and licence matrix | GPL/LGPL/AGPL, permissive licences, compatibility and use-case matrix | Legal review for consequential use |
| FFC-03 | GNU engineering practice | Coding standards, maintainer guidance, package evaluation and contribution checklist | WARENA review |
| FFC-04 | Free Culture and rights | CC/GFDL/public-domain matrix; software/music/video/image/dataset distinctions | Rights review |
| FFC-05 | Livecoding and Algorave | Community practice, manifesto, event safety, code of conduct and attribution plan | GENJE/community review |
| FFC-06 | Collaborative infrastructure | LibreSource historical case study and maintained forge alternatives | Source/maintenance/security audit |
| FFC-07 | African and Kenyan application | Local-language resources, repair, public procurement, education, community networks and creative commons cases | Country-specific evidence |
| FFC-08 | Charter and governance | Consultation draft, decision rights, stewardship and revision process | Explicit human ratification |
| FFC-09 | Practical demonstration | One reproducible, rights-cleared libre workflow with source, build and export evidence | Separate prototype approval |

## 7. Immediate priorities

1. Preserve and map the existing upstream initiatives before proposing a new FELOH campaign.
2. Build a precise licence/artefact matrix; do not apply GPL to every form of creative work.
3. Reconcile WARENA's Technology Constitution and GNU practice with the Coding Standards and maintainer guidance.
4. Align GENJE's livecoding and Algorave practice with community-authored guidance, local cultural context and consent.
5. Evaluate forge infrastructure from a current maintenance and security baseline; treat LibreSource as historical.
6. Develop a Kenya/Africa programme only after mapping existing organisations, local communities, policy and practical needs.
7. Seek community and specialist review before adopting the proposed charter.

## 8. Evidence and limitations

This initial record verifies the conceptual scope and selected upstream references. It does not claim an exhaustive audit of current FSF campaigns, a complete licence compatibility analysis, a current security review of LibreSource, a Kenyan legal opinion, a locally consulted Algorave policy, or a ratified FELOH charter.

### Primary and reference sources

- GNU Project, [Free Software Definition](https://www.gnu.org/philosophy/free-sw.html).
- GNU Project, [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html).
- GNU Project, [GNU Licensing Resources](https://www.gnu.org/licenses/).
- GNU Project, [GNU Coding Standards](https://www.gnu.org/prep/standards/); current inspected PDF states last updated 5 July 2025.
- GNU Project, [Information for GNU Maintainers](https://www.gnu.org/prep/maintain/).
- FSF, [Campaigns](https://www.fsf.org/campaigns).
- FSFE, [Our Work](https://fsfe.org/about/ourwork.en.html).
- Creative Commons, [CC BY 4.0 deed](https://creativecommons.org/licenses/by/4.0/) and [licence chooser](https://creativecommons.org/chooser/).
- Lawrence Lessig, [Free Culture](https://lessig.org/product/free-culture/), 2004; Library of Congress [catalogue record](https://www.loc.gov/item/2019666613/).
- Algorave, [General Guidelines](https://github.com/Algorave/guidelines/blob/master/README_en.md) and [Code of Conduct](https://github.com/Algorave/algoraveconduct).
- LibreSource, [platform overview](https://dev.libresource.org/home/overview.html).

**Decision status:** Proposed research programme and charter. No campaign launch, licence adoption, legal determination, platform selection, event policy or deployment is approved by this document.
