# FELOH GitHub Repository Quality Standard

**Document ID:** FELOH-GITHUB-QUALITY-001  
**Revision:** 1.0  
**Date:** 24 December 2026  
**Status:** PROPOSED OPERATING STANDARD — human review required  
**Authority:** FELOH Corpus shared governance; specialist repositories retain domain authority.

## 1. Purpose

This standard defines a practical quality floor for the eight-repository FELOH portfolio. It improves discoverability, navigation, maintainability, security, evidence quality and cross-repository coordination without forcing every repository into an identical structure.

It is a review and maintenance standard, not evidence that every repository currently passes every check. It does not authorize deployment, publication of creative assets, commercial activity, adoption of technologies or changes to specialist policy.

## 2. Portfolio boundaries

| Repository | Primary authority | Quality emphasis |
|---|---|---|
| `donfelohke` | Author identity and profile navigation | Accurate identity, concise routing, maintained links |
| `donfelohke.github.io` | Public website and audience journeys | Accessibility, responsive behaviour, content accuracy, Pages build |
| `feloh-corpus` | Shared identity, governance, evidence, provenance and cross-project navigation | Canonical definitions, indexes, source traceability, schema validation |
| `WARENA` | Systems engineering and infrastructure | Reproducibility, threat boundaries, build/test evidence, recovery |
| `Ikai` | Reflective-computing research and participant safeguards | Privacy, consent, local-first boundaries, research evidence |
| `Genje` | Creative and embodied practice | Authorship, rights, provenance, reproducible creative materials |
| `NAKEBUSEN` | Commercial services and operations | Accurate service scope/prices, customer safeguards, enquiry/booking clarity |
| `Gallery` | Asset rights, consent, provenance and publication approval | Asset manifests, checksums, permissions, explicit release decisions |

The Corpus coordinates shared definitions and routing. It does not supersede specialist records. **ONLY NAKEBUSEN TRANSACTS commercially.** Gallery is a supporting governance repository, not an additional practice domain or automatic public asset source.

## 3. Minimum repository quality floor

Every repository should maintain, as appropriate to its purpose:

1. **README:** purpose, status, audience, boundaries, start-here links and authoritative contact/participation route where applicable.
2. **Navigation:** a maintained documentation index; links must point to canonical specialist records.
3. **Contribution guidance:** focused changes, evidence expectations, review requirements and a usable pull-request checklist.
4. **Governance:** decision authority, change control and any project-specific approval boundaries.
5. **Security:** a security reporting route and explicit prohibition on committing credentials or private records.
6. **Agent guidance:** repository-specific instructions that reinforce, rather than contradict, human authority and specialist policy.
7. **License and rights:** a license appropriate to the repository; creative assets and third-party materials must retain their own rights and permission records.
8. **Status honesty:** distinguish proposed, research, prototype, implemented, tested, qualified, published and deployed states.
9. **Maintenance metadata:** meaningful repository description and a small, accurate topic set where repository permissions allow.
10. **Release integrity:** changes are reviewed; generated outputs, public assets and deployments follow their respective approval gates.

Not every repository needs an application build, package manifest, release workflow or code-coverage badge. Do not add automation that has no meaningful artefact to validate.

## 4. README information architecture

Use this order where it fits the repository:

- Name and one-sentence purpose.
- Current maturity/status statement.
- Relationship to FELOH and neighbouring repositories.
- Explicit non-goals and transaction/authority boundaries.
- Start-here links to the authoritative index and principal records.
- Active research, engineering or practice areas.
- Evidence, privacy, rights or operational safeguards.
- Contribution, governance and security routes.
- Current validation and release status, if applicable.

Keep the README a navigational front door, not a duplicate of the entire documentation corpus. Avoid unverified metrics, decorative badges without a maintained source, stale release claims and claims of deployment based only on a merged PR.

## 5. Documentation and provenance rules

- Prefer stable relative links within a repository and canonical links across repositories.
- Update the relevant index in the same change as a new authoritative document.
- Give substantial research records a unique identifier, date, scope, status, sources, limitations and next actions.
- Preserve historical snapshots and mark superseded material; do not silently rewrite the evidence trail.
- Record upstream project, exact URL, revision/release, retrieval date and license when relevant.
- Distinguish upstream existence from package availability, successful build, runtime behaviour, qualification and deployment.
- Keep unknown fields explicitly `UNKNOWN`; do not infer them from a project name or README mention.
- Use machine-readable schemas only when the data has a clear consumer and validation path.

