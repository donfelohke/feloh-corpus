# FELOH Master Execution and Remediation Register

**Baseline:** 2026-12-26  
**Status:** Proposed for review  
**Governance:** This register does not ratify the proposed FELOH Corpus Charter or confer unapproved authority.  
**Principle:** ROOTED · SOVEREIGN · OPEN

## 1. Purpose and scope

This is the cross-repository execution-control document for the FELOH GitHub ecosystem. FELOH Corpus maintains the programme-level register; each repository retains ownership of its implementation and local records. This is a federated model: central coordination, distributed execution.

The initial baseline is derived from the portfolio audit supplied for 2026-12-26. Repository states, PR numbers, branch protections, issue states and acceptance results must be re-verified against GitHub before execution decisions. Nothing is complete merely because it appears here.

## 2. Governance rules

1. **No implied ratification.** The proposed Charter remains proposed until a proper ratification process is completed and recorded.
2. **Evidence before completion.** Every completed item links to implementation and verification evidence.
3. **Reconcile before merge.** Overlapping research registers must be reconciled before dependent work is integrated.
4. **Preserve provenance.** Retain dated snapshots and historical PR/branch records. Supersede and cross-reference; do not silently erase history.
5. **No maturity inflation.** Distinguish proposed, research-only, implemented, tested, released and independently verified.
6. **No implicit mutation authority.** This register does not itself authorise merges, settings changes or releases.
7. **Repository autonomy.** Local maintainers execute local work and maintain local evidence.

## 3. Controlled vocabularies

**Status:** Proposed · Ready · Active · Blocked · In review · Verified · Deferred · Superseded.

**Priority:** P0 integrity/release safety; P1 discoverability and high-leverage consistency; P2 documentation/research integrity; P3 evidence and longer-horizon assurance.

A task is **Verified** only when its acceptance criteria pass and evidence is linked.

## 4. Dependency-ordered programme

### Phase 0 — Integrity and trustworthy baselines (P0)

**0.1 Branch protection and CI**
- Re-verify default branch and protection/ruleset state for all eight repositories.
- Identify actual CI checks before configuring required checks; do not require a check that does not exist or report consistently.
- Confirm pull-request requirements, force-push restrictions and branch-deletion restrictions.
- Record exceptions and rationale.
- **Acceptance:** an eight-repository protection matrix links to verified settings and active checks; every exception has a follow-up.

**0.2 Website release acceptance**
- Keep website issue #187 open until acceptance evidence is recorded.
- Test the deployed build in real desktop and mobile browsers.
- Verify EN/SW toggle, keyboard navigation, accessible names and focus order, screen-reader landmarks, contrast, responsive layout, and call/WhatsApp hand-off paths.
- Record the exact tested commit and deployment.
- **Acceptance:** dated test report identifies devices/browsers, commit, pass/fail results, defects and retest evidence. Close #187 only after agreed criteria pass.

**0.3 Corpus shared-register baseline**
- Inspect shared-file overlap and current diffs in #222, #223, #225 and #226.
- Produce one reconciled baseline preserving citations, evidence labels, terminology and dated provenance.
- Record contradictions and dispositions explicitly.
- **Acceptance:** reviewed conflict/disposition log and internally consistent baseline. No overlapping PR merges before this gate.

### Phase 1 — Research and standards integration (P1/P2)

**1.1 Stacked continental review**
- Re-evaluate #224 only after dependency #223 and the shared-register baseline are settled.
- Confirm its base branch and diff; identify duplicate or superseded material.
- **Acceptance:** dependency satisfied; diff reviewed against reconciled baseline; citations and evidence classifications pass.

**1.2 Editorial / technical / creative standards**
- Review #221 for consistency with evidence rules, terminology, accessibility and designcopy/techcopy/adcopy doctrine.
- **Acceptance:** standards are actionable, non-contradictory and linked from relevant documentation.

