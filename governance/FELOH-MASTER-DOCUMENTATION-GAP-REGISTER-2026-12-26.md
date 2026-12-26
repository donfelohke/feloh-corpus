# FELOH Master Documentation Gap Register

**Audit date:** 2026-12-26  
**Scope:** Eight owned repositories under `donfelohke`  
**Status:** Initial evidence-based audit; proposed for review  
**Audit method:** Live `docs/README.md` documentation indexes inspected across all eight repositories. This is not yet a complete recursive source, workflow, issue, PR, link-target or implementation audit.

## 1. Executive finding

The initial README/index inspection shows that FELOH is **not broadly undocumented**. All eight repositories have a documentation index at `docs/README.md`, and the indexes expose substantial domain-specific documentation, maturity labels and cross-repository authority boundaries.

The primary observed weaknesses are more specific:

1. **Navigation points to pull requests as if they were durable documentation destinations.** Multiple indexes link to website PR #353 for the public website blueprint rather than a canonical merged file URL. A PR is a review record, not a stable documentation authority.
2. **Cross-repository boilerplate is repeated.** Portfolio ownership and public-copy sections recur in specialist indexes. The repeated material risks drift and increases maintenance burden.
3. **Index completeness and freshness are uneven.** Some indexes provide detailed current programmes; others contain sparse headings, legacy references or older records without an obvious current-authority pointer.
4. **Operational evidence is not established by the index alone.** The indexes describe research, specifications and maturity boundaries, but do not by themselves prove reproducible builds, deployed systems, tested operations, browser acceptance or validated experiments.
5. **The documentation surface is larger than the navigation layer.** This pass has not yet recursively checked every linked document, workflow, issue, PR, source citation, code example or external link. Absence from an index is not proof that a document does not exist.

Do not interpret the domain-level gaps below as claims that no related documents exist. They are audit questions and targeted improvement areas pending full file-level verification.

## 2. Audit coverage and confidence

| Repository | Index inspected | Index-level assessment | Confidence |
|---|---|---|---|
| `donfelohke.github.io` | `docs/README.md` | Rich platform, editorial and research navigation; verify canonical destinations and acceptance evidence | Medium |
| `feloh-corpus` | `docs/README.md` | Strong institutional, editorial and research entry points; verify register authority and operating procedures | Medium |
| `WARENA` | `docs/README.md` | Detailed Guix, XR and movement/compute research index; verify implementation and operations evidence | Medium |
| `Ikai` | `docs/README.md` | Strong research boundaries and reflective-computing navigation; verify new compute-mirror programme integration and experiment records | Medium |
| `NAKEBUSEN` | `docs/README.md` | Detailed brand, service, customer and operations navigation; verify operational procedures and evidence in linked files | Medium |
| `Genje` | `docs/README.md` | Creative and movement research navigation; some section headings appear sparse; verify schema/examples and validation records | Medium |
| `Gallery` | `docs/README.md` | Clear asset-governance role, approval workflow and templates; verify lifecycle schema consistency and records | Medium |
| `donfelohke` | `docs/README.md` | Strong portfolio authority, ownership and quality navigation; verify selected-work evidence and pin state | Medium |

## 3. Confirmed index-level findings

### GAP-001 — Pull-request URLs used as documentation destinations
**Severity:** P1  
**Affected:** Website, FELOH Corpus, WARENA, IKAI, NAKEBUSEN, GENJE, Gallery, Profile  
**Evidence:** The inspected `docs/README.md` indexes repeatedly link to `https://github.com/donfelohke/donfelohke.github.io/pull/353` as the public website blueprint.

**Problem:** A PR URL is mutable review context and may remain unmerged, be retargeted, or become stale. It should not be the default canonical documentation destination.

**Action:** Verify PR #353 state and destination. Once merged, replace index references with the canonical `blob/main/docs/<path>` URL. If not merged, label it explicitly as a proposal under review and link to the current approved blueprint separately.

**Acceptance:** All eight indexes distinguish canonical approved documentation from proposed PRs; no index presents an unmerged PR as an established authority.

### GAP-002 — Repeated portfolio ownership and authority boilerplate
**Severity:** P2  
**Affected:** Website, Corpus, WARENA, IKAI, NAKEBUSEN, GENJE, Gallery; profile has its own fuller ownership list.

**Problem:** The same eight-repository/two-external-reference explanation and commercial boundary is repeated in several indexes.

**Action:** Keep the canonical ownership/dependency audit in FELOH Corpus. Replace repeated long passages with a concise link and only repository-specific authority notes. Preserve the local statement `ONLY NAKEBUSEN TRANSACTS` where needed to prevent commercial-boundary ambiguity.

**Acceptance:** One canonical ownership record; local indexes contain short, accurate references; no conflicting repository counts or ownership statements.

