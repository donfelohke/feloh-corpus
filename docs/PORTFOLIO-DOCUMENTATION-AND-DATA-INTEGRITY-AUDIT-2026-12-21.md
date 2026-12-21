# FELOH Portfolio Documentation and Data Integrity Audit

**Audit date:** 21 December 2026  
**Scope:** All eight authenticated @donfelohke-owned public repositories, plus two external engineering references where relevant  
**Method:** GitHub repository metadata, recursive default-branch Git trees, selected entrypoint file reads, exact relative-link resolution, targeted repository/path checks and open pull-request inventory  
**Status:** CURRENT SNAPSHOT / PARTIAL CONTENT AUDIT — NOT A DECLARATION THAT ALL RESEARCH IS CURRENT

## 1. Executive result

The authenticated owner inventory contains **eight owned repositories**. Two additional repositories used in WARENA engineering research are owned by engstrand-config and are external references. The previous ten-source research scope remains valid only as eight owned repositories plus two external references.

This audit found three confirmed defect classes across eleven files, plus a historical ownership-scope wording issue in the public website record:

1. Stale @donfelohke URLs for the external dwl-guile and home-service-dwl-guile projects appeared in WARENA's README, eight historical Corpus audit/register records and the profile portfolio-overhaul record.
2. FELOH Corpus docs/README.md linked to a WARENA research file at the wrong path; the file is under docs/research/.
3. The Corpus link-integrity workflow attempted to check out the two external projects as if they were owned repositories, skipped portfolio-wide checkout on pull-request events, and configured Lychee failures as non-blocking.
4. The website's 23 November ecosystem record already had a later ownership correction, but its opening scope sentence still described the ten-source list as an authenticated ten-repository inventory.