**1.3 Gallery asset governance**
- Establish one asset lifecycle vocabulary, with rights clearance and publication approval tracked independently.
- Proposed lifecycle: proposed → received → under_review → approved_for_use → published → archived; rejected and withdrawn are explicit dispositions.
- Track provenance, creator/rights holder, permission basis, consent scope, attribution, expiry/review date and publication decision separately.
- **Acceptance:** documented schema, migration map from legacy terms and examples for cleared, uncleared, restricted, withdrawn and archived assets.

### Phase 2 — Repository-local integration and discoverability (P1/P2)

**2.1 Specialist documentation links**
- Review website #359, profile #60, Gallery #52, NAKEBUSEN #78, Genje #80 and WARENA #113.
- Verify every destination exists, is canonical and represents the current authority.
- **Acceptance:** links resolve, labels reflect destination status, and no stale or circular navigation is introduced.

**2.2 IKAI research drafts**
- Review IKAI #79 (Compute Mirror programme) and #80 (systems foundations) against existing M1 / REFLECTION± records and the current master dossier.
- Inventory companion specifications as present, forthcoming, superseded or out of scope.
- Preserve draft/research-only status until technical review and evidence requirements are met.
- **Acceptance:** no duplicate authority; master dossier includes a companion-document map, unresolved questions and maturity labels.

**2.3 Repository metadata**
- Audit descriptions, topics and homepage fields for all eight repositories. The audit reports seven incomplete repository cards; verify which seven remain incomplete before editing.
- Do not describe proposed institutions or research prototypes as ratified or released products.
- **Acceptance:** metadata is applied through reviewed, repository-scoped changes and all links resolve.

**2.4 Profile presentation**
- After destinations and metadata stabilise, order profile pins: website → NAKEBUSEN → WARENA → feloh-corpus → Ikai → Genje.
- **Acceptance:** pinned repositories exist, are public, accurately described and reflect current priorities.

### Phase 3 — Evidence and continuity (P3)

**3.1 IKAI bounded optical experiment**
- Select one experiment after reviewing optical feasibility and safety.
- Write the protocol and measurable acceptance criteria before hardware claims.
- Candidate measures include visible-area uniformity, ambient-light readability, reflected-image quality, digital-output legibility, switching behaviour, thermal behaviour and power consumption. Select only those relevant to the chosen configuration.
- Record equipment, geometry, environment, calibration, raw observations, uncertainty, failures and reproduction steps.
- **Acceptance:** repeatable experiment report with raw evidence, limitations and clear separation of measurement from interpretation.

**3.2 Engineering assurance**
- Inventory existing CI before adding checks.
- Prioritise dependency pinning/update policy, basic secret and vulnerability scanning, appropriate static checks and reproducibility records.
- Avoid tools that create noise or cannot be maintained.
- **Acceptance:** each check has documented scope, owner, failure policy and successful run evidence; exceptions are recorded.

**3.3 Living review**
- Review this register on a defined cadence; update status only with evidence.
- Record decisions, blockers, scope changes and supersession history.
- **Acceptance:** every active/blocked item has a next action and dependency; verified items link to evidence.

## 5. Eight repository workstreams

Repository identifiers below follow the supplied audit and must be checked against GitHub before changes. Workstream ownership defaults to the repository maintainers; no individual owner is invented.

| ID | Repository | Accountable scope | Dependencies |
|---|---|---|---|
| WS-01 | donfelohke.github.io | Release QA, #187, metadata, #359, customer hand-offs | Phase 0; Corpus link baseline |
| WS-02 | feloh-corpus | Shared registers, master registers, evidence rules, programme governance | Phase 0 |
| WS-03 | WARENA | Engineering doctrine, reproducibility, CI assurance, #113 | Phase 0 |
| WS-04 | Ikai | Compute-mirror dossier, #79/#80, experiment protocol | Research reconciliation |
| WS-05 | NAKEBUSEN | Accurate service/location/payment copy, links, metadata | Website content baseline |
| WS-06 | Genje | Creative records, documentation links, maturity labels | Canonical link map |
| WS-07 | Gallery | Rights, consent, provenance, publication lifecycle, #52 | Taxonomy decision |
| WS-08 | donfelohke | Profile README, pin order, #60, canonical links | Metadata and destination stability |

