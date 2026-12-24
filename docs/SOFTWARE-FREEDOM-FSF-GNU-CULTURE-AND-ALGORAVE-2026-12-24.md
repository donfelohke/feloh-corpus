# Software Freedom, Free Culture, GNU Standards and Algorithmic Performance

**Date:** 2026-12-24  
**Status:** RESEARCH SYNTHESIS / GOVERNANCE ROUTING  
**Authority:** FELOH Corpus for shared policy and rights distinctions; WARENA for software engineering; GENJE for creative practice; Gallery for asset rights and publication approval.  
**Boundary:** This document does not change the existing GPL decision, grant FSF affiliation, or select licences for all works.

## 1. Core distinction

Software freedom, cultural freedom, open access, open data and public-domain status are related but not identical. A free software licence grants specified rights in software; it does not automatically grant rights to music, performances, datasets, photographs, choreography, personal information, trademarks or culturally restricted knowledge.

The FELOH Corpus' existing decision **DEC-2026-11-29-002 — Software Freedom and GPL Governance** remains binding for original software where the copyright holder has authority. GPL-3.0-only is the default for newly authored software unless a dated decision approves another compatible licence or a specific later-version grant. Upstream rights and notices must be preserved.

## 2. FSF campaign landscape

The FSF's current campaigns page groups its work around adoption, digital rights, privacy/surveillance, software freedom and hardware freedom. The live campaign page lists initiatives including:

- **LibrePhone:** research and reverse-engineering of proprietary firmware used in common Android devices, with the long-term aim of free implementations.
- **Email Self-Defense:** practical email encryption education and tools.
- **Freedom Ladder:** gradual user migration toward GNU/Linux and greater software freedom.
- **LibreLocal:** local community meetups and peer learning.
- **Fight to Repair:** repair rights for software-driven devices and resistance to proprietary control over hardware.
- **Defective by Design:** opposition to digital restrictions management (DRM).
- **End Software Patents:** legal and legislative work against software patents.
- **Surveillance:** decentralised, trustworthy infrastructure and individual encryption.
- **Free JavaScript:** reducing dependence on nonfree JavaScript and supporting LibreJS/JShelter.
- **GNU Operating System and High Priority Free Software Projects:** development and advocacy for important gaps in free software.
- **Respects Your Freedom / hardware freedom:** promoting hardware users can control and support with free software.
- **Free BIOS:** support for free firmware projects such as GNU Boot and Libreboot/Canoeboot.

The FSF's High Priority Projects page states that the initiative highlights strategic gaps and welcomes community feedback; the FSF does not claim to run or control all listed projects. Its current page says feedback is being collected and submissions are under review.

**Interpretation:** campaigns form a public-interest intervention map across firmware, hardware, repair, encryption, web standards, software replacement, community capacity and political/legal advocacy. They are not a single technical stack. For FELOH, map each campaign to a concrete capability gap, a project owner, an evidence requirement and a possible contribution route. Do not imply endorsement or partnership.

## 3. GNU Coding Standards and engineering practice

The GNU Coding Standards were written by Richard Stallman and GNU Project volunteers. Their stated purpose is to make GNU software clean, consistent and easy to install, while also serving as guidance for portable, robust and reliable programs. The manual focuses on C but notes that many principles apply to other languages.

The official PDF surfaced in this research identifies a last-updated date of **5 July 2025**. Always check the GNU project page for the current revision before adopting or citing a rule.

The standards should be used as an engineering reference, not blindly imposed on every codebase. WARENA should distinguish:
- GNU package maintainer requirements from general coding guidance;
- language-specific conventions from repository architecture;
- source formatting from API design, portability, error handling and installability;
- local project policy from upstream contribution requirements.

For Guile, C23, Ada, Objective-C/GNUstep and other languages, combine GNU-wide portability and maintainability principles with the language's own authoritative style and tooling. Do not claim official GNU package status simply because GNU Coding Standards are followed.

## 4. Rights architecture by work type

| Work type | Rights questions | Candidate instruments / controls |
|---|---|---|
| Software code | Source, modification, linking, distribution, patent clauses | GPL, LGPL, AGPL, other compatible free-software licences |
| Manuals and technical documentation | Preferred source form, modification, attribution | GFDL or suitable Creative Commons licence |
| Research writing | Attribution, adaptation, commercial reuse, publication venue | CC BY, CC BY-SA, CC BY-NC only where restrictions are intentional and justified |
| Datasets and metadata | Database rights, privacy, provenance, community authority | Explicit data licence plus privacy/consent and access protocol |
| Music and compositions | Composition, recording, samples, performers, collecting societies | Work-specific rights, permissions and licence |
| Performance recordings | Performer consent, recording rights, venue and audience rights | Separate capture, editing, publication and commercial-use permissions |
| Choreography and notation | Author, choreographer, notator, performer and cultural rights | Explicit attribution and permissions; consider CC only when rights are clear |
| Photography/video | Photographer, subjects, location, model releases and context | Asset-specific licence and consent |
| Trademarks/brand | Source code licence does not grant mark rights | Separate trademark and brand policy |
| Indigenous/community knowledge | Collective authority, restricted knowledge, benefit-sharing and context | Community protocols, CARE principles and negotiated access terms |

A licence is not a substitute for consent, privacy compliance or cultural governance. Public visibility does not imply permission for training, remixing, commercial reuse or archival redistribution.

## 5. Free Culture and data governance