Corrections are proposed in four review branches: [WARENA PR #91](https://github.com/donfelohke/WARENA/pull/91), [Corpus PR #186](https://github.com/donfelohke/feloh-corpus/pull/186), [profile PR #47](https://github.com/donfelohke/donfelohke/pull/47) and [website PR #302](https://github.com/donfelohke/donfelohke.github.io/pull/302). None of these PRs is merged at this audit stage.

## 2. Authenticated repository inventory

All eight owned repositories are public, unarchived and use main as the default branch at the audit snapshot.

| Owned repository | Tree entries | Blobs | Text/config/source-like blobs | docs/ blobs | Last pushed (UTC) | Tree SHA |
|---|---:|---:|---:|---:|---|---|
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | 243 | 211 | 210 | 149 | 2026-12-21 15:17:45 | d1197bde4d3f68fb7ce29f950449ece1a89ff7c4 |
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | 149 | 139 | 133 | 88 | 2026-12-21 15:17:43 | 6da28e2580b5281dc3fb5ee6fa3528ba8dc6dadc |
| [WARENA](https://github.com/donfelohke/WARENA) | 111 | 105 | 105 | 96 | 2026-12-21 15:09:01 | af9c2f5c8f1d5d46316bf23f18526408a9c7a91f |
| [Ikai](https://github.com/donfelohke/Ikai) | 97 | 80 | 79 | 39 | 2026-12-19 05:23:02 | bd0286f0cf52d9802fc81575fa15c04d54bbb275 |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | 59 | 56 | 56 | 48 | 2026-12-19 05:22:57 | 2e41617df255fea76fcf1a06e67ad41457c3e7e5 |
| [Genje](https://github.com/donfelohke/Genje) | 54 | 50 | 50 | 42 | 2026-12-21 06:36:21 | 9c17f62e56a00a14725aefd036919cafba8a6e63 |
| [Gallery](https://github.com/donfelohke/Gallery) | 30 | 27 | 27 | 14 | 2026-12-19 05:23:07 | 9760991eae0019a373309b318f136e417c270935 |
| [donfelohke](https://github.com/donfelohke/donfelohke) | 25 | 22 | 22 | 14 | 2026-12-21 15:14:06 | c6f6d76e04bb4c76842564b119740d04d2044d5b |
| **Owned total** | **768** | **640** | **682** | **490** | — | — |

Text/config/source-like counts include documentation, structured data, configuration and source files; they are inventory counts, not a claim that 682 documents were read or verified.

### External references — not owned

| Repository | Tree entries | Blobs | Relationship |
|---|---:|---:|---|
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) | 33 | 28 | Fork of djpohly/dwl; GitHub metadata reports parent djpohly/dwl. |
| [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | 18 | 16 | Independent repository; GitHub metadata reports fork=false. |

GitHub API checks for the two corresponding donfelohke repository paths returned HTTP 404. Do not assign their commits, issues or pull requests to @donfelohke.

## 3. Entrypoint and path validation

- All eight owned repositories' docs/README.md files were inspected.
- **372 Markdown links** were counted across those eight documentation indexes.
- The checked relative file/directory targets in those eight indexes produced **zero unresolved local targets**.
- The WARENA root README and historical Corpus/profile records contained stale external-owner URLs; proposed corrections are in WARENA PR #91, Corpus PR #186 and profile PR #47. The website's dated scope sentence is corrected separately in PR #302.
- The Corpus documentation index contained one incorrect cross-repository research path; the correct WARENA path is docs/research/WARENA-UTILITY-SHELL-KERNEL-AND-COMPOSABLE-SYSTEMS-RESEARCH-2026-11-27.md. The website's historical scope sentence is corrected in PR #302.

This was a selected entrypoint/navigation check. It is not a complete link scan of all 682 text/config/source-like blobs, all anchors, all generated pages or all external URLs.

## 4. Pull-request inventory snapshot

The following open PRs were returned by GitHub on 21 December 2026. Open does not mean approved, mergeable, validated or current. Draft status is shown where GitHub reported it.

| Repository | Open PRs |
|---|---|
| FELOH Corpus | [#185](https://github.com/donfelohke/feloh-corpus/pull/185) (draft), [#184](https://github.com/donfelohke/feloh-corpus/pull/184), [#179](https://github.com/donfelohke/feloh-corpus/pull/179) (draft), [#176](https://github.com/donfelohke/feloh-corpus/pull/176) (draft), [#154](https://github.com/donfelohke/feloh-corpus/pull/154) (draft), [#153](https://github.com/donfelohke/feloh-corpus/pull/153), [#148](https://github.com/donfelohke/feloh-corpus/pull/148), [#147](https://github.com/donfelohke/feloh-corpus/pull/147), [#145](https://github.com/donfelohke/feloh-corpus/pull/145) (draft), [#144](https://github.com/donfelohke/feloh-corpus/pull/144) (draft), [#143](https://github.com/donfelohke/feloh-corpus/pull/143) (draft), [#142](https://github.com/donfelohke/feloh-corpus/pull/142) (draft; GitHub reported not mergeable at audit time). |
| Public website | [#280](https://github.com/donfelohke/donfelohke.github.io/pull/280) (draft), [#279](https://github.com/donfelohke/donfelohke.github.io/pull/279). |
| WARENA | [#91](https://github.com/donfelohke/WARENA/pull/91). |
| IKAI | [#61](https://github.com/donfelohke/Ikai/pull/61). |
| NAKEBUSEN | [#68](https://github.com/donfelohke/NAKEBUSEN/pull/68). |
| GENJE | [#68](https://github.com/donfelohke/Genje/pull/68) (draft), [#67](https://github.com/donfelohke/Genje/pull/67), [#65](https://github.com/donfelohke/Genje/pull/65). |
| Gallery | [#41](https://github.com/donfelohke/Gallery/pull/41). |
| Profile | [#45](https://github.com/donfelohke/donfelohke/pull/45). |

The old Corpus PR #142 contains checkout steps for the two nonexistent donfelohke repositories and is reported non-mergeable. Do not merge it as-is. This refresh creates a separate clean review branch rather than rewriting or closing that historical PR. The new correction PRs #186, #47 and #302 were opened after the initial 22-PR snapshot above.

### Correction PR status — refreshed 21 December 2026, 15:22 UTC

| PR | Current state | Evidence at refresh |
|---|---|---|
| [WARENA #91](https://github.com/donfelohke/WARENA/pull/91) | Open; mergeable; clean | README correction present; repository baseline workflow passed. |
| [Corpus #186](https://github.com/donfelohke/feloh-corpus/pull/186) | Open; mergeable; clean | Documentation validation passed on the prior head. The link-integrity workflow failed on an earlier head because its stale-owner guard scanned other repositories' still-unmerged `main` branches. The guard has now been scoped to the proposed Corpus tree for pull-request runs. The corrected link-integrity workflow [run 50833071618](https://github.com/donfelohke/feloh-corpus/actions/runs/50833071618) was in progress on the immediately preceding head `4e4a8054f5b2ccc8a98237e5aea35025b7c0f94c`; documentation validation [run 50833071492](https://github.com/donfelohke/feloh-corpus/actions/runs/50833071492) passed on that head. This audit-note update advances PR #186 to `bd8a8a24ceac31779d51f00a1958ec25f5bf20ea`; a fresh workflow result for that exact head is still pending. |
| [Profile #47](https://github.com/donfelohke/donfelohke/pull/47) | Open; mergeable; clean | Documentation-link validation passed. |
| [Website #302](https://github.com/donfelohke/donfelohke.github.io/pull/302) | Open; mergeability not yet reported | Static validation, site checks and GitHub Pages workflow passed. |

These are review states, not merged production changes. The cross-repository stale-owner guard will scan all eight repositories on default-branch, scheduled and manual runs; pull-request runs inspect the Corpus PR tree so independent corrections can be reviewed and merged without false failures from other repositories' unmerged branches.

## 5. Corrections in this refresh

### WARENA

The existing PR #91 branch replaces the two false owned-repository links with verified engstrand-config URLs, labels both projects as external, and corrects a broken GNU Hurd research cross-reference from the WARENA root docs directory into `docs/research/`. Latest commit: `99634f70efa8bf88c9fc1da4332b6ed8a11e3854`.

### FELOH Corpus

The refresh branches update:

- WARENA README.md (PR #91): replaces false owner URLs with verified external links.
- Corpus docs/README.md: adds this audit, distinguishes the 21 December current snapshot from the 16 December historical execution register, and fixes the WARENA research path.
- Eight Corpus historical records — PORTFOLIO-QUALITY-RELEASE-RECORD, ECOSYSTEM-REVAMP-STATUS, FELOH-GITHUB-ECOSYSTEM-MASTER-AUDIT, FELOH-DOCUMENTATION-REGISTER, ECOSYSTEM-DOCUMENTATION-RECONCILIATION, COORDINATED-REVAMP-BASELINE-AND-AUDIT, ECOSYSTEM-REVAMP-EXECUTION-REGISTER and DEEP-SCOPE-ECOSYSTEM-AUDIT — preserve historical PR/commit assertions as unverified and correct current repository attribution. The Corpus docs index path correction is a ninth Corpus file.
- Profile docs/PORTFOLIO-OVERHAUL-2026-12-15.md (PR #47): corrects the portfolio count and labels both Guile projects external.
- Website docs/ECOSYSTEM-UPDATE-2026-11-23.md (PR #302): corrects the opening ten-source scope statement.
- .github/workflows/ecosystem-link-integrity.yml: checks out the eight owned repositories on pull-request, push, scheduled and manual runs; removes invalid external checkouts; checks the proposed Corpus tree for obsolete owner URLs during pull requests and all eight repositories on default-branch/scheduled/manual runs; scans the seven non-IKAI repositories and the separately rendered IKAI Pages portal; and makes Lychee failures blocking.
- lychee.toml: updates the audit scope description.
- docs/corpus-manifest.yml: refreshes repository review status and the current content-review scope while preserving evidence and maturity limits.
- docs/cross-repository-source-inventory.yml: replaces the 12 December tree snapshot with current tree SHAs, counts and push timestamps for all eight owned repositories and two external references.
- docs/FELOH-GITHUB-ECOSYSTEM-MAP-2026-12-14.md: updates its current-state date.
- This report: records the evidence, findings, PR state and limitations.

## 6. What is not being asserted

This audit does not establish that every historical research claim, statistic, citation, price, legal statement, asset right, workflow semantic, account setting, deployed runtime or live service is current. It does not treat file presence, a passing navigation check, a commit, an open PR or a successful documentation workflow as proof of those things.

The remaining 682-file content review must be performed by domain, with source dates, claim-level evidence, exact repository revisions and clear VERIFIED / INTERPRETATION / PROPOSAL / UNKNOWN distinctions. Historical records should be preserved rather than silently rewritten.

## 7. Reproduction and proof

The tree SHAs above identify the exact repository snapshots used for the inventory. Repository metadata and file contents are available from GitHub's authenticated API. The focused navigation checks and corrected paths can be reproduced from the linked repository files.

The first automated link run [50830863225](https://github.com/donfelohke/feloh-corpus/actions/runs/50830863225) completed all eight checkouts and the IKAI build, then failed at the obsolete-owner guard. A second run [50831593499](https://github.com/donfelohke/feloh-corpus/actions/runs/50831593499) failed at the same guard while scanning other repositories' still-unmerged default branches; it did not reach Lychee. The Corpus documentation validation passed on the preceding head in [run 50831593689](https://github.com/donfelohke/feloh-corpus/actions/runs/50831593689). The guard has now been changed so pull-request runs inspect the proposed Corpus tree, while default-branch, scheduled and manual runs scan all eight owned repositories. The corrected workflow change is on head `4e4a8054f5b2ccc8a98237e5aea35025b7c0f94c`; run [50833071618](https://github.com/donfelohke/feloh-corpus/actions/runs/50833071618) was still in progress at refresh. The audit-note commit then advanced the PR to `bd8a8a24ceac31779d51f00a1958ec25f5bf20ea`; that latest head still needs its own CI result. WARENA baseline validation passed on PR #91 in [run 50830332093](https://github.com/donfelohke/WARENA/actions/runs/50830332093); profile documentation-link validation passed on PR #47 in [run 50831428394](https://github.com/donfelohke/donfelohke/actions/runs/50831428394); website static validation, site checks and Pages workflow all passed on PR #302 (runs [50831445471](https://github.com/donfelohke/donfelohke.github.io/actions/runs/50831445471), [50831445499](https://github.com/donfelohke/donfelohke.github.io/actions/runs/50831445499) and [50831446104](https://github.com/donfelohke/donfelohke.github.io/actions/runs/50831446104)). A fresh full link run is still required after the corrections merge; no portfolio-wide link pass is claimed.

**Audit disposition:** ownership and selected navigation reconciliation complete; stale owner/path references and one historical scope statement have been corrected on four focused review PRs; selected documentation-index navigation checks found no unresolved relative targets; Corpus documentation validation passed on the prior PR head; the link-integrity workflow's earlier failure was traced to a cross-repository guard that has now been scoped correctly for PR runs; current-head CI evidence is still pending; full content and network-link verification remain pending.


## 8. CI follow-up — 21 December 2026, 18:xx UTC

The failed link-check job log was inspected rather than treated as an unexplained generic failure. It exposed two concrete classes of defects:

1. IKAI's Jekyll site uses the GitHub Pages base path `/Ikai`. The previous local scan treated those deployment-root URLs as filesystem-root URLs, and it scanned raw Jekyll source plus generated output as if both were deployable pages. This generated false unresolved-root and extensionless-route errors.
2. WARENA's agentic operating environment research document linked to the GNU Hurd/Nix compatibility record at the wrong relative path. The record exists under `docs/research/`.

The current Corpus PR branch now builds IKAI into a separate staged site root at `repositories/site-root/Ikai`, excludes raw IKAI source from the generic multi-repository Lychee pass, and adds a dedicated rendered-portal pass using `--root-dir repositories/site-root`. This models the deployed `/Ikai` base path rather than pretending it is the runner's filesystem root. The WARENA PR #91 branch corrects the research cross-reference.

Commits: Corpus workflow `520e5d22458f90f4f14f0ede25d16c6a65fc12d6`; Corpus Lychee scope `72a5659a41ef210cb462565c740227124454c05a`; WARENA link correction `99634f70efa8bf88c9fc1da4332b6ed8a11e3854`.

Corpus head `72a5659a41ef210cb462565c740227124454c05a` was superseded before its link check completed. The current workflow implementation is on head `e8456609a966e7fb8196f214f9540cc682c53349`: documentation validation [50835534550](https://github.com/donfelohke/feloh-corpus/actions/runs/50835534550) passed; link-integrity run [50835534100](https://github.com/donfelohke/feloh-corpus/actions/runs/50835534100) is pending. WARENA baseline validation for its latest PR head passed in [50835388120](https://github.com/donfelohke/WARENA/actions/runs/50835388120). The pending link run is the current gate; no portfolio-wide pass is claimed.

**Updated disposition:** root causes of the previous link-check failure are identified; proposed workflow and source-link corrections are committed to the existing review branches; fresh CI is pending. The 682-file content review and full external-link validation remain outstanding.


## 9. Execution reconciliation — 21 December 2026, 17:00 UTC

This section records changes after the point-in-time inventory and CI follow-up above. Earlier dated snapshots remain preserved as historical evidence.

### Verified integrations

| Repository | PR | Merge time (UTC) | Merge commit | Scope and gate |
|---|---:|---|---|---|
| Profile | #47 | 16:34:08 | `e3098e7d7f3d6140224bfd4f5d9dce4105a43e28` | Eight owned repositories / two external references attribution; documentation-link validation passed. |
| WARENA | #94 | 16:43:30 | `827ee95af879908981fe6615969f9e7dcbf58469` | Public-platform navigation and GNU Hurd research-link correction; repository baseline validation passed. |
| Website | #311 | 16:51:35 | `3e63818aabf4aad7121f1c3b24321c6b0a1ca599` | Explicit human-confirmed appointment copy; all three website PR workflows passed. |
| IKAI | #64 | 16:52:49 | `955aee2e1530a3e359f2316ce8f786e7ac2ad42a` | Corrected nested docs, pretty-permalink and excluded-governance links; IKAI build passed. |
| Website | #314 | 16:55:50 | `04135d6c912aec41efd28c415eabc2f9e802220c` | Historical ten-source inventory wording clarified as eight owned plus two external; all three website PR workflows passed. |
| IKAI | #65 | 16:59:12 | `47cc49d45748a8511f2d8b73248d8ca21b282537` | Replaced two raw Markdown links with the rendered engineering routes; IKAI build passed. |
| Website | #318 | 16:59:29 | `38dcd435efec21f0e40f61a1ad28fd6a82086bb0` | Refined service descriptions and aligned regression tests with current Eldoret local-search metadata and HairSalon structured data; all three website PR workflows passed. |

These merges do not establish live availability, appointment capacity, a completed IKAI product, or a deployment by themselves. The IKAI Pages deploy gate remains disabled.

### Cross-repository integrity result

Corpus PR #188 is rebuilt from current `main`, with zero commits behind and 15 changed files. On its current head:

- Knowledge-base documentation validation: PASS (run 50851556134).
- Cross-repository Markdown/HTML/Org links: PASS.
- Rendered IKAI portal routes: PASS after IKAI #64 and #65 reached `main`; the rerun of link-integrity run 50851556120 completed successfully.

The earlier 29-route failure was reduced to three, then resolved at source. The workflow uses Lychee `--index-files index.html` and `--fallback-extensions html` for the rendered Jekyll portal. The check is not weakened or made non-blocking.

### Superseded branches

The following older branches were closed only after their useful changes were recreated on current `main` or merged in a replacement:

- WARENA #91 → replaced by merged #94.
- Corpus #186 → replaced by current-main #188.
- Website #302 and #310 → replaced by current-main #314.
- Website #279, #312 and #315 → dependency update carried forward to current-main #319 (still under CI).
- Website #313 and #316 → local SEO/structured-data work already present on main; remaining service-copy and test alignment merged in #318.
- Website #317 → replaced by current-main #319.
- NAKEBUSEN #68 → current-main #71.
- GENJE #65 → current-main #70.
- IKAI #61 → current-main #66.
- Gallery #41 → current-main #44.
- Profile #45 → current-main #49.

### Open pull-request inventory at this update

GitHub returned **24 open PRs** across the eight owned repositories:

- Website: #319, #309, #308, #280.
- FELOH Corpus: #188, #185, #184, #179, #176, #154, #153, #148, #147, #145, #144, #143, #142.
- NAKEBUSEN: #71.
- WARENA: none.
- GENJE: #70, #68, #67.
- IKAI: #66.
- Gallery: #44.
- Profile: #49.

The founder-led homepage proposals #308/#309 remain unmerged. Their hero/title direction requires a deliberate decision because NAKEBUSEN's commercial-first customer journey is the current public baseline. The Kenyan music research PR pairs (#184/#185 and #67/#68) still require overlap and evidence review; no research maturity is promoted by this reconciliation.

### Deployment and release boundary

Website PR checks passed before merges, but the post-merge GitHub Pages run for the latest site update is not yet independently verified as a completed deployment. No production release is claimed here. Real-device QA and independent production verification remain separate release gates.

**Updated disposition:** ownership correction and selected navigation fixes integrated; WARENA and IKAI route dependencies resolved; Corpus cross-repository and rendered-portal link checks passed on the current PR head; website appointment, historical-scope and local-search regression updates integrated; remaining work is PR evidence review, the v5.0.1 Pages action check, founder-hero decision, research overlap review and deployment verification.