## 6. Metadata proposals (not yet applied)

| Repository | Proposed description | Suggested topics |
|---|---|---|
| Website | Public website for NAKEBUSEN loc-care services in Eldoret and the FELOH portfolio. Static, accessible and tracking-free. | static-site, nakebusen, portfolio, kenya |
| feloh-corpus | Shared governance, evidence, terminology and research records for the FELOH ecosystem. Proposed institutional framework; not yet ratified. | governance, research, african-studies, evidence |
| WARENA | Libre-first systems engineering and infrastructure practice focused on reproducible, local-first, inspectable computing. | gnu, guix, systems-engineering, reproducible-builds |
| Ikai | Reflective-computing research integrating human practice and sovereign systems. Passive-first; research programme, not a released product. | research, optics, human-computer-interaction, privacy |
| NAKEBUSEN | Specialist loc-care enterprise. Beautiful Roots. Considered Loc Care. Eldoret, Kenya. | locs, beauty, kenya, craft |
| Genje | Creative practice for sound, movement, live coding and Genge-rooted expression. | live-coding, movement, creative-coding, genge |
| Gallery | Asset rights, consent, provenance and publication governance for the FELOH ecosystem. | governance, assets, rights, provenance |
| Profile | Public profile and navigation hub for FELOH projects and work. | Confirm repository purpose before applying topics |

Homepage fields should point to the public website or the repository's own documentation index according to purpose. Do not point every repository to the same homepage merely for uniformity.

## 7. PR sequencing and verified disposition

The complete 26 December 2026 open-PR recount, changed-file inventory, workflow observations, dependencies, recommended merge order and acceptance checklist are maintained in [FELOH Open Pull Request Disposition](FELOH-OPEN-PR-DISPOSITION-2026-12-26.md). That report supersedes the preliminary sequencing snapshot in earlier audit notes. Re-fetch PR state and head SHA immediately before every integration decision.

The initial audit snapshot found 17 open PRs across eight repositories. Ten have since been integrated in dependency order; seven remain open. See the linked disposition's post-audit integration log for exact merge SHAs and current blockers. Baseline CI/mergeability observations are historical and do not constitute browser acceptance, deployment, research validation or policy ratification.

This register authorises no merge. Apply each repository's actual review policy, dependency gates and current PR head SHA.

## 8. Required task record

Every task must record: stable ID; exact repository; priority/status; verified baseline and date; dependencies; bounded change; observable acceptance criteria; evidence links (PR, commit, workflow, issue, test or source register); decision and rationale; one concrete next action.

A merged PR is not proof of successful deployment, usability or experimental validity.

## 9. Immediate next actions

1. Re-fetch all eight repository identities, default branches, protection settings and listed open PRs.
2. Confirm the exact profile repository name and verify the reported seven metadata gaps.
3. Refresh Corpus #222/#224/#225/#226 against current main serially; preserve shared registers and keep #225/#226 draft pending source/governance review.
4. Inspect issue #187 and define browser acceptance against the current deployed commit.
5. Review Gallery's current asset vocabularies and draft a migration table.
6. Reconcile IKAI #79/#80 with the master dossier and companion specifications.
7. Only after review, open focused repository-scoped PRs for agreed changes.

## 10. Change log

| Date | Change |
|---|---|
| 2026-12-26 | Initial proposed cross-repository execution and remediation register based on the portfolio audit and yearbook synthesis. |

**Closing rule:** Preserve provenance. Reconcile before merging. Demonstrate before claiming. Build only where necessary.

**2026-12-26 audit update:** Repository identity and the initial 17 open PRs were re-verified. The profile repository is `donfelohke`. Ten PRs have since merged; eight are currently open, including #228. See the linked PR disposition for exact SHAs, remaining conflicts and revised sequencing. Branch protection and repository metadata settings remain to be independently verified.

