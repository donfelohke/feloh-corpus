# FELOH Ecosystem — Digital Audit & Implementation Register

**Date:** 2026-12-02  
**Status:** READ-ONLY AUDIT / IMPLEMENTATION PLAN  
**Scope:** Connected GitHub account, ten visible public repositories, NAKEBUSEN public website and cross-project documentation.  
**Commercial rule:** **ONLY NAKEBUSEN TRANSACTS.**

## 1. Executive findings

The connected GitHub account exposes ten public repositories relevant to the ecosystem. The current architecture is more mature than a generic portfolio landing page: it already has a shared Corpus, specialist repositories, a static public website, a supporting asset-governance repository and two technical forks.

The right approach is not to create new repositories or replace the existing architecture. Improve the current sources of truth, cross-links, evidence and publication checks.

### Confirmed architecture
- FELOH Corpus owns shared identity, terminology, cross-project policy, evidence, provenance and navigation.
- NAKEBUSEN owns service facts, customer journeys, operations and commercial terms.
- WARENA owns systems architecture, technology policy, engineering and reproducibility.
- GENJE owns creative practice, movement, music, source work and attribution.
- IKAI owns reflective-computing research, protocols, privacy and experiments.
- Gallery owns asset intake, rights, consent, attribution and approval.
- Public website owns rendered copy, accessible behaviour, browser tests and deployment evidence.
- Profile owns founder identity and navigation.
- dwl-guile and home-service-dwl-guile remain supporting technical repositories.

## 2. Repository inventory

| Repository | Role | Required treatment |
|---|---|---|
| donfelohke.github.io | Public website | NAKEBUSEN-first commercial entry; static HTML/CSS |
| feloh-corpus | Shared constitution | Canonical cross-domain governance and index |
| NAKEBUSEN | Business operations | Services, customers, privacy and commercial facts |
| WARENA | Engineering | Technical policy, architecture, tests and runbooks |
| Genje | Creative practice | Authorship, works, notation, production and rights |
| Ikai | Research | Protocols, privacy, evidence and prototypes |
| Gallery | Asset governance | Provenance, rights, consent and approvals |
| donfelohke | Founder profile | Human authorship and repository navigation |
| dwl-guile | Supporting technical fork | Upstream lineage, tests, Guix integration |
| home-service-dwl-guile | Supporting Guix service | Integration tests and reproducibility |

No new repository is recommended.

## 3. Public website source audit

### 3.1 Observed implementation
The current `index.html` and `assets/css/site.css` show:
- Native static HTML and CSS.
- One primary stylesheet.
- No JavaScript runtime or framework.
- No package manager/build dependency for the page.
- No external fonts, scripts, analytics or tracking pixels.
- English default with a CSS/native-control Kiswahili state.
- Theme behaviour governed by the system colour preference in the architecture documentation.
- Direct WhatsApp, telephone, email and anchor links.
- NAKEBUSEN loc care as the first-screen commercial proposition.
- WARENA DIGITAL as a secondary, scoped capability pathway.
- IKAI research and GENJE creative practice kept distinct.
- A compact anchored page rather than multiple competing top-level portals.

This implementation aligns with WARENA's policy: static publication is not the application/runtime architecture for WARENA or IKAI.

### 3.2 Positive design decisions to preserve
1. Task-first H1: “Loc care in Eldoret.”
2. Primary WhatsApp enquiry action.
3. Secondary services/prices anchor.
4. Published prices visible early.
5. Clear enquiry-is-not-booking disclosure.
6. Separate technical capability pathway.
7. Founder authorship without making FELOH another checkout brand.
8. Opaque reading surfaces; glass restricted to navigation/context.
9. CSS-only language state and no tracking/runtime dependency.
10. Mobile dock focused on LOCS, DIGITAL and CONNECT.

Do not reintroduce historical proposals for icon-only navigation, multi-page portals, five equal hero cards, a generic portfolio landing page, remote fonts, JS frameworks or animated decoration without new evidence and a documented decision.

### 3.3 Discrepancies and open issues