### GAP-003 — Cross-repository editorial authority duplicated in indexes
**Severity:** P2  
**Affected:** All eight indexes.

**Problem:** Repeated links to the same public-copy standard are useful for discovery, but the accompanying descriptions and dated section labels can drift.

**Action:** Establish one canonical editorial-standard URL and a short consistent link label. Verify whether the standard is adopted, proposed or superseded before describing it as active.

**Acceptance:** Every index points to the same canonical version and accurately states its governance status.

### GAP-004 — Uneven index structure and discoverability
**Severity:** P2  
**Affected:** Particularly GENJE; verify all indexes.

**Problem:** GENJE's inspected index includes a standalone "Spatial movement and reflective computing" heading with no immediately listed item beneath it, and its sections are less consistently organised than the detailed WARENA, NAKEBUSEN and Profile indexes.

**Action:** Audit every heading for at least one valid destination or remove/rename empty headings. Apply a consistent lightweight index pattern: Start here; current authority; foundations/research; specifications; implementation; validation; operations; governance/archive as applicable.

**Acceptance:** No empty or misleading headings; each index identifies the current authority and distinguishes active work from historical material.

## 4. Domain-specific documentation gaps to verify

These are **verification work items**, not confirmed absences. Existing indexes already point to substantial material in several of these areas.

### WS-01 — Public website: `donfelohke.github.io`
The index identifies platform architecture, commercial facts, editorial controls, implementation and release checks.

Verify:
- Real-browser acceptance report tied to exact deployed commit.
- EN/SW content parity and toggle behaviour.
- Keyboard and screen-reader testing evidence.
- Contrast and responsive test records.
- Call/WhatsApp hand-off tests.
- Deployment, rollback and recovery runbook.
- SEO/indexing verification with dated evidence.
- Canonical links replacing PR #353 where appropriate.

**Acceptance:** issue #187 has a reproducible acceptance report; the report names tested browsers/devices, commit/deployment, outcomes and defects.

### WS-02 — FELOH Corpus: `feloh-corpus`
The index already lists Charter, Institutional Architecture, Decision Register, Stewardship and Continuity, Maturation Roadmap, editorial standards and technical documentation standards.

Verify:
- Whether the proposed governance procedures are sufficiently executable: decision quorum, appointment/removal, conflicts, amendment, disputes and financial accountability.
- Clear separation of proposed policy, adopted policy and repository-maintainer practice.
- One authoritative master execution/remediation register and a supersession map for prior registers.
- Research-to-evidence workflow with source, claim, method, result and review traceability.
- Retention, archival and correction procedures.

**Acceptance:** every institutional rule states status, authority, decision process and effective date; master registers have one current authority and explicit historical links.

### WS-03 — WARENA: `WARENA`
The index exposes WGRP-001 through WGRP-004 and clearly labels candidate baselines and implementation as pending.

Verify:
- Executed source authentication and immutable revision evidence.
- Actual Guix build/reproduction logs and machine profile.
- Hardware qualification matrix and tested configurations.
- Install, upgrade, rollback, backup and restore procedures.
- Network/service threat models and security update policy.
- Operational runbooks for implemented services.
- Clear separation of research specification from executed engineering.

**Acceptance:** at least one bounded system has a clean reproduction record and an independently repeatable recovery test; unexecuted specifications remain labelled pending.

### WS-04 — IKAI: `Ikai`
The index lists a reflective-computing master dossier, research protocol, agenda, evidence/release criteria and reflective spatial interface architecture.

Verify:
- Compute-mirror master programme and companion-document map, including PRs #79/#80 if still current.
- Optical configuration diagrams and component specification comparisons.
- Camera/projector/display/mirror roles and geometry.
- Optical and electronic feasibility separated from software/product feasibility.
- Experiment protocol, measurable criteria, calibration, raw observations and uncertainty.
- Privacy, participant authority and sensing boundaries applied to each proposed configuration.
- Safety and failure analysis.

**Acceptance:** one bounded optical experiment is specified before hardware claims; results are recorded reproducibly and limitations are explicit.

### WS-05 — NAKEBUSEN: `NAKEBUSEN`
The index already links a Brand Standards & Operating Manual, service catalogue, customer journey, Service Operations, loc-care knowledge, UX/publication SOP and name evidence.

Verify:
- Service-by-service SOPs and quality criteria.
- Consultation, suitability, consent and aftercare records.
- Hygiene, tool cleaning and equipment procedures.
- Appointment, deposit/payment and reconciliation controls.
- Customer privacy, retention and incident handling.
- Service exception and complaint handling.
- Current operational location and pricing consistency across all public surfaces.

**Acceptance:** every publicly offered service has an approved scope, procedure, price authority, customer safeguards and reviewable quality criteria.

### WS-06 — GENJE: `Genje`
The index already links movement IR, notation research, interoperability validation, Kinetography Lab and Microsoft LabanotationSuite research.

