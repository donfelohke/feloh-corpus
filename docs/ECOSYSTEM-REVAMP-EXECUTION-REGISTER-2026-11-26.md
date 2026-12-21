# FELOH Ecosystem Revamp — Execution Register

**Date:** 26 November 2026 · updated 2 December 2026  
**Programme:** [Coordinated revamp issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Scope:** Historical ten-source scope: eight owned repositories plus two external engineering references, the public website and GitHub account  
**Ownership correction:** 21 December 2026 — dwl-guile and home-service-dwl-guile are external under engstrand-config; historical PR/commit references under @donfelohke are unverified.
**Status:** ACTIVE — implementation in focused branches and pull requests  
**Repository policy:** No new repositories by default; preserve history, licences, upstream attribution and project ownership.

## 1. Operating direction

The revamp is one coordinated programme with three workstreams:

1. **ALL REPOS:** improve project identity, documentation, architecture, research quality, provenance, implementation evidence, tests and cross-repository navigation.
2. **PUBLIC PAGE:** improve the live public experience through evidence-based design and copy work, preserving the approved commercial hierarchy and static, text-first publication model.
3. **GITHUB ACCOUNT:** improve profile discovery and first impression; apply account-level settings manually where the connected GitHub integration does not expose write operations.

Work is delivered as focused branches and reviewable pull requests. The programme does not authorize deletion, repository renaming, history rewriting, unreviewed asset publication or unverified claims.

## 2. Verified repository inventory

The authenticated GitHub account is `@donfelohke`. The connected account returned these ten public repositories; each currently uses `main` as its default branch and none was reported archived in the inventory.

| Repository | Canonical responsibility | Revamp work |
|---|---|---|
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | Public website | Design/copy refinement, mobile and accessibility review, public-facts integrity, regression and deployment checks |
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | Shared canon and governance | Canonical identity alignment, clean navigation, documentation index and cross-project source routing |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | ROOT practice and sole commercial interface | Service and price accuracy, customer journey, operational documentation and payment safeguards |
| [WARENA](https://github.com/donfelohke/WARENA) | CAPABILITY engineering | Architecture, reproducibility, real-time I/O research, technical validation and implementation evidence |
| [Ikai](https://github.com/donfelohke/Ikai) | MIRROR / reflective-computing research | M1 optical/display research, privacy, participant authority and evidence maturity |
| [Genje](https://github.com/donfelohke/Genje) | EXPRESSION creative practice | Movement notation, interoperability, creative provenance, rights and research indexing |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset governance | Rights, consent, attribution, approval workflow and honest initialized/pending status |
| [donfelohke](https://github.com/donfelohke/donfelohke) | GitHub profile README | Human-author introduction, coherent project map, research links and discovery order |
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) (external) | External compositor reference | Upstream attribution, reproducible build guidance, compatibility and test evidence |
| [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) (external) | External Guix Home integration reference | Upstream relationship, installation instructions, Guix channel provenance and activation validation |

This inventory is not a complete security, dependency, runtime or source-code audit. Each repository requires a scope-appropriate review.

## 3. Cross-project canonical rules

- **Human author:** Felix Lwova · Don Feloh · @donfelohke · #HisGenjeness.
- **Current pillars:** GRACE → NAKEBUSEN; GRIT → WARENA; GLORY → GENJE / GENJENESS.
- **Commercial boundary:** ONLY NAKEBUSEN TRANSACTS.
- **Public lockup:** NAKEBUSEN · WARENA POWERED / GRACE · GRIT · GLORY | GENJE ZA WARENA / BEAUTIFUL ROOTS. SOVEREIGN SYSTEMS.
- **Relationship:** FELOH is the human author; NAKEBUSEN is ROOT; WARENA is CAPABILITY; IKAI integrates NAKEBUSEN + WARENA through reflective-computing R&D; GENJE is EXPRESSION.
- **IKAI:** IKAI = NAKEBUSEN + WARENA; integration research / WIP, not a merger, released product or transaction domain. The founder-provided Turkana naming context associates the name with “home”; validation remains open.
- **WARENA:** libre-first, local-first, native-first, reproducible and human-controlled; GNU is foundational but not an exclusive technology boundary.
- **JavaScript:** not an approved WARENA/IKAI application runtime, language, framework or architectural dependency. Static documentation/publication is distinct.
- **Reuse:** investigate existing scholarship, standards, projects and hardware before proposing new inventions; reuse, adapt and credit creators.
- **Evidence:** distinguish research, concept, prototype, implementation, validation and deployment. A merge is not a deployment.

See [Identity Canonical Clarification (2026-11-26)](IDENTITY-CANONICAL-CLARIFICATION-2026-11-26.md).

## 4. Website workstream

The website remains the primary public entry and NAKEBUSEN remains the commercial lead. Preserve the static, text-first architecture and approved design direction unless documented evidence justifies a change.

Acceptance checks:
- Correct service names, prices, location and enquiry disclosure.
- English default and deliberate Kiswahili option.
- No unapproved imagery or external runtime dependencies.
- No analytics, trackers or hidden data collection.
- No payment API, STK push, automated verification or false payment-success state.
- Preserve the approved M-PESA Buy Goods Support Us information and manual recipient/amount verification wording.
- Keyboard access, semantic structure, visible focus, reduced-motion support, mobile layout and WCAG 2.2 AA target review.
- Automated regression checks plus manual browser/device verification.
- Verify deployed output separately from merged source.

Existing research records include the 24 November design, copy and ecosystem integration audits in the website repository. They are desk research, not participant testing or a conformance certificate.

## 5. GitHub account workstream

The intended pinned repository order is:

1. `donfelohke.github.io`
2. `NAKEBUSEN`
3. `WARENA`
4. `feloh-corpus`
5. `Ikai`
6. `Genje`

The profile README should remain the detailed human-author landing page. The short bio should be concise. Repository descriptions and topics should be accurate, searchable and maturity-safe.

The connected integration does not expose profile-editor, pin-order, repository-description or topic-edit operations. These account settings require manual application using [the account settings guide](GITHUB-ACCOUNT-REVAMP-MANUAL-SETTINGS-2026-11-24.md).

## 6. Delivery protocol

For each repository:

1. Read its contributor/agent instructions and current source-of-record documents.
2. Inventory root files, documentation tree, workflows, tests, licence and upstream notices.
3. Identify contradictions, broken links, duplicate content, unsupported claims and missing validation.
4. Make focused changes on a dedicated branch.
5. Run available checks; record checks that cannot be run and why.
6. Open a pull request with scope, rationale, changed files, evidence and limitations.
7. Review the diff and automated results before merging.
8. Verify the resulting default-branch state and, where relevant, deployed behaviour.

No destructive cleanup or history rewrite. Historical records remain available and are marked as historical/superseded rather than silently deleted.

## 7. Programme acceptance gates

- All ten repositories have a documented, evidence-based audit and actionable next steps.
- Each repository has a clear README and documentation entry point appropriate to its actual purpose.
- Shared identity and commercial boundaries are consistent without flattening project ownership.
- Specialist documents remain in their owning repositories.
- Links, citations, licences, attribution and source provenance are checked.
- Tests and build instructions are truthful; successful builds are not overstated as runtime validation.
- Website research is reflected in implementation and manually reviewed.
- GitHub profile, pins, descriptions and topics are completed or explicitly recorded as manual account actions.
- Merged source and live publication are verified separately.

## 8. Current delivery state

This register establishes the programme baseline and current cross-project rules. It does not claim that all ten repository revamps, the website implementation or account-level settings are complete. Record each completed change by pull request, commit, check result and verification evidence as the work proceeds.

---

**ONE CORPUS → MANY VIEWS → ONE PRACTICE.**  
**GRACE · GRIT · GLORY — HERITAGE · BLACK EXCELLENCE · SOVEREIGN FUTURES.**


## 9. Delivery update — 26 November 2026

### Merged first implementation tranche

The following pull requests were merged on 26 November:

| Repository | Pull request | Delivered |
|---|---|---|
| `feloh-corpus` | [#86](https://github.com/donfelohke/feloh-corpus/pull/86) | Corpus README consolidation, current identity clarification, Master Corpus amendment and this execution register |
| `donfelohke` | [#27](https://github.com/donfelohke/donfelohke/pull/27) | Human-author profile README and six-project navigation |
| `donfelohke.github.io` | [#212](https://github.com/donfelohke/donfelohke.github.io/pull/212) | Website documentation index and current identity alignment in active page/copy |
| `NAKEBUSEN` | [#36](https://github.com/donfelohke/NAKEBUSEN/pull/36) | Business documentation index and current identity note |
| `WARENA` | [#58](https://github.com/donfelohke/WARENA/pull/58) | Engineering documentation index and current identity note |
| `Ikai` | [#40](https://github.com/donfelohke/Ikai/pull/40) | Research index, current pillar mapping and founder-provided naming context |
| `Genje` | [#43](https://github.com/donfelohke/Genje/pull/43) | Creative research/provenance index and current GLORY mapping |
| `Gallery` | [#28](https://github.com/donfelohke/Gallery/pull/28) | Asset-governance documentation index |
| engstrand-config/dwl-guile (external) | Historical PR #9 — UNVERIFIED under former owner | Documentation index and relative ecosystem link were recorded historically |
| engstrand-config/home-service-dwl-guile (external) | Historical PR #9 — UNVERIFIED under former owner | Configuration/provenance documentation index was recorded historically |

The website's first post-merge test run exposed one stale test assertion for the superseded identity mapping. It was corrected in [website PR #213](https://github.com/donfelohke/donfelohke.github.io/pull/213), then merged.

### Verified website workflow result

For commit `6333e479272e5cd49b81e38d4ad28b88fbe0dbc5`:

- Static site validation: **PASS — 26 tests**.
- GitHub Pages validation: **PASS**.
- Pages artifact build: **PASS**.
- GitHub Pages deploy job: **PASS**.

The web retrieval surface returned a cached pre-deployment page snapshot during this pass. Therefore workflow deployment success is recorded, while fresh visual/device confirmation remains open.

### GitHub account metadata

[Corpus PR #87](https://github.com/donfelohke/feloh-corpus/pull/87) records the 26 November metadata audit and manual copy-ready settings. The authenticated audit found seven repositories with no description, three with descriptions, all ten with empty topics and all ten with no homepage URL set. The connected integration does not expose profile, pin, description or topic writes; these settings remain manual.

### Still open

This is the first documentation and identity pass, not completion of the full revamp. Remaining work includes:

- Deeper source, dependency, build, test and operational audits for each repository.
- Link validation across documentation trees.
- Website visual, keyboard, screen-reader, mobile and live-page checks.
- Design and content refinement beyond identity alignment.
- Manual profile bio, pin order, repository descriptions, topics and homepage metadata.
- Evidence-backed implementation and validation of the specialist technical research.



## 10. Deep-scope technical audit — 26 November 2026

The first technical audit pass is documented in [Deep-scope ecosystem audit](DEEP-SCOPE-ECOSYSTEM-AUDIT-2026-11-26.md). It inspects current README and documentation entry points, workflow definitions, selected build files and recent Actions outcomes across all ten repositories. It is not a complete source-code, security, dependency or accessibility audit.

Key outcomes:
- Confirmed fixed public prices: KES 700, KES 1,500 and KES 3,500; no plus signs or starting-price language.
- Corrected current-facing identity drift in the Corpus, website and supporting Guile READMEs.
- Corrected IKAI's failing Pages deployment path with an explicit fail-closed variable gate; validation and Jekyll build pass while Pages remains disabled.
- Strengthened NAKEBUSEN and Corpus CI to enforce exact prices and canonical identity; current main workflows pass.
- Identified the next technical gaps: no CI/test harness in the two Guile repositories, docs-only workflows in several specialist repositories, no cross-repository link validator, and outstanding website manual verification.

See the audit for commit/run evidence, repository-by-repository status, limitations and P0–P3 work queue. The broader revamp remains ACTIVE.


## 10. Delivery update — 27 November 2026

### Unified homepage implementation opened for review

Website PR [#217](https://github.com/donfelohke/donfelohke.github.io/pull/217) begins the next implementation tranche:

- The homepage's first impression now introduces Don Feloh and the connected FELOH ecosystem rather than presenting the site as only a loc-care landing page.
- The public lockup **BEAUTIFUL ROOTS. SOVEREIGN SYSTEMS.** is used as the umbrella introduction.
- NAKEBUSEN remains the primary commercial entry, with published loc-care prices retained in the hero.
- WARENA, IKAI and GENJE are introduced as distinct technical, research and creative practices.
- Page title, search description and social metadata now describe the complete public home.
- The website README and regression tests are aligned with the new hierarchy.

### Verification

For website head commit `5ee9e807e98fdd885c0c48b1a2081e71b3e59bca`:

- Static site validation: **PASS**.
- GitHub Pages validation: **PASS**.
- Pages build and deploy jobs: **SKIPPED** for the pull-request event, as expected; no production deployment is claimed.
- Earlier failing checks exposed obsolete test assertions and metadata drift. The assertions were updated to test the new public identity and bilingual introduction; the current head passes.

The PR remains open for review and manual visual/device verification. The live site has not been changed by this branch.

### Programme status

This is the first visible homepage tranche, not completion of the ten-repository programme. The remaining account metadata work is manual because the connected GitHub integration does not expose profile editing, pin ordering, repository descriptions or topic writes. Specialist repository audits, documentation reconciliation, source/build validation, link integrity and manual site accessibility/device checks remain in scope.

Do not interpret a successful pull-request validation as production deployment, accessibility certification, or completion of the broader revamp.


## 11. Delivery update — 27 November 2026 · second implementation tranche

### Merged repository changes

- **FELOH Corpus:** PR #94 refreshed the execution register and manual account-settings guide; PR #95 added the ten-repository link-audit workflow; PR #96 corrected the lychee fragment flag; PR #97 made the initial link audit report-only and added a Jekyll build for IKAI before link inspection.
- **dwl-guile:** PR #11 deduplicated identity guidance; PR #12 repaired README links to the actual shared and local documentation.
- **home-service-dwl-guile:** PR #11 deduplicated identity guidance; PR #12 corrected the exported `libdrm-2.4.113` binding and removed an obsolete Electron-support TODO that contradicted WARENA's native-first / JavaScript-free policy.
- **WARENA:** PR #59 repaired research-note paths and replaced an unpublished glass-terminal route with the existing design specification.
- **NAKEBUSEN:** PR #38 corrected the remaining current-facing “starting-price” wording in its knowledge index.
- **IKAI:** PR #43 replaced an unpublished glass-terminal route with the actual design source.
- **GENJE:** PR #44 strengthened CI assertions for its GLORY / EXPRESSION role and sole transaction boundary; PR #45 repaired the glass-terminal reference.
- **Gallery:** PR #29 strengthened CI assertions for its supporting-repository role, INITIALIZED maturity and no-CDN boundary.

All listed pull requests were merged after their available checks passed. The home-service source correction was reviewed as a narrow symbol/comment change; a reproducible Guix build and service-activation test remain outstanding.

### Ecosystem link-integrity baseline

The new Corpus workflow checks Markdown, HTML and Org references across all ten public repositories using the existing Rust-based lychee checker. The first run exposed a mixture of:
- genuine missing local or external targets;
- Jekyll/Liquid source-template false positives;
- extensionless Jekyll routes that require rendered-site inspection;
- 403/429/503 responses from publishers, DOI resolvers, GitHub and other sites that block or rate-limit automated requests.

The workflow now builds the IKAI Jekyll portal and checks its rendered output rather than treating Liquid templates as ordinary HTML. It excludes the raw Jekyll wiki source from local-file parsing and keeps the first baseline non-blocking while findings are triaged. The first post-fix main-branch run was still in progress at the time of this update; no clean-link claim is made.

Confirmed reference defects have been corrected in the merged WARENA, NAKEBUSEN, IKAI, GENJE, Gallery, dwl-guile and Corpus documentation changes. Remaining 404s and network errors require source-by-source verification before being classified or suppressed.

### Website PR remains open

Website PR [#217](https://github.com/donfelohke/donfelohke.github.io/pull/217) now includes the unified Don Feloh / FELOH homepage entry, aligned page metadata and README, fixed-price corrections, updated product/acceptance specifications, historical supersession notes and regression assertions for the new masthead and practice summary.

Latest website head `97beba5aa140fb210ad30921a7d7bd8f5fae3e6a` passed static-site validation and GitHub Pages pull-request validation. The PR remains unmerged; its Pages build/deploy jobs are not production deployment evidence. Manual visual, mobile, keyboard, screen-reader, contrast, reduced-motion/transparency and Kiswahili editorial review remain release gates.

### Account metadata remains manual

The 27 November GitHub API recheck remains unchanged: 7/10 repositories have no description, 10/10 have no topics, and 10/10 have no homepage URL. The connected integration exposes no profile, pin, description, topic or homepage write operation. The copy-ready guide is updated; no manual account setting is claimed as applied.

### Outstanding programme gates

- Complete source, licence, dependency, security, workflow and architecture audits across the ten repositories.
- Establish pinned Guix channel provenance, package evaluation/build and Home service activation evidence for the two Guile projects.
- Triage all confirmed 404s and relative-link defects; classify blocked/rate-limited hosts and only then promote the link checker to a required gate.
- Complete live website visual and accessibility verification before merging/deploying PR #217.
- Apply and signed-out verify GitHub profile, pin and repository metadata changes manually.

This register records merged work and remaining gates; it does not mark the full revamp complete.


## 12. Delivery update — 27 November 2026 · source-integrity tranche

### Merged source and link corrections

- **Corpus PR #99:** updated the SLSA artifact-verification link to the versioned v1.2 specification and downgraded the unavailable Pubstrate URL to an explicitly unverified historical research lead.
- **Corpus PR #100:** replaced a dead third-party PDF URL for *African History: A Very Short Introduction* with the official Oxford Academic publisher record; retained the DOI for Fayemi Kazeem's Oruka methodology article while adding its verified AJOL article record; expanded link-audit triggers to all Markdown, HTML and Org paths.
- **WARENA PR #60:** corrected the Artanis project references, replaced the obsolete RDE and OpenSceneGraph URLs, pointed OpenAFS research to the official release/documentation archive, and marked the unavailable SoDeV URL as unverified rather than recommending it as a dependency.
- **IKAI PR #44:** replaced the unavailable OpenXR-Headers repository with Khronos' OpenXR-SDK, OpenXR-Docs and official registry.
- **Corpus PR #98:** corrected relative links from the UNESCO research brief, replaced a stale local WARENA policy link, and updated the glass-terminal references to the existing source design specification.
- **WARENA PR #59:** corrected Hurd/Nix research paths, replaced a non-existent Corpus reference map with the actual source register, and replaced the unpublished glass-terminal route with the source design specification.
- **IKAI PR #43 and GENJE PR #45:** replaced unpublished glass-terminal routes with the existing design source.
- **dwl-guile PR #12:** repaired README references to actual local and shared documentation.
- **NAKEBUSEN PR #38:** corrected the knowledge index's last current-facing “starting-price” label.

### Link-audit workflow

Corpus PR #95 introduced the ten-repository lychee baseline; PR #96 corrected the CLI fragment flag; PR #97 made the first audit report-only, added a Jekyll build for IKAI, and excluded raw Liquid/wiki source from direct parsing. PR #100 expanded triggers to Markdown, HTML and Org changes throughout the repository tree.

The first baseline completed with a mixture of:
- genuine broken local and external references;
- bot-blocked or rate-limited sites (403 / 429 / 503);
- Jekyll/Liquid source-template and extensionless-route false positives.

Confirmed defects were corrected in the merged PRs above. The first post-correction audit was still running at the time of this register update; its results must be inspected before the baseline is promoted to a blocking gate. Do not claim the ten-repository link set is clean yet.

### Remaining technical and release gates

- Triage remaining external 404s and network errors from the newest audit report; verify every proposed replacement against primary sources.
- Keep SoDeV and Pubstrate marked as unverified research leads until a maintained source or successor is confirmed.
- Complete Guix channel pinning, package evaluation/build, Home service activation and compositor-session validation for the Guile support projects.
- Keep website PR #217 open until manual rendered visual, mobile, keyboard, screen-reader, contrast, reduced-motion/transparency and Kiswahili editorial review are completed. Its automated checks have passed; no production deployment is claimed.
- Apply and signed-out verify account-level profile, pin and repository metadata settings manually; the GitHub integration still exposes no write operations for those fields.

This source-integrity tranche improves provenance and removes known dead references; it does not certify every external source or complete the overall revamp.


## 13. Delivery update — 27 November 2026 · audit hardening and source recovery

### Additional merged changes

- **home-service-dwl-guile PR #13:** clarified that the preserved README.org channel and service examples are upstream-only provenance, not a verified installation path for the WARENA fork.
- **GENJE PR #46:** replaced the malformed duplicate FACT paper URL and moved FineDance references to the authors' project page.
- **GENJE PR #47:** replaced a dead Library of Congress direct-PDF URL with the current Finding Aids portal and explicitly marked the exact collection record as not yet re-identified.
- **Corpus PR #106:** updated the GIDA CARE Principles reference to the current official page and qualified the unavailable Library of Congress PDF in the source register.
- **Corpus PR #102–105:** introduced and corrected the Jekyll-aware lychee configuration, fixed its nested workspace path and v0.16.1 schema, and ensured config changes trigger the audit.
- **Corpus PR #107:** tuned the report-only checker to concurrency 4, 10-second timeouts and one retry.

### Link-audit execution evidence

The ten-repository workflow now:
- checks out all ten public repositories at their main branches;
- builds the IKAI Jekyll site before checking rendered HTML;
- uses the nested Corpus `lychee.toml` configuration with the pinned lychee v0.16.1 schema;
- excludes raw Liquid templates, raw Jekyll wiki source and Markdown copied into the generated site, while retaining rendered HTML;
- runs on documentation changes across Markdown, HTML and Org paths, on configuration changes, manually and weekly.

The first correctly configured full run completed successfully after the config path and schema corrections. This confirms that the workflow and Jekyll build execute; the audit is deliberately report-only, and a successful check status is not a claim that every external URL is valid. The tuned run was still in progress at the time of this register update. Review the job summary and triage the report before changing the workflow to a blocking gate.

### Remaining research-source uncertainty

- **SoDeV:** previous GitHub source URL returned 404; project identity and current maintainer remain unverified.
- **Pubstrate:** previous GitHub source URL returned 404; no maintained successor is claimed.
- **Library of Congress:** legacy finding-aid PDF URL returned 404; current search portal is linked, but the exact collection record has not been re-identified.
- Other external 403/429/503 responses may be bot blocks or rate limits; they require primary-source verification before being classified as broken or suppressed.

### Website release status

Website PR [#217](https://github.com/donfelohke/donfelohke.github.io/pull/217) remains open at head `9534f75daf6b033208d8a059b8cd4711d295f8ea`. Its static validation and GitHub Pages pull-request validation are green, including the new static-delivery regression checks for the absence of JavaScript, inline handlers, JavaScript URLs, remote iframes and external CSS imports.

The PR has not been merged or deployed. Manual visual, responsive/mobile, keyboard, screen-reader, contrast, reduced-motion/transparency and Kiswahili editorial review remain release gates.

### Account and engineering gates

- Profile display name, bio, location, website, social field, pinned repositories and repository descriptions/topics/homepage URLs still require manual GitHub settings changes and signed-out verification.
- The WARENA Guix and Home service repositories still need pinned channel provenance, package evaluation/build, service activation and compositor-session validation. The source-level export correction and upstream documentation clarification do not substitute for these tests.

The ecosystem revamp remains in progress. This update records verified changes and outstanding work; it does not declare completion.


## 14. Delivery update — 27 November 2026 · current audit state

### Link-audit configuration verified

- Corpus PR #104 corrected the pinned lychee v0.16.1 configuration schema.
- Corpus PR #105 added `lychee.toml` to both pull-request and main-branch push triggers.
- Corpus PR #107 tuned the checker to GET requests, concurrency 4, a 10-second timeout and one retry.
- The tuned PR-branch audit run completed successfully: the ten repository checkouts, IKAI Jekyll build, configuration-path preflight, link-check step and baseline-outcome step all completed successfully.
- A main-branch audit and the audit triggered by this register PR were still running when this note was written.

The audit remains report-only. A successful action run confirms that the workflow executed; it does not certify that every external URL is valid. Review the lychee job summary and classify remaining 404s, timeouts and bot/rate-limit responses before any move to blocking status.

### Latest source corrections

- **GENJE PR #46:** FineDance references now point to the authors' project page; a malformed duplicate FACT link was removed.
- **GENJE PR #47:** the dead Library of Congress PDF path was replaced by the current Finding Aids portal, with the exact collection record explicitly marked unverified.
- **Corpus PR #106:** GIDA CARE Principles reference updated to the current official page; source register records the unresolved Library of Congress identifier.
- **home-service-dwl-guile PR #13:** upstream-only channel and service examples in the preserved Org README are now clearly labelled as provenance, not fork installation instructions.
- **Corpus PR #108:** this execution-register tranche was merged, keeping programme status and remaining gates current.

### Website PR

Website PR #217 remains open at head `9534f75daf6b033208d8a059b8cd4711d295f8ea`. Its static validation and GitHub Pages pull-request validation are green. The page's current fixed-price facts, NAKEBUSEN footer support route and payment safeguards remain present. The static-delivery regression test rejects script elements, inline handlers, JavaScript URLs, remote iframes and external CSS imports.

No production deployment is claimed. Manual rendered visual, mobile, keyboard, screen-reader, contrast, reduced-motion/transparency and Kiswahili editorial checks remain release gates.

This is a current status record, not a completion declaration.


## 15. Link-audit milestone — 27 November 2026

The first tuned **main-branch** ecosystem link-audit run completed successfully:

- Workflow run: [46013602573](https://github.com/donfelohke/feloh-corpus/actions/runs/46013602573)
- All ten repository checkouts completed.
- The IKAI Jekyll site built successfully.
- The nested lychee configuration path preflight passed.
- The Markdown / HTML / Org link-check step and baseline-outcome step completed successfully.

This is evidence that the cross-repository audit pipeline now executes on main with the pinned lychee configuration. It is **not** a certification that every external link is valid: the workflow intentionally remains report-only, and the job summary must be reviewed for 404s, timeouts, rate limits and bot-blocked hosts. No external failures are silently promoted to verified sources.

The next step is to review the generated report, correct confirmed broken references, document hosts that block automated checks, and only then consider making internal-link checks blocking.


## 16. Delivery update — 29 November 2026 · GPL governance and live-page verification

### Ten-repository GPL governance tranche merged

The coordinated GPL and regulatory governance tranche has now merged across all ten repositories:

| Repository | Pull request | Result |
|---|---:|---|
| `feloh-corpus` | [#124](https://github.com/donfelohke/feloh-corpus/pull/124) | Binding GPL decision, preliminary root-licence inventory, conflict-register reconciliation and read-only security/branch-governance audit |
| `WARENA` | [#64](https://github.com/donfelohke/WARENA/pull/64) | GPL policy integration and current CA ULF / Kenyan telecommunications licensing research |
| `NAKEBUSEN` | [#41](https://github.com/donfelohke/NAKEBUSEN/pull/41) | Links to binding software-freedom governance; brand, customer content and third-party rights remain separate |
| `Ikai` | [#50](https://github.com/donfelohke/Ikai/pull/50) | Links to binding policy; research text, participant data and media rights remain separate |
| `Genje` | [#51](https://github.com/donfelohke/Genje/pull/51) | Links to binding policy; music, performance, notation and media rights remain separate |
| `donfelohke.github.io` | [#227](https://github.com/donfelohke/donfelohke.github.io/pull/227) | Maintainer-facing GPL governance reference; no public page or deployment change in this PR |
| `Gallery` | [#32](https://github.com/donfelohke/Gallery/pull/32) | Code licence distinguished from asset-level rights, consent and approval |
| `donfelohke` | [#30](https://github.com/donfelohke/donfelohke/pull/30) | Governance reference; no blanket licence applied to profile text or brand materials |
| engstrand-config/dwl-guile (external) | Historical PR #16 — UNVERIFIED under former owner | GPL policy reference was recorded historically; no current PR attribution |
| engstrand-config/home-service-dwl-guile (external) | Historical PR #16 — UNVERIFIED under former owner | Governance reference was recorded historically; no current PR attribution |

All ten PRs are confirmed merged. Repository validation workflows passed for Corpus, WARENA, NAKEBUSEN, IKAI, GENJE, the website and Gallery. The Corpus knowledge-base validation and report-only ecosystem link-integrity workflow both completed successfully on the Corpus governance commit. No workflow runs were returned for the profile README or the two Guile documentation-only PRs; those changes require manual diff review and do not claim runtime validation.

The binding policy applies to original software controlled by the ecosystem while preserving exact upstream and mixed-licence notices. It does not automatically license documentation, media, data, trademarks, hardware or participant contributions. See Corpus PR #124 and WARENA PR #64 for the specialist records.

### Website source and public-page verification

- Website PR [#217](https://github.com/donfelohke/donfelohke.github.io/pull/217) is confirmed merged. It delivers the full ecosystem homepage hierarchy, the current public-facts reconciliation and static-delivery regression checks.
- Website PR [#229](https://github.com/donfelohke/donfelohke.github.io/pull/229) is confirmed merged as `fa51fa30c697e3f65591906e74ef23efc1f3622b`. Its bilingual possibility-led innovation section is now visible in a fresh public-page extraction at [donfelohke.github.io](https://donfelohke.github.io/).
- The live extraction now contains the current **PRACTICAL ENGAGEMENTS** label and no longer returns the superseded **CAPABILITY AREAS** label. The new section includes both English and Kiswahili copy, the Mars navigation example, a nuanced AI research-history explanation and the Question → Explore → Prototype → Steward discipline.
- This fresh public-page observation resolves the earlier crawler mismatch recorded in website issue [#187](https://github.com/donfelohke/donfelohke.github.io/issues/187) for the content currently checked. It does not substitute for physical-device, keyboard, screen-reader or full visual QA.

### Publication fact authority — current prices verified

The current NAKEBUSEN source catalogue at [`docs/service-catalogue.md`](https://github.com/donfelohke/NAKEBUSEN/blob/main/docs/service-catalogue.md) and the website [Public Facts Register](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/PUBLIC-FACTS-REGISTER.md) agree on the current approved public pricing:

- Retouch & Styling — **KES 700+**, approved starting price.
- Sisterlocs Retie — **KES 1,500+**, approved starting price.
- Artificial Locs Installation — **KES 3,500**, approved fixed price; no plus sign.

A fresh public-page extraction matches those values and the starting-price/fixed-price disclosures. Older dated notes that describe all three amounts as fixed are superseded by the 27 November 2026 service-catalogue clarification and the current Public Facts Register. No price change is required. Preserve the source-of-record hierarchy: the NAKEBUSEN catalogue controls service names, scope and prices; the Public Facts Register controls the public fact claims; the website must match both.

### Current remaining acceptance gates

1. **GitHub account:** manually apply and signed-out verify the profile display name/bio, website/social fields, six pinned repositories, repository descriptions and accurate topics. The integration still does not expose these account-level writes.
2. **Repository security:** obtain an authorized administrative session to inspect legacy branch protection and stage a least-privilege ruleset baseline. The read-only audit found active rulesets only on the website and Corpus; both currently block deletion and non-fast-forward updates only and include a repository-role bypass. Legacy branch-protection reads returned HTTP 403, so their absence is not established.
3. **Guile engineering:** pin the correct Guix channel provenance; evaluate and build packages reproducibly; validate Home service activation, rollback and compositor-session behaviour. Documentation changes are not build/runtime evidence.
4. **Cross-repository links:** inspect the latest report-only link-integrity output. A successful workflow run proves execution, not that every external URL is valid; classify confirmed dead links separately from bot blocks and rate limits before considering a blocking gate.
5. **Website QA:** complete physical-device mobile/desktop review, keyboard navigation, screen-reader/TalkBack, contrast, zoom/reflow, reduced-motion/transparency and human Kiswahili editorial review. Record device, browser, viewport, date and results.
6. **Price source of truth:** resolve the specific KES 700 / KES 1,500 fixed-versus-starting-price discrepancy before any public price edits.

No repository was created, renamed, deleted or archived; no history was rewritten. No account metadata, repository rulesets, legacy branch protection, customer transaction flow or network infrastructure was changed by this tranche.

**Programme status: ACTIVE — governance tranche merged; account, security, Guile runtime, price-source and manual publication gates remain open.**


## 17. Delivery update — 30 November 2026 · audit tooling, Guile source boundary and website QA

### Cross-repository link-integrity audit modernized

Corpus PR [#127](https://github.com/donfelohke/feloh-corpus/pull/127) merged as `bc2dc9f7e52adc48503a9013b97a02e4c68500e0`. The audit now pins lychee-action v2.9.0 / lychee 0.24.2 instead of the old v2.0.0 / lychee 0.16.1, uses the current `include_fragments = "anchor-only"` syntax, preserving the prior anchor-checking scope without expanding to text-fragment checks, retains the Jekyll/Liquid source exclusions and reduces per-host request bursts.

The policy remains report-only. The first upgraded run (#67) exposed a configuration-schema mismatch and was corrected before merge. Upgraded audit run #68 (PR event) and run #69 (main push) were still running at the time of this register update. Do not claim that all links are valid, do not classify unresolved 403/429/5xx responses as dead links, and do not promote the workflow to a required gate until the completed report has been reviewed and false positives separated from genuine missing targets.

### Guile / WARENA package-source boundary recorded

The 30 November 2026 record attributed a home-service PR #17 and a separate WARENA-maintained dwl-guile fork to @donfelohke. The 21 December authenticated ownership audit supersedes that attribution: dwl-guile is an external fork of djpohly/dwl under engstrand-config; home-service-dwl-guile is an independently maintained external repository, not a fork. The old PR #17 and commit e084c0bf649d88d21976754cd1e86807ed8554a8 cannot be resolved under the former owner and are not reattributed.

The prior technical statements about a WARENA-owned fork head, ahead/behind counts, merge base, local package version and default package source are **UNVERIFIED historical assertions** for the claimed owner. Do not use them as current dependency or build facts. Re-evaluate the external repositories at exact current revisions before relying on package-source, Guix evaluation, activation or runtime conclusions.

### Website source-level QA

Website issue [#187](https://github.com/donfelohke/donfelohke.github.io/issues/187) now records source checks on `index.html` commit `921ba39a47c16e0d97255e227885403c5f512579` and `assets/css/site.css`:

- 29 unique IDs; 11 in-page fragment links all resolve.
- No script tags, forms or image elements in the HTML source.
- Semantic landmarks, skip link, English/Kiswahili language attributes, native language radio controls and focus-visible styling are present.
- Adaptive light/dark styling, reduced-motion and reduced-transparency rules are present.
- A potential assistive-technology grouping risk is recorded: language radio inputs are outside their visible fieldset. Verify with NVDA and TalkBack before changing the no-JavaScript control structure.

These checks are source-level only. Rendered contrast, zoom/reflow, physical mobile/desktop, focus traversal, actual screen-reader order and visual consistency remain unverified. No production website source was changed.

### Remaining acceptance gates

1. Manual GitHub profile/bio/social/pins and repository descriptions/topics/homepage metadata, followed by signed-out verification.
2. Authorized review of legacy branch protection and staged least-privilege rulesets; legacy protection reads previously returned HTTP 403, so their absence is not established.
3. Pinned Guix environment and reproducible package evaluation/build, Home generation/activation/rollback and compositor-session tests.
4. Complete and classify the upgraded link audit report before considering any blocking CI gate.
5. Physical-device responsive, keyboard, screen-reader/TalkBack, contrast, reduced-motion/transparency and human Kiswahili review.
6. Confirm account and security settings only through an authorized administrative session; no account metadata or branch protections were changed by this tranche.

No repositories were created, renamed, deleted or archived; no history was rewritten. No production prices, transaction flows, website content, account settings, repository rulesets, legacy branch protections, hardware or network infrastructure were changed.

**Programme status: ACTIVE — documentation and audit-tooling tranche merged; account, security, Guix runtime, link-report and manual browser/assistive-technology acceptance gates remain open.**


## 8. Coordinated alignment update · 2 December 2026

### Canonical architecture

The [Beauty × Movement — Ecosystem Architecture](BEAUTY-MOVEMENT-ECOSYSTEM-ARCHITECTURE-2026-12-02.md) is the current strategic framework. It distinguishes BEAUTY and MOVEMENT across Science & Technology and Business; maps WARENA MOVEMENT as a developing technical programme; preserves GENJE ZA WARENA as cultural and creative expression; and defines IKAI = NAKEBUSEN + WARENA as integration R&D / WIP.

**ONLY NAKEBUSEN TRANSACTS.** The wider matrix is a research and opportunity map, not an announcement that salons, cosmetics, retail, wholesale, manufacturing, beauty shows, hackathons, performance programmes or products are already operating.

### Website implementation

Website PR #241 remains open and unmerged. The current branch now includes a stronger loc-care hook/proposition/sinker, desktop masthead navigation, bilingual WARENA and GENJE content, +254 contact formatting, KES and Kenya localisation, current public-facts clarifications and an experience-refinement record. The homepage remains NAKEBUSEN-first; IKAI is not presented as a public service.

Release remains gated on execution of repository tests, responsive and accessibility review, language-state parity, external-link handoff checks and verified Pages deployment.

### Account and repository metadata

The GitHub account's current display name was observed as **F3L0H #HisGenjeness**. The profile README and six practice/source READMEs have been aligned through reviewable branches. The connected GitHub tools do not expose writes for account profile fields, pinned repositories, repository descriptions, topics or homepage metadata. Copy-ready settings and the six-repository pin order are documented in [GitHub Account Revamp — Manual Settings and Copy](GITHUB-ACCOUNT-REVAMP-MANUAL-SETTINGS-2026-11-24.md). No manual metadata changes are claimed as applied.

### Repository work delivered for review

- Website: PR #241 updated in place; no merge or production deployment performed.
- FELOH Corpus: architecture orientation, documentation index and account-settings guide updated on a dedicated branch.
- Profile README: founder introduction and practice architecture updated.
- NAKEBUSEN: README clarifies its contribution to IKAI integration without adding public services.
- WARENA: README defines WARENA MOVEMENT and IKAI integration boundaries.
- IKAI: README foregrounds the integration proposition and R&D maturity.
- GENJE: README distinguishes creative/cultural expression from WARENA MOVEMENT engineering.

All specialist changes remain on dedicated branches pending PR review. No repository was renamed, deleted, relicensed or merged by this update.