| ID | Finding | Priority | Action |
|---|---|---|---|
| D-01 | Fixed-price decision confirmed by owner on 2 December 2026: KES 700 / 1,500 / 3,500 for the three listed scopes | MERGED 2 DEC 2026 — POST-MERGE VERIFICATION OPEN | NAKEBUSEN PR #51 aligns the service catalogue and dated decision; website PR #241 aligns public facts, bilingual copy and tests. Both source PRs merged 2 December; post-merge source and deployment verification remain separate gates |
| D-02 | Current website README and public HTML use the approved King's Square / Kisumu Road locality and owner-supplied Maps link as orientation only; older roadmap/research records retained the superseded F743+R35 Plus Code | P0 | Website PR #247 updates the roadmap and earlier research record; keep the exact destination and shop entrance labelled unverified until independently confirmed |
| D-03 | Historical starting-price notation conflicts with the explicit 2 December owner decision | RESOLVED IN REVIEW BRANCH | All three listed prices are fixed for their published scopes; no plus signs or starting-price wording. See NAKEBUSEN PR #51 and website PR #241 |
| D-04 | Existing English/Kiswahili copy needs a fresh bilingual terminology and accessibility review | P1 | Review each visible state and language attribute; verify assistive technology behaviour |
| D-05 | Full palette/contrast matrix and rendered visual QA remain open in prior audit | P1 | Recompute every active token pair and test actual surfaces, opacity and focus |
| D-06 | Manual keyboard, screen-reader, physical-device and live-page QA are outstanding in programme records | P1 | Record device/browser, steps, result, defect and evidence |
| D-07 | GitHub profile bio, pins, repository descriptions/topics and homepage require manual account settings | P1 | Use copy-ready account checklist; connector does not expose all account settings writes |
| D-08 | Cross-repository link integrity automation remains open | P1 | Add reproducible link checker with allowlist for external links and historical records |
| D-09 | IKAI repository Pages is intentionally disabled; do not link it as a live deployed portal | P1 | Keep research links to source files; only announce deployment after a separately approved Pages decision |
| D-10 | Repository-level research/test presence is not equivalent to technical validation | P1 | Improve tests and evidence gates per specialist repository |

### 3.4 Price decision · resolved 2 December 2026

The owner explicitly confirmed Retouch & Styling at KES 700, Sisterlocs Retie at KES 1,500 and Artificial Locs Installation at KES 3,500, each fixed for its listed service scope. This supersedes earlier starting-price notation. NAKEBUSEN PR #51 updates the service catalogue and dated decision record; website PR #241 updates the public facts register, bilingual page copy and regression assertions. Both PRs merged on 2 December 2026. Verify the merged service catalogue and website source independently; live deployment and manual visual/accessibility QA remain separate acceptance gates.

### 3.5 Location status
NAKEBUSEN's approved locality is **Beside King's Square · Kisumu Road · Eldoret Town · Uasin Gishu County · Kenya**. The current website README and public HTML use the owner-supplied Google Maps link as an orientation reference only. Its exact destination and the shop entrance are not independently verified. The former F743+R35 Plus Code and QE9 map link are superseded and must not be published as the business destination. Website PR #247 reconciles the older roadmap and consolidated research record; it remains a draft until checks and review complete. Do not publish guessed coordinates or entrance instructions.

## 4. Website implementation priorities

### P0 — factual correctness
- Verify that the fixed-price decision is present consistently after PR #51 and website PR #241 are merged.
- Preserve the current locality wording and orientation-only Maps link; keep the superseded Plus Code and unverified entrance details out of public copy.
- Recheck all public service names and scope against NAKEBUSEN catalogue.
- Ensure private extras (nails, braiding, facials/general hair care) are not exposed in public navigation, service cards, public prices, metadata or promotional copy.
- Preserve manual M-PESA safeguards; no STK/API/automated success claim.
- Keep enquiry separate from booking confirmation.

### P1 — accessibility and editorial
- Run English and Kiswahili content review with competent human speakers.
- Check document language and hidden-language behaviour with screen readers.
- Validate WCAG 2.2 AA contrast, keyboard focus, target sizes and reflow.
- Test 320, 360, 390, 430, 760 and desktop widths.
- Test reduced motion/transparency and no-backdrop-filter fallback.
- Check heading order, link purpose, skip link, landmarks, fieldsets and accessible labels.
- Verify phone, WhatsApp, email and location links.

### P1 — visual design
- Preserve the existing dark editorial design and token baseline until a reviewed palette migration is approved.
- Avoid CSS override accumulation; maintain one authoritative token definition.
- Keep text and price surfaces opaque.
- Use genuine images only after Gallery rights/consent approval.
- Do not add remote fonts or third-party analytics.

### P2 — measured enhancement
- Add visual regression snapshots only if they can run reproducibly without changing the static runtime.
- Add external-link and internal-anchor checks.
- Add language-parity checks for essential customer facts.
- Add a release checklist with source commit, workflow result, deployed URL and manual QA evidence.

## 5. GitHub account and navigation

### Recommended pinned order
1. donfelohke.github.io — public home.
2. NAKEBUSEN — operating enterprise.
3. WARENA — systems engineering.
4. feloh-corpus — shared governance and evidence.
5. Ikai — reflective-computing research.
6. Genje — creative practice.

Supporting repositories should not displace the six core destinations.

### Profile copy proposal
**F3L0H 🇰🇪 · @donfelohke · #HisGenjeness**  
Founder · CTO · Loctician · Creative Technologist

Human authorship across NAKEBUSEN (ROOT), WARENA (CAPABILITY), GENJE (EXPRESSION) and IKAI (MIRROR). I document the work, evidence and limits behind each.

**GRACE · GRIT · GLORY**  
**NAKEBUSEN · WARENA POWERED**  
**BEAUTIFUL ROOTS. SOVEREIGN SYSTEMS.**

Use the existing approved profile repository rather than inventing a second bio or competing personal brand.

