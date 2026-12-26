# FELOH Open Pull Request Disposition

**Audit date:** 2026-12-26  
**Audit scope:** Eight owned repositories; all open PRs returned by the connected GitHub account.  
**Baseline result:** 17 open PRs identified in the initial 26 December audit snapshot. Subsequent integrations and branch refreshes are recorded in §7. The baseline's green checks and mergeability are historical observations, not current status. This is not blanket merge approval, and successful workflows do not prove browser acceptance, deployment, research validity or production readiness.

## 1. Executive disposition

The 17-PR table and sequencing below are the historical initial audit snapshot, not the current inventory. They are superseded by the live 21-PR recount in §8. Historical merge recommendations must be re-evaluated against current branch heads, current diffs and workflow results.

The correct strategy is a dependency-aware, serial integration programme:

1. Update and review the Corpus master execution register (#227), including this disposition.
2. Review and integrate the shared editorial/technical standards (#221).
3. Integrate the website's source-linked presentation change (#359), then the six specialist/profile link PRs.
4. Integrate the Africa 2026 research stack in dependency order, reconciling shared Corpus registers after each merge.
5. Integrate IKAI foundations (#80) before the Compute Mirror programme (#79).
6. Preserve the website real-browser acceptance gate (#187) as open until independently tested.
7. Do not merge merely because a PR is green and mergeable.

## 2. Verified inventory and individual dispositions

| Repository | PR | Subject | Current state | CI observed | Disposition |
|---|---:|---|---|---|---|
| donfelohke.github.io | #359 | Source-linked practice records and portfolio journeys | Open, mergeable, non-draft | 3 successful runs | Review final diff and source destinations; integrate after #221; no production QA claim |
| feloh-corpus | #227 | Master execution/remediation register | Open, mergeable, draft | 2 successful runs | Update profile repo identity and PR count; include this disposition; review before ratification |
| feloh-corpus | #226 | AU institutional capacity research | Open, mergeable, draft | 2 successful runs | Retain; integrate serially after shared-register reconciliation and rebase |
| feloh-corpus | #225 | Epistemic sovereignty research | Open, mergeable, draft | 2 successful runs | Retain; integrate serially after shared-register reconciliation and rebase |
| feloh-corpus | #224 | East Africa country evidence | Open, mergeable, non-draft; base is #223 research branch | 2 successful runs | Stacked dependency; integrate only after #223, then retarget/rebase against main and rerun checks |
| feloh-corpus | #223 | Africa 2026 continental strategic review | Open, mergeable, non-draft | 2 successful runs | Integrate first in Africa 2026 stack after source/navigation review; prerequisite for #224 |
| feloh-corpus | #222 | Johannesburg symposium / AU–REC governance | Open, mergeable, non-draft | 2 successful runs | Retain bounded claims; primary Declaration text remains unavailable, so do not infer clauses, signatories or commitments |
| feloh-corpus | #221 | Designcopy, Techcopy, Webcopy, Adcopy and technical documentation standards | Open, mergeable, non-draft | 2 successful runs | Review and integrate before dependent editorial-link PRs; proposed standards become adopted only through explicit governance decision |
| feloh-corpus | #220 | Portfolio PR and Guile evidence reconciliation | Open, mergeable, non-draft | 2 successful runs | Retain as dated historical reconciliation; ensure 24 Dec zero-open-PR statement is explicitly time-bounded, not presented as current |
| Ikai | #80 | Systems foundations | Open, mergeable, draft | 1 successful run | Review terminology and WARENA policy compatibility; integrate before #79 |
| Ikai | #79 | Passive-first Compute Mirror programme | Open, mergeable, draft | 1 successful run | Review optics, source applicability, provisional thresholds and M1 reconciliation; integrate after #80; research-only |
| Ikai | #78 | Canonical editorial blueprint links | Open, mergeable, non-draft | 1 successful run | Integrate after #221 and verification of canonical destinations |
| WARENA | #113 | Canonical editorial and technical standards links | Open, mergeable, non-draft | 1 successful run | Integrate after #221; retain WARENA authority over engineering facts and validation |
| NAKEBUSEN | #78 | Canonical public-site blueprint link | Open, mergeable, non-draft | 1 successful run | Integrate after #221; verify service, price, location and payment facts remain unchanged |
| Genje | #80 | Canonical editorial and technical standards links | Open, mergeable, non-draft | 1 successful run | Integrate after #221; preserve creative authorship, provenance and maturity boundaries |
| Gallery | #52 | Canonical public-site blueprint link | Open, mergeable, non-draft | 1 successful run | Integrate after #221; does not itself approve assets or change rights/consent status |
| donfelohke | #60 | F3L0H profile and editorial source links | Open, mergeable, non-draft | 1 successful run | Integrate after destinations and metadata are stable; verify featured links and mobile rendering |

## 3. Dependency graph and recommended merge sequence

### Gate A — Programme control
- Update #227 with the verified repository identity, 17-PR count and this disposition.
- Keep #227 draft until the programme baseline and dependencies receive review.
- This register coordinates work; it does not confer authority to merge specialist changes or ratify the Corpus Charter.

### Gate B — Shared standards
- Review and merge #221 after content review.
- Treat the playbook and technical documentation standard as proposed until the appropriate governance decision is recorded.
- Do not let dependent repositories imply that proposed guidance is already ratified.

### Gate C — Public presentation and link federation
- Review and merge website #359 after #221 and destination checks.
- Then review #78 (IKAI), #113 (WARENA), #78 (NAKEBUSEN), #80 (GENJE), #52 (Gallery) and #60 (profile).
- These six are documentation/navigation changes, not implementation or release evidence.
- The website's real-browser issue #187 remains a separate release gate.

### Gate D — Africa 2026 research stack
- Merge #223 first, subject to source and navigation review.
- Rebase or retarget #224 from its current research-branch base to the intended integration base after #223 is integrated; rerun all required checks.
- Review #222, #225 and #226 serially because they modify overlapping Corpus navigation, source, claim and programme registers. Rebase each against the latest main and rerun checks after each integration.
- For #222, keep the missing original Johannesburg Declaration as an explicit unresolved source gate.
- For #225, preserve the distinction between epistemic equality and truth equivalence, and retain community authority/consent safeguards.
- For #226, keep AESTIF legal status, capitalisation and disbursement, audited financing and country-level implementation as unresolved verification gates.
- Do not merge all four PRs concurrently based only on their currently green branch checks.

### Gate E — IKAI research
- Review and merge #80 before #79.
- Rebase #79 onto the updated main after #80, resolve terminology or document-index overlap and rerun the IKAI workflow.
- Keep all Compute Mirror content at research/proposal maturity. No hardware procurement, optical qualification or prototype completion is authorised by these PRs.

### Gate F — Historical reconciliation
- Review #220's exact dated language and source links. Its zero-open-PR snapshot refers to 24 December, not the current state. Keep that distinction explicit.

## 4. Cross-cutting blockers and risks

1. **Overlapping Corpus registers:** #222, #223, #225 and #226 touch common indexes and source/claim registers. Serial integration and post-merge rebasing are mandatory.
2. **Stacked base:** #224 currently targets the #223 research branch, not main. Its base must be deliberately reconciled after #223.
3. **Proposed standards:** #221 is not automatically adopted policy merely because it merges. Record the governance decision and scope.
4. **Website QA:** #359's green workflows do not close issue #187. Test the deployed commit in real desktop/mobile browsers, keyboard and screen-reader paths, EN/SW toggle, and call/WhatsApp hand-offs.
5. **Research maturity:** IKAI #79/#80 and Corpus research PRs are documentation/research contributions, not proof of working prototypes or adopted institutional policy.
6. **Gallery lifecycle:** reconcile legacy statuses (including INGESTED, PENDING, APPROVED, RESTRICTED and WITHDRAWN) with the proposed lifecycle. Keep rights clearance, consent scope and publication approval as distinct fields.
7. **Repository governance:** protection settings and required checks were not verified by this PR audit. Do not claim that all repositories are protected or compliant.
8. **Metadata:** profile repository identity is confirmed as `donfelohke`; the remaining repository metadata audit still needs direct field-by-field verification.

## 5. Acceptance checklist before each merge

- [ ] Re-fetch PR state, base SHA and head SHA.
- [ ] Review the complete current diff, not only the PR description.
- [ ] Confirm dependency PRs are merged or otherwise deliberately resolved.
- [ ] Rebase/retarget where required and rerun checks on the resulting head.
- [ ] Confirm internal links, source links, terminology and specialist authority boundaries.
- [ ] Confirm no unsupported implementation, deployment, commercial, rights or research-maturity claims.
- [ ] Record the merge commit and post-merge verification.
- [ ] Keep separate release, browser, experimental and governance gates open until their own evidence exists.

## 7. Post-audit integration log · 26 December 2026

### Merged after review and current-head validation

| Repository | PR | Result |
|---|---:|---|
| feloh-corpus | #221 | Merged as `bce5538cb8e6b58c1e541d2223dc13c39dde5e18`; both current-head workflows passed. The two standards remain proposed and non-binding pending separate governance ratification. |
| donfelohke.github.io | #359 | Merged as `0866a920bb7c07d545b6632d9aeb7a997cf4a840`; site checks, static validation and Pages workflow passed. Issue #187 remains a separate browser-acceptance gate. |
| Ikai | #78 | Merged as `3b90d07126e79ed1691a2de167f2ba7a539a6ff3`. |
| WARENA | #113 | Merged as `0c7b4080036a3cc70fa32927199c8364fedd5d4b`. |
| NAKEBUSEN | #78 | Merged as `6e53ab491971a7f2b2ce30b14add683b15d20017`. |
| Genje | #80 | Merged as `0c7feb48294f551f2d17f78d9b61eed20393d09e`. |
| Gallery | #52 | Merged as `327a84e31059ab638353659dced9271386bd2add`. |
| donfelohke | #60 | Merged as `e0bebf0df1dd7047964fb43597758374108eb926`. |
| feloh-corpus | #223 | Merged as `79bdec8659824f88bf9653f76b8a32cb0ccd6a4f`; Africa 2026 continental strategic review integrated. |
| Ikai | #80 | Merged as `6ead29807450d05ddb066128e9ada89e127d7dd7`; foundations hierarchy integrated before Compute Mirror. |

The downstream repository links were updated from PR #221 URLs to canonical Corpus document URLs before integration. All merged PRs had successful relevant checks on their final heads.

### Current remaining open work

The initial 17-PR snapshot has reduced to **8 open PRs** after a further documentation-gap register PR was opened:

- Corpus #227 — this governance/remediation register; remains draft and currently mergeable.
- Corpus #228 — master documentation gap register; remains draft and mergeable; index-level findings are distinguished from unverified file-level audit questions.
- Corpus #220 — historical portfolio/Guile evidence reconciliation; verify its dated 24 December snapshot language.
- Corpus #222 — Johannesburg symposium / AU–REC governance; both checks passed, but shared-register conflicts arose after the Africa 2026 integration. Refresh against current `main`; retain the missing primary Declaration text as an explicit evidence gate.
- Corpus #224 — East Africa country evidence; retargeted from the now-merged #223 branch to `main`, but the resulting diff includes parent-history overlap and is not mergeable. Reconstruct the PR so it contains only the country batch, then rerun checks.
- Corpus #225 — epistemic sovereignty; remains draft. Refresh shared Corpus indexes/registers against current `main`; preserve community authority/consent and the distinction between epistemic equality and truth equivalence.
- Corpus #226 — AU institutional capacity; remains draft. Refresh shared Corpus indexes/registers against current `main`; keep AESTIF legal status, capitalisation/disbursement, audited financing and country implementation as unresolved verification gates.
- IKAI #79 — Compute Mirror; remains draft. Refresh against current `main` after IKAI #80; preserve the foundations hierarchy and rerun the portal validation.

PRs #222, #224, #225, #226 and IKAI #79 now have review comments describing the required conflict-aware refresh. They were not merged. Do not resolve shared-register conflicts by overwriting newer main-branch content.

### Updated sequencing

1. Refresh and validate Corpus #222 and #224 against current `main`; keep #224's diff limited to the East Africa batch.
2. Refresh and review #225 and #226 serially; do not remove draft status until source and governance review is complete.
3. Refresh IKAI #79 against the merged foundations and rerun its portal workflow.
4. Review and update #220 as a dated historical snapshot.
5. Keep #227 draft until the complete programme baseline is reviewed; its passing checks do not ratify the Charter or the proposed companion standards.
6. Complete issue #187 browser acceptance independently of CI and Pages workflow success.

## 8. Audit limitations

This disposition verifies the currently returned open PR inventory, PR metadata, changed-file lists and workflow runs. It does not establish that branch protections are configured, that every diff has been line-by-line reviewed, that a deployment is live, or that real-world acceptance tests have passed. The initial audit's available workflow results showed successful completed runs for all 17 PR heads at that time. The subsequent PR #228 is a later addition; its workflow status is tracked separately. Any rebase or new commit requires fresh checks.

## 9. Audit correction log

- Corrected the interim estimate from 18 to 17 open PRs after a complete recount across all eight repositories.
- Confirmed the profile repository as `donfelohke`.
- Confirmed all 17 PRs in the initial snapshot reported mergeable and had successful completed workflow runs at the time of that snapshot; later integrations and PR #228 are recorded separately.
- Distinguished CI success from browser acceptance, deployment, research validation and policy ratification.

**Operating rule:** Reconcile before merging. Rebase after shared-register changes. Demonstrate before claiming.

**ROOTED · SOVEREIGN · OPEN**


## 10. Live correction · 26 December 2026

The current open-PR inventory is **8**, not 17: Corpus #220, #222, #224, #225, #226, #227, #228 and IKAI #79. The earlier 17-PR table and merge-sequence sections above are retained as the initial audit snapshot and historical provenance only. They must not be used as current merge instructions.

Since that snapshot, the following were merged: Corpus #221 and #223; website #359; IKAI #78 and #80; WARENA #113; NAKEBUSEN #78; GENJE #80; Gallery #52; founder profile #60. The merged commits are recorded in §7. IKAI #80 is now the merged foundations prerequisite for #79.

Current branch/PR state from fresh individual metadata and compare results:
- #227: draft; 2 commits behind `main`; currently non-mergeable.
- #228: draft; 1 commit behind `main`; currently mergeable. The #353 pointer finding is superseded: PR #353 is merged and no current `docs/README.md` index links to it.
- #222, #224, #225, #226: 2 commits behind `main`; currently non-mergeable; shared Corpus index/source/claim-register changes overlap. #224 now targets `main`, but includes parent-history overlap and requires a narrowed diff.
- #220: open; current mergeability and dependency status should be re-fetched before action.
- IKAI #79: draft; 1 commit behind `main` after #80 merged; currently mergeable, but must be refreshed and its workflow rerun.

All eight current open PR heads returned successful completed workflow runs in the latest workflow-run query. Combined status endpoints returned no status entries. Branch protection could not be inspected through the available integration (403); no protection claim is made. Website issue #187 remains open for live publication and real-browser acceptance.

**Integration order:** first refresh the IKAI #79 branch against foundations #80; then reconcile Corpus shared-register PRs serially, narrowing #224; update #227's execution register and PR inventory; retain #220 as a dated historical reconciliation. Do not merge solely on successful CI or a mergeable flag.


## 11. Live count correction — after index cleanup PRs

The open-PR inventory is now **10** after opening two additional focused documentation PRs: WARENA #114 (remove the empty XR index heading) and GENJE #81 (remove the empty spatial-movement index heading). Current open PRs: Corpus #220, #222, #224, #225, #226, #227, #228; IKAI #79; WARENA #114; GENJE #81. This is a point-in-time count and supersedes the eight-open-PR count in §10. Both new PRs are drafts and require current workflow, diff and mergeability checks.


## 12. Current open-PR inventory correction

Corpus #220 has now merged as `fc868ece562145d95a1e95481f5eea191b5d6051`. Gallery #53 is open and adds a proposed multidimensional asset-state model. The current ten open PRs are: Corpus #222, #224, #225, #226, #227, #228; IKAI #79; WARENA #114; GENJE #81; Gallery #53. All earlier current-inventory lists in this document that include #220 are superseded.

Gallery #53's current head returned one completed successful workflow and reports mergeable. Its seven-file diff separates asset class, lifecycle, rights/consent and publication decision, clarifies that the manifest is a candidate intake register, and corrects campaign pricing copy to the fixed approved NAKEBUSEN prices (KES 700 / 1,500 / 3,500 without plus signs). It does not publish or approve assets. Review transition semantics and legacy status migration before merging.


## 12. Live inventory correction after historical reconciliation · 26 December 2026

Corpus PR #220 was merged as `fc868ece562145d95a1e95481f5eea191b5d6051`. Two additional focused index-cleanup PRs were opened in WARENA and GENJE. The current open-PR inventory is therefore **9**:

- FELOH Corpus: #222, #224, #225, #226, #227, #228.
- IKAI: #79.
- WARENA: #114.
- GENJE: #81.

Current metadata snapshot: #222, #224, #225 and #226 are open but non-mergeable; #225 and #226 remain drafts. #227 and #228 are drafts and currently report mergeable, though their current workflow states must be re-fetched before any decision. IKAI #79 is draft and mergeable; WARENA #114 and GENJE #81 are drafts and mergeable. PR #220 is merged and must not be counted as open.

Review correction: WARENA #114 removes a genuinely empty “XR and reflective spatial computing” index heading. GENJE #81 removes a heading whose spatial-movement link is actually misplaced below the subsequent portfolio-ownership section; deleting the heading alone leaves the link under the wrong section. The review requested moving the link under its proper heading or another accurate section, and the documentation-gap register #228 was asked to correct its finding. Do not merge GENJE #81 until this is resolved.

The #227 live inventory and #228 audit summary should be refreshed from the above state after any further PRs are opened, closed or merged. The historical 17-, 8- and 10-PR snapshots above remain dated records, not current instructions.


## 13. Live inventory correction after Gallery lifecycle PR · 26 December 2026

A new Gallery asset-governance PR #53 has been opened. The current open-PR inventory is **10**:

- FELOH Corpus: #222, #224, #225, #226, #227, #228.
- IKAI: #79.
- WARENA: #114.
- GENJE: #81.
- Gallery: #53.

Corpus #220 is merged and excluded from this count. At the latest metadata/workflow check, all ten open PR heads had successful completed relevant workflows. #222, #224, #225 and #226 still report non-mergeable; #227, #228, IKAI #79, WARENA #114, GENJE #81 and Gallery #53 report mergeable but remain drafts. Do not treat mergeability or green workflows as approval to remove draft status.

Gallery #53 proposes independent lifecycle, rights/consent and channel-specific publication dimensions. It preserves the text-only public website restriction and does not grant rights or approve any asset. Review the existing manifest/queue migration carefully before ratification.

GENJE #81 relocates the spatial-movement link beneath its own dated section in the documentation index, preserving the link and removing the empty heading at its former location. The resulting hierarchy appears coherent on the current diff; verify the full rendered index and link target before merge. WARENA #114 removes a genuinely empty heading.

This is a point-in-time snapshot. Re-fetch the live inventory before any further integration decision.


## 14. Live inventory correction — IKAI ecosystem index PR added · 26 December 2026

The current open-PR inventory is **11**:

- FELOH Corpus: #222, #224, #225, #226, #227, #228.
- IKAI: #79, #81.
- WARENA: #114.
- GENJE: #81.
- Gallery: #53.

Corpus #220 is merged and excluded. The latest exact-head workflow check returned completed successes for #222, #224, #225, #226, #228, IKAI #79/#81, WARENA #114 and GENJE #81. Corpus #227's documentation validation passed while its ecosystem-link integrity workflow remained in progress at the time of this snapshot. Gallery #53's latest previously observed Gallery validation passed; re-fetch its head and checks before integration.

Mergeability snapshot: Corpus #222/#224/#225/#226 report non-mergeable. Corpus #227/#228, IKAI #79/#81, WARENA #114, GENJE #81 and Gallery #53 report mergeable but remain drafts where applicable. All PRs remain subject to content review and current-head verification.

IKAI #81 moves the Ecosystem relationship links above the consciousness/perception section, giving that section a proper hierarchy. GENJE #81 still needs correction: its spatial-movement link is below the portfolio-ownership section; deleting the heading alone is insufficient. Gallery #53 proposes separate lifecycle, rights/consent and channel-specific publication states; it does not approve assets or grant rights.

The PR inventory changes as new drafts are opened. This is a point-in-time record, not a substitute for a fresh repository-wide query.


## 15. Live inventory correction · eight additional supply-chain PRs · 26 December 2026

The current portfolio inventory is **19 open PRs**:

- Website: #360.
- FELOH Corpus: #230, #228, #227, #226, #225, #224, #222.
- WARENA: #115, #114.
- GENJE: #82, #81.
- IKAI: #82, #81, #79.
- NAKEBUSEN: #79.
- Gallery: #54, #53.
- Founder profile: #61.

Eight new CI supply-chain drafts are open: Website #360, Corpus #230, WARENA #115, GENJE #82, IKAI #82, NAKEBUSEN #79, Gallery #54 and founder profile #61. They pin actions to immutable SHAs where applicable and add weekly Dependabot updates where missing. The latest exact-head checks were green for all except IKAI's Pages build, which was still in progress; Website Pages build/deploy are expectedly skipped on PR events.

IKAI #79 received a documentation correction to its master roadmap so it no longer describes companion dossiers in the same PR as forthcoming. Its content remains research, not validated product evidence.

This live snapshot supersedes earlier counts for current execution. It does not authorise merging. Re-fetch each PR's exact head, base, review and checks before integration.


## 8. Current inventory and revised disposition — 26 December 2026

A fresh repository-by-repository recount finds **21 open PRs across eight owned repositories**. This section supersedes the historical 17-PR inventory and all earlier merge sequencing in §§1–7 where branch identities or dependencies have changed.

| Repository | Open PRs | Current disposition |
|---|---|---|
| Website | [#360](https://github.com/donfelohke/donfelohke.github.io/pull/360) | Three PR workflows passed on the current recorded head. Draft CI supply-chain hardening; no deployment or live-browser acceptance. |
| FELOH Corpus | [#232](https://github.com/donfelohke/feloh-corpus/pull/232), [#231](https://github.com/donfelohke/feloh-corpus/pull/231), [#230](https://github.com/donfelohke/feloh-corpus/pull/230), [#228](https://github.com/donfelohke/feloh-corpus/pull/228), [#227](https://github.com/donfelohke/feloh-corpus/pull/227), [#226](https://github.com/donfelohke/feloh-corpus/pull/226), [#225](https://github.com/donfelohke/feloh-corpus/pull/225), [#224](https://github.com/donfelohke/feloh-corpus/pull/224), [#222](https://github.com/donfelohke/feloh-corpus/pull/222) | #231 is a link-register recovery baseline (103 exact URLs, not live-checked); documentation and link-integrity checks passed on the current head (1029, 549). #232 is stacked on #226; documentation and link-integrity checks passed on the current head (1031, 551), but parent research integration remains unresolved. #230 checks passed. #227 documentation and ecosystem link-integrity checks passed on the current head (1034, 554). #228 is two commits behind/diverged; documentation and ecosystem link-integrity checks passed on its current head (1033, 553). #222/#224/#225/#226 need content and branch reconciliation. |
| WARENA | [#115](https://github.com/donfelohke/WARENA/pull/115), [#114](https://github.com/donfelohke/WARENA/pull/114) | Both branches compare cleanly against `main`; validation passed. #114 is a narrow documentation-index cleanup. #115 is CI hardening. |
| IKAI | [#82](https://github.com/donfelohke/Ikai/pull/82), [#81](https://github.com/donfelohke/Ikai/pull/81), [#79](https://github.com/donfelohke/Ikai/pull/79) | #81 is a narrow index correction, one commit ahead and validation passed. #82 is CI hardening. #79 remains research-only and diverged (12 ahead, 2 behind); refresh after foundations and current index changes. |
| NAKEBUSEN | [#79](https://github.com/donfelohke/NAKEBUSEN/pull/79) | Dependabot-only configuration; validation passed. |
| GENJE | [#82](https://github.com/donfelohke/Genje/pull/82), [#81](https://github.com/donfelohke/Genje/pull/81) | #81 is a narrow index hierarchy correction, two commits ahead and validation passed. #82 is CI hardening. |
| Gallery | [#54](https://github.com/donfelohke/Gallery/pull/54), [#53](https://github.com/donfelohke/Gallery/pull/53) | #54 Dependabot configuration; validation passed. #53 needs asset lifecycle, rights, consent and publication policy review; no automatic rights clearance. |
| Founder profile | [#61](https://github.com/donfelohke/donfelohke/pull/61) | Dependabot-only configuration; no workflow run returned for its head. |

### Updated dependency order

1. Complete review of the narrow index changes WARENA #114, IKAI #81 and GENJE #81. Their current branches compare cleanly with `main` and validation passed; merge only after final diff and destination checks.
2. Review the seven Dependabot/action hardening PRs against actual repository configuration, exact pinned upstream release refs, token permissions, triggers and current workflow runs. Website #360 remains draft.
3. Complete Corpus #227's current-head workflows and reconcile its register; retain #228 as the separate gap register and refresh its two-commit divergence before integration.
4. Review Corpus #231's 103-record URL baseline; rerun the cancelled link-integrity workflow and keep the missing 127-ID/133-URL workbook, incomplete history recovery and no-live-check limitations explicit.
5. Reconcile Corpus #226 and its dependent #232 research branch first. Do not integrate #232 independently or imply that article-derived claims are primary evidence.
6. Reconcile Corpus #222, #224 and #225 serially against the latest shared registers; preserve source-level verification gates and stacked-base relationships.
7. Refresh IKAI #79 against current `main` after the merged foundations and index changes; preserve research maturity and all six research documents.
8. Keep Website issue #187 open until deployed-commit identity, real-browser accessibility and conversion-path acceptance are evidenced.

No PR is merged, closed or retargeted by this disposition update. `mergeable=true` and green CI are not substitutes for review. Branch protection/ruleset status remains unverified.


### Review-state correction — 26 December 2026

All 21 PRs remain open. **11 are now ready for review and 10 remain draft.** The eight supply-chain PRs (#360, #230, #115, IKAI #82, GENJE #82, NAKEBUSEN #79, Gallery #54 and profile #61) are ready for review. The three focused documentation-index PRs (WARENA #114, IKAI #81 and GENJE #81) are also ready for review; their branches compare cleanly against `main` and their repository validation passed. The remaining ten are intentionally draft: Corpus #232/#231/#228/#227/#226/#225/#224/#222, IKAI #79 and Gallery #53. Their draft status reflects unresolved research/source, branch-dependency, shared-register or asset-rights review gates. Ready-for-review is not merge approval.


## 16. Live inventory and disposition — 26 December 2026, 13:15 UTC

This section supersedes earlier open-PR counts and dispositions. A fresh per-repository listing returns **11 open PRs** across the eight owned repositories: nine in FELOH Corpus, one in IKAI and one in Gallery. Four non-PR issues remain open: Corpus #229 and #78; Website #187 and #35.

| Repository | PR | Subject | Current state | Exact-head CI | Base relation | Disposition |
|---|---:|---|---|---|---|---|
| FELOH Corpus | #222 | Johannesburg symposium and AU–REC governance | Draft | Documentation + link checks passed | 9 ahead / 4 behind | Rebase; review primary sources and shared-register overlap before integration. |
| FELOH Corpus | #224 | East Africa 2026 country evidence | Draft | Documentation + link checks passed | 24 ahead / 4 behind | Rebase; serially reconcile claim/source registers with #222/#225/#226. |
| FELOH Corpus | #225 | D-60 epistemic sovereignty | Draft | Documentation + link checks passed | 1 ahead / 4 behind | Rebase; review source provenance and the one-line master-topic YAML change explicitly. |
| FELOH Corpus | #226 | AU institutional capacity and productive transformation | Draft | Documentation + link checks passed | 10 ahead / 4 behind | Rebase; review the dossier and shared claim/source/topic-register edits. |
| FELOH Corpus | #232 | Africa and the future international order | Draft | Documentation + link checks passed | 26 ahead / 0 behind its #226 base | Stacked on #226; hold until #226 is reconciled and integrated. |
| FELOH Corpus | #231 | ChatGPT master website/reference link register | Draft | Documentation + link checks passed | 10 ahead / 1 behind | Refresh against main; verify URL inventory scope and live links; do not claim exhaustive coverage. |
| FELOH Corpus | #228 | Master documentation gap register | Draft | Documentation + link checks passed | 14 ahead / 3 behind | Keep separate from the execution register; refresh the baseline and verify each claimed gap against the linked file. |
| FELOH Corpus | #233 | Eight-repository integrity baseline | Draft | Documentation + link checks passed | 4 ahead / 1 behind | Retain as a dated audit record; refresh against current main before merge. |
| FELOH Corpus | #227 | Broad master execution and remediation register | Draft | Documentation + link checks passed (runs 1056 and 576) | 50 ahead / 1 behind | Competes with #234 on the same two register documents. Do not merge both; owner to choose one. |
| FELOH Corpus | #234 | Focused master execution and PR disposition register | Draft | Documentation validation + link integrity passed (runs 1055 and 575) | 3 ahead / 0 behind | Three-file governance-only PR; review current HEADs, open-PR inventory and acceptance gates. |
| IKAI | #79 | Passive-first Compute Mirror programme | Draft | Portal validation/build passed | 12 ahead / 6 behind | Rebase after the merged #85 index correction; review optical sources, experiment controls and six research documents. No prototype or participant study is claimed. |
| Gallery | #53 | Asset lifecycle, rights and publication approval | Draft | Gallery governance validation passed | 10 ahead / 2 behind | Keep draft; proposed state model requires migration review. Rebase against merged #55 manifest/queue changes. No asset approval is implied. |

### 16.1 Recent integrations and superseded branches

- Profile #61/#62 — Dependabot configuration and the verified WARENA implementation case study.
- Website #361/#362/#363/#364 — no-braiding public correction, immutable action pins, invalid Dependabot-label removal and Checkout v7.0.1 update.
- FELOH Corpus #230 — immutable action pins, weekly Dependabot and read-only checkout hardening.
- WARENA #115/#117/#118/#119 — workflow hardening, archive-audit regression tests, evidence-bounded case study and empty-index cleanup.
- IKAI #82/#84/#85 — workflow hardening, Upload Pages Artifact v5.0.1 and ecosystem-index correction.
- NAKEBUSEN #80/#81 — no-braiding service-catalogue correction and workflow hardening.
- GENJE #81/#82 — documentation-index hierarchy and workflow hardening.
- Gallery #54/#55 — Dependabot hardening and fixed-price reconciliation; no assets were approved or published.
- Corpus #227 remains open and competes with #234 on the same register documents. #227 has 50 commits/4 changed files; #234 has a four-file diff based directly on current main. Do not merge both; owner selection is required.
- Old branches Website #360, NAKEBUSEN #79, WARENA #114/#116 and IKAI #81 were closed as superseded. No unique merged change was discarded.

### 16.2 Cross-PR dependencies and merge controls

1. Corpus #226 is the parent of #232; integrate neither until shared registers are reconciled. Then rebase #232 onto the integrated parent.
2. Corpus #222/#224/#225/#226 all edit shared research registers; review and integrate serially, revalidating the shared source/claim/topic data after each merge.
3. Corpus #231/#228/#233 must be refreshed against current main before merge. Keep #228's gap register distinct from this execution register.
4. IKAI #79 is six commits behind current main. Rebase and review after #85's merged documentation-index correction; preserve its research-only maturity.
5. Gallery #53 is two commits behind current main and overlaps the manifest/queue changed by #55. Rebase after #55's merge; rights, consent and channel-specific publication approval remain independent gates.
6. Website issue #187 remains open until deployed-commit and real-browser/accessibility acceptance is recorded.

All 11 other current open PR heads have passing exact-head workflow checks. PR #234's latest-head validation is queued; its prior head passed both jobs (runs 1059 and 579). Green CI and mergeability do not replace source review, domain review, rights review, branch-history reconciliation or human approval. No merge is authorised by this register.
