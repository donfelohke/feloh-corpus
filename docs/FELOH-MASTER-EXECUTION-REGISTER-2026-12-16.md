# FELOH Master Execution Register

**Register date:** 16 December 2026  
**Programme:** Coordinated FELOH ecosystem revamp  
**Programme issue:** [feloh-corpus#78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Register status:** PROPOSED CONTROL DOCUMENT — reviewable update; not yet canonical  
**Scope:** All ten existing repositories, public website, account presentation, research, engineering, creative practice and governance.

> **Operating rule:** finish, verify and consolidate before expanding. No new repositories. Preserve repository ownership, history, licences, upstream attribution and human approval gates. **ONLY NAKEBUSEN TRANSACTS.**

This register is the execution view for the existing programme. It does not replace FELOH-MANIFEST-001, the ecosystem map, portfolio quality standard or specialist repository authorities.

## 2026-12-19 status update — FELOH public platform

This dated update supersedes the website-role and website-PR status statements in the 16 December snapshot below. The historical 16 December record is retained for provenance; it must not be read as current GitHub state.

- **Public website role:** `donfelohke.github.io` is now the primary public front door for FELOH: author/worldview, GRACE · NAKEBUSEN, GRIT · WARENA, GLORY · GENJE, ideas, research, projects, repository orientation and participation. The GitHub profile is the secondary discovery/developer surface.
- **Website PR #260:** MERGED on 19 December 2026 by squash merge. Merge commit: [`a59b3a896ef9ee3bb3fd5010e7a8822f28d29825`](https://github.com/donfelohke/donfelohke.github.io/commit/a59b3a896ef9ee3bb3fd5010e7a8822f28d29825). Main source was verified to contain the FELOH title and new homepage hero after merge.
- **Pre-redesign archive:** `archive/main-before-feloh-public-platform-2026-12-19` preserves baseline commit `ebde43e71531652140010a6aaf11c11b0c96f098`.
- **Automated post-merge workflows:** Site checks, Static site validation and GitHub Pages workflow were queued at the last inspection; completion and live deployment are NOT VERIFIED in this record.
- **Human release gates remain open:** mobile/desktop browser review, keyboard and screen-reader review, contact/repository link verification and live URL/deployment confirmation.
- **Cross-repository documentation alignment:** this update is being proposed through a separate Corpus PR. The profile and specialist repository READMEs are being aligned through separate focused PRs. No specialist ownership or commercial boundary changes.
- **Commercial boundary:** ONLY NAKEBUSEN TRANSACTS. Website is the audience-facing route; NAKEBUSEN remains authoritative for services, prices, booking terms and payment safeguards. WARENA, GENJE, IKAI, Gallery and the Corpus do not gain transaction authority.
- **Acceptance:** merge of the website source does not equal human QA, successful deployment or proof of customer outcomes. Update this register only when the corresponding evidence is observed.

## 1. Status vocabulary

| Status | Meaning |
|---|---|
| READY | Can proceed through existing repository access without new owner input. |
| IN PROGRESS | Work is represented by an active branch or open PR. |
| BLOCKED — HUMAN | Requires owner, customer, language, rights, physical-device or account-level action. |
| BLOCKED — TECHNICAL | Requires source inspection, conflict resolution, missing evidence or technical checks. |
| DEFERRED | Valid work whose prerequisites or higher-priority deliverables come first. |
| VERIFIED | The specified acceptance evidence has been inspected. |
| NOT VERIFIED | Adequate evidence has not been supplied or observed. |

A document, commit, passing unit test, merge, deployment dispatch or planned test does not prove runtime behaviour, accessibility, customer outcomes or live publication.

## 2. Current verified programme state

### Portfolio inventory

Ten existing public repositories were returned by the connected GitHub account:

1. `donfelohke.github.io` — public NAKEBUSEN-first website.
2. `NAKEBUSEN` — loc-care enterprise, service catalogue and operations.
3. `WARENA` — systems engineering and infrastructure.
4. `feloh-corpus` — shared identity, governance, evidence and cross-project navigation.
5. `Ikai` — reflective-computing research.
6. `Genje` — creative and embodied expression.
7. `Gallery` — asset provenance, rights and publication approval.
8. `donfelohke` — founder profile and portfolio navigation.
9. `dwl-guile` — supporting WARENA compositor engineering.
10. `home-service-dwl-guile` — supporting GNU Guix Home integration.

No new repository is required. The account has administrative/push access to the ten returned repositories. This inventory is not a complete source-code, dependency, security, licence, runtime or deployment audit.

### Confirmed recent changes

- Profile PR #44 is **MERGED**. Do not recreate its portfolio overhaul.
- Website PR #256 is **OPEN** and reported mergeable. Its current head is `b973201fe734fe8dc572a94b5c4faeb16678eccc`.
- Three workflow runs for PR #256's head were returned as completed/successful: Site checks, GitHub Pages and Static site validation. This is branch workflow evidence, not proof of merged publication or live-site QA.
- Website PR #253 is **CLOSED — SUPERSEDED**, not merged. Its unique mobile-navigation, language-target, navigation-documentation and QA-record improvements were reconciled into #256. Its proposed CI workflow consolidation was deliberately deferred for separate review; its branch and commit history remain available.
- NAKEBUSEN PR #67 is **OPEN**, documentation-focused, and establishes the cross-channel Brand Standards & Operating Manual. It is the companion brand authority for website PR #256.
- The master execution register and programme issue #78 already exist. Maintain them; do not create a parallel programme master.

### Website brand hierarchy to reconcile

- **NAKEBUSEN** remains the commercial masterbrand.
- **THE BLACK PEARL / #TheBlackPearl** is the editorial and campaign signature, not a second business or service.
- Website PR #256 uses **Beautiful Roots.** as the hero headline and **Considered loc care, rooted in skill, individuality and respect.** as the supporting lead. The complete promise remains **Beautiful Roots. Considered Loc Care.**
- NAKEBUSEN brand manual PR #67 is the single cross-channel authority for the canonical palette and type hierarchy. The website implementation now maps its CSS tokens to charcoal `#171A18`, forest `#284638`, warm ivory `#E9E4D8`, clay `#A66F4E` and muted ochre `#B8A17B`; the same roles govern the site and editorial materials.
- Typography is consolidated as Cormorant Garamond for editorial/display, Inter for body/navigation/service information, and JetBrains Mono for prices/labels/metadata. Locally hosted licensed files only; otherwise system fallbacks. No remote font/CDN.
- The manual records contrast ratios and disallows clay/ochre text on forest surfaces. The site source has been aligned; real-device/browser/keyboard/screen-reader QA remains a separate human release gate.
- **NAKEBUSEN · WARENA POWERED** remains technical attribution, not the primary customer-facing lock-up.
- Lodwar/Kanamkemer is provenance; Eldoret is the sole current operating base.
- The three approved fixed-price services and the human-confirmed enquiry journey remain unchanged. An enquiry is not a booking.

### Brand-system reconciliation update — 16 December 2026

- PR #67 now documents one canonical five-colour palette, the three-font role system, and measured reference contrast ratios.
- PR #256 now applies the canonical palette throughout its stylesheet, restores the complete brand promise in metadata and supporting copy, and keeps the shorter hero headline as a channel-specific expression.
- The Black Pearl remains a subordinate editorial signature. NAKEBUSEN remains the masterbrand and sole transaction owner.
- PR #256 remains open and mergeable; PR #67 remains open as the brand authority. Website PR #253 is closed as superseded, not merged.
- The mobile dock now exposes Services, Process, Visit and Enquire; language controls use 44px-class targets. Tests, navigation documentation, release checklist and QA record were updated.
- Latest PR #256 checks pass: Site checks, Static site validation and GitHub Pages validation. The Pages deployment job is skipped on pull requests.
- No merge or production deployment was performed. Human Kiswahili, device, keyboard and screen-reader QA remain pending.

## 3. Immediate execution priorities

| ID | Priority | Action | Owner | Status | Acceptance evidence |
|---|---|---|---|---|---|
| FE-001 | P0 | Complete review of merged profile PR #44 and verify the current profile front door | donfelohke | IN PROGRESS | Current main files, links and profile presentation inspected |
| FE-002 | P0 | Complete website PR #256 source reconciliation; retain workflow changes for separate review | Website | SOURCE RECONCILED | Four-item mobile dock, 44px language controls, docs/tests updated, current branch checks pass |
| FE-003 | P0 | Complete human website QA | Website / owner | BLOCKED — HUMAN | Kiswahili review; mobile/browser, keyboard and screen-reader results |
| FE-004 | P0 | Review NAKEBUSEN brand manual PR #67 and align derivative copy | NAKEBUSEN | IN PROGRESS | Relative links, terminology, source precedence and editorial hierarchy reviewed |
| FE-005 | P0 | Refresh issue #78 and this register with live PR dispositions | Corpus | IN PROGRESS | Dated status, owner, dependencies and acceptance gate for every open PR |
| FE-006 | P1 | Select one bounded WARENA reproducibility demonstration | WARENA | READY | Pinned source, hardware/environment, inputs, repeatable test and rollback criteria |
| FE-007 | P1 | Validate NAKEBUSEN enquiry journey and exact arrival directions | NAKEBUSEN | BLOCKED — HUMAN | Owner-confirmed entrance, real enquiry handoff and operator/customer feedback |
| FE-008 | P1 | Reconcile overlapping Corpus research and legacy documentation PRs | Corpus | READY | Full diff/source review and explicit keep, revise, rebase, close or merge recommendation |
| FE-009 | P1 | Prepare profile descriptions, topics and pin instructions | Profile | READY | Exact values checked against canonical identity and repository roles |
| FE-010 | P1 | Audit upstream provenance, licences, builds and runtime evidence in both Guile repositories | Supporting engineering repos | READY | Upstream revision, local delta, licence evidence, build and runtime records |

## 4. Live open pull-request queue

GitHub search on 16 December 2026 returned thirteen open PRs authored by the account. States below are snapshots; inspect current heads and checks before acting.

| Repository | PR | Subject | Current disposition |
|---|---:|---|---|
| donfelohke.github.io | #256 | NAKEBUSEN · The Black Pearl identity | Primary current website release candidate; review and complete human QA |
| NAKEBUSEN | #67 | Brand Standards & Operating Manual | Review as cross-channel brand authority; align website derivatives |
| donfelohke.github.io | #253 | NAKEBUSEN page and The Black Pearl identity | CLOSED — SUPERSEDED by #256; workflow consolidation deferred |
| feloh-corpus | #179 | Kenya local–regional–continental geopolitical atlas | Continue source/claim review; preserve EPRA discrepancy and county-data limits |
| feloh-corpus | #176 | Africa justice, sovereignty and self-determination | Review evidence, source diversity, claim boundaries and overlap |
| feloh-corpus | #154 | The Land Before Kenya evidence atlas refresh | Compare against master synthesis and source register |
| feloh-corpus | #153 | Black International Solidarity Track C | Continue substantive source and historiography review |
| feloh-corpus | #148 | Identity, status and portfolio navigation | Reconcile against merged profile #44 and current ecosystem map |
| feloh-corpus | #147 | Imported FELOH technical-services report | Preserve as historical source; do not imply current service capability |
| feloh-corpus | #145 | World History and African Heritage charter | Review scope, evidence standards and overlap with programme master |
| feloh-corpus | #144 | World Today and Africa Today baseline atlas | Review country coverage, date boundaries and source freshness |
| feloh-corpus | #143 | The Land Before Kenya historical evidence atlas | Compare with #154 and master synthesis; avoid duplicate masters |
| feloh-corpus | #142 | Restore ecosystem programme on current main | Reconcile against merged ecosystem map and current governance records |

Do not merge, close or rebase a PR solely from its title or age. Inspect its complete diff, base/head relationship, conflicts, current-main overlap, source quality, checks and ownership. Preserve research provenance when an implementation branch is superseded.

## 5. Ten-repository execution matrix

| Repository | Immediate deliverable | Next evidence gate |
|---|---|---|
| Website | Complete source reconciliation in #256; review workflow consolidation separately | Human language/accessibility QA, merge approval, Pages deployment and live URL check |
| NAKEBUSEN | Review #67; validate service facts and customer journey | Catalogue alignment, owner-confirmed location and real enquiry test |
| WARENA | Select one reproducible technical demonstration | Exact hardware/environment, pinned inputs/toolchain, logs, repeatability and rollback |
| Corpus | Maintain manifest, programme register and PR dispositions | Source/claim mapping, current ownership and dated decisions |
| IKAI | Select one optical/display research question | Protocol, apparatus, calibration, repeatability and null-result recording |
| GENJE | Select one original, rights-cleared creative sample | Authorship, collaborator credit, consent, provenance and publication approval |
| Gallery | Audit asset inventory and rights records | Item-level owner, licence/permission, consent and publication decision |
| Profile | Verify merged #44 presentation and prepare account metadata | Current profile review; manual account settings verified by owner |
| dwl-guile | Inspect upstream base and local changes | Licence, pinned dependencies, reproducible build and compositor runtime tests |
| home-service-dwl-guile | Inspect upstream relationship and Guix service definition | Channel/fingerprint, evaluation, build, activation, runtime and rollback tests |

## 6. Public website release gates

### Source and automated checks
- Review the entire current #256 diff and compare #253 for unique improvements.
- Verify all internal anchors, local assets, case-sensitive paths and cross-repository links.
- Validate HTML metadata, canonical URL, social previews and EN/SW language attributes.
- Run the repository's dependency-free regression tests and record exact commit/check results.
- Preserve the static HTML/CSS architecture and existing language-toggle-only runtime boundary.
- No analytics, tracking, remote fonts, CDN, unnecessary runtime, booking engine or checkout.

### Human QA
- Fluent Kiswahili editorial review of the final published copy.
- Real-device responsive checks, including 320 CSS-pixel reflow and text zoom.
- Keyboard-only navigation, visible focus and screen-reader landmarks.
- Contrast, reduced-motion, forced-colour and touch-target inspection.
- WhatsApp, telephone, email and map handoff checks.
- Verify the live URL after merge and successful Pages deployment.

Automated checks are currently successful for the reported #256 head; human QA and post-merge publication verification remain open.

## 7. Research, engineering and creative deliverables

| Programme | Immediate output | Quality requirement |
|---|---|---|
| The Land Before Kenya | Reconciled evidence atlas and source/claim map | Distinguish archaeology, linguistics, oral history, material culture and inference |
| World & Africa Today | Dated country, regional and continental baseline | Separate official statements, verified actions, independent outcomes and analysis |
| Kenya geopolitics | Local-to-global analytical map | Separate constitutional mandates, county outcomes, national policy and external relationships |
| African sovereignty and industrial capacity | Country/sector capability evidence map | Trace ownership, production, value capture, infrastructure and institutional capacity |
| Black International Solidarity | Evidence-led historical and contemporary programme | Specific institutions, actors, dates and source provenance |
| Religion and historical traditions | Critical comparative historical study | Separate historical evidence, theology and later institutional interpretation |
| Beauty × Technology × Creative Experience | African-first research and experience framework | Separate market evidence, user needs, technology proposals and demonstrated products |
| Libre systems and WARENA | Reproducible technical evidence | Upstream provenance, licence, inputs, build, test and rollback evidence |

Research programmes remain research until their evidence and methods support stronger claims.

## 8. Account presentation and repository quality

Prepare concise descriptions and relevant topics for all ten repositories. Keep profile pins in the established order:

1. Public website
2. NAKEBUSEN
3. WARENA
4. FELOH Corpus
5. IKAI
6. GENJE

Do not add irrelevant topics, generic badges, counters or inflated maturity claims. Profile bio, pinned repositories and some account metadata require account-level actions and must not be reported as changed until verified.

Every repository front door should state purpose, audience, maturity, start point, validation, contribution route and next destination. Each substantial documentation collection should have a maintained index. Link to the owning source of truth; avoid duplicate masters.

## 9. Human, physical and consequential-change gates

| Gate | Required action | Do not claim before evidence |
|---|---|---|
| Website language | Human Kiswahili review | Bilingual editorial approval |
| Website usability | Real browser/device, keyboard and screen-reader review | Accessibility conformance |
| Website release | Merge review, Pages result and live URL inspection | Live deployment |
| NAKEBUSEN operations | Confirm exact entrance and real enquiry handoff | Verified directions or customer journey |
| WARENA Gate A | Read-only inventory, independent backup and restore verification | Hardware qualification, installation or rollback pass |
| IKAI experiment | Actual apparatus and repeatable measurements | Calibrated optical capability |
| GENJE publication | Rights and collaborator approvals | Permission to publish |
| GitHub account | Owner applies and verifies bio, pins, descriptions and topics | Account metadata changed |

Destructive installation, repartitioning, firmware changes, production release, payment changes and public asset publication remain separately gated. Approval of the overhaul does not waive safety, data-protection, licensing or release controls.

## 10. Execution cadence

### Immediate
- Complete #256 review; reconcile #253.
- Review #67 and align the website's brand hierarchy.
- Update issue #78 and the open PR dispositions.
- Verify merged profile #44.
- Prepare NAKEBUSEN QA and WARENA demonstration scopes.

### Next 2–3 days
- Complete safe documentation and navigation corrections in owning repositories.
- Reconcile Corpus PR overlaps and record dispositions.
- Select WARENA demonstration and reproducibility criteria.
- Prepare account metadata pack.
- Start source/licence/build audits for the Guile repositories.

### Next 7 days
- Complete human website QA where the owner/reviewer can perform it.
- Run NAKEBUSEN field validation.
- Begin WARENA Gate A only after backup/recovery prerequisites.
- Define a GENJE work-sample and IKAI bench protocol.
- Publish a consolidated status report with evidence links.

### By 31 December 2026
- Reconcile all ten repository front doors and current status records.
- Give every open PR an explicit keep, revise, rebase, close or merge-review disposition.
- Report website release status accurately, including any human QA still outstanding.
- Validate NAKEBUSEN operating facts and enquiry journey or mark them pending.
- Define the WARENA demonstration and record its actual evidence.
- Record 2027 milestones, owners, dependencies and measurable outcomes.

## 11. Reporting contract

Every status update must include:
- Action ID and repository.
- Current status.
- Exact branch, PR or commit.
- What changed.
- Validation performed and result.
- What was not tested.
- Blocker or dependency.
- Next action and acceptance criterion.

Do not report an action complete because a file was created. Completion requires the acceptance evidence specified for that action.

---

**Programme principle:** one coherent ecosystem, ten repositories, clear authority boundaries, evidence before claims, human control over consequential changes.  
**NAKEBUSEN · WARENA POWERED · GRACE · GRIT · GLORY.**
