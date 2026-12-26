# FELOH Ecosystem — Execution Authorisation and Implementation Plan

**Record ID:** FELOH-EXEC-AUTH-2026-12-27  
**Date:** 27 December 2026  
**Status:** IMPLEMENTATION AUTHORISED — EXECUTION IN PROGRESS  
**Governing baseline:** [FELOH 347-Question Architecture Consolidation](../docs/FELOH-347-QUESTION-CONSOLIDATION-2026-12-26.md)  
**Programme index:** [Issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Audit workstream:** [Issue #229](https://github.com/donfelohke/feloh-corpus/issues/229)

## 1. Authorisation and limits

The repository owner explicitly authorised the necessary GitHub changes and updates across the full FELOH portfolio on 27 December 2026. This record translates that approval into a controlled, reviewable implementation programme.

The authorisation covers focused repository changes, documentation corrections, source and workflow improvements, issue/PR coordination, and validation needed to bring the eight owned repositories into alignment with the consolidated architecture.

It does **not** authorise:
- Destructive history rewriting, deletion of repositories, branches, tags, releases, source records or assets.
- Force-pushing, unreviewed bulk merges, or merging a draft solely because checks pass.
- Changing secrets, credentials, payment identifiers, account access, permissions, branch protection, repository security settings or deployment settings without a separately verified action and explicit action-specific approval.
- Publishing Gallery assets without item-level rights, consent and channel approval.
- Deploying unverified software, activating hardware, collecting participant data, or claiming a research prototype is a released product.
- Changing NAKEBUSEN service scope, prices, booking or payment arrangements without specialist operational evidence and owner approval.

All changes must use focused branches and pull requests, preserve history and provenance, and retain specialist repository authority. **ONLY NAKEBUSEN TRANSACTS.**

## 2. Canonical ecosystem model

| Identity / repository | Governing responsibility | Authority boundary |
|---|---|---|
| FELOH | Authorship, intellectual direction, synthesis and cross-project governance | Does not replace specialist practice or create a duplicate commercial entity |
| WARENA | Systems engineering, computing, infrastructure and technical qualification | Engineering authority; no parallel checkout |
| NAKEBUSEN | Loc-care enterprise, customer relationship and service transactions | Sole commercial transaction authority |
| IKAI | Reflective computing and computational-mirror research | Research / work in progress; not a released product or biometric authority |
| GENJE ZA WARENA | Creative, computational and embodied practice | Independent creative authorship; not a WARENA subsidiary |
| FELOH Corpus | Shared identity, terminology, governance, evidence, provenance and cross-project navigation | Shared source of record; does not override specialist records |
| Gallery | Asset provenance, rights, consent and publication approval | Supporting governance asset; not a fifth practice domain or automatic CDN |

**Operating relationship:** WARENA enables. GENJE embodies. NAKEBUSEN grounds. FELOH generates. IKAI reflects.

**Foundational principles:** ROOTED · SOVEREIGN · OPEN; Beautiful Roots. Sovereign Systems; AI suggests. The human decides; evidence before claims; local-first and offline-first; upstream reuse before reinvention; repair before replacement; preservation before destruction; independence without isolation.

## 3. Verified account baseline — 27 December 2026

The connected account returned eight accessible, public, non-archived repositories, all using `main` as the default branch:

1. `donfelohke/donfelohke.github.io`
2. `donfelohke/feloh-corpus`
3. `donfelohke/WARENA`
4. `donfelohke/Genje`
5. `donfelohke/Ikai`
6. `donfelohke/NAKEBUSEN`
7. `donfelohke/Gallery`
8. `donfelohke/donfelohke`

The Guile repositories under `engstrand-config` remain external technical references, not FELOH-owned repositories.

### Open pull requests observed

A direct open-pulls query across all eight repositories returned ten open PRs in this snapshot:

| Repository | PRs | Current state observed |
|---|---|---|
| FELOH Corpus | #237, #232, #231, #228, #226, #225, #224, #222 | Eight open; #237 non-draft, the other seven drafts |
| IKAI | #79 | One draft |
| Gallery | #53 | One draft |
| Website, WARENA, GENJE, NAKEBUSEN, profile | None returned | No open PR returned by the direct query |

This is a point-in-time open-PR inventory, not a complete historical PR audit.

### Exact-head workflow observations

- Corpus #237: `knowledge-base` and cross-repository link checks completed successfully on the inspected head.
- Corpus #228: the same two checks completed successfully on the inspected head.
- IKAI #79: `build` and `validate` passed; `deploy` was skipped.
- Gallery #53: `documentation-baseline` passed.

These results prove only the named jobs on the inspected commits. They do not establish research approval, asset clearance, deployment, usability or full repository quality.

### Open issues observed

- Corpus #78 — coordinated ecosystem revamp programme.
- Corpus #229 — recursive file-level documentation, workflow and evidence audit.
- Website #187 — deployed-page browser and accessibility acceptance.
- Website #35 — website architecture and public-platform alignment.

## 4. Audit state and known limits

The recursive file-level audit is not complete. Earlier repository-wide enumeration recorded 844 blob files / 777 Markdown files across the eight default branches. The audit must continue from current mainline trees and inspect exact content, not infer quality from filenames or indexes.

Known access/evidence limits:
- The connected integration returned HTTP 403 for classic branch-protection inspection. Protection state is **NOT VERIFIED**, not absent.
- Full historical branch pagination and complete tag enumeration remain outstanding.
- Full source-code, dependency, licence-by-file, vulnerability-alert and secret-scanning review is not complete.
- Full claim-level source review across all research material is not complete.
- Website live-browser, keyboard, screen-reader, device and Kiswahili acceptance remain human release gates.
- Gallery item-level rights, consent and publication decisions remain separate from documentation validation.
- External Guile references require bounded upstream provenance and integration review.

Each finding must identify its exact repository, path, line/section or link target, evidence, confidence, severity, dependency, recommended action and observable acceptance test. Distinguish NOT PRESENT, NOT FOUND, NOT ACCESSIBLE, NOT ASSESSED, UNKNOWN and NOT APPLICABLE.

## 5. Implementation sequence

### P0 — Integrity and release safety
1. Refresh the eight-repository inventory, mainline tree SHAs, open PRs, issues, workflow definitions and exact-head checks.
2. Complete the recursive documentation, navigation and source-evidence audit tracked in issue #229.
3. Reconcile overlapping Corpus research branches and stacked dependencies before any merge.
4. Keep website #187 open until a real-browser acceptance record identifies tested commit, deployment, devices/browsers, keyboard/screen-reader results, EN/SW review and customer handoff checks.
5. Verify repository protection/security settings through an authorised route; record inaccessible settings as unknown.

### P1 — Canonical architecture and repository quality
1. Apply the 347-question consolidation as the shared architecture baseline without implying Charter ratification.
2. Reconcile the master authority register, specialist README boundaries, cross-repository links and documentation indexes.
3. Adopt repository-specific quality criteria proportionate to each repository; do not impose a generic application test suite on research or creative work.
4. Keep research, prototype, implementation, validation, release and deployment labels distinct.
5. Review the profile landing experience and account metadata; prepare manual instructions for settings not exposed by the connector.

### P2 — Specialist execution
- **Corpus:** evidence, governance, provenance, research registers, source/claim traceability and cross-project navigation.
- **WARENA:** upstream provenance, reproducible environments, technical tests, threat boundaries, recovery and local/offline operation.
- **IKAI:** fundamentals → primitives → models/contracts → components → systems → validation; passive-first physical operation; privacy and participant authority; bounded optical experiments with protocols before claims.
- **GENJE:** authorship, movement/sound research, notation interoperability, collaborator credit, consent and creative provenance.
- **NAKEBUSEN:** current service catalogue, accurate Eldoret operations, customer safeguards, enquiry/booking clarity and payment verification.
- **Gallery:** asset-specific master/derivative records, rights, consent, provenance, channel-specific approval and withdrawal.
- **Website:** static, text-first, mobile-first public entry; accessible EN/SW content; no unapproved images, tracking or remote runtime dependencies.
- **Profile:** concise author identity and repository navigation, with pins in the established priority order.

### P3 — Continuity and assurance
1. Verify reproducibility and restore procedures where applicable.
2. Review dependencies, licence compatibility, upstream maintenance and migration paths.
3. Preserve historical and negative results, corrections, dissent and superseded decisions.
4. Establish a dated review cadence and keep the master execution register evidence-linked.

## 6. Research maturity and evidence rules

Use the portfolio's maturity scale consistently:

- **E0** — assertion, hypothesis or unverified proposal.
- **E1** — documented secondary research.
- **E2** — primary-source or repository evidence.
- **E3** — independently verified implementation or test.
- **E4** — independently reproducible validation.
- **E5** — external adoption or sustained real-world impact.

Research proceeds through **Question → Sources → Methods → Experiments → Artefacts → Findings → Publications → Subsequent work**. Preserve negative results and limitations. FAIR practices do not override CARE, consent, community authority or legitimate restrictions on knowledge.

## 7. Merge, release and implementation controls

- Re-fetch branch heads, base SHAs, full diffs, reviews and checks immediately before every merge decision.
- Resolve overlapping changes and stacked dependencies explicitly; do not merge duplicate execution registers.
- Require specialist review for domain-specific policy, operational, research, creative and asset decisions.
- Use focused commits and pull requests with summary, exact scope, evidence, checks, limitations, status impact and follow-up.
- Do not claim a workflow passed unless the exact head SHA and named check are recorded.
- Do not claim deployment from a merged commit or a queued workflow.
- Do not claim legal incorporation, ratification, compliance, qualification, market validation or external adoption without appropriate evidence.

## 8. Acceptance and reporting

The programme is complete only when:
- All eight owned repositories have an evidence-based, path-level audit and a documented disposition for each material finding.
- Open PRs and their dependencies have explicit keep/revise/rebase/supersede/merge decisions based on current evidence.
- Documentation, workflow and technical claims match the actual repository state.
- Rights, consent, privacy, licences and upstream provenance are recorded for the relevant artefacts.
- Website source and live publication are separately verified, including human accessibility and language review.
- Account-level settings that cannot be changed through the integration are delivered as exact, owner-executable instructions.
- Every accepted change links to its PR, commit and validation evidence.

This authorisation starts implementation; it does not falsely mark the programme complete. The current audit and execution registers remain open until the above criteria are evidenced.

## 9. Change log

| Date | Change |
|---|---|
| 2026-12-27 | Recorded explicit owner authorisation to proceed with focused changes across the eight owned repositories; established current live PR snapshot, audit limitations, dependency-ordered work and action-specific safety boundaries. |