A rights-aware programme should distinguish:
- **access:** who can view or obtain the work;
- **reuse:** what actions are permitted;
- **adaptation:** whether translation, remix or derivative work is allowed;
- **commercial use:** whether use for revenue is allowed;
- **attribution:** how creators and communities are credited;
- **source availability:** whether editable/source materials are provided;
- **privacy:** whether personal information is present;
- **consent:** whether people agreed to the particular use;
- **community authority:** who can authorise access to collectively held or culturally sensitive knowledge;
- **withdrawal and retention:** what happens when consent or permission changes.

FAIR data principles improve findability, accessibility, interoperability and reuse; CARE principles add collective benefit, authority to control, responsibility and ethics. Neither should be treated as a substitute for a specific community's own protocols.

## 6. Algorave and livecoding

The Algorave site publishes event guidance and identifies the practice as live-coded music and audiovisual performance. Its calendar is explicitly incomplete and community-led. The TidalCycles community material documents contributors, local communities and links among Tidal, FoxDot, Sonic Pi and Pure Data.

For GENJE, treat Algorave as:
- a performance practice in which code is an instrument and often visible to the audience;
- a community and event format, not just a software category;
- a relationship among performer, audience, algorithm, sound, visuals and space;
- a context where reproducibility and source sharing can support learning but do not erase authorship or rights.

Technical systems to compare by role:
- **TidalCycles:** pattern language and livecoding environment;
- **SuperCollider:** synthesis server and language ecosystem;
- **Hydra:** live-coded visual synthesis;
- **FoxDot / Sonic Pi:** livecoding environments with distinct workflows and communities;
- **Pure Data:** visual programming for audio and interactive systems;
- **OSC / MIDI:** inter-application control and event protocols, not notation systems or licences.

A performance release needs separate decisions for code, patches, samples, composition, recordings, visuals, venue capture and performer consent. Publishing source code does not automatically license third-party samples or the performance recording.

GENJE retains cultural and creative authorship. WARENA can support reliable and libre technical infrastructure; it does not own or define the creative practice.

## 7. FELOH implementation map

| Action | Authority | Evidence / output |
|---|---|---|
| Maintain software licence policy | FELOH Corpus | Existing decision and file/component licence inventory |
| Review upstream dependencies | WARENA | SPDX/SBOM, notices and compatibility review |
| Apply GNU Coding Standards where relevant | WARENA | Language-specific contribution checklist |
| Set documentation rights | FELOH Corpus | Explicit documentation licence decision; do not infer from software licence |
| Govern research datasets | FELOH Corpus | Data provenance, access, privacy and community authority |
| Govern creative assets | Gallery | Asset manifest, rights, consent and channel-specific approval |
| Govern movement scores and performance rights | GENJE | Creator/notator/performer attribution and use permissions |
| Document livecoding workflows | GENJE | Reproducible patches, tool versions and rights manifests |

## 8. Sources

- FSF current campaigns: https://www.fsf.org/campaigns
- FSF High Priority Free Software Projects: https://www.fsf.org/campaigns/priority-projects
- GNU Coding Standards: https://www.gnu.org/prep/standards/
- GNU Coding Standards PDF: https://www.gnu.org/prep/standards/standards.pdf
- FSF 2026 Ethical Tech Giving Guide news entry: https://www.fsf.org/news/2026-ethical-tech-giving-guide
- GNU GPL and licence resources: https://www.gnu.org/licenses/
- GNU Free Documentation License: https://www.gnu.org/licenses/fdl-1.3.html
- Creative Commons licence chooser: https://creativecommons.org/choose/
- CARE Principles: https://www.gida-global.org/care
- FAIR Principles: https://www.go-fair.org/fair-principles/
- Algorave: https://algorave.com/
- Algorave guidelines: https://algorave.com/guidelines/
- TidalCycles community blog: https://tidalcycles.org/blog/

## 9. Decisions not made

This research does not:
- amend DEC-2026-11-29-002;
- choose a universal licence for all documentation, media or data;
- claim that all FSF campaigns are currently active at identical maturity;
- imply FSF/FSFE endorsement, partnership or affiliation;
- authorise reuse of any third-party sample, performance, photograph or dataset;
- establish an Algorave event or community mandate;
- approve publication of any Gallery asset.

**Principle:** grant the freedoms the project controls, preserve rights granted by others, and never mistake technical access for ethical or legal permission.

## Canonical research map and specialist authority

This thematic synthesis is complemented by the portfolio's [Free Culture, LibreSource and Open Creative Practice — Research Map](FREE-CULTURE-LIBRESOURCE-AND-OPEN-CREATIVE-PRACTICE-RESEARCH-2026-12-24.md), which records the upstream adoption map, GNU engineering references, Free Cultural Works, Creative Commons, TOPLAP/Algorave, libre graphics, open hardware, REUSE/SPDX and cultural-protocol boundaries. Use that map for cross-domain terminology and source routing; retain this document for the focused FSF campaign and GPL/cultural-rights synthesis. WARENA's [GNU engineering reference](https://github.com/donfelohke/WARENA/blob/main/docs/research/GNU-SOFTWARE-ENGINEERING-AND-MAINTAINER-PRACTICE-REFERENCE-2026-12-24.md) and GENJE's [live-coding practice crosswalk](https://github.com/donfelohke/Genje/blob/main/docs/GENJE-FREE-CULTURE-AND-LIVE-CODING-PRACTICE-2026-12-24.md) remain specialist records.