**2026-12-26 integration update:** Shared editorial/technical standards and seven downstream editorial-link/portfolio PRs were merged after current-head checks. Africa 2026 (#223) and IKAI foundations (#80) were then merged. The dependent East Africa batch (#224), Johannesburg research (#222), epistemic sovereignty (#225), AU institutional capacity (#226) and Compute Mirror (#79) require conflict-aware refreshes; #225, #226 and #79 remain drafts. Documentation gap register #228 is a new draft audit record, not an implementation task. Website issue #187 remains open for real-browser acceptance.

**ROOTED · SOVEREIGN · OPEN**


## 11. Live portfolio reconciliation · 26 December 2026 — live recheck

This update supersedes the earlier 17-open-PR snapshot for current execution decisions. A repository-by-repository open-PR listing and individual PR metadata now show **8 open PRs** across the eight owned repositories: seven in FELOH Corpus (#220, #222, #224, #225, #226, #227 and #228) and one in IKAI (#79). IKAI #80 (systems foundations) is now merged as `6ead29807450d05ddb066128e9ada89e127d7dd7`. Corpus #223 and #221 are merged; the website #359 and the six specialist/profile link PRs are also merged as recorded in the disposition log.

Current constraints:
- Corpus #227 is draft and currently reports non-mergeable; its branch is two commits behind `main`. Its historic PR count and mergeability statements must not be used as current facts.
- Corpus #228 is draft, reports mergeable, and is one commit behind `main`. Its GAP-001 claim about PR #353 appearing in all eight indexes is superseded: a fresh scan found zero `/pull/353` references in all eight current `docs/README.md` indexes, and PR #353 is merged.
- Corpus #222, #224, #225 and #226 are not currently mergeable and their branches are two commits behind `main`; shared-register overlap requires serial reconciliation. #224's base is now `main`, not the already-merged #223 branch, but its diff contains parent-history overlap and must be narrowed before integration.
- IKAI #79 remains draft and reports mergeable, but is one commit behind `main` after foundations #80 merged. Refresh and rerun its workflow before review.
- Current workflow-run queries returned successful completed runs for all eight open PR heads. Combined commit-status endpoints returned no status entries; do not confuse the workflow runs with branch-protection or required-check verification.
- Branch protection could not be inspected through the available GitHub integration (403 permission response). Do not claim branch protection is enabled or absent.
- Website issue #187 remains open: the recorded live-publication mismatch and real-browser acceptance are unresolved. The merged website PR and successful Pages workflow do not close this gate.

The eight-open-PR inventory is a point-in-time snapshot. Re-fetch PR state, head SHA, base SHA and workflows immediately before any integration decision.


### Live count correction — after repository index cleanup PRs

The live open-PR count is now **10** after opening WARENA #114 and GENJE #81 for two verified empty-index-heading cleanups. The current list is Corpus #220, #222, #224, #225, #226, #227, #228; IKAI #79; WARENA #114; and GENJE #81. This supersedes the immediately preceding eight-open-PR snapshot above. Both new cleanup PRs are documentation-only drafts and remain subject to workflow and diff review.


### Live inventory correction — after Corpus #220 and Gallery #53 update

The live open-PR inventory remains **10**, but its membership has changed. Corpus #220 is now merged as `fc868ece562145d95a1e95481f5eea191b5d6051`; Gallery #53 is an open draft for the asset lifecycle / rights / publication state model. Current open PRs: Corpus #222, #224, #225, #226, #227, #228; IKAI #79; WARENA #114; GENJE #81; Gallery #53. The earlier eight/ten-PR lists that include Corpus #220 are superseded.

Gallery #53 has one successful completed governance-validation workflow and reports mergeable at the latest metadata check. Its proposed schema keeps lifecycle, rights/consent, and channel-specific publication decision independent; it does not clear rights or approve any asset. Review its migration against existing candidate manifest records before integration.


**2026-12-26 live inventory correction:** Corpus #220 was merged as `fc868ece562145d95a1e95481f5eea191b5d6051`. WARENA #114 and GENJE #81 were opened for index cleanup. The current open-PR inventory is **9**: Corpus #222/#224/#225/#226/#227/#228, IKAI #79, WARENA #114 and GENJE #81. WARENA #114 removes a genuinely empty index heading. GENJE #81 must be revised: its spatial-movement link is below the subsequent portfolio-ownership section, so deleting the heading alone leaves the link misplaced. Review comments on #81 and #228 request a structural correction before merge.


**2026-12-26 live inventory correction after Gallery #53:** The current open-PR inventory is **10**: Corpus #222/#224/#225/#226/#227/#228, IKAI #79, WARENA #114, GENJE #81 and Gallery #53. Corpus #220 is merged and excluded. At the latest check, all ten open heads had successful relevant workflow runs; #222/#224/#225/#226 report non-mergeable, while the other six report mergeable but remain drafts. GENJE #81 requires a structural correction to relocate the spatial-movement link rather than merely deleting its heading. Gallery #53 proposes independent lifecycle, rights/consent and channel-publication states; it grants no asset permissions or approvals.


**2026-12-26 live inventory correction after IKAI #81:** The current open-PR inventory is **11**: Corpus #222/#224/#225/#226/#227/#228; IKAI #79/#81; WARENA #114; GENJE #81; Gallery #53. Corpus #220 is merged and excluded. At the latest exact-head check, all relevant workflows passed except Corpus #227's ecosystem-link integrity workflow, which remained in progress; Gallery #53's previously observed validation passed but should be re-fetched. Corpus #222/#224/#225/#226 report non-mergeable and require conflict-aware refresh. IKAI #81 correctly moves ecosystem links under their heading; GENJE #81 still needs the spatial-movement link moved to its proper section before merge.


### Live execution correction — 26 December 2026, 12:00 UTC

This correction supersedes earlier live-status paragraphs above where they conflict. The current open-PR inventory is **11**:
- FELOH Corpus: #222, #224, #225, #226, #227, #228.
- IKAI: #79, #81.
- WARENA: #114.
- GENJE: #81.
- Gallery: #53.

Corpus #222 and #224 have been returned to **draft** because their shared-register history requires refresh/reconstruction against current `main`. Specific integration gates have been recorded in their PR discussions. Corpus #225 and #226 remain drafts with source/governance verification and shared-register reconciliation outstanding. No Corpus research PR has been merged as part of this correction.

Exact-head workflow observations from this recheck:
- Corpus #222: documentation validation and ecosystem-link integrity passed (runs 949 and 469).
- Corpus #224: documentation validation and ecosystem-link integrity passed (runs 957 and 477); passing CI does not resolve the branch-history overlap.
- Corpus #225: documentation validation and ecosystem-link integrity passed (runs 958 and 478).
- Corpus #226: documentation validation and ecosystem-link integrity passed (runs 962 and 482).
- Corpus #227: documentation validation passed (run 993); ecosystem-link integrity run 513 was still in progress at the check.
- Corpus #228: documentation validation and ecosystem-link integrity passed (runs 986 and 506).
- IKAI #79: portal validation passed (run 244); the PR remains draft and requires a conflict-aware refresh against foundations now on `main`.
- IKAI #81: portal validation passed (run 245).
- WARENA #114: repository validation passed (run 447).
- GENJE #81: repository validation passed on the prior head (run 261); a subsequent index correction moves the spatial-movement research link into its proper section, so a new validation run is required.
- Gallery #53: governance validation passed (run 105); asset vocabulary migration and rights/publication-state review remain human review gates.

The open-PR inventory and workflow outcomes are point-in-time observations. Re-fetch exact head SHAs and workflow runs before integration. Branch protection remains unverified because the available integration returned 403. Website issue #187 remains open for real-browser acceptance; no deployment or browser acceptance is claimed.

**Immediate execution order:** (1) finish the GENJE index correction and rerun its workflow; (2) finish the Corpus #227 link-integrity run and refresh the execution register; (3) reconstruct/rebase Corpus #224 and refresh #222/#225/#226 serially; (4) refresh IKAI #79 without reverting foundations; (5) review Gallery #53 migration against existing asset records; (6) complete website #187 browser acceptance. Keep governance, commercial, rights and publication decisions under explicit human review.