Verify:
- Normative movement data schema and versioning.
- Coordinate-frame and timebase conventions.
- Fully worked example files and expected parse/transform outputs.
- Conversion fidelity and lossy/lossless transformation rules.
- Synthetic validation dataset and test oracle.
- Authorship, cultural context, consent and provenance model.
- Actual implementation status of parsers/converters versus research proposals.

**Acceptance:** a small, versioned example can be independently interpreted and validated; no converter or capture capability is claimed without code and tests.

### WS-07 — Gallery: `Gallery`
The index lists Curation Policy, Asset Approval Workflow, review template, inventory template, upload archive register and provenance standards.

Verify:
- One controlled lifecycle vocabulary across templates, inventory and records.
- Rights clearance and publication approval as independent fields.
- Asset identifiers, checksums and original/derivative relationships.
- Permission evidence, consent scope, attribution and expiry.
- Withdrawal, takedown, retention and deletion procedures.
- Actual records tested against the schema.

**Acceptance:** representative asset records pass validation for approved, restricted, rejected, withdrawn and archived cases.

### WS-08 — Profile: `donfelohke`
The index lists portfolio system, operating guide, current portfolio review, identity, asset/credit guide and quality/assurance review.

Verify:
- Every featured claim links to a concrete repository artefact, demonstration or evidence record.
- Project maturity labels agree with specialist repositories.
- Profile pins and links reflect current repository state.
- External contributions and references are distinguished from owned work.
- Case studies show problem, constraints, implementation, tests and outcomes.

**Acceptance:** each major portfolio claim has a traceable evidence destination and an accurate maturity label.

## 5. Cross-cutting audit work

| ID | Audit | Priority | Acceptance |
|---|---|---|---|
| X-01 | Validate every internal and external link in all eight indexes | P1 | Report of valid, broken, redirected and PR-only links |
| X-02 | Identify duplicate documents and competing canonical authorities | P1 | Authority/supersession matrix |
| X-03 | Check source citations and evidence labels in research dossiers | P1 | Sampled claim-to-source traceability report |
| X-04 | Inspect workflows, tests and coverage against documented claims | P1 | Workflow-to-requirement matrix |
| X-05 | Find specifications without implementation/test status | P1 | Maturity reconciliation |
| X-06 | Find implemented capabilities without operator documentation | P1 | Runbook coverage matrix |
| X-07 | Check examples, schemas and code snippets for reproducibility | P2 | Executed example report |
| X-08 | Check accessibility, translation and publication evidence | P1 | Website and public-copy acceptance report |
| X-09 | Audit archival, retention, consent and rights handling | P1 | Records lifecycle review |
| X-10 | Check index headings, ordering and stale dated pointers | P2 | Eight index review reports |

## 6. Recommended remediation order

1. **P0 — Authority and status:** confirm current canonical docs, proposed/adopted distinctions and the status of PR #353; reconcile master registers.
2. **P1 — Link integrity:** replace PR-as-authority references where merged destinations exist; label proposals accurately.
3. **P1 — Evidence and release:** website acceptance (#187), IKAI experiment protocol, WARENA reproducibility, and Gallery rights lifecycle.
4. **P1 — Research traceability:** claim/source/method/evidence review for Corpus and specialist research.
5. **P2 — Index quality:** remove empty headings, reduce repeated boilerplate and make navigation patterns consistent.
6. **P2 — Operational completeness:** service manuals, runbooks, schemas and worked examples, only where the linked-document audit confirms gaps.

## 7. What this audit does not claim

- It does not claim that the repositories lack documentation; all eight inspected repositories have a `docs/README.md` index.
- It does not claim that every domain-specific item above is absent; most are verification questions.
- It does not certify branch protection, CI, browser behaviour, deployments, builds, hardware tests or operational readiness.
- It does not authorise merging existing PRs or changing repository settings.
- It does not ratify the FELOH Corpus Charter or any proposed standard.

## 8. Next audit pass

The next pass must inspect the actual linked files and their targets, not only indexes. For each repository:
1. Enumerate the documentation tree.
2. Read README, index, current authority, specifications, validation and operations records.
3. Verify all index links and PR destinations.
4. Inspect workflow files and tests.
5. Cross-check issues/PRs against documented requirements.
6. Record each finding with exact file path, line or section, evidence, severity and acceptance criteria.

Only after that pass should file-creation PRs be proposed. Prefer correcting navigation or improving existing canonical documents over creating duplicate documents.

## 9. Change log

| Date | Change |
|---|---|
| 2026-12-26 | Initial evidence-based gap register from live `docs/README.md` indexes across all eight owned repositories. Domain-specific gaps are explicitly marked for verification. |

**Closing rule:** Audit the evidence, not the impression. Improve existing authority before creating another document. Preserve provenance.

**ROOTED · SOVEREIGN · OPEN**
