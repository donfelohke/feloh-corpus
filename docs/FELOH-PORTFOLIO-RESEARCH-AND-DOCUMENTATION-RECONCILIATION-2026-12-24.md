# FELOH Portfolio — Research and Documentation Reconciliation

**Record:** FELOH-PORTFOLIO-RECONCILIATION-2026-12-24  
**Date:** 24 December 2026  
**Status:** CROSS-REPOSITORY RESEARCH UPDATE / INTEGRATION REGISTER  
**Authority:** FELOH Corpus governs shared identity, taxonomy, evidence routing and portfolio coordination. Each specialist repository remains authoritative for its own technical, commercial, creative, participant and asset records.  
**Evidence cut-off:** Public sources reviewed on 24 December 2026; repository state checked against the current `main` branches during this review.  
**Boundary:** This is a documentation and research reconciliation. It does not establish implementation, qualification, deployment, legal compliance, commercial adoption or independent verification of issuer-reported performance.

## 1. Executive disposition

This update consolidates the portfolio's current cross-domain evidence and corrects several maturity distinctions that matter to future decisions:

1. **GNU Guix 1.6.0:** the 1.6.0 release process and toolchain/transition freeze are evidenced in upstream mailing-list records. The material reviewed here does not establish that a final 1.6.0 release has shipped. WARENA must retain the release state as *release preparation / verification pending* until an official release artefact and authenticated source reference are checked.
2. **GNU Guile:** the exact latest upstream release and the version packaged by a selected Guix revision must be verified independently. Guix build-farm records sampled in December 2026 show Guile 3.0.9 in particular derivations; that is not a complete package inventory or proof that 3.0.9 is the newest upstream release.
3. **GNUnet:** 0.29.0 is a real upstream release, but GNUnet's own 0.29 status page describes the project as early-stage. GNS is the most mature component; other applications and network subsystems have mixed development/experimental status. Small network size, major-version incompatibility and mobile privacy issues remain material limitations.
4. **PAPSS–PesaLink:** a public partnership announcement establishes a Kenyan technical-connectivity initiative, not proof of universal participant enablement, transaction scale, finality, lower customer cost or live use by every institution named in network totals.
5. **OpenXR / Monado:** OpenXR 1.1.65 adds ratified spatial extensions and a detailed hand-tracking permission string. Monado's 22 December development changelog shows active runtime work. Neither source establishes target-device compatibility or a qualified WARENA/IKAI system.
6. **Movement tooling:** notation, annotation, observation, motion capture, pose estimation, kinematics, choreography and interpretation remain distinct record classes. A robotics gesture editor or generic video annotator must not be represented as a complete Kinetography/Labanotation authoring system.
7. **Portfolio integration:** several proposals were divergent during the earlier review cycle. The refreshed 24 December 11:18 EAT GitHub endpoint check recorded zero open PRs across the eight owned repositories. Closed-but-unmerged proposals remain excluded from `main`; any wanted content must be re-proposed from the current baseline.

## 2. Source-backed research updates

### 2.1 GNU Guix and GNU Guile

**Observed evidence**
- The Guix release team announced the 1.6.0 toolchain/transition freeze for 2 November 2026 and later confirmed that the freeze was in effect on master. The release process is therefore materially underway, but these messages are not a final release announcement.
- The Guix Data Service recorded `master` at commit `a0440f3422ce07055065c62d7de38ed5395bb960` on 22 December 2026. This is a useful newer upstream snapshot than the third-party mirror candidate in WGRP-001, but it is not itself an authenticated channel pin or a release tag. The 1.6.0 minimal-manifest update is a source-tree change, not evidence that a WARENA package set or host has been qualified.
- The latest GNU Guile release was not independently confirmed from the GNU archive in this pass. Guix build-farm snapshots dated 13–17 December show `guile-3.0.9` among inputs for selected derivations; this only establishes those derivation inputs, not the latest upstream release or the full Guix package definition state. Record the exact Guix revision and package source before stating a Guile version.

