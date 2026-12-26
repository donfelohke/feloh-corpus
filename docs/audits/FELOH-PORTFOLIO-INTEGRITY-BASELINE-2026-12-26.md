# FELOH Portfolio Integrity Baseline

> **Integration note — 26 December 2026:** This remains a dated metadata snapshot, not a live inventory. Since its initial capture, the 347-question architecture consolidation (PR #235) and the master execution/remediation and PR-disposition registers (PR #234) have been merged. Seven specialist/profile documentation indexes have also received links to the consolidated architecture baseline. Counts and PR states below describe the original capture and must not be reused as current values. The live file-level audit continues under [issue #229](https://github.com/donfelohke/feloh-corpus/issues/229).

**Audit date:** 26 December 2026  
**Account:** `@donfelohke` (authenticated through the connected GitHub account)  
**Scope:** Eight owner repositories named in the FELOH portfolio mandate  
**Status:** Initial live baseline; not a completed technical, security, research or release audit  
**Purpose:** Preserve a dated, reproducible snapshot and distinguish observed facts from work still requiring inspection.

## 1. Method and evidence boundary

Repository metadata and selected repository resources were retrieved from GitHub on the audit date. Default-branch commit SHAs, root directory listings, README files, branch listings (where returned), open pull requests, open issues and workflow directory entries were inspected.

This is a first-pass baseline, not proof that every file, branch, tag, release, workflow run, issue, historical record or pull-request dependency has been inspected. Branch-list results are paginated; counts marked as minimums must not be represented as totals. No conclusion about code quality, build reproducibility, deployment success, branch rulesets, vulnerability status or research validity follows from ownership or metadata alone.

## 2. Ownership and default-branch baseline

The authenticated account is `donfelohke`. The owner-repository query returned the following eight repositories, matching the portfolio scope supplied for this audit.

| Repository | Default branch | Observed HEAD SHA |
|---|---|---|
| `donfelohke/donfelohke` | `main` | `e0bebf0df1dd7047964fb43597758374108eb926` |
| `donfelohke/donfelohke.github.io` | `main` | `0866a920bb7c07d545b6632d9aeb7a997cf4a840` |
| `donfelohke/feloh-corpus` | `main` | `fc868ece562145d95a1e95481f5eea191b5d6051` |
| `donfelohke/WARENA` | `main` | `0c7b4080036a3cc70fa32927199c8364fedd5d4b` |
| `donfelohke/Ikai` | `main` | `6ead29807450d05ddb066128e9ada89e127d7dd7` |
| `donfelohke/NAKEBUSEN` | `main` | `6e53ab491971a7f2b2ce30b14add683b15d20017` |
| `donfelohke/Genje` | `main` | `0c7feb48294f551f2d17f78d9b61eed20393d09e` |
| `donfelohke/Gallery` | `main` | `327a84e31059ab638353659dced9271386bd2add` |

All eight repositories were reported public and the authenticated account was reported to have administrative repository permissions. This does not establish ownership of every individual asset or third-party contribution.

## 3. Branch inventory — pagination limits

The following are observed returned counts, not necessarily complete totals:

| Repository | Branches returned / inspected | Completeness |
|---|---:|---|
| Profile | 65 | One page returned |
| Website | at least 200 | First two pages; more may exist |
| FELOH Corpus | at least 200 | First two pages; more may exist |
| WARENA | at least 100 | First page reached page limit |
| IKAI | 86 | One page returned |
| NAKEBUSEN | 83 | One page returned |
| GENJE | 86 | One page returned |
| Gallery | 57 | One page returned |

No branch is classified as stale, safe to delete or superseded solely from its name or age. A complete paginated inventory, branch-to-PR association, commit ancestry and unique-work assessment remain required.

The default-branch metadata reported `protected: false` for the inspected `main` branch records. This field alone is not a complete check of repository rulesets, classic protection settings, enforcement status or bypass permissions. Those settings remain **NOT ASSESSED**.

## 4. Open pull-request baseline

A live open-PR query returned 21 open pull requests across the eight repositories:

| Repository | Open PRs | Observed PR numbers |
|---|---:|---|
| Profile | 1 | #61 |
| Website | 1 | #360 |
| FELOH Corpus | 9 | #232, #231, #230, #228, #227, #226, #225, #224, #222 |
| WARENA | 2 | #115, #114 |
| IKAI | 3 | #82, #81, #79 |
| NAKEBUSEN | 1 | #79 |
| GENJE | 2 | #82, #81 |
| Gallery | 2 | #54, #53 |

The following supply-chain PRs were inspected at diff level: profile #61, website #360, Corpus #230, WARENA #115, IKAI #82, NAKEBUSEN #79, GENJE #82 and Gallery #54. They propose GitHub Actions dependency automation and/or action pinning and reduced checkout credential persistence. Metadata reported these PRs open and mergeable at inspection time. **Mergeability is not approval.** Workflow-context review, validation results and dependency/security review are still required before disposition.

Other open PRs were identified but not all their diffs were reviewed in this baseline. In particular, the nine Corpus PRs include overlapping research and governance work with non-identical bases; these require dependency and ancestry analysis before consolidation.

## 5. Open issue baseline

The open-issues query returned four non-PR issues:

- Website #187 — post-deployment QA of the current Pages artifact in a real browser.
- Website #35 — align public site with FELOH ecosystem architecture.
- FELOH Corpus #229 — file-level documentation, workflow and evidence audit across eight repositories.
- FELOH Corpus #78 — coordinated repositories, public page and GitHub account revamp.

These existing issues are relevant execution records and should be updated rather than duplicated.

## 6. Workflow inventory

Workflow directory entries were returned for all eight repositories:

| Repository | Workflow files observed |
|---|---|
| Profile | `.github/workflows/documentation-links.yml` |
| Website | `html-check.yml`, `pages.yml`, `site-checks.yml` |
| FELOH Corpus | `ecosystem-link-integrity.yml`, `knowledge-base-validation.yml` |
| WARENA | `validate.yml` |
| IKAI | `validate.yml` |
| NAKEBUSEN | `validate.yml` |
| GENJE | `validate.yml` |
| Gallery | `validate.yml` |

Workflow contents, triggers, permissions, action versions, secret exposure, artifact handling, concurrency and deployment-environment controls remain **NOT ASSESSED**. A separate push-run query for each captured default-branch HEAD returned completed/success conclusions for the workflow runs listed in Section 13. This confirms those specific runs only; it does not validate every trigger, workflow file or deployment state.

## 7. Initial documentation and policy observations

Root directory listings show that each repository has a README, contribution guidance, agent/development guidance and a security policy. Governance files are present in most specialist repositories; the profile and website also contain governance-related documentation. Presence does not establish completeness, correctness or operational adoption.

A root `LICENSE` file was observed in the website, Corpus, WARENA, IKAI, NAKEBUSEN, GENJE and Gallery listings. No root `LICENSE` appeared in the profile repository listing. The profile repository's intended licensing and reuse terms require an explicit decision; no licence has been added or changed by this audit.

README review confirms that the portfolio describes distinct authority boundaries: NAKEBUSEN is the only commercial transaction interface; WARENA is engineering capability; IKAI is research/work in progress; GENJE is creative expression; FELOH Corpus coordinates shared evidence and governance; Gallery governs asset provenance and publication approval. These are documented representations, not independently verified operational outcomes.

## 8. Existing work to preserve and reconcile

The active PR inventory already contains material relevant to this mandate:

- Corpus #227: proposed master execution and remediation register.
- Corpus #228: proposed documentation gap register.
- Corpus #229 issue: cross-repository file-level audit.
- Corpus #230 and the seven parallel repository PRs: Actions supply-chain maintenance.
- WARENA #114 and IKAI #81: documentation index corrections.
- GENJE #81: spatial research documentation hierarchy.
- IKAI #79: passive-first Compute Mirror research.
- Gallery #53: asset lifecycle, rights and publication approval.
- Corpus #224–#226 and #232: country evidence, epistemic sovereignty, continental institutional capacity and international-order research.

These must be reconciled with current main-branch content and one another. Their existence is not evidence that they have passed review or been adopted.

## 9. Initial risk register

| ID | Finding | Severity | Required action | Acceptance evidence |
|---|---|---|---|---|
| F-001 | Large branch inventories and parallel histories | High | Complete pagination; map branches to PRs, commits and unique work; classify without destructive cleanup | Dated branch/ancestry register with evidence-based disposition |
| F-002 | 21 open PRs, including multiple Corpus PRs with different base branches | High | Review each head/base, changed files, dependencies, checks and overlap | Per-PR disposition register and verified dependency graph |
| F-003 | Workflow files exist but workflow security and outcomes are not yet audited | High | Inspect every workflow and recent run; assess least privilege, pinning, credentials and artifacts | File-level workflow matrix and passing relevant checks |
| F-004 | Profile root has no observed LICENSE file | Medium | Determine intended copyright and reuse policy before adding any licence | Explicit owner decision and documented terms |
| F-005 | Branch protection/ruleset posture not established | Medium | Inspect rulesets, classic protections and bypass actors | Settings evidence with scope and date |
| F-006 | Root README presence does not establish documentation quality | Medium | Audit indexes, internal links, examples, setup and maturity statements | Per-repository documentation matrix and link/test evidence |
| F-007 | Portfolio claims require implementation-level verification | High | Map material public claims to code, records, deployment or explicit limitations | Claim-to-evidence register with status and source paths |

Severity is an initial prioritisation, not a statement that a vulnerability or failure has been confirmed.

## 10. Explicitly unassessed

The following are not claimed complete:

- All branches and historical refs, including complete pagination and ancestry.
- Tags, releases, release assets, changelog consistency and versioning.
- Full issue histories, closed PRs, review threads and check results.
- Every changed file in every active PR.
- Complete source-tree and documentation-index audit.
- Link integrity and build/test execution.
- Website browser QA, accessibility and performance measurement.
- Secret scanning, dependency advisories, SBOM/provenance and licence compatibility.
- Repository rulesets and branch protection settings.
- Research claim-level citations, primary-source accuracy and consent.
- Gallery asset rights and individual publication approvals.
- Deployed behaviour and customer outcomes.

## 11. Execution sequence and acceptance gates

1. **P0 — Integrity:** complete repository/ref inventory; inspect critical workflows and security exposure; verify current publication and correct materially misleading claims.
2. **P1 — Foundations:** finish file-level architecture/documentation audit; reconcile active PRs; establish claim, source, asset and decision registers.
3. **P2 — Excellence:** implement focused tests, documentation, accessibility, performance and developer-experience improvements; build case studies only from verifiable work.
4. **P3 — Differentiation:** publish reproducible demonstrations and cross-repository integration only when implementation and verification evidence exist.

Each change should be made on a dedicated branch, tested, reviewed and submitted as a focused PR. Do not rewrite history, delete branches or repositories, change licences, alter security settings, merge PRs or publish assets without the required explicit decision and evidence.

## 12. Audit record

- **Baseline date:** 26 December 2026.
- **Account:** `@donfelohke`.
- **Repositories:** eight owner repositories in scope.
- **Default-branch SHAs:** recorded in Section 2.
- **Implementation status:** this document records the initial live baseline only.
- **Next authority:** continue the existing FELOH Corpus issue #229 and proposed register PR #227; update their evidence rather than creating competing master registers.


## 13. Default-branch CI run snapshot

A follow-up query inspected GitHub Actions runs associated with each captured default-branch HEAD, using the `push` event. All returned runs were completed with a `success` conclusion at inspection time:

| Repository | Workflow run names returned | Result |
|---|---|---|
| Profile | Documentation link validation | SUCCESS |
| Website | Site checks; Static site validation; GitHub Pages | SUCCESS |
| FELOH Corpus | Knowledge base documentation validation; Ecosystem link integrity baseline | SUCCESS |
| WARENA | Validate repository baseline | SUCCESS |
| IKAI | Validate and build IKAI portal | SUCCESS |
| NAKEBUSEN | Validate repository baseline | SUCCESS |
| GENJE | Validate repository baseline | SUCCESS |
| Gallery | Validate Gallery governance baseline | SUCCESS |

**Interpretation boundary:** this is evidence of successful runs associated with the eight recorded HEAD SHAs, not proof of comprehensive test coverage, reproducible builds, vulnerability absence, production correctness, browser-level website QA or independently verified research. The website issue #187 remains open and its requested real-browser post-deployment QA is not satisfied by this CI result alone.

The workflow source files still require a separate file-level review of least-privilege permissions, token persistence, third-party action pinning, untrusted input handling, artifact provenance, deployment approvals and secret exposure.

## 14. Updated execution status

- **Completed:** authenticated owner-scope baseline; eight default-branch HEAD captures; first-pass root/README/workflow-directory inspection; open-PR and non-PR issue inventory; push-run outcome snapshot for the captured HEADs.
- **In progress:** full branch pagination and ancestry; all-PR file and dependency review; workflow source/security review; complete documentation tree and link audit.
- **Not assessed:** comprehensive source/test quality, release/tag inventory, repository rulesets, secret/dependency scanning, full licence compatibility, research claim-level verification, Gallery per-asset rights and publication approvals, accessibility/performance measurements, and real-browser deployment QA.
- **Next execution authority:** continue Corpus issue #229 and reconcile evidence into the existing proposed register PR #227. This audit snapshot supplements those records; it does not supersede them.


## 15. Workflow source — first-pass security review

The 11 workflow files listed in Section 6 were read from the captured default branches. All declare workflow-level `contents: read`. Website deployment permissions are scoped to the deployment job (`pages: write`, `id-token: write`); this is narrower than granting deployment permissions to the entire workflow.

The source review found floating action references on the captured default branches:

- Website `.github/workflows/html-check.yml`, `pages.yml` and `site-checks.yml`: unpinned `actions/setup-python@v7` and, in `site-checks.yml`, `actions/checkout@v4`.
- FELOH Corpus `.github/workflows/ecosystem-link-integrity.yml`: unpinned `actions/jekyll-build-pages@v1`.
- IKAI `.github/workflows/validate.yml`: unpinned `actions/jekyll-build-pages@v1`, `actions/upload-pages-artifact@v3` and `actions/deploy-pages@v4`.

The existing open supply-chain PRs contain corresponding SHA-pinning changes for Website #360, Corpus #230 and IKAI #82. The PR diffs were inspected; they remain unmerged and their changes must not be described as protections already active on `main`.

A further least-privilege improvement was added to the existing supply-chain PRs:
- NAKEBUSEN #79 now sets `persist-credentials: false` for its checkout step (commit `6e3f480a1650fba277b5fdeaf7f072b45f5859cc`).
- Gallery #54 now sets `persist-credentials: false` for its checkout step (commit `91a7b4d1c271a34ec3e96feab54a6d96c53aad7a`).

The other existing supply-chain PRs already add or preserve checkout credential minimisation in their reviewed diffs: Profile #61 (existing main workflow already uses it), Website #360, Corpus #230, WARENA #115, IKAI #82 and GENJE #82.

**Current-state boundary:** these improvements are proposed on open PR branches, not active default-branch controls until reviewed and merged. The PRs still require checks and final review. The NAKEBUSEN commit had no check run returned at the time of inspection; the Gallery validation job was queued. No security setting or repository ruleset was changed.

This is a first-pass source review, not a complete workflow threat model. Remaining checks include action maintainer/commit provenance, untrusted PR input flows, artifact integrity and retention, Pages environment protection, deployment approvals, secret scanning and repository ruleset/bypass configuration.

## 17. Post-integration verification · 26 December 2026

**Snapshot time:** 2026-12-26 12:40 UTC (15:40 EAT)  
**Status:** Interim live update; portfolio audit remains open.

### Current default-branch heads after verified integrations

| Repository | Current observed main HEAD |
|---|---|
| Profile | 6963615099cc6659adffcf5ae025e1301f773085 |
| Website | 4bb56df637b8085dabc95f99e732014cd2cb7480 |
| FELOH Corpus | a8ec02bf74c2e84ebead2d2a96bc0f669762688c |
| WARENA | 4c3d853254cb4ba6162421de448bf5a155c4ad91 |
| IKAI | ee8cc80c2191cd5e2dee126aac7be0c54ecc84a8 |
| NAKEBUSEN | ae217336c529387743240593fcd84a199435698e |
| GENJE | 9a3a8d994387c73da6ad36ae70be085772ac2948 |
| Gallery | 89fc5de4dcf50e291cec78282cd0dda2f1c53113 |

### Integrations completed in this execution

- NAKEBUSEN #80: no-braiding commercial boundary correction.
- Website #361: mirrored no-braiding copy, bilingual copy, documentation and regression test.
- Profile #61, Corpus #230, WARENA #115, IKAI #82, GENJE #82 and Gallery #54: GitHub Actions dependency automation and/or action pinning and checkout credential minimisation, according to each reviewed diff.

All listed merges used the expected PR head SHA. Website #361 passed its three PR checks and its post-merge validate, build and Pages deployment jobs. Post-merge default-branch validation succeeded for Corpus knowledge-base validation, WARENA, IKAI, NAKEBUSEN, GENJE and Gallery. Corpus ecosystem-link validation was still running at this snapshot. Profile #61 changed only Dependabot configuration; no workflow run was returned for that path-filtered change.

### Current open work inventory

Live GitHub search returned **16 open PRs**: Corpus #233, #228, #227, #231, #232, #226, #225, #224 and #222; NAKEBUSEN #79; Website #360; GENJE #81; Gallery #53; IKAI #79 and #81; WARENA #114.

Four open programme/release issues remain: Corpus #229 and #78; Website #187 and #35.

Website #360 and NAKEBUSEN #79 are one commit behind their updated default branches and have diverged comparisons; their workflow-only changes require fresh integration before merge. Corpus research PRs #222, #224, #225 and #226 have overlapping shared-register/index changes and report merge conflicts; review them as a dependency group, not as independent merges. Corpus #232 depends on the unresolved research sequence.

### Security and publication qualifications

- Branch-protection endpoint reads returned HTTP 403 Resource not accessible by integration for all eight main branches. Protection and ruleset state remain **NOT ASSESSED**.
- Current website source no longer claims braiding is available; the post-merge Pages validate/build/deploy run succeeded. A web-extraction snapshot still returned the old sentence, so clean-browser publication acceptance remains **NOT VERIFIED**.
- The website still presents independent-works voluntary support with a separate M-PESA payment path. Its compatibility with the literal principle **ONLY NAKEBUSEN TRANSACTS** requires an explicit governance decision; no payment identifiers were changed.
- This addendum does not complete the recursive code, link, release, source/claim, asset-rights or operational audit.
