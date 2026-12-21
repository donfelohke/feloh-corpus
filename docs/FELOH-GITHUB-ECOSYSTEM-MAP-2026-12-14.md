# FELOH GitHub Ecosystem Map

**Status:** CURRENT PORTFOLIO ARCHITECTURE · updated 19 December 2026  
**Authority:** This map describes repository responsibilities and routing. It does not supersede specialist repository records, licences, governance files or the Corpus manifest.

## Operating model

FELOH is a deliberately separated polyrepo ecosystem. Repositories are split by practice, operational responsibility and provenance—not by technology for its own sake.

- **FELOH** is the human author, founder and accountable decision-maker.
- **NAKEBUSEN** is the only commercial and transactional practice.
- **WARENA** owns systems engineering, infrastructure and technical capability.
- **GENJE** owns creative and embodied expression.
- **IKAI** is a research programme at the intersection of NAKEBUSEN and WARENA; it is not a released product or business.
- **feloh-corpus** governs shared identity, terminology, cross-project relationships, evidence, provenance and navigation.
- **Gallery** governs creative-asset provenance, rights, consent and publication approval.
- The public website is the primary FELOH public front door: author/worldview, practice orientation, editorial ideas, research, projects and participation. It also carries the NAKEBUSEN customer journey; it does not replace specialist sources of truth.
- The profile repository is the portfolio discovery surface.
- Two external repositories are referenced in WARENA engineering research; neither is owned by @donfelohke. `engstrand-config/dwl-guile` is a fork of `djpohly/dwl`; `engstrand-config/home-service-dwl-guile` is an independently maintained Guix Home integration.

## Repository responsibility matrix

| Repository | Primary responsibility | Authority boundary |
|---|---|---|
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | Primary FELOH public front door; public storytelling, orientation, discovery, participation and NAKEBUSEN customer conversion | Audience-facing publication and navigation; not the canonical authority for specialist research, engineering, creative assets or NAKEBUSEN service operations |
| [donfelohke](https://github.com/donfelohke/donfelohke) | Secondary GitHub profile and developer/repository discovery surface | Profile presentation and navigation; not the primary public front door or a canonical policy source |
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | Shared identity, governance, evidence, provenance and cross-project index | Shared cross-project records; not a replacement for specialist records |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | Loc-care enterprise, service catalogue and operations | Sole commercial and transactional authority |
| [WARENA](https://github.com/donfelohke/WARENA) | Libre-first systems engineering and infrastructure | Engineering capability; no separate checkout or commercial transaction |
| [Genje](https://github.com/donfelohke/Genje) | Creative practice, sound, movement and performance | Creative authorship and practice; not a WARENA subsidiary |
| [Ikai](https://github.com/donfelohke/Ikai) | Reflective-computing research | Research / work in progress; no product, diagnosis or surveillance claim |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset provenance, rights, consent and publication decisions | Asset governance; possession or commit does not grant publication rights |

## External engineering references — not portfolio-owned

| External repository | Verified relationship | Boundary |
|---|---|---|
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) | Fork of [djpohly/dwl](https://github.com/djpohly/dwl); owner is engstrand-config | External source reference only; do not attribute ownership, commits or pull requests to @donfelohke |
| [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | Independently maintained repository; owner is engstrand-config; not marked as a fork | External source reference only; do not describe it as a FELOH-owned fork |

The authenticated @donfelohke inventory contains eight owned repositories. The two external references above are not included in that portfolio count. The ten-source research inventory therefore means eight owned repositories plus two external references, not ten owned repositories. See the [repository ownership and dependency audit](REPOSITORY-OWNERSHIP-AND-DEPENDENCY-AUDIT-2026-12-21.md).

## Cross-repository rules

1. **One owner per fact.** A specialist repository owns its detailed operational or technical record. The Corpus links and governs cross-project meaning; it does not silently fork specialist truth.
2. **ONLY NAKEBUSEN TRANSACTS.** Commercial enquiries, agreements and payments belong to NAKEBUSEN.
3. **No implied maturity.** Research, proposal, prototype, implementation, validation and deployment are distinct states.
4. **No unverified claims.** Cite evidence for factual, linguistic, historical, technical, performance and operational claims. Mark unresolved items UNKNOWN or PENDING.
5. **Preserve provenance.** Retain upstream attribution, licences, source revisions, authorship, asset rights and transformation history.
6. **Prefer small, reviewable changes.** Cross-repository changes should be linked by issue/PR references and a concise change record, not duplicated documents.
7. **Do not create a meta-repository by default.** The Corpus, repository links and focused automation are sufficient unless a demonstrated coordination problem justifies additional infrastructure.
8. **No automated authority escalation.** Agents and workflows may inspect, validate and propose. Human approval remains required for commercial, publication, security-sensitive and destructive decisions.

## Change routing

| Change concerns | Start in | Notify or link |
|---|---|---|
| Shared identity, naming, cross-project policy or evidence method | FELOH Corpus | Affected specialist repositories |
| Services, prices, booking terms, customer safeguards or operations | NAKEBUSEN | Website and Corpus navigation |
| Operating systems, infrastructure, packaging, reproducibility or security architecture | WARENA | Corpus when cross-project policy changes |
| Reflective-computing experiment, participant data or prototype evidence | IKAI | WARENA / NAKEBUSEN as relevant; Corpus for shared policy |
| Creative work, notation, performance or collaborator credits | GENJE | Gallery for asset clearance; Corpus for cross-project context |
| Asset rights, consent, provenance or publication approval | Gallery | Intended publishing repository |
| Public ecosystem storytelling, orientation, discovery and participation | Website repository | Corpus for shared identity/governance; specialist repositories for their own authoritative records |
| Public NAKEBUSEN service details, prices and customer safeguards | NAKEBUSEN | Website for presentation; Corpus for cross-project navigation |
| Portfolio presentation | Profile repository | Link to canonical specialist records |
| Compositor or Guix Home integration research | WARENA | Link to external source repositories; preserve upstream attribution and do not imply ownership |

## Polyrepo coordination policy

- Keep specialist repositories independently understandable and independently licensed.
- Use relative links within a repository and stable GitHub URLs for cross-repository links.
- Record cross-repository work in the Corpus only when it changes shared policy, authority, evidence or navigation.
- Reusable workflows may be introduced when at least two repositories have the same stable validation need and the shared workflow reduces maintenance without hiding permissions or execution.
- Do not create a process handbook repository or meta-repository merely to centralise links.
- A cross-repository automation must declare its trigger scope, token permissions, third-party actions, secret requirements, failure behaviour and human approval points.
- Never use a successful CI run as a substitute for source review, runtime validation, rights clearance or scholarly verification.

## Maintenance

Review this map when a repository changes role, ownership, public status or authority boundary. The Corpus manifest remains the machine-readable inventory; this document is the human-readable responsibility map.

**Governing principles:** NO DOCUMENTATION WITHOUT PURPOSE · NO CLAIM WITHOUT EVIDENCE · NO COMPLEXITY WITHOUT VALUE.