**Disposition**
- Keep Guix as WARENA's reference foundation by architectural decision, not as an assertion of completed deployment.
- Preserve an explicit candidate commit, authenticated channel history, signer trust, substitute policy and anti-rollback checks before accepting a source baseline.
- Do not update the WARENA stack register to say "Guix 1.6.0 released" without a final upstream release artefact.
- Do not present Guile 3.0.12 as the verified latest upstream release. The latest upstream version was not established in this review; any version claim requires a dated primary-source archive check. Guix package availability remains a separate, revision-specific fact.

**Sources**
- [Guix 1.6.0 release-team freeze announcement, 4 October 2026](https://www.mail-archive.com/guix-devel%40gnu.org/msg76332.html)
- [Guix 1.6.0 freeze in effect, 9 November 2026](https://www.mail-archive.com/guix-devel%40gnu.org/msg76518.html)
- [Guix 1.6.0 minimal-manifest update, 15 November 2026](https://mid.mail-archive.com/guix-commits%40gnu.org/msg405959.html)
- [GNU Guile download and release information](https://www.gnu.org/software/guile/download/) — primary-source check still required for the exact latest release.
- [Guix Data Service — master snapshot, 22 December 2026](https://data.guix.gnu.org/) — reports commit `a0440f3422ce07055065c62d7de38ed5395bb960`; use as an upstream observation, not as authenticated WGRP baseline.

### 2.2 GNUnet: maturity must be assessed by component

GNUnet 0.29.0 was released on 20 August 2026. The upstream 0.29 documentation, last reviewed in November 2026, explicitly describes GNUnet as an early-stage research project.

| Component | Upstream status in 0.29 documentation | Portfolio implication |
|---|---|---|
| GNU Name System (GNS) | Most mature; protocol specified in RFC 9498; stable API | First candidate for bounded technical study |
| re:claimID | In development | Do not assume service maturity |
| Messenger | In development | Test application and protocol boundaries separately |
| File sharing | In development; known design/usability limitations | No production file-service claim |
| VPN | In development; does not provide anonymity | Do not market as an anonymity VPN |
| Conversation | Experimental | Research only |
| CADET | Known performance limitations | Measure under controlled workloads |
| RPS | Experimental | Not a stable dependency |
| Network as a whole | Small; major-version incompatibility; known mobile privacy issues | No claim of strong network anonymity or broad deployment readiness |

**Disposition:** WARENA should begin with GNS and component-specific qualification. A GNUnet label must never be used as a blanket security, privacy or production-readiness guarantee.

**Sources**
- [GNUnet 0.29.0 release announcement](https://www.gnunet.org/en/news/2026-08-0.29.0.html)
- [GNUnet 0.29 — What works today](https://docs.gnunet.org/v0.29.x/status.html)
- [GNUnet 0.29 release notes](https://git.gnunet.org/gnunet/gnunet/file/NEWS.html)

### 2.3 PAPSS and Kenya's payment infrastructure

PAPSS announced on 26 February 2026 that PesaLink had become a technical connectivity provider for cross-border payment termination into Kenya. The announcement describes 24/7 payments from PAPSS participants to Kenyan banks and mobile-money operators in local currencies. It also describes connectivity between more than 80 PesaLink participants and more than 160 PAPSS participants.

The Central Bank of Kenya's Financial Sector Stability Report 2025 provides a distinct institutional snapshot: as at June 2026, PAPSS had more than 190 participating financial institutions across 15 African countries, while its extended network reached additional institutions in 31 countries. For Kenya, the report describes five banks with a further 48 banks and SACCOs and one mobile wallet reachable through the extended network.

**These counts are not interchangeable.** Direct participants, extended-network reachability, technical connectivity, product enablement and actual transactions are different measures.

The public evidence reviewed does not establish:
- which named Kenyan institutions are live for each PAPSS product or corridor;
- actual transaction counts and values for the Kenya corridor;
- customer-level fees, FX spreads or comparative cost savings;
- the liquidity and settlement path for every currency pair;
- end-to-end finality under compliance holds, liquidity constraints or operational exceptions;
- that correspondent banking, foreign-currency liquidity or existing payment rails have been displaced.

PAPSS describes itself as a centralised financial-market infrastructure that works with central banks and offers IPS, PACM and PAPSSCARD. It must not be described as a peer-to-peer network or treated as equivalent to GNU Taler, GNUnet, M-PESA or PesaLink.

**Disposition**
- WARENA owns the technical and institutional comparison.
- Any GNU Taler exchange, payment service, wallet or merchant integration requires separate legal, regulatory, banking, liquidity and operational analysis.
- NAKEBUSEN remains the sole commercial transaction interface in FELOH. This research does not change NAKEBUSEN's service catalogue, payment instructions, pricing or customer journey.

**Sources**
- [PAPSS–PesaLink Kenya partnership announcement, 26 February 2026](https://papss.com/media/pesalink-and-papss-unlock-cross-border-payments-in-local-currencies-in-kenya/)
- [Central Bank of Kenya — Financial Sector Stability Report 2025](https://www.centralbank.go.ke/uploads/financial_sector_stability/819597526_Kenya%20FInancial%20%20Sector%20Stability%20Report%202025.pdf)

### 2.4 OpenXR and Monado

The Khronos public changelog records OpenXR Specification 1.1.65 on 16 October 2026. Among its ratified extensions are spatial object and mesh tracking, spatial plane semantic labels, spatial entity archetypes, app-consumed swapchain formats and a standard permission string for detailed hand-tracking data.

Monado's public changelog records continued development through 22 December 2026, including device-role reassignment and runtime interface work. This is evidence of ongoing upstream engineering, not a compatibility guarantee.

**Disposition**
- OpenXR is the application/runtime API and extension contract; the loader selects a runtime; Monado supplies a runtime/compositor and device-driver integration; hardware support remains device- and driver-specific.
- Pin the specification, headers, loader, runtime, drivers, firmware and extension set for each test.
- Query extension support at runtime. Do not infer support from the OpenXR version alone.
- A permission string is not informed consent, legal authority, purpose limitation or a complete privacy control.
- IKAI retains participant authority, local-first defaults, data minimisation, revocation and non-sensing modes. No sensing or participant study is authorised by an upstream API release.

**Sources**
- [Khronos OpenXR 1.1.65 changelog](https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md)
- [OpenXR 1.1.65 release commit](https://github.com/KhronosGroup/OpenXR-Docs/commit/18ebc03)
- [Monado changelog](https://monado.pages.freedesktop.org/monado/_c_h_a_n_g_e_l_o_g.html)

### 2.5 Movement notation and annotation

The portfolio's movement research must retain distinct semantic layers:

- **Notation:** authored symbolic representation under a particular notation tradition.
- **Annotation:** labels or events attached to media.
- **Observation:** a situated account of an event.
- **Motion capture:** instrument-derived measurements.
- **Pose estimation:** model-derived estimates with uncertainty and bias.
- **Kinematics:** mathematical descriptions of movement.
- **Choreography:** authored arrangement and intention.
- **Interpretation:** a human reading with context and attribution.

The Microsoft Labanotation Suite is a robotics-oriented gesture-authoring research reference with documented upper-torso limitations. It is not a complete full-body dance notation platform. Generic video annotation tools likewise do not become Labanotation editors merely because they support temporal labels.

**Disposition:** GENJE owns movement authorship, notation practice, interpretation, cultural context and creative provenance. WARENA owns runtime, data architecture and systems integration. IKAI owns reflective interaction and participant safeguards. No one technical format becomes the universal canonical representation; adapters must record coordinate systems, timebases, uncertainty, provenance and information loss.

## 3. Eight-repository ownership and current work

| Repository | Authority | Current integration treatment |
|---|---|---|
| [Public website](https://github.com/donfelohke/donfelohke.github.io) | Public presentation and audience routing | Keep public claims aligned to verified specialist records; no research proposal becomes a public service claim |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset rights, consent, provenance and publication approval | No generated, uploaded or committed asset is automatically cleared for publication |
| [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) | Shared identity, evidence, taxonomy, provenance and coordination | Maintain canonical cross-project synthesis and dated evidence register |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | Loc-care enterprise and sole commercial transaction interface | PAPSS/Taler/GNUnet research does not alter services, prices, payment route or booking safeguards |
| [Founder profile](https://github.com/donfelohke/donfelohke) | Public author identity and portfolio directory | Reflect current ownership and maturity without presenting research as a released product |
| [WARENA](https://github.com/donfelohke/WARENA) | Engineering, infrastructure, technical qualification | Own Guix, GNUnet, PAPSS technical research, XR runtime and system qualification |
| [IKAI](https://github.com/donfelohke/Ikai) | Reflective-computing research and participant safeguards | Preserve "a mirror, not a judge"; no biometric authority or implied participant consent |
| [GENJE](https://github.com/donfelohke/Genje) | Creative, movement, sound and performance practice | Preserve practitioner authorship, cultural specificity and notation distinctions |

## 4. Pull-request and integration disposition — refreshed 24 December 2026, 11:18 EAT

This section supersedes the earlier open-PR snapshot in the original research pass. The current GitHub open-pull-request endpoint returned **zero open PRs across the eight owned repositories** at this refresh. This is a state snapshot, not evidence that every proposed change was merged.

### FELOH Corpus
- [#216 — Research and reconcile the FELOH portfolio documentation](https://github.com/donfelohke/feloh-corpus/pull/216): **merged** on 24 December 2026. It is the current shared portfolio reconciliation record.
- [#214 — 2026 working notes compendium](https://github.com/donfelohke/feloh-corpus/pull/214): **closed, not merged**.
- [#215 — Before Africa evidence update](https://github.com/donfelohke/feloh-corpus/pull/215): **closed, not merged**.
- [#202 — proposed Technology & Systems Atlas](https://github.com/donfelohke/feloh-corpus/pull/202): **closed, not merged**.

The unique research in #214, #215 and #202 must not be described as part of `main` merely because the PRs existed. Any content still wanted should be re-reviewed and ported in focused proposals from current `main`.

### WARENA
- [#99 — comparative technology research and benchmarking framework](https://github.com/donfelohke/WARENA/pull/99): **merged**.
- [#107 — PAPSS, GNU Taler, GNUnet and XR updates](https://github.com/donfelohke/WARENA/pull/107): **merged**.
- [#108 — GNU engineering and maintainer standards](https://github.com/donfelohke/WARENA/pull/108): **merged**.
- [#98](https://github.com/donfelohke/WARENA/pull/98), [#100](https://github.com/donfelohke/WARENA/pull/100), [#101](https://github.com/donfelohke/WARENA/pull/101), [#103](https://github.com/donfelohke/WARENA/pull/103), [#104](https://github.com/donfelohke/WARENA/pull/104), [#105](https://github.com/donfelohke/WARENA/pull/105), and [#106](https://github.com/donfelohke/WARENA/pull/106): **closed, not merged**.
- [#102 — evidence-led pull request template](https://github.com/donfelohke/WARENA/pull/102): **closed, not merged**. Do not assume the template change is on `main`.
- [#110 — portfolio reconciliation and upstream status index](https://github.com/donfelohke/WARENA/pull/110): **closed, not merged**.

The current WARENA `main` already contains substantial specialist research including WGRP-001–004, the movement/compute atlas, KineKit architecture, OpenXR/OVXR research and Kenya payments research. These current files—not the closed PR branches—are the authoritative starting point for further work.

### IKAI
- [#75 — convergence research ported from current main](https://github.com/donfelohke/Ikai/pull/75): **merged** on 24 December 2026.
- [#71 — earlier convergence branch](https://github.com/donfelohke/Ikai/pull/71): **closed, not merged**; its substantive changes were ported into #75.
- [#74 — portfolio index routing](https://github.com/donfelohke/Ikai/pull/74): **closed, not merged**.

### Other specialist repositories
- [Website #357](https://github.com/donfelohke/donfelohke.github.io/pull/357): **merged**.
- [Gallery #50](https://github.com/donfelohke/Gallery/pull/50): **merged**.
- [NAKEBUSEN #76](https://github.com/donfelohke/NAKEBUSEN/pull/76): **merged**.
- [Founder profile #58](https://github.com/donfelohke/donfelohke/pull/58): **merged**.
- [GENJE #77](https://github.com/donfelohke/Genje/pull/77): **merged**.

### Integration interpretation

A closed, unmerged PR is not an integrated change. Merged documentation is not proof of technical qualification. Current `main` is authoritative; branch history, PR title and review comments are not substitutes for checking the files that actually landed.

## 5. Revised integration and research sequence

1. **Current-main audit:** retain the zero-open-PR snapshot, then verify the current tree and CI state before making additional proposals.
2. **WARENA upstream evidence:** reconcile the Guix 1.6.0 release state, exact Guile package revision, GNUnet component maturity, OpenXR conformance/runtime matrix and PAPSS November participant evidence in WARENA's specialist records.
3. **Corpus synthesis:** keep #216 as the shared entry point, correct its historical PR register and route to specialist records rather than duplicating their full technical content.
4. **GENJE research:** use ICKL and Dance Notation Bureau as specialist authorities for notation practice; keep robotics gesture authoring, video annotation and formal notation separate.
5. **IKAI research:** tie OpenXR extension claims to actual runtime/extension availability and preserve participant authority, consent separation, revocation and non-sensing modes.
6. **NAKEBUSEN and public surfaces:** preserve the existing customer-facing transaction boundary; do not add payment integrations or public claims based on infrastructure research.
7. **Review and merge:** all new work should be focused, based on current `main`, source-linked and checked for link integrity. A merge does not authorise deployment or qualify hardware/software.

## 6. Explicit non-authorisations

This update does not authorise or claim:
- installation, procurement, host changes, package builds or workstation qualification;
- GNUnet or GNU Taler deployment, payment processing, exchange operation or regulated financial activity;
- PAPSS/PesaLink integration into NAKEBUSEN or a new customer payment route;
- XR device purchase, headset use, sensor activation, participant capture or biometric processing;
- a production movement notation editor, parser, converter or motion-capture pipeline;
- Gallery asset publication without asset-specific rights, consent and human approval;
- adoption of proposed WARENA governance text;
- automatic merge, release or deployment of any pull request.

## 7. Maintenance rule

When new upstream evidence arrives, update the specialist record first, then route the finding into this shared register. Record the exact source, date, version, evidence class, what it proves, what it does not prove, and the next verification gate. Do not copy specialist implementation claims into the shared Corpus as if independently verified.

**Beautiful Roots. Sovereign Systems.**  
**NAKEBUSEN · WARENA POWERED · GENJE ZA WARENA**


### Portfolio reconciliation PRs opened during this work

The following companion PRs were opened from fresh branches based on each repository's current `main`. Their branches compare as ahead with zero commits behind at the time of verification. They are documentation-only and remain subject to review; none has been merged by this update.

| Repository | PR | Scope |
|---|---|---|
| FELOH Corpus | [#216](https://github.com/donfelohke/feloh-corpus/pull/216) | Canonical research and documentation reconciliation record |
| Public website | [#357](https://github.com/donfelohke/donfelohke.github.io/pull/357) | Cross-project research routing; public-claim discipline |
| Gallery | [#50](https://github.com/donfelohke/Gallery/pull/50) | Research routing; asset rights and publication approval remain separate |
| NAKEBUSEN | [#76](https://github.com/donfelohke/NAKEBUSEN/pull/76) | Research routing; commercial facts, payments and customer journey unchanged |
| Founder profile | [#58](https://github.com/donfelohke/donfelohke/pull/58) | Portfolio routing and maturity discipline |
| WARENA | [#110](https://github.com/donfelohke/WARENA/pull/110) | Upstream status/qualification note and shared research routing |
| IKAI | [#74](https://github.com/donfelohke/Ikai/pull/74) | Participant-authority and research routing |
| GENJE | [#77](https://github.com/donfelohke/Genje/pull/77) | Creative/movement authority and research routing |

The companion PRs do not replace the existing specialist research PRs listed above. Existing research branches remain diverged from current `main` and require controlled porting of unique work onto fresh branches; no force-push is requested.


### Fresh-current-main integration branches opened after the initial inventory

The substantive work in the earlier diverged branches has now been ported additively to fresh branches based on current main:

- [FELOH Corpus #217](https://github.com/donfelohke/feloh-corpus/pull/217) — Before Africa evidence update, 2026 working notes, Technology & Systems Atlas data/schema and index entries.
- [WARENA #111](https://github.com/donfelohke/WARENA/pull/111) — upstream review, governance/capability proposals, systems audit, MAVERIK, XR, African digital sovereignty and roadmap records.
- [IKAI #75](https://github.com/donfelohke/Ikai/pull/75) — convergence research programme and additive current-main updates to its core documentation.

These integration PRs preserve unique substantive files while avoiding force-pushes to the diverged source branches. The original diverged PRs were subsequently closed as superseded after their unique substantive files and non-conflicting document updates were ported to the fresh-current-main integration branches. Their old branch refs were not force-pushed.


### Supersession and closure record · 24 December 2026

After porting the unique work to current-main integration branches, the following stale PRs were closed with a supersession comment:

- FELOH Corpus: #202, #214 and #215 → [#217](https://github.com/donfelohke/feloh-corpus/pull/217).
- WARENA: #98, #100, #101, #103, #104, #105, #106 and the intermediate index-only #110 → [#111](https://github.com/donfelohke/WARENA/pull/111).
- IKAI: #71 and the intermediate index-only #74 → [#75](https://github.com/donfelohke/Ikai/pull/75).

The current substantive integration PRs are therefore Corpus #217, WARENA #111 and IKAI #75. The shared portfolio register remains #216. Companion authority-routing PRs remain open in the website, Gallery, NAKEBUSEN, founder profile and GENJE repositories. Closing the stale PRs did not merge, delete or force-update their branches.


### Final integration status · 24 December 2026

The preceding PR inventory and "companion PRs remain open" statement record an earlier review cut. They are superseded by the final merge state:

| Repository | Merged PR | Integrated result |
|---|---:|---|
| FELOH Corpus | [#216](https://github.com/donfelohke/feloh-corpus/pull/216), [#217](https://github.com/donfelohke/feloh-corpus/pull/217) | Shared evidence register, Before Africa update, 2026 working notes, Technology & Systems Atlas and schema |
| WARENA | [#111](https://github.com/donfelohke/WARENA/pull/111) | Upstream research, governance/capability proposals, systems audit, MAVERIK, XR, African digital sovereignty and reconciled indexes |
| IKAI | [#75](https://github.com/donfelohke/Ikai/pull/75) | Convergence programme, privacy/participant safeguards and current-main documentation updates |
| Public website | [#357](https://github.com/donfelohke/donfelohke.github.io/pull/357) | Cross-project research routing and public-claim discipline |
| Gallery | [#50](https://github.com/donfelohke/Gallery/pull/50) | Cross-project routing; asset-specific rights and approval remain mandatory |
| NAKEBUSEN | [#76](https://github.com/donfelohke/NAKEBUSEN/pull/76) | Research routing; services, prices, payment instructions and customer journey unchanged |
| Founder profile | [#58](https://github.com/donfelohke/donfelohke/pull/58) | Portfolio routing and maturity discipline |
| GENJE | [#77](https://github.com/donfelohke/Genje/pull/77) | Creative/movement authority and research routing |

The final GitHub open-PR inventory returned **zero open pull requests across all eight owned repositories**. This is an integration status, not a certification of every repository's implementation, release readiness or deployment.

No system installation, procurement, host modification, payment integration, participant sensing, device qualification, asset publication or production deployment was performed or claimed. The website and business-facing content were not changed by these documentation-routing updates.
