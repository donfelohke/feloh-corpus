# FELOH Ecosystem Documentation Register

**Register ID:** FELOH-MANIFEST-001  
**Initial audit date:** 2026-12-03  
**Latest refresh:** 2026-12-06  
**Ownership correction:** 2026-12-21 — the ten-source research scope is eight @donfelohke-owned repositories plus two external engstrand-config references.
**Status:** HISTORICAL TEN-SOURCE INVENTORY (EIGHT OWNED + TWO EXTERNAL); SELECTED METADATA, README, TREE AND WORKFLOW SOURCE REVIEW COMPLETED; FULL DOCUMENTATION QUALITY AUDIT IN PROGRESS  
**Authority:** FELOH Corpus; specialist repositories remain authoritative for their own implementation and operational records.  
**Principle:** ONE CORPUS → MANY VIEWS → ONE PRACTICE.

## 1. Purpose

This register is the operational inventory for the FELOH documentation programme. It records repository roles, current evidence, documentation ownership, open review work and the next audit gates.

It extends the existing `docs/corpus-manifest.yml`; it does not create a second manifest or replace existing canonical records. This is a point-in-time baseline, not a claim that all files, workflows, settings, deployments or technical behaviour have been audited.

## 2. Authority and scope

- **FELOH Corpus** owns shared identity, terminology, governance, cross-project architecture, evidence standards, decision provenance and repository navigation.
- **NAKEBUSEN** owns its business facts, approved service catalogue, customer terms, operations and transaction safeguards.
- **WARENA** owns systems-engineering research, architecture, infrastructure, technical specifications, reproducibility and operational procedures.
- **IKAI** owns reflective-computing research, experiment protocols, privacy boundaries and prototype evidence.
- **GENJE** owns creative practice, authored works, movement, performance, production and creative provenance.
- **Gallery** owns asset provenance, rights, consent and release approval records.
- **Profile and public website** are audience-facing publication surfaces; they must defer to the relevant source records.
- **dwl-guile** and **home-service-dwl-guile** are supporting WARENA engineering repositories, not independent practice or commercial domains.

**Commercial boundary: ONLY NAKEBUSEN TRANSACTS.**

## 3. Ten-repository baseline

Repository metadata and recursive Git trees were queried on 2026-12-03. All ten repositories are public, use `main` as the default branch, and the connected account reports administrative and push permissions. All ten README files were fetched. Recursive trees returned without truncation. The inventory totals 735 tracked tree entries across the ten repositories. A fresh 2026-12-03 path recount found 449 entries under `docs/`, `doc/` or `wiki/` (including directories), containing 433 files; an additional 73 entries under top-level `research/` contain 60 files. Thus 493 documentation/research files are present in those locations. Workflow source files were inspected and selected run histories were reviewed; this remains a point-in-time inventory, not a completed quality audit. Tree counts do not establish documentation quality, branch rules, security posture, deployment state or runtime correctness.