## 6. Pull-request and issue discipline

A pull request should state:

- **Purpose:** problem and intended outcome.
- **Scope:** exact files, repositories and boundaries affected.
- **Evidence:** sources, tests, observations or rationale.
- **Checks:** commands run and results; state what was not run.
- **Status impact:** any change to maturity, adoption, authority or public claims.
- **Provenance:** material AI assistance, third-party inputs and human review.
- **Follow-up:** unresolved risks and dependencies.

Keep PRs narrow enough to review. Separate research updates from implementation, visual redesign from content corrections, and cross-repository coordination from specialist policy changes. Link dependent PRs and state merge order. Do not merge merely because GitHub reports a branch as mergeable.

Issues should be actionable: one problem or bounded workstream, expected result, acceptance criteria, relevant repository paths, dependencies and evidence needed to close it. Avoid vague umbrella issues without a decomposition plan.

## 7. Automation and continuous integration

Adopt automation proportionately:

| Repository content | Useful checks |
|---|---|
| Markdown/documentation | Markdown lint where configured, link checking, whitespace and conflict-marker checks |
| YAML/JSON data | Syntax and schema validation |
| Source code | Format, static analysis, unit/integration tests appropriate to the language |
| Guix definitions | Evaluation/build checks in a pinned, documented environment; no claim of host qualification |
| Static website | Build, HTML validation, accessibility checks and link checking |
| Creative assets | Manifest/schema, checksums and rights metadata; CI must not imply publication approval |
| Research-only repository | Link/source checks and document integrity; no artificial software test suite |

CI must be deterministic where practical, use least privilege, pin third-party actions/dependencies where feasible, avoid exposing secrets, and not publish or deploy without an explicit release workflow and approval boundary. A green workflow proves only the checks that actually ran.

## 8. Security, privacy and human authority

- Never commit passwords, tokens, private keys, customer records or unnecessary personal data.
- Use least-privilege workflow permissions and avoid write permissions for read-only checks.
- Keep IKAI participant data local and purpose-limited; no face identification, emotion inference or beauty scoring.
- Do not publish Gallery assets until rights, consent, context and channel-specific approval are recorded.
- Preserve NAKEBUSEN customer safeguards and the distinction between enquiry and confirmed booking.
- AI and automation may propose, classify and validate; human maintainers retain authorship, approval and release authority.

## 9. Repository review scorecard

Review each repository against the following dimensions. Use `PASS`, `PARTIAL`, `FAIL`, or `NOT APPLICABLE`, with a dated evidence link.

| Dimension | Acceptance question |
|---|---|
| Purpose and boundaries | Can a new visitor understand what belongs here and what does not? |
| Discoverability | Does the README lead to the authoritative start page and key records? |
| Documentation integrity | Are indexes, relative links and cross-repository references maintained? |
| Evidence and provenance | Can material claims be traced to sources, revisions and dates? |
| Governance | Are decision authority and approval gates clear? |
| Security and privacy | Are secrets, personal data, permissions and reporting routes handled appropriately? |
| Validation | Do automated checks test real repository artefacts and report their limits? |
| Maintenance | Are stale references, open work and release status visible and actionable? |

A scorecard is a dated snapshot, not a permanent certification. Do not calculate a portfolio-wide percentage until every repository has been reviewed using the same rubric.

## 10. Adoption sequence

1. Inventory all eight repositories and record default branch, latest commit, README, documentation index, workflows and open PRs.
2. Review each repository against the scorecard; cite exact files and workflow runs.
3. Fix broken navigation and contradictory public claims before cosmetic changes.
4. Add only relevant, low-risk validation workflows.
5. Improve repository descriptions and topics where permissions permit.
6. Review open PRs for overlap, stale evidence, merge order and acceptance criteria.
7. Publish a dated portfolio quality report and track remaining gaps as issues.

## 11. Current limitations

This document records the proposed standard only. No complete eight-repository scorecard, workflow execution, branch-protection audit, secret scan, deployment verification or release qualification is claimed by its creation. Repository-level checks must be run and recorded before any PASS status is assigned.

---

**Human review required.** This standard supplements existing governance and does not amend specialist constitutions, policies, service catalogues, participant safeguards or asset-approval rules.
