# FELOH Master Execution Register

**Register date:** 16 December 2026  
**Programme:** Coordinated FELOH ecosystem revamp  
**Programme issue:** [feloh-corpus#78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Register status:** PROPOSED CONTROL DOCUMENT — submitted for review; not yet canonical  
**Scope:** All ten existing repositories, public website, account presentation, research, engineering, creative practice and governance.

> **Operating rule:** finish, verify and consolidate before expanding. No new repositories. Preserve repository ownership, history, licences, upstream attribution and human approval gates. **ONLY NAKEBUSEN TRANSACTS.**

This register turns the existing programme issue and current repository state into an executable queue. It is a coordination view, not a replacement for specialist repository records or FELOH-MANIFEST-001.

## 1. Status vocabulary

| Status | Meaning |
|---|---|
| READY | Can be executed through existing repository access without new owner input. |
| IN PROGRESS | Work is already represented by an open PR or active branch. |
| BLOCKED — HUMAN | Requires physical access, human editorial review, customer evidence, rights approval or account-owner action. |
| BLOCKED — TECHNICAL | Requires conflict resolution, missing evidence, CI or source inspection. |
| DEFERRED | Valid work, but a prerequisite or higher-priority deliverable comes first. |
| VERIFIED | Acceptance evidence exists and has been inspected. |
| NOT VERIFIED | No adequate evidence has been supplied or observed. |

A document, commit, passing unit test, merge, deployment dispatch or planned test does not prove runtime behaviour, accessibility, customer outcomes or live deployment.

## 2. Immediate programme priorities

| ID | Priority | Action | Owner repository | Status on 2026-12-16 | Acceptance evidence |
|---|---|---|---|---|---|
| FE-001 | P0 | Review portfolio PR #44 and verify all six changed files, links and latest checks | donfelohke | IN PROGRESS | Reviewed diff, current head SHA, link validation and recorded CI result |
| FE-002 | P0 | Resolve and review website PR #253 merge conflict | donfelohke.github.io | BLOCKED — TECHNICAL | Conflict-free branch, complete diff review and fresh required checks |
| FE-003 | P0 | Complete human website QA | donfelohke.github.io | BLOCKED — HUMAN | Kiswahili editorial sign-off; mobile, keyboard, screen-reader and browser results |
| FE-004 | P0 | Refresh the programme issue and reconcile all open PRs | feloh-corpus | READY | Dated status, disposition, dependencies and next gate for each open PR |
| FE-005 | P0 | Publish this master execution register and link it from issue #78 | feloh-corpus | IN PROGRESS | Reviewable PR and programme issue link |
| FE-006 | P1 | Select the first bounded WARENA reproducibility demonstration from existing work | WARENA | READY | Chosen scope, source revision, inputs, test plan and pass/fail criteria |
| FE-007 | P1 | Prepare and execute NAKEBUSEN customer-journey validation | NAKEBUSEN | BLOCKED — HUMAN | Verified enquiry handoff, field directions, customer comprehension and operator feedback |
| FE-008 | P1 | Reconcile overlapping Corpus research and legacy documentation PRs | feloh-corpus | READY | Per-PR compare, source review, evidence review and explicit keep/rebase/close recommendation |
| FE-009 | P1 | Prepare copy-ready account descriptions, topics and pin instructions | donfelohke | READY | Exact values reviewed against the canonical identity and repository roles |
| FE-010 | P1 | Audit upstream provenance, licences, builds and runtime evidence in the two Guile repositories | dwl-guile; home-service-dwl-guile | READY | Upstream revision, local delta, licence evidence, build and runtime test records |

## 3. Current open pull-request queue

Live account search on 16 December 2026 returned twelve open PRs. These are review items, not approved merges.

| Repository | PR | Subject | Initial disposition |
|---|---:|---|---|
| donfelohke | #44 | Ten-repository portfolio overhaul map and analysis | Review focused documentation change; keep separate from website release |
| donfelohke.github.io | #253 | NAKEBUSEN public-page experience and bilingual policy | Resolve dirty mergeability; human QA remains a separate release gate |
| feloh-corpus | #179 | Kenya local–regional–continental geopolitical atlas | Continue source and claim review; retain explicit EPRA discrepancy and 47-county limitations |
| feloh-corpus | #176 | Africa justice, sovereignty and self-determination | Review evidence, source diversity, claim boundaries and overlap |
| feloh-corpus | #147 | Imported FELOH technical-services report | Preserve as historical source; do not imply current service capability |
| feloh-corpus | #154 | The Land Before Kenya evidence atlas refresh | Compare against current master synthesis and source register |
| feloh-corpus | #153 | Black International Solidarity Track C | Continue substantive source and historiography review |
| feloh-corpus | #148 | Identity, status and portfolio navigation | Reconcile against current profile PR #44 and merged ecosystem map |
| feloh-corpus | #145 | World History and African Heritage charter | Review scope, source standards and overlap with current programme master |
| feloh-corpus | #144 | World Today and Africa Today baseline atlas | Review country coverage, date boundaries and source freshness |
| feloh-corpus | #143 | The Land Before Kenya historical evidence atlas | Compare with #154 and master synthesis; avoid duplicate parallel masters |
| feloh-corpus | #142 | Restore ecosystem programme on current main | Reconcile against merged ecosystem map and current governance documents |

No PR should be merged, closed or rebased solely from its title or age. Inspect the full diff, base/head relationship, conflicts, current-main overlap, source quality, tests and ownership first. Historical research and provenance should be preserved even when an implementation branch is superseded.

## 4. Ten-repository execution matrix

| Repository | Immediate deliverable | Next evidence gate | Status boundary |
|---|---|---|---|
| `donfelohke.github.io` | Resolve #253; complete release review and manual QA | Conflict-free PR, human language/accessibility QA, deployment and live-page verification | Source change is not live release |
| `NAKEBUSEN` | Validate service facts and customer enquiry journey | Human field check, exact entrance confirmation, customer/operator feedback | Enquiry is not booking; only approved services/prices are public |
| `WARENA` | Select one reproducible technical demonstration | Exact hardware/environment, pinned source/toolchain, logs, rollback and repeatability | Gate A plan remains NOT EXECUTED until evidence says otherwise |
| `feloh-corpus` | Maintain master execution register and reconcile PR queue | Source/claim mapping, programme ownership and dated decisions | FELOH-MANIFEST-001 remains the authority; this register does not replace it |
| `Ikai` | Select one optical/display research question | Protocol, apparatus, calibration, repeatability and recorded null results | RESEARCH / WORK IN PROGRESS; not a released product |
| `Genje` | Select one original, rights-cleared creative sample | Authorship, collaborator credits, consent, provenance and publication approval | Research/notation is not a finished implementation or performance |
| `Gallery` | Audit asset inventory and rights records | Item-level owner, licence/permission, consent and publication approval | No automatic public publication or CDN assumption |
| `dwl-guile` | Inspect upstream base and local changes | Licence, pinned dependencies, reproducible build and compositor runtime tests | Fork provenance and upstream ownership remain explicit |
| `home-service-dwl-guile` | Inspect upstream relationship and Guix service definition | Channel/fingerprint, evaluation, build, activation, runtime and rollback tests | Evaluation is not activation or runtime validation |
| `donfelohke` | Finish #44 review; prepare account presentation values | Final profile review and manual pin/metadata changes | Account-level changes are not applied by this register |

## 5. Work that can proceed now

These actions require no destructive host operations, production deployment or account-setting mutation:

1. Inspect open PR diffs and compare branches against current main.
2. Validate documentation paths and cross-repository links.
3. Reconcile duplicate research routes and update dated programme indexes through review branches.
4. Review source registers, claims, dates, evidence labels and unresolved discrepancies.
5. Prepare focused test plans and acceptance criteria.
6. Audit README claims against current source and project maturity.
7. Prepare account descriptions, topics, homepage and pin instructions as copy-ready values.
8. Select bounded WARENA, IKAI and GENJE evidence deliverables from existing work.
9. Produce a NAKEBUSEN human QA script and customer-journey checklist.
10. Record security and licence audit gaps without asserting that unread settings are disabled or compliant.

## 6. Human and physical verification gates

| Gate | Required human/owner action | Do not claim before evidence |
|---|---|---|
| Website language | Native/competent Kiswahili editorial review | Bilingual editorial approval |
| Website usability | Real browser/device, keyboard and screen-reader review | Accessibility conformance |
| Website release | Merge review, Pages result and live URL inspection | Deployment or publication |
| NAKEBUSEN operations | Confirm exact shop entrance and test real enquiry handoff | Verified directions or customer journey |
| WARENA Gate A | Read-only inventory, independent backup and restore verification on the actual host | Hardware qualification, installation or rollback pass |
| IKAI experiment | Access to actual apparatus and repeatable measurements | Calibrated or validated optical capability |
| GENJE publication | Rights and collaborator approvals | Permission to publish |
| GitHub account | Owner applies bio, pins, descriptions, topics and homepage settings | Account metadata changed |

Destructive installation, repartitioning, firmware changes, production release, payment changes and public asset publication remain separately gated. Broad approval of the overhaul does not waive safety, data-protection, licensing or release controls.

## 7. Research and programme deliverables

| Programme | Immediate output | Quality requirement |
|---|---|---|
| The Land Before Kenya | Reconciled evidence atlas and source/claim map | Archaeology, linguistics, oral histories, material culture and other evidence types remain distinguishable |
| World & Africa Today | Dated country/regional/continental research baseline | Distinguish official statements, verified actions, independent outcomes and analysis |
| Kenya geopolitics | Local-to-global analytical map | Separate constitutional mandates, county outcomes, national policy and external relationships |
| African sovereignty and industrial capacity | Country/sector capability evidence map | Trace ownership, production, value capture, infrastructure and institutional capacity |
| Black International Solidarity | Evidence-led historical and contemporary programme | Specific institutions, actors, dates and source provenance |
| Religion and historical traditions | Critical comparative historical study | Separate historical evidence, theological claims and later institutional interpretation |
| Beauty × Technology × Creative Experience | African-first research and experience framework | Separate market evidence, user needs, technology proposals and demonstrated products |
| Libre systems and WARENA | Reproducible technical evidence | Upstream provenance, licence, inputs, build, test and rollback evidence |

## 8. Account presentation preparation

The approved pin priority remains:

1. `donfelohke.github.io`
2. `NAKEBUSEN`
3. `WARENA`
4. `feloh-corpus`
5. `Ikai`
6. `Genje`

Prepare concise descriptions and relevant topics for all ten repositories. Do not add irrelevant topics, generic badges, counters or inflated maturity claims. The GitHub connector does not expose account-level profile/pin and repository metadata writes; these require manual application and verification by the account owner.

## 9. Execution cadence and reporting

### First 24 hours
- Review #44 and #253 current heads and diffs.
- Publish this register for review and link it to #78.
- Classify all twelve open PRs.
- Refresh the Corpus programme dashboard.
- Prepare NAKEBUSEN QA and WARENA demonstration scopes.

### Next 2–3 days
- Complete safe documentation and navigation corrections in owning repositories.
- Reconcile Corpus PR overlaps and record dispositions.
- Select the WARENA demonstration and define reproducibility criteria.
- Prepare the account metadata pack.
- Start source/licence/build audits for the Guile repositories.

### Next 7 days
- Complete human website QA where the owner/reviewer can perform it.
- Run NAKEBUSEN field validation.
- Begin WARENA Gate A only after backup and recovery prerequisites are met.
- Produce a GENJE work-sample candidate and define the IKAI bench protocol.
- Publish a consolidated status report with evidence links.

### By 31 December 2026
- All ten repository front doors and current status records reconciled.
- Every open PR has an explicit keep, revise, rebase, close or merge-review disposition.
- Website release status is reported accurately, including any human QA still outstanding.
- NAKEBUSEN operating facts and enquiry journey are validated or clearly marked pending.
- WARENA demonstration has a defined test scope and evidence record; no unearned pass claim.
- 2027 milestones, owners, dependencies and measurable outcomes are recorded.

## 10. Reporting contract

Every status update must include:

- **Action ID and repository**
- **Current status**
- **Exact branch/PR/commit when applicable**
- **What changed**
- **Validation performed and result**
- **What was not tested**
- **Blocker or dependency**
- **Next action and acceptance criterion**

Do not report an action as complete because a file was created. Completion requires the acceptance evidence specified for that action.

---

**Programme principle:** one coherent ecosystem, ten repositories, clear authority boundaries, evidence before claims, human control over consequential changes.  
**NAKEBUSEN · WARENA POWERED · GRACE · GRIT · GLORY.**
