# GitHub account and repository metadata — canonical settings

**Review date:** 23 December 2026  
**Status:** COPY-READY MANUAL SETTINGS; not yet applied to account metadata  
**Programme:** [Coordinated revamp issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)

This document is the current concise settings authority. It supersedes conflicting historical proposals in [the earlier manual-settings guide](GITHUB-ACCOUNT-REVAMP-MANUAL-SETTINGS-2026-11-24.md). Historical audit records remain preserved.

## 1. Public profile

| Field | Approved value |
|---|---|
| Public display name | **F3L0H 🇰🇪** |
| Username | `@donfelohke` |
| Bio | `Founder · CTO · Loctician · Creative Technologist · #HisGenjeness` |
| Website | `https://donfelohke.github.io/` |
| Location | `Kenya` |
| Social link | `https://x.com/donfelohke` |
| Company | Leave blank unless a specific legal/operating entity is deliberately selected |
| Pronouns | Leave unchanged; no value has been supplied |
| Status message | Leave unchanged; no availability or hiring claim is approved |
| Public email | Do not expose an address without a separate explicit decision |

Use **F3L0H 🇰🇪** as the public display identity and **@donfelohke** as the account identifier. Keep Felix Lwova for formal/legal attribution where needed, not as the dominant profile heading. Keep the bio concise; the profile README carries the fuller story.

## 2. Pinned repositories — exact order

1. [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) — public home and first entry point.
2. [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) — focused loc-care enterprise and sole transaction interface.
3. [WARENA](https://github.com/donfelohke/WARENA) — systems engineering, infrastructure and technology R&D.
4. [feloh-corpus](https://github.com/donfelohke/feloh-corpus) — shared canon, governance, evidence and provenance.
5. [Ikai](https://github.com/donfelohke/Ikai) — reflective-computing research; R&D / WIP.
6. [Genje](https://github.com/donfelohke/Genje) — GENJE ZA WARENA creative practice.

Keep Gallery discoverable in the owned-repository list. Link to the two external Guile projects from WARENA documentation; they are not entries in the @donfelohke owned-repository list.

## 3. Repository descriptions — eight owned repositories

| Repository | Description |
|---|---|
| `donfelohke.github.io` | Public home for Don Feloh: NAKEBUSEN loc care, WARENA systems engineering and GENJE creative practice |
| `NAKEBUSEN` | Specialist loc care and beauty craft in Eldoret, Kenya |
| `WARENA` | Libre-first systems engineering, GNU/Linux, computing infrastructure and technology R&D |
| `feloh-corpus` | Shared canon, research governance, evidence, provenance and cross-project documentation |
| `Ikai` | Reflective-computing and mirror-system research integrating NAKEBUSEN and WARENA — work in progress |
| `Genje` | GENJE ZA WARENA: Genge-rooted sound, livecoding, music, movement and creative technology |
| `Gallery` | Governed creative and research archive for asset provenance, rights, consent and publication |
| `donfelohke` | F3L0H profile README and public index of the FELOH ecosystem |

Descriptions state purpose and maturity without claiming production readiness, certification or unsupported capabilities.

The two Guile projects are **external references**, not account-owned repositories. Do not apply @donfelohke repository descriptions or imply account-level ownership:

- [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) — external Guile-configurable Wayland compositor.
- [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) — external Guix Home integration.

## 4. Repository topics — eight owned repositories only

Add only topics supported by each repository's current content.

| Repository | Topics |
|---|---|
| Website | `github-pages`, `static-site`, `html`, `css`, `accessibility`, `bilingual`, `portfolio` |
| NAKEBUSEN | `loc-care`, `dreadlocks`, `natural-hair-care`, `eldoret`, `kenya`, `beauty-services` |
| WARENA | `gnu-linux`, `guile`, `scheme`, `systems-engineering`, `infrastructure`, `reproducible-builds`, `libre-software`, `local-first` |
| FELOH Corpus | `research`, `governance`, `provenance`, `knowledge-management`, `documentation`, `evidence` |
| IKAI | `reflective-computing`, `human-computer-interaction`, `optics`, `mirror-systems`, `privacy`, `research` |
| GENJE | `genge`, `livecoding`, `algorithmic-music`, `movement`, `choreography`, `creative-technology` |
| Gallery | `digital-archive`, `asset-provenance`, `rights-management`, `consent`, `curation` |
| Profile | `profile-readme`, `portfolio` |

External Guile repositories retain their owners' own metadata and topics. No description or topic changes to those repositories are authorised by this guide.

## 5. Homepage URL policy

- Website repository: `https://donfelohke.github.io/`.
- Profile repository: may use the same public website as the profile destination.
- Specialist repositories: set a homepage only when that project has a maintained, relevant public destination. Do not fill every homepage field with the umbrella website.
- Do not point IKAI to a product landing page; it remains research/WIP.
- Do not create new sites or repositories merely to populate metadata.

## 6. Apply and verify manually

The connected GitHub integration used for this programme can update repository files and PRs but does not expose writes for account profile fields, pinned repository order, repository descriptions, topics or homepage metadata.

1. Open [GitHub profile settings](https://github.com/settings/profile) and apply the approved profile fields.
2. Open [the public profile](https://github.com/donfelohke), choose **Customize your pins**, and apply the exact six-repository order above.
3. Open each repository's **About** section, edit its description and add only relevant topics.
4. Set homepage URLs only according to section 5.
5. Verify the profile and repository About panels in a signed-out/private browser session.

## 7. Governance and boundaries

- **NAKEBUSEN** is a focused loc-care beauty enterprise and the only current transaction interface. It is not the umbrella owner of every practice.
- **WARENA** is a distinct systems-engineering and infrastructure practice.
- **GENJE ZA WARENA** is the creative identity and practice.
- **IKAI** is integration-oriented reflective-computing R&D / WIP, not a released product or transaction domain.
- **FELOH Corpus** governs shared canon, research evidence and provenance; it is not a fifth commercial practice.
- **ONLY NAKEBUSEN TRANSACTS.**
- Do not infer current personal location from the business address.
- Do not claim profile metadata or pins have changed until they are applied and independently read back.

## 8. Completion register

| Item | State |
|---|---|
| Profile copy and field values approved | COPY READY |
| Six-repository pin order | COPY READY |
| Eight owned-repository descriptions | COPY READY |
| Eight owned-repository topic sets | RECOMMENDED; apply only relevant topics |
| Homepage URL policy | DEFINED |
| Account fields applied | MANUAL ACTION PENDING |
| Pins applied | MANUAL ACTION PENDING |
| Descriptions/topics applied | MANUAL ACTION PENDING |
| Signed-out verification | PENDING |

**Completion rule:** do not mark the account presentation complete until the manual changes are applied and independently verified.
