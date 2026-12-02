# FELOH Ecosystem Documentation Register

**Register ID:** FELOH-MANIFEST-001  
**Audit date:** 2026-12-03  
**Status:** TEN-REPOSITORY METADATA, README, RECURSIVE TREE AND WORKFLOW-FILE REVIEW COMPLETED; WORKFLOW RUN / FULL DOCUMENTATION QUALITY AUDIT IN PROGRESS  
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

Repository metadata and recursive Git trees were queried on 2026-12-03. All ten repositories are public, use `main` as the default branch, and the connected account reports administrative and push permissions. All ten README files were fetched. Recursive trees returned without truncation. The inventory totals 735 tracked tree entries across the ten repositories. Workflow files were located, but their contents and run histories have not yet been fully audited. Tree counts do not establish documentation quality, branch rules, security posture, deployment state or runtime correctness.

| Repository | Documentation authority / role | Baseline evidence | Next audit gate |
|---|---|---|---|
| `donfelohke/feloh-corpus` | Shared constitution, canon, terminology, evidence, provenance and cross-repository index | Repository metadata, README, docs index, existing corpus manifest and wiki-system proposal inspected | Full document-tree reconciliation; source/claim/decision links; workflow and link checks; reconcile current draft PR #136 |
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
| dwl-guile | 42 | 4 | 0 |
| home-service-dwl-guile | 28 | 6 | 0 |
| **Total** | **735** | **446** | **10** |

The `docs/` or `wiki/` count is a path-prefix count, not a quality score or count of substantive Markdown pages. Workflow counts are files found under `.github/workflows/`, not passing checks.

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

## 4. Current open pull-request register

Open PRs were searched on 2026-12-03.

| Repository | PR | Current state | Handling |
|---|---|---|---|
| FELOH Corpus | [#136 — Brand ecosystem research, identity standards and implementation registers](https://github.com/donfelohke/feloh-corpus/pull/136) | Open, draft; 5 files, 1,131 additions; mergeability not confirmed | Review as an existing substantive tranche. Do not duplicate its brand, strategy, legal/IP or digital-audit documents. |
| WARENA | [#77 — NeXT, GNUstep, DEVA3, MAVERIK and spatial alternatives research](https://github.com/donfelohke/WARENA/pull/77) | Open | Review on its own technical merits and evidence boundaries. |
| WARENA | [#78 — Gate B GNUstep and Gershwin Guix qualification](https://github.com/donfelohke/WARENA/pull/78) | Open | Review against upstream provenance, reproducibility and explicit qualification criteria. |

No open PRs were returned by the search for NAKEBUSEN, IKAI, GENJE, Gallery, profile, public website, dwl-guile or home-service-dwl-guile. This search result is a snapshot, not a claim that no issues or unmerged work exist.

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

1. Review the existing Corpus PR #136 and WARENA PRs #77/#78; do not duplicate their work.
2. Inspect all ten repository trees and documentation/workflow directories before proposing a shared template migration.
3. Reconcile the Corpus manifest and this register after the full-tree pass.
4. Audit specialist source records in this order: NAKEBUSEN customer/service truth; WARENA engineering truth; IKAI research truth; GENJE creative provenance; Gallery rights/consent.
5. Inspect website and profile only as publication surfaces, with their source facts checked against specialist records.
6. Produce repository-specific, evidence-backed PRs. Preserve existing histories and do not commit directly to `main`.

## 10. Audit limitations

This 2026-12-03 baseline verifies repository metadata, all ten README files, recursive Git trees (735 entries, no truncated responses), all ten located workflow files at source level, selected Corpus documentation, and open PR search results. It does **not** yet verify:

- substantive content and quality of every file or nested documentation directory;
- latest workflow run results or required checks / branch-protection enforcement;
- branch protection / ruleset configuration;
- dependency, licence or security scans;
- build reproducibility, runtime operation or hardware compatibility;
- website browser/device/accessibility behaviour or live deployment;
- Gallery asset rights and consent item-by-item;
- account-level profile pins, descriptions or topics.

These are open audit tasks, not presumed failures. Update this register only when the corresponding evidence has been inspected.

---

**Governing rule:** Documentation describes what is known, decided, implemented and tested—without collapsing those states into one another.