| Repository | Documentation authority / role | Baseline evidence | Next audit gate |
|---|---|---|---|
| `donfelohke/feloh-corpus` | Shared constitution, canon, terminology, evidence, provenance and cross-repository index | Repository metadata, README, docs index, existing corpus manifest and wiki-system proposal inspected | Full document-tree reconciliation; source/claim/decision links; workflow and link checks; reconcile current draft PR #142 |
| `donfelohke/NAKEBUSEN` | Loc-care enterprise, service catalogue, customer terms and operations | Repository metadata and README inspected | Full service/operations docs audit; reconcile source-of-truth prices and package scope; verify customer-safety and privacy controls |
| `donfelohke/WARENA` | Systems R&D, computing, infrastructure, engineering and technical governance | Repository metadata and README inspected | Full architecture/specification inventory; inspect CI/build/recovery evidence; review open PRs #77 and #78 independently |
| `donfelohke/Ikai` | Reflective-computing research, protocols, privacy and prototype evidence | Repository metadata and README inspected | Full research/experiment index; Pages remains a separate deployment gate; inspect validation evidence |
| `donfelohke/Genje` | Creative expression, movement, music, livecoding, performance and provenance | Repository metadata and README inspected | Full creative-work and rights/provenance audit; distinguish research, rehearsal, finished work and cleared release |
| `donfelohke/Gallery` | Asset provenance, rights, consent, curation and release approval | Repository metadata and README inspected | Audit each asset record and approval state; do not infer permission from possession or public availability |
| `donfelohke/donfelohke` | Founder identity, profile README and repository navigation | Repository metadata and README inspected | Check links, pins/descriptions/topics and account settings; account-level edits may require manual action |
| `donfelohke/donfelohke.github.io` | Public, bilingual, text-first website; NAKEBUSEN-first customer entry | Repository metadata and README inspected | Audit public facts against NAKEBUSEN source records; inspect build, accessibility, browser/device and live deployment evidence separately |
| `donfelohke/dwl-guile` | Supporting Guile-configurable dwl compositor engineering | Repository metadata and README inspected | Inspect source, dependency/channel provenance, CI, build reproducibility, test strategy and runtime qualification |
| `donfelohke/home-service-dwl-guile` | Supporting GNU Guix Home integration for dwl-guile | Repository metadata and README inspected | Inspect upstream lineage, Guix channel provenance, evaluation/build/activation, CI and rollback evidence |

### 3.1 Recursive tree and workflow inventory

| Repository | Tree entries | `docs/` or `wiki/` entries | GitHub Actions workflows |
|---|---:|---:|---|
| FELOH Corpus | 207 | 120 | 2 |
| NAKEBUSEN | 49 | 38 | 1 |
| WARENA | 101 | 88 | 1 |
| IKAI | 92 | 58 | 1 |
| GENJE | 49 | 38 | 1 |
| Gallery | 26 | 11 | 1 |
| Profile | 12 | 6 | 0 |
| Public website | 129 | 77 | 3 |
| dwl-guile | 42 | 7 | 0 |
| home-service-dwl-guile | 28 | 6 | 0 |
| **Total** | **735** | **449** | **10** |

The `docs/`, `doc/` or `wiki/` count is a path-prefix count and includes directories; it is not a count of substantive Markdown pages or a quality score. A separate file-only count found 433 files in those locations. Top-level `research/` adds 73 tree entries, including 60 files. Workflow counts are files found under `.github/workflows/`, not passing checks.

Observed workflow filenames:
- Corpus: `ecosystem-link-integrity.yml`, `knowledge-base-validation.yml`.
- NAKEBUSEN, WARENA, IKAI, GENJE and Gallery: `validate.yml` in each repository.
- Public website: `html-check.yml`, `pages.yml`, `site-checks.yml`.
- Profile, dwl-guile and home-service-dwl-guile: no workflow files found under `.github/workflows/` in the current recursive tree.

The ten located workflow files were opened and inspected at source level. Initial design observations:
- Corpus has a scheduled / PR / push cross-repository link-integrity workflow and a separate knowledge-base validation workflow. The latter asserts required documentation and canonical wording; it is not a substitute for source-level correctness or a complete semantic review.
- NAKEBUSEN, WARENA, GENJE and Gallery each have a repository validation workflow focused substantially on required documentation and canonical-boundary assertions. These checks are useful regression guards but do not, by themselves, validate business operations, system builds, creative releases or asset permissions.
- IKAI's workflow validates the static portal, checks for prohibited script/iframe patterns, builds the Jekyll site and has a fail-closed deployment condition requiring an explicit repository variable.
- The public website has static unit/regression checks and a GitHub Pages build/deploy workflow. A separate site-check workflow also runs source tests; overlapping workflow responsibility should be reviewed for maintainability.
- Profile, dwl-guile and home-service-dwl-guile have no workflow files under `.github/workflows/` in their current trees. This is an identified validation-coverage gap, not an automatic instruction to add CI without first defining meaningful checks.

