# FELOH Technical Documentation & Evidence-Led Case Study Standard

**Issued:** 24 December 2026  
**Status:** Proposed shared standard for review; remains non-binding after merge until separately ratified  
**Scope:** WARENA, IKAI, GENJE, NAKEBUSEN, FELOH Corpus, Gallery, the founder profile and the public website, with specialist ownership preserved.

## Governance boundary

Merging this document only places the proposed text in the repository. It does not adopt or make it binding FELOH policy. Adoption requires a separate, recorded governance decision identifying the approving authority, scope, version and effective date.

## Governing rule

**SHOW DON'T TELL applies to engineering documentation as much as public copy.** A technical claim should lead to the source, configuration, command, artifact, test, measurement, decision record or limitation that lets another person inspect it.

Do not make a document sound more mature than the system it describes. Do not create documentation volume as a substitute for implementation, test coverage, reproducibility or a clear user path.

This is a shared editorial and documentation method. It does not transfer technical authority from a specialist repository to the Corpus, and it does not mandate a new documentation platform or framework.

## 1. Start with reader intent

Use the four Diátaxis content modes as a practical classification, not as a requirement to reorganise every repository into four top-level folders:

| Reader need | Document type | FELOH example |
|---|---|---|
| Learn by completing a guided first task | Tutorial | Build a minimal Guix environment and verify its profile |
| Complete a known task | How-to | Configure a WireGuard peer; reproduce a specific benchmark |
| Look up exact facts | Reference | Package inputs, command flags, interface contracts, supported hardware |
| Understand a decision or system | Explanation | Why local-first storage was selected; threat model and trade-offs |

A page may link to other types, but it should have one primary purpose. Do not bury setup instructions in a research essay or put speculative rationale in a reference table. Keep topic-based navigation where it already works; label the content type in the page metadata or heading where that helps readers.