### Repository descriptions
- NAKEBUSEN: “ROOT · Loc care, beauty craft, enterprise operations and customer experience in Eldoret, Kenya. Sole commercial interface.”
- WARENA: “CAPABILITY · Libre-first, native-first, local-first systems engineering, infrastructure and reproducible computing.”
- Genje: “EXPRESSION · Genge-rooted sound, livecoding, music, movement, choreography and embodied creative practice.”
- Ikai: “MIRROR · Reflective-computing research, optics, local interaction and participant-controlled systems. Work in progress.”
- feloh-corpus: “Shared constitution, identity, terminology, evidence, provenance and cross-project governance for the FELOH practice.”
- Gallery: “Asset provenance, creator rights, consent, review and publication approval.”

Descriptions are proposals and must be checked for GitHub length/format limits before manual application.

## 6. Documentation and evidence architecture

One source of truth per fact:
- Shared identity and relationship → FELOH Corpus.
- Service names, prices, scope and operations → NAKEBUSEN.
- Technical architecture and reproducibility → WARENA.
- Creative works, notation, authorship and rights → GENJE.
- Research protocols, participant authority and experiments → IKAI.
- Asset rights and approval → Gallery.
- Rendered public copy, accessibility and deployment → website repository.
- Founder identity and navigation → profile repository.

Do not copy full technical dossiers across repositories. Link to the owner. Keep customer records, private messages, payment references, credentials and personal data out of public Git.

## 7. Ten-repository audit and next actions

| Repository | Immediate audit focus | Acceptance evidence |
|---|---|---|
| Website | Prices, location, bilingual parity, contrast, live visual and keyboard QA | Source tests + fresh deployed verification + manual QA log |
| Corpus | Canonical brand docs, decision provenance, cross-links | No conflicting current hierarchy; index and links valid |
| NAKEBUSEN | Price register, market research, customer journey, privacy and service operations | Approved catalogue; fieldwork log; service economics |
| WARENA | Capability maturity, reproducibility, tests and licensing | Rebuild/restore evidence and scoped capability status |
| GENJE | Authorship, release rights, reproducible creative work | Work records, credits, permissions and release gates |
| IKAI | Research evidence, privacy and prototype maturity | Experiment protocol, data minimisation and bench results |
| Gallery | Asset rights, consent and approval | Complete rights metadata before publication |
| Profile | Bio, pinned order, links and descriptions | Manual account-setting checklist completed |
| dwl-guile | Upstream provenance, Guix service integration, build and tests | Reproducible test/build evidence |
| home-service-dwl-guile | Guix channel/source compatibility, service activation and rollback | Integration tests and reproducible activation evidence |

## 8. Execution sequence

**Wave 0 — Resolve facts**
1. Merge and verify the fixed-price decision across NAKEBUSEN and the public website.
2. Complete location copy cleanup and live-page verification.
3. Confirm current service scope and public claims.
4. Record legal ownership decisions for marks before registration or licensing.

**Wave 1 — Improve discoverability**
1. Publish the Corpus brand architecture/identity standards.
2. Add NAKEBUSEN customer-value, service-quality and unit-economics research.
3. Update documentation indexes.
4. Align profile and repository descriptions manually.

**Wave 2 — Test and validate**
1. Website bilingual, accessibility and physical-device QA.
2. Cross-repository link integrity.
3. WARENA reproducibility and recovery tests.
4. GENJE creative release/provenance checks.
5. IKAI optical and privacy validation.

**Wave 3 — Public release**
1. Review PRs and source changes.
2. Run repository workflows.
3. Merge only after owner review.
4. Verify deployed website separately.
5. Record final account settings manually.
6. Update issue #78 with evidence and remaining blockers.

## 9. Acceptance criteria

- Every current public identity maps to the canonical practice architecture.
- Only NAKEBUSEN is presented as a transaction path.
- No unapproved service, price, location, credential, customer result or product claim is published.
- Every repository links to its proper authority without duplicating specialist detail.
- Website remains static, native HTML/CSS, no framework or JS runtime, no tracking or remote fonts.
- English and Kiswahili states expose the same essential commercial facts.
- Accessibility tests and manual QA are recorded, not merely asserted.
- Research/prototype/deployment maturity is labelled accurately.
- GitHub account settings are recorded as manual until actually changed.
- A merged PR is not described as a deployed website change.

## 10. Source records

- Programme issue #78: https://github.com/donfelohke/feloh-corpus/issues/78
- Corpus domain map: https://github.com/donfelohke/feloh-corpus/blob/main/docs/domain-map.md
- Website architecture: https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/ARCHITECTURE.md
- Website accessibility: https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/ACCESSIBILITY.md
- Website design discrepancy status: https://github.com/donfelohke/donfelohke.github.io/blob/main/research/WEBSITE-PROPOSAL-AND-DISCREPANCY-STATUS-2026-11-24.md
- NAKEBUSEN service catalogue: https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/service-catalogue.md
- NAKEBUSEN operations and regulatory verification: https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/ELDORET-LOC-CARE-OPERATIONS-AND-REGULATORY-VERIFICATION-2026-11-24.md

**Conclusion:** Preserve the architecture already established. Fix canonical discrepancies, strengthen evidence, improve navigation and validation, and release only what has passed its relevant gate.