Workflow source inspection is not a run-history audit. Latest run results, branch protection / required checks, dependency/security scanning and actual build/runtime evidence remain unverified. No conclusion about CI health or build reproducibility is drawn from file presence or YAML contents alone.

## 4. Current pull-request register

Pull-request states and checks were refreshed on 2026-12-03.

| Repository | PR | Current state | Handling |
|---|---|---|---|
| FELOH Corpus | [#136](https://github.com/donfelohke/feloh-corpus/pull/136) | Closed, not merged; diverged from `main` | Superseded by replacement PR #142; five-file programme carried forward. |
| FELOH Corpus | [#141](https://github.com/donfelohke/feloh-corpus/pull/141) | Open, draft; clean and mergeable; two Actions checks passed at inspected head | Documentation register and existing corpus-manifest update. |
| FELOH Corpus | [#142](https://github.com/donfelohke/feloh-corpus/pull/142) | Open, draft; clean and mergeable; both Actions checks passed after CI correction; all ten repositories checked out | Reconciled documentation programme; also corrects PR-time all-repository local-link coverage. |
| WARENA | [#77 — NeXT/GNUstep/DEVA3/MAVERIK research](https://github.com/donfelohke/WARENA/pull/77) | Open; documentation-baseline check passed; review comments submitted | Improve bibliographic metadata, source types, commit pins and claim-to-source mapping. |
| WARENA | [#78 — Gate B GNUstep/Gershwin qualification](https://github.com/donfelohke/WARENA/pull/78) | Open; documentation-baseline check passed; review comments submitted | Gate B remains NOT PASSED until package, build, runtime and recovery evidence exists. |
| Public website | [#247 — Superseded Eldoret directions](https://github.com/donfelohke/donfelohke.github.io/pull/247) | Open, draft; clean and mergeable; Static Site Validation, Site Checks and GitHub Pages build passed | Removes obsolete Plus Code from legacy docs; no public HTML change. |
| Profile | [#38 — Documentation link validation](https://github.com/donfelohke/donfelohke/pull/38) | Open, draft; local-link workflow passed | Documentation-only validation; no profile content change. |
| engstrand-config/dwl-guile (external) | Historical PR #20 — UNVERIFIED under former owner | Former-owner state and CI claim not independently verifiable | Documentation-only validation; no build/runtime claim. |
| engstrand-config/home-service-dwl-guile (external) | Historical PR #21 — UNVERIFIED under former owner | Former-owner state and CI claim not independently verifiable | Documentation-only validation; Guix evaluation/build/runtime remain separate. |

NAKEBUSEN PR #51 and public website PR #241 both merged on 2026-12-02. Their source merges do not establish live deployment or post-merge manual QA.

## 5. Documentation standard

Substantive documentation should use the smallest structure that makes it maintainable and verifiable:

1. **Purpose and scope** — what the record covers and excludes.
2. **Status and authority** — canonical, research, proposal, prototype, validated, deployed, historical or superseded.
3. **Requirements / findings** — explicit, bounded and attributable.
4. **Evidence and provenance** — sources, versions, dates, authorship, permissions and limitations.
5. **Implementation relationship** — distinguish requirements and plans from actual code/configuration.
6. **Validation** — exact environment, method, result, logs or reproducible command where applicable.
7. **Risks and open questions** — unknowns remain visible.
8. **Related records** — link to the authoritative specialist source rather than copy it.
9. **Change history** — dated decisions and supersession trail.

Use stable identifiers where they materially improve traceability. Do not add metadata ceremony to trivial notes. Do not invent reviewer identities, review dates, test results or evidence.

## 6. Evidence and lifecycle vocabulary

Keep evidence status separate from work lifecycle.

**Evidence:** `VERIFIED`, `INTERPRETATION`, `OPINION`, `UNVERIFIED`, `DISPUTED`, `UNKNOWN`.

**Lifecycle:** `LIVE`, `PROTOTYPE`, `RESEARCH`, `CONCEPT`, `HISTORICAL`, `SUPERSEDED`, `UNKNOWN`.

A merged document is not proof of implementation. A passing documentation check is not proof of runtime behaviour. A design render is not a physical prototype. A prototype is not a released product. A repository or public URL is not proof that a service is operational.

## 7. Cross-project rules to preserve

- Preserve provenance, original authorship, upstream licences and history.
- Reuse and interoperate with mature projects before proposing new components.
- Keep local-first, libre-first and human-control requirements in the relevant WARENA / IKAI technical records.
- Do not publish customer records, credentials, secrets or private correspondence in public repositories.
- Do not publish Gallery assets without explicit rights, consent and channel approval.
- Keep nails and braiding as private on-demand NAKEBUSEN capabilities; do not elevate them into public menu items.
- Keep IKAI labelled research / work in progress unless a specific prototype or release is evidenced.
- Keep GENJE creative authorship distinct from WARENA engineering enablement.
- Do not turn the shared corpus into a duplicate implementation manual.
- Do not document competitor catalogues by default; use research to improve the ecosystem's own quality, service, systems and execution.

## 8. Programme sequence

| Priority | Work package | Completion evidence |
|---|---|---|
| P0 | Canon and authority reconciliation | No unresolved conflicting source-of-truth statements for shared facts; conflicts explicitly registered |
| P1 | Full repository file-tree inventory | Dated tree/file register for all ten repositories |
| P2 | Documentation coverage and quality audit | Per-repository gaps, stale links, duplicates, missing ownership and maturity labels |
| P3 | Workflow, build and validation audit | Actual workflow files, latest runs, tests and environment evidence inspected |
| P4 | Focused documentation improvements | Small, reviewable PRs in the owning repositories |
| P5 | Cross-repository link and metadata validation | Reproducible automated checks and actionable reports |
| P6 | Publication and preservation | Approved public/private boundary, export/checksum plan and tested restoration procedure |

## 9. Immediate next actions

1. Track Corpus PRs #141 and #142 separately; #136 is closed and superseded. WARENA #77/#78 have received non-approval review comments.
2. Inspect all ten repository trees and documentation/workflow directories before proposing a shared template migration.
3. Reconcile the Corpus manifest and this register after the full-tree pass.
4. Audit specialist source records in this order: NAKEBUSEN customer/service truth; WARENA engineering truth; IKAI research truth; GENJE creative provenance; Gallery rights/consent.
5. Inspect website and profile only as publication surfaces, with their source facts checked against specialist records.
6. Produce repository-specific, evidence-backed PRs. Preserve existing histories and do not commit directly to `main`.

## 10. Audit limitations

This 2026-12-03 baseline verifies repository metadata, all ten README files, recursive Git trees (735 entries, no truncated responses), documentation path counts, all ten located workflow files at source level, selected workflow run logs, selected Corpus documents, and current PR states. It does **not** yet verify:

- substantive content and quality of every file or nested documentation directory;
- all workflow run histories or required-check / branch-protection enforcement;
- branch protection / ruleset configuration;
- dependency, licence or security scans;
- build reproducibility, runtime operation or hardware compatibility;
- website browser/device/accessibility behaviour or live deployment;
- Gallery asset rights and consent item-by-item;
- account-level profile pins, descriptions or topics.

These are open audit tasks, not presumed failures. Update this register only when the corresponding evidence has been inspected.

---

**Governing rule:** Documentation describes what is known, decided, implemented and tested—without collapsing those states into one another.


## 11. Newly identified CI coverage defect

The Corpus `ecosystem-link-integrity.yml` workflow was inspected through the PR #142 run log. On pull-request events, the nine specialist/public repositories were skipped at checkout and Lychee scanned only `repositories/feloh-corpus` in offline mode. The workflow's job name therefore overstated PR coverage. A correction has been committed to the replacement documentation branch in PR #142: all ten repositories are checked out for PRs and local Markdown/HTML/Org link checks target the complete repository set. The updated workflow's own run must confirm that all nine non-Corpus checkout steps execute before this correction is considered validated. Scheduled/manual/default-branch runs continue to perform the network-enabled scan.

The correction is not yet merged and does not establish external-link validity, semantic correctness, or full documentation quality.


## 12. Branch governance and workflow-run snapshot

A ruleset inventory was retrieved for all ten repositories on 2026-12-03. Only two active `main` rulesets were returned: FELOH Corpus and the public website. Each currently prevents branch deletion and non-fast-forward updates; neither ruleset specifies required pull-request approvals or required status checks. Both allow the repository role used by the connected account to bypass the ruleset at all times. The other eight repositories returned no repository rulesets.

The legacy branch-protection endpoint returned HTTP 403 (resource not accessible by this integration). Therefore this register does not claim that legacy branch-protection settings are absent; they remain unverified.

Latest workflow-run snapshots showed successful main-branch validation for NAKEBUSEN, WARENA, GENJE, IKAI, Gallery and the public website. FELOH Corpus validation was running on the updated register branch when inspected. Profile, dwl-guile and home-service-dwl-guile had no main-branch workflows/runs at initial inventory. Draft documentation-only link-validation workflows are now proposed in PRs #38, #20 and #21 respectively; #38 and #20 passed, while #21 was still running at the latest check.

**Recommendation:** review required PR approvals, required status checks, administrator bypass policy and code-owner review as explicit governance decisions. Do not activate rules until each repository has meaningful checks and a documented recovery/bypass procedure. This is a finding and recommendation, not a settings change.


## 13. Existing citation and claim infrastructure

A targeted inventory of the current Corpus reference files found:

| Record | Extracted inventory | Interpretation |
|---|---:|---|
| `docs/source-register.md` | 127 distinct `SRC-` identifiers; 133 unique URLs | Existing cross-domain source register; records vary in depth and are not all independently re-verified in this audit. |
| `docs/claim-register.md` | 15 claim headings on current `main` | One duplicate identifier (`CLM-0013`) was found; PR #142 corrects the second record to `CLM-0016`, producing 16 unique claims after merge. |
| `research/bibliography/master-bibliography.md` | 8 individually annotated external entries; 9 internal source-family inventory targets | Explicitly an initial working bibliography, not an exhaustive catalogue. |
| `docs/REFERENCE-INDEX.md` | Navigation index | Links to research and specialist records; not itself a source bibliography. |

Existing subject bibliographies include African sovereignty and compute arts. The programme should extend these and the source register rather than create another competing bibliography. The next source-audit pass must reconcile source IDs, full bibliographic metadata, exact versions/access dates, claim-level support, contradictory evidence and review status. A URL being present in a document does not establish that the source was read, verified or supports every adjacent claim.


## 11. Current refresh · 6 December 2026

This section updates the point-in-time inventory and review state without rewriting the original 3 December baseline.

### 11.1 Current main-branch tree snapshot

All ten repository trees were fetched recursively from their current `main` branches on 2026-12-06. All responses were complete and not truncated.

| Repository | Tree entries | Files | `docs/`, `doc/`, `wiki/` files | Top-level `research/` files | Workflows |
|---|---:|---:|---:|---:|---:|
| `donfelohke/donfelohke` | 12 | 11 | 6 | 0 | 0 |
| `donfelohke/donfelohke.github.io` | 129 | 119 | 76 | 14 | 3 |
| `donfelohke/NAKEBUSEN` | 49 | 46 | 38 | 0 | 1 |
| `donfelohke/WARENA` | 101 | 95 | 86 | 0 | 1 |
| `donfelohke/feloh-corpus` | 210 | 180 | 118 | 35 | 2 |
| `donfelohke/Ikai` | 92 | 75 | 51 | 11 | 1 |
| `donfelohke/Genje` | 49 | 45 | 37 | 0 | 1 |
| `donfelohke/Gallery` | 26 | 23 | 11 | 0 | 1 |
| `donfelohke/dwl-guile` | 42 | 36 | 7 | 0 | 0 |
| `donfelohke/home-service-dwl-guile` | 28 | 25 | 6 | 0 | 0 |
| **Total** | **738** | **655** | **436** | **60** | **10** |

The 436 documentation files are under `docs/`, `doc/` or `wiki/`; the 60 research files are under top-level `research/`. The combined current count is **496 files** in those locations. These are path-based inventory counts, not a count of all possible documentation-like files, a content-quality score or evidence that each file is current. The 3 December counts remain valid for that earlier snapshot and are not overwritten.

### 11.2 README and documentation-entry review

On 6 December, the current root README and the existing `docs/QUALITY-AND-ASSURANCE-2026-12-03.md` were fetched for all ten repositories.

Findings:
- All ten repositories have a project-specific quality/assurance document.
- Nine of ten root READMEs already link to the portfolio-wide documentation and assurance standard.
- The profile repository lacked a `docs/README.md` navigation index and did not link to the shared standard. Profile PR [#39](https://github.com/donfelohke/donfelohke/pull/39) adds both; it is open and unmerged.
- The other repositories already expose documentation indexes and shared-standard links in their root READMEs. Their specialist quality documents should be retained and improved only where a content-level finding justifies a change.
- These README and assurance-document reads are a targeted entry-point review, not a line-by-line review of all 496 documentation/research files.

### 11.3 Documentation standard update

Corpus PR [#146](https://github.com/donfelohke/feloh-corpus/pull/146) updates the existing portfolio-wide quality standard in place. It adds document classification, metadata guidance, research dossier structure, claim-to-evidence traceability, source provenance, community/Indigenous knowledge stewardship, AI-assisted research accountability, correction/supersession rules and conversation-to-document handling.

Both current-head Corpus checks passed:
- [Knowledge base documentation validation](https://github.com/donfelohke/feloh-corpus/actions/runs/47597066103).
- [Ecosystem link integrity baseline](https://github.com/donfelohke/feloh-corpus/actions/runs/47597066099).

This PR changes the existing standard; it does not introduce another manifest or replace `FELOH-MANIFEST-001`.

### 11.4 Website documentation reconciliation

Website PR [#247](https://github.com/donfelohke/donfelohke.github.io/pull/247) now changes eleven documentation/research files. In addition to the location corrections, it reconciles outdated fixed-price statements and superseded homepage recommendations in legacy records.

The PR branch was re-fetched after changes. The targeted legacy publication architecture no longer contains the old KES 700+ / KES 1,500+ claims, and the UI/UX research supersession note now reflects the NAKEBUSEN-first page and current fixed prices.

The latest inspected workflow runs for commit `ad973add76030281e0228a9a0b9bb0813b776765` passed:
- Static site validation.
- Site checks.
- GitHub Pages build.

A subsequent documentation-only commit `1a73c43124aec03fa4f42a490bd9b0c6812739ae` removed one additional stale starting-price sentence. Its own workflow run was not yet visible at the time of this refresh. No live-site deployment or manual browser QA is claimed from these PR checks.

### 11.5 Current open review work

| Repository | PR | Scope | Current handling |
|---|---:|---|---|
| FELOH Corpus | [#141](https://github.com/donfelohke/feloh-corpus/pull/141) | Documentation register and existing manifest extension | This register; preserve as the audit trail |
| FELOH Corpus | [#142](https://github.com/donfelohke/feloh-corpus/pull/142) | Reconciled ecosystem documentation and all-repository PR link validation | Review independently; do not assume merge |
| FELOH Corpus | [#143](https://github.com/donfelohke/feloh-corpus/pull/143) | Land Before Kenya / Turkana Basin research atlas | Research review; not a completed national history |
| FELOH Corpus | [#146](https://github.com/donfelohke/feloh-corpus/pull/146) | Portfolio documentation and research integrity standard | Both current-head checks passed; draft |
| Public website | [#247](https://github.com/donfelohke/donfelohke.github.io/pull/247) | Location, price and legacy-copy reconciliation | Checks passed on prior head; latest commit requires fresh run confirmation |
| Profile | [#38](https://github.com/donfelohke/donfelohke/pull/38) | Documentation-link workflow | Draft; separate from profile index update |
| Profile | [#39](https://github.com/donfelohke/donfelohke/pull/39) | Documentation index and README navigation | Draft; no workflow run available on current main baseline |
| WARENA | [#77](https://github.com/donfelohke/WARENA/pull/77) | NeXT/GNUstep/DEVA3/MAVERIK research | Review comments remain; assess evidence and scope |
| WARENA | [#78](https://github.com/donfelohke/WARENA/pull/78) | Gate B GNUstep/Gershwin qualification | Review comments remain; no package/build/runtime qualification claimed |
| engstrand-config/dwl-guile (external) | Historical PR #20 — UNVERIFIED under former owner | Documentation-link workflow | Former-owner reference; not a verified external PR |
| engstrand-config/home-service-dwl-guile (external) | Historical PR #21 — UNVERIFIED under former owner | Documentation-link workflow | Former-owner reference; not a verified external PR |

All listed PRs remain unmerged in this refresh. Their presence is not evidence of approval or deployment.

### 11.6 Remaining audit boundary

Still not completed:
- Line-by-line content audit of all 496 documentation/research files.
- Full cross-repository source/claim citation verification.
- Complete issue, commit and release history review for every repository.
- Full workflow history and required-check enforcement review.
- Branch protection/ruleset review beyond previously verified accessible endpoints.
- Item-level Gallery rights, consent and cultural-context audit.
- NAKEBUSEN operational and regulatory evidence review beyond the current source records.
- WARENA build/runtime qualification and hardware validation.
- IKAI experiment and privacy evidence review.
- GENJE work-level authorship, rights and release review.
- Manual website/profile accessibility, browser/device and live deployment verification.

This refresh does not claim the entire corpus has been rewritten. The next updates should be driven by specific discrepancies, missing evidence, broken links or genuinely incomplete documentation—not blanket file replacement.


### 11.7 Specialist content-audit tranche · 6 December 2026

The first substantive specialist content pass has now inspected the current `main` entry points and selected source-of-truth records in NAKEBUSEN and WARENA. This is a focused audit tranche, not a line-by-line review of either repository's complete documentation set.

**NAKEBUSEN:** the root README, documentation index, quality/assurance record, service catalogue, fixed-price decision, customer journey, service operations, privacy policy and Eldoret regulatory research were inspected. The service catalogue and owner decision were consistent, but `docs/SERVICE-OPS.md` still described the three services as starting prices and retained a superseded locality phrase. The regulatory research record also retained earlier variable-price claims. NAKEBUSEN PR [#55](https://github.com/donfelohke/NAKEBUSEN/pull/55) corrects the operations note, expands privacy/media handling controls and adds a dated supersession notice to the historical regulatory record. Its documentation-baseline workflow passed on the inspected PR head. This does not establish legal compliance, service readiness or a complete customer-data audit.

**WARENA:** the root README, documentation index, quality/assurance record, Technology Constitution, Stack Register, Evidence Status, Validation, Architecture, Gate A plan, research update, Governance and Contributing records were inspected. The central engineering policies already make strong distinctions between research, upstream existence, builds, runtime and deployment. The remaining weakness was a compact validation contract and explicit statuses for not-tested, failed and superseded evidence; the stack register also contains dated October/November snapshots that must be revalidated before implementation. WARENA PR [#79](https://github.com/donfelohke/WARENA/pull/79) strengthens those records without changing the Technology Constitution or claiming new upstream verification. Its documentation-baseline workflow passed on the inspected PR head. Existing WARENA PRs #77 and #78 were left untouched.

Both new PRs are open, draft and unmerged. The current main branches were not modified. No host, customer data, payment system, production site, package, firmware or service was changed. Full semantic review, source re-verification, specialist runtime qualification and remaining repository audits are still open.


## 12. Portfolio and research update · 12 December 2026

This addendum updates the 3 December baseline without rewriting the historical tree counts or claiming that every file has received a content audit.

### 12.1 Portfolio front doors and documentation assurance

The public-facing README/front-door documentation has been refreshed or reconciled across all ten repositories: FELOH Corpus, WARENA, NAKEBUSEN, IKAI, GENJE, Gallery, the founder profile, the public website repository, dwl-guile and home-service-dwl-guile.

Documentation-link validation workflows are now present in the profile and both supporting Guile repositories. Selected documentation-baseline, knowledge-base and static-publication checks passed on the merged changes. These checks establish repository and CI state only; they do not establish runtime behaviour, live-site deployment, accessibility conformance or hardware qualification.

### 12.2 Merged research and governance additions

The current main branches now include:
- The 77-domain Expanded Cross-Disciplinary Subject Atlas.
- WARENA GNU Guix foundation, security, configuration and extensibility research.
- World & Africa Today geopolitical programme expansion.
- NAKEBUSEN name, meaning and Turkana evidence update, preserving the distinction between historical and contemporary attestations and unresolved morphology.
- African economic sovereignty comparative assessment.
- Portfolio documentation and research-integrity standard.
- WARENA technology qualification matrix, Gate B GNUstep/Gershwin plan, and NeXTSTEP/GNUstep/DEVA3/GNU-MAVERIK/native spatial research.
- NAKEBUSEN Brand Foundation Dossier and Research & Quality Overhaul.
- Gallery asset-governance and fixed-price copy references.

These are research, documentation and qualification records at their stated maturity. They do not establish completed research across all domains, a live AI deployment, a Guix host migration, a released IKAI product or a new NAKEBUSEN service.

### 12.3 Current commercial and technical boundaries

- **NAKEBUSEN:** specialist loc-care enterprise; public prices remain fixed at KES 700, KES 1,500 and KES 3,500 for the listed service scopes. No unverified M-PESA till, paybill or merchant identifier is published. No payment API, STK push, automated payment verification, booking engine or live-availability claim is implied.
- **WARENA:** distinct engineering and infrastructure practice; technical research does not create a second NAKEBUSEN checkout or public service menu. No host installation, firmware change, migration or production deployment is claimed by the documentation updates.
- **IKAI:** reflective-computing research; no released product or diagnostic/identification capability is claimed.
- **GENJE:** creative and embodied expression; asset publication remains subject to provenance and rights approval through Gallery.
- **FELOH Corpus:** shared governance, evidence, terminology and navigation; specialist repositories retain authority for their detailed records.

### 12.4 Open pull requests at the 12 December snapshot

The current open Corpus review queue is recorded in `docs/corpus-manifest.yml` under `pull_requests_as_of_2026_12_12`. It contains older research and consolidation branches that require individual review, rebase or supersession decisions. An open PR is not an approved change; a green documentation workflow is not evidence of substantive research validity.

### 12.5 Remaining audit boundary

Still pending:
- A fresh recursive tree inventory of all ten repositories after the 12 December merges.
- Full line-by-line review of the historical 496 documentation/research files in the 6 December snapshot, plus subsequent additions.
- Full source-to-claim verification and independent review of contested historical, linguistic, market and geopolitical claims.
- Branch protection, ruleset and required-check enforcement review.
- Full workflow history, licence compatibility and security review.
- Gallery item-level rights, consent and cultural-context review.
- NAKEBUSEN regulatory and field validation beyond the current research records.
- WARENA build/runtime and hardware qualification.
- IKAI experiment, privacy and participant-consent evidence.
- GENJE work-level authorship, rights and release review.
- Manual accessibility, browser/device and live deployment verification.

The 12 December work improved repository navigation, documentation assurance and research routing. It did not complete the FELOH Corpus audit or authorise production changes.