Primary method: [Diátaxis](https://diataxis.fr/). Further practice: [Python documentation style guide](https://devguide.python.org/documentation/style-guide/) and [nix.dev documentation framework](https://nix.dev/contributing/documentation/diataxis.html).

## 2. Repository front door

A README is a routing page, not a compressed copy of the entire project archive. In the first screen, answer:

1. What is this repository?
2. Who is it for and what problem or question does it address?
3. What is its current maturity?
4. What can a reader inspect or run now?
5. Where are the first task, core explanation, technical reference, governance and contribution instructions?
6. What is explicitly not claimed?

Recommended structure, adapted to each repository:

- One-sentence purpose and current status.
- A concrete capability or research question.
- One verified quickstart, sample artifact or source-record route; omit a runnable example if the repository has no safe, validated execution path.
- Selected work with maturity labels and direct links.
- Documentation index organised by reader task and topic.
- Dependencies, licence, security, support and contribution routes where applicable.
- Specialist authority and cross-project boundaries.

Never fabricate a quickstart, demo, screenshot, benchmark or successful command to make a README look complete.

## 3. Technical explanation and implementation record

For a meaningful engineering decision or implementation, document the parts that apply:

- **Problem / workload:** the observed need, environment and intended operator.
- **System boundary:** what is included, excluded and trusted.
- **Constraints:** hardware, kernel, runtime, network, power, legal, privacy and operational limits.
- **Alternatives:** plausible options considered and the reason for selection or rejection.
- **Decision:** selected approach, owner, date, status and reversible assumptions.
- **Implementation:** exact repository path, commit, configuration, package or service definitions.
- **Dependencies:** upstream project, version, revision, source URL, licence and local modifications.
- **Reproduction:** environment, prerequisites, commands, inputs and expected outputs.
- **Validation:** test method, hardware/software matrix, date, logs or artifacts, result and failures.
- **Operations:** backup, rollback, upgrade, recovery, observability and maintenance responsibilities.
- **Limitations:** unsupported cases, known risks, unresolved questions and next gate.

Do not fill every heading with generic boilerplate. Include only relevant fields; explicitly mark important unknowns as UNKNOWN or NOT TESTED.

## 4. Evidence and claim ledger

For any consequential public or technical claim, maintain enough provenance for another reviewer to reconstruct the statement:

| Field | Required meaning |
|---|---|
| Claim | Exact, bounded statement being made |
| Evidence class | Primary source, implementation, test, measurement, observation, interpretation or hypothesis |
| Source | Stable URL, repository path, commit, document, log or artifact |
| Scope | Version, platform, hardware, sample, period and environment |
| Method | How the evidence was obtained |
| Result | What was observed, including failure or null result |
| Limitation | What the evidence does not establish |
| Owner / date | Responsible reviewer and last verification date |
| Publication use | Where the claim may safely appear |

Evidence hierarchy is contextual, not a universal ranking: primary specifications establish what a standard says; source code establishes what a particular revision contains; tests establish what a tested environment did; measurements establish only the measured workload and conditions; user reports and interpretation should be attributed. A source citation alone does not prove local implementation.

Use explicit labels: **SOURCE-BACKED**, **IMPLEMENTED**, **TESTED**, **MEASURED**, **OBSERVED**, **INTERPRETED**, **PROPOSED**, **UNKNOWN**. More than one may apply to a statement, but do not collapse them into a vague “verified” badge.

A successful CI job proves only the checks it ran. A merged PR proves a source change entered a branch. A deployment workflow proves that workflow reported a deployment. None alone proves usability, accessibility, security, production readiness or user outcomes.

## 5. Reproducible examples and tests

- Prefer complete, minimal examples over disconnected fragments.
- State the operating system, versions, dependencies, environment variables and required privileges.
- Show expected output and common failure modes.
- Never publish secrets, private endpoints, personal data or destructive commands without safeguards.
- Mark pseudocode, illustrative output and unexecuted commands explicitly.
- Run examples in CI when safe and practical; otherwise record the manual verification environment and date.
- Pin or identify the source revision for version-sensitive instructions.
- For hardware-dependent work, distinguish static inspection, emulation, bench test and target-device validation.
- For research code, record data provenance, consent/rights where relevant, transformations, parameters and known reproducibility limits.

A code block is not a test. A command copied into documentation is not evidence that it works.

## 6. Case studies: show the decision, not a catalogue

Use a compact sequence for selected portfolio work:

1. **Context:** the problem, question or opportunity.
2. **Role:** what the founder or contributors actually did.
3. **Constraints:** the real boundaries.
4. **Decision:** the consequential choice and trade-off.
5. **Artifact:** the source, interface, configuration, score, research record or physical output.
6. **Verification:** tests, measurements, review or documented absence of validation.
7. **Maturity:** current state, stated narrowly.
8. **Learning:** what changed, what failed and what remains open.

Choose a small number of representative artifacts. Annotate what a reader should notice. Link to the authoritative source record. Do not turn a list of repository topics into a claim of completed products.

When quantitative outcome data is absent, do not invent impact metrics. Use a clearly labelled engineering artifact, test result, decision record or research question as the proof. Attribute collaborative work precisely: proposed, implemented, reviewed, tested and approved are different contributions.

## 7. Technical copy rules

Prefer:
- “The service starts under systemd on [tested distribution/version]” over “seamless service management”.
- “The profile was rebuilt from commit [revision] using [channel state]” over “fully reproducible”.
- “The test passed on [device/kernel/runtime]” over “hardware compatible”.
- “The prototype currently reads [specific input]” over “real-time spatial intelligence”.
- “The recovery procedure was exercised on [date]” over “disaster-proof”.
- “This proposal has not been implemented” over ambiguous future-tense capability language.

Use active verbs and exact nouns. Put commands, values, paths, versions and limitations near the claim they qualify. Define uncommon acronyms on first use. Keep headings task- or question-shaped. Avoid promotional adjectives where a source, artifact or result can do the work.

## 8. Documentation architecture and maintenance

- Keep documentation beside the code, research or asset record it describes.
- Use a short README as the front door and a maintained index as the map.
- Preserve specialist authority; link to canonical records rather than copying mutable facts across repositories.
- Mark superseded material and retain provenance; do not silently erase historical decisions.
- Date time-sensitive technical observations and identify the upstream revision.
- Add a documentation change to the same PR as a behavior, interface, dependency or operational change when the documentation is affected.
- Review external links and version-sensitive claims periodically; automate local links and structural checks where reliable.
- Do not add a new documentation generator, hosted service, font, analytics or runtime dependency merely for appearance.

The design-system documentation principle is also relevant: document actual components, states and use cases alongside their implementation, and keep the reference synchronized with the code. See [Storybook: documenting a design system](https://storybook.js.org/blog/how-to-document-your-design-system-best-practices-tools) and [Figma: documentation that drives adoption](https://www.figma.com/blog/design-systems-103-documentation-that-drives-adoption/).

## 9. Review gates

Before merging a substantive documentation change, reviewers should be able to answer:

- [ ] Is the reader and document purpose clear?
- [ ] Does the opening state what is true now?
- [ ] Can every consequential claim be traced to an appropriate source or artifact?
- [ ] Are version, platform, workload and date boundaries explicit?
- [ ] Are commands and examples tested or labelled unexecuted?
- [ ] Are implementation, test, deployment and research maturity kept distinct?
- [ ] Are failure cases, unknowns and limitations preserved?
- [ ] Are ownership, attribution, licence, privacy and consent boundaries correct?
- [ ] Are internal links valid and external links authoritative?
- [ ] Does the change improve reader success without duplicating a specialist source?

**Acceptance principle:** the document is complete when a reader can find the right task, understand the decision, reproduce the stated evidence where possible and identify what remains unknown—not when every section is long.

---

## Research references

- [Diátaxis — a systematic approach to technical documentation](https://diataxis.fr/).
- [Python Developer's Guide — Documentation Style Guide](https://devguide.python.org/documentation/style-guide/).
- [nix.dev — Documentation Framework](https://nix.dev/contributing/documentation/diataxis.html).
- [Storybook — How to document your design system](https://storybook.js.org/blog/how-to-document-your-design-system-best-practices-tools), updated 9 September 2026.
- [Figma — Documentation that drives adoption](https://www.figma.com/blog/design-systems-103-documentation-that-drives-adoption/), 23 January 2025.
