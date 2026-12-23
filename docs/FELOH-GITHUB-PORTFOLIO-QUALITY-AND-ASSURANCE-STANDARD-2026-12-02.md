# FELOH GitHub Portfolio — Experience, Documentation and Assurance Standard

**Original issue:** 2 December 2026 · **Updated:** 6 December 2026 · **Status:** Portfolio-wide operating standard · **Scope:** Ten public repositories, profile README, GitHub Pages, docs, navigation, copy, engagement and interactive experiences.

**Implementation evidence:** [Portfolio Quality Release Record · 2 December 2026](PORTFOLIO-QUALITY-RELEASE-RECORD-2026-12-02.md).

## Purpose

Make the public GitHub presence coherent, discoverable, trustworthy, usable and maintainable. “Full-proof” means resilient, evidence-backed and failure-aware; it does not mean literally foolproof. This is a standard and verification contract, not a claim that every gate has passed.

## Portfolio map and authority

| Surface | Authority and visitor purpose |
|---|---|
| [Public home](https://donfelohke.github.io/) | NAKEBUSEN-first public entry; understand loc care and enquire |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | Loc-care services, customer experience, operations and commercial facts |
| [WARENA](https://github.com/donfelohke/WARENA) | Libre-first systems engineering, research and infrastructure |
| [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) | Shared canon, decisions, evidence, governance and cross-project navigation |
| [IKAI](https://github.com/donfelohke/Ikai) | Reflective-computing integration R&D |
| [GENJE](https://github.com/donfelohke/Genje) | Creative, musical, movement and embodied practice |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset provenance, consent, rights and curation |
| [F3L0H profile](https://github.com/donfelohke) | Public identity and curated discovery |
| [dwl-guile](https://github.com/engstrand-config/dwl-guile) | Guile-configurable dwl engineering artefact |
| [home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | GNU Guix Home integration |

**GRACE · GRIT · GLORY. ONLY NAKEBUSEN TRANSACTS.** NAKEBUSEN owns customer transactions; WARENA enables; IKAI researches integration; GENJE creates and embodies; Gallery governs assets; FELOH authors and stewards the corpus. Never turn research or supporting repositories into implied customer offers.

## Information architecture and navigation

1. Each README states purpose, audience, maturity, start point, validation, contribution route and next destination.
2. Each substantial docs collection has a maintained `docs/README.md` with start-here paths, topic groups, authoritative decisions, status and related repositories.
3. Link to the owning source of truth; avoid duplicated documents and competing authority.
4. Use relative links within repositories and canonical HTTPS links across repositories. Verify case-sensitive paths, anchors, renamed files and deployed Pages routes.
5. Mark superseded documents and link replacements; preserve history and decision provenance.
6. Keep visitor navigation shallow: primary tasks first, supporting research second, archive/history last.
7. Curate profile pins in this order: public home, NAKEBUSEN, WARENA, FELOH Corpus, IKAI, GENJE. Supporting projects remain linked in the profile README.

## Design and interaction

- Design for each surface's audience and task; do not force one visual template onto unrelated repositories.
- Public home stays NAKEBUSEN-first, editorial, responsive, lightweight, text-first and bilingual EN/SW, with semantic HTML/CSS and working direct enquiry routes.
- Keep the public home usable without JavaScript; no analytics, tracking, remote fonts, CDN or third-party runtime dependencies.
- Keep nails and braiding as private/on-demand enquiries, not public loc-care menu items.
- Use semantic links for navigation and buttons for actions; visible focus, labels, keyboard operation, meaningful states and reduced-motion support are required.
- Every interactive control must work, have a clear purpose and offer an accessible fallback where practical. No inert controls, dark patterns, fake counters, fabricated social proof, engagement bait or autoplay.
- Check contrast, touch targets, line length, zoom, language metadata, landmarks, alt text, mobile overflow and screen-reader operation.

## Copy and content integrity

- Lead with visitor needs and next actions. Prefer concrete verbs, plain language and specific claims over generic superlatives.
- Preserve approved identity and domain boundaries. Use contextual, precise language for distinct peoples, histories and knowledge traditions.
- Label verified fact, owner-approved statement, interpretation, proposal, hypothesis and unvalidated plan distinctly.
- Never invent testimonials, ratings, customer counts, market share, certifications, partnerships, availability, performance claims or release dates.
- NAKEBUSEN's approved fixed public prices (2 December 2026): Retouch & Styling KES 700; Sisterlocs Retie KES 1,500; Artificial Locs Installation KES 3,500. Prices apply to listed scopes; additional scope must be explained and agreed before work. An enquiry is not a booking.
- WhatsApp is the primary NAKEBUSEN enquiry path; call and email are secondary. Do not imply online booking, checkout or automated payment confirmation where none exists.

## Engagement and community

- Make contribution routes proportionate and visible: issue templates, contribution guidance, security reporting and maintainer expectations.
- Invite feedback tied to a real decision or improvement, not empty stars or vanity metrics.
- Respond with reproducible steps, scope, evidence, respectful tone and a clear next action.
- Obtain explicit permission for client imagery, testimonials, participant media and third-party assets. Service consent is not publication consent.
- Keep Gallery asset approval distinct from code review and commercial approval. Do not expose private data or credentials in issues, commits or docs.

## Link, accessibility and technical release gates

Before merging or publishing material changes:
- Validate Markdown links, anchors, images, case-sensitive paths and cross-repository destinations.
- Validate HTML, metadata, canonical URL, social previews, page titles and language attributes.
- Test primary navigation, CTAs, WhatsApp, telephone, email, external links and all controls by keyboard and touch.
- Test responsive widths/orientation, zoom, visible focus, reduced motion, contrast, screen-reader landmarks and text resizing.
- Check broken images, missing alt text, console errors, dead controls, horizontal overflow and inaccessible overlays.
- Check performance and resilience: avoid unnecessary third-party runtime, blocking assets and oversized images; verify caching and graceful failure.
- Run repository-specific workflows. Record command, environment, commit SHA, result and limitations.
- For Pages, verify the deployed URL after workflow success; source checks do not prove the live page is correct.
- For software, separate static checks, build, installation, activation and runtime validation. A successful build is not proof of a working system.
- For research, preserve citations, methods, source dates, uncertainty and evidence status.

## Security and governance

- Keep secrets out of Git, Pages, issue text, screenshots and logs; use least privilege and rotate exposed credentials.
- Preserve upstream licence notices, copyright, attribution and component-level licence boundaries.
- Prefer small, reviewable PRs. Require PR review and relevant checks on default branches where repository plan and permissions allow.
- Do not require a status check before it exists and has been observed. Do not create permanently blocking rules for nonexistent checks.
- Separate deployment from PR validation; minimise workflow permissions and pin third-party actions where practical.
- Preserve source history; do not force-push, delete branches or rewrite provenance as cosmetic cleanup.
- Maintain backups or reproducible recovery paths for irreplaceable content/configuration.

## Evidence states and maintenance

Use explicit states: **DISCOVERED** (inventory only), **UPDATED** (branch changes), **REVIEWABLE** (PR opened), **CHECKED** (automated checks passed), **VISUALLY VERIFIED** (human browser/device/accessibility checks), **PUBLISHED** (merged, deployed and live URL checked), **MAINTAINED** (ownership and review cadence assigned).

A task is not complete merely because docs changed or CI passed. Report changed files, checks actually run, manual work remaining and unverified surfaces.

- Every change: link validation, relevant tests, review and source-of-truth check.
- Monthly: stale links, outdated copy, dependency alerts, open issues and Pages health.
- Quarterly: navigation, pinned order, permissions/rulesets, workflows, external links, privacy and accessibility.
- New public claims/offers: owner approval, evidence, scope, price/availability and publication review.

## Execution boundary · 2 December 2026

This document establishes the shared quality bar and portfolio map. It does not assert that every repository, account setting, page, external link, workflow, accessibility state or deployment has passed every gate. Account bio, pinned repositories, repository descriptions/topics and some branch-protection controls require account-level UI or permissions not exposed by the connected integration; treat them as manual until verified.


## Documentation record standard · 6 December 2026

This section governs new and materially revised documentation across eight owned repositories, with external references governed by provenance and licence checks. It is a common minimum, not a requirement to rewrite every historical file or impose identical structures on different disciplines.

### 1. Classify before writing

Choose the document type that matches the job:

| Type | Purpose | Minimum content |
|---|---|---|
| Constitution / policy | Establish authority, principles and constraints | Purpose, scope, authority, rules, exceptions, review trigger |
| Decision record | Preserve a consequential choice | Context, options, evidence, decision, rationale, consequences, revisit trigger |
| Register / index | Make records discoverable and status visible | Stable ID, title, owner, status, canonical path, date, relationships |
| Research dossier | Answer a defined question | Question, scope, method, sources, claims, analysis, counterarguments, limitations, conclusions |
| Research note | Record bounded investigation | Question, sources, observations, interpretation, uncertainty, next step |
| Specification / architecture | Define intended system behaviour or structure | Requirements, constraints, components, interfaces, trade-offs, acceptance criteria |
| Procedure / runbook | Guide repeatable action | Preconditions, steps, expected result, failure handling, rollback |
| Validation report | Record what was actually tested | Commit/version, environment, method, commands, results, logs, limitations |
| Publication | Communicate approved findings to an audience | Authoritative source links, scope, evidence, attribution, publication status |

Do not create a new document when an existing authoritative record can be corrected or extended without confusing its purpose. Do not turn a register into a substitute for substantive research.

### 2. Minimum identity and metadata

For substantive documents, use a concise header or equivalent clearly visible metadata. Include fields where they are useful and known:

```yaml
---
id: FELOH-<DOMAIN>-<NNN>
title: "Descriptive document title"
document_type: research-dossier
domain: "Owning subject or practice"
status: RESEARCH
authority: "Owning repository or decision record"
created: YYYY-MM-DD
updated: YYYY-MM-DD
author: "Actual author or contributors"
review_status: NOT_REVIEWED
sources: []
related_documents: []
---
```

Rules:
- IDs must be unique within their declared namespace; never invent an ID before checking existing registers.
- Keep evidence status, research maturity, review status and publication status separate.
- Unknown values stay UNKNOWN or are omitted; do not infer dates, authors, reviewers or approvals.
- A version number does not replace Git history. A Git commit does not replace a document's purpose, scope or change rationale.
- Small notes may omit formal metadata when it adds no practical value.

### 3. Research and evidence requirements

A substantive research dossier should address, in proportion to its scope:

1. Research question and why it matters.
2. Scope, definitions, chronology and exclusions.
3. Method and discipline-specific evidence requirements.
4. Source register with provenance and source type.
5. Claim-level evidence for material factual propositions.
6. Analysis that distinguishes observation from interpretation.
7. Competing explanations and contrary evidence.
8. Uncertainty, limitations and unresolved questions.
9. Conclusions proportionate to the evidence.
10. Further research and revision history.

Maintain the chain **conclusion → claim → evidence → source**. A citation is not sufficient unless the cited material actually supports the associated claim. Record relevant page, section, dataset, table, archival reference or timestamp where available. Do not count repeated publications of the same underlying dataset as independent corroboration.

For each material claim, identify its kind (factual, causal, interpretive, normative or proposed), scope, evidence status, supporting and contrary sources, date checked and limitations. Do not force laboratory-style falsification onto interpretive or historical questions; use empirical, interpretive and comparative tests appropriate to the claim.

### 4. Source provenance and citation

Record enough information for another reader to locate and assess a source: creator, title, publication or archive, date, stable identifier or URL, relevant page/section, source type, language, access date where useful, and known limitations. Preserve original-language titles and distinguish original sources from translations, abstracts, reviews and discovery aids.

For software and engineering sources, also record upstream project, exact revision or release, licence, local patch delta and verification environment where relevant. For oral/community knowledge, record consent, attribution preferences, language, translation method, access conditions and community restrictions. Never treat public availability as automatic permission to reproduce.

### 5. Ethics, community knowledge and publication boundaries

Open access is a goal, not an absolute entitlement. Apply privacy, copyright, consent, cultural protocols and community authority. For Indigenous and community-held knowledge, assess collective benefit, authority to control, responsibility and ethics; document who may access, reuse, translate or republish the material. Separate consent to participate from consent to record, archive, quote, translate or publish.

Do not publish sensitive personal, sacred, restricted or identifying information merely because it was collected or technically accessible. Where appropriate, return accessible copies or summaries to participating communities and preserve their correction or contextual input without implying that all members of a community share one view.

### 6. AI-assisted research and authorship

AI may assist with discovery, classification, drafting, translation or comparison, but it is not a primary historical source and does not verify its own claims. Verify citations, quotations, dates, translations, technical facts and source interpretations against the original material. Disclose material AI assistance where it affects the research method or reader's assessment. Protect private, sensitive and restricted information from unsuitable external systems. Human authors remain responsible for every published claim.

### 7. Review, correction and supersession

- Record who or what authority reviewed a document, when, and what scope was reviewed. Do not imply independent peer review when none occurred.
- Corrections must preserve a traceable history: what changed, why, which claims or decisions were affected, and whether prior publications need notice.
- Mark obsolete guidance as SUPERSEDED and link its successor. Retain historical records unless there is a justified legal, privacy, safety or rights reason to restrict or remove them.
- A document can be complete as a deliverable while its subject remains under research. Never use COMPLETE to imply that all questions are settled.
- Automated link, metadata or formatting checks are structural assurance only; they do not establish factual accuracy, ethical approval, legal clearance, accessibility conformance or runtime correctness.

### 8. Specialist adaptations

Apply the common standard without erasing disciplinary differences:

- **NAKEBUSEN:** commercial facts, service names, fixed prices, package scope, customer terms and payment safeguards must defer to owner-approved business records. Enquiry is not booking.
- **WARENA and engineering repositories:** distinguish upstream facts, design proposals, implementation, evaluation, build, installation, activation and runtime evidence.
- **IKAI:** distinguish literature, hypothesis, protocol, measurement, prototype and participant experience; preserve consent, privacy and human authority.
- **GENJE:** preserve creative intent, cultural context, performer/creator credits, original artefacts, rights, consent and transformation history.
- **Gallery:** asset ingestion, rights/consent review, approval and publication are separate states; no asset is publishable by default.
- **Profile and public website:** treat copy as a derivative view; link to specialist sources and do not silently redefine their facts.
- **FELOH Corpus:** own shared governance, vocabulary, research programme navigation, evidence standards and cross-repository authority; do not duplicate specialist implementation manuals.

### 9. Conversation-to-document rule

Conversations, meeting notes and AI transcripts are source records of discussion, not automatically authoritative policies or research publications. Before synthesis, extract and classify claims, decisions, corrections, hypotheses, proposals and open questions. Reconcile them against existing decisions and specialist source records. Preserve the wording and date of consequential decisions where exact provenance matters. Publish a standalone document that a future reader can understand without access to the originating conversation.

### 10. Acceptance test

A substantive document is ready for review when a reader can determine:
- what it is for and what it does not cover;
- who owns its authority and who authored or contributed to it;
- whether it is fact, research, proposal, decision, implementation or validation;
- how material claims connect to evidence and original sources;
- what remains uncertain, restricted or unverified;
- which related record is canonical;
- what changed and how to correct or supersede it.

The standard is **independent understandability, traceability and honest status**, not maximum length or metadata ceremony.


## Public copy and editorial assurance · 23 December 2026

Apply the [FELOH Public Copy & Editorial Standard](FELOH-PUBLIC-COPY-AND-EDITORIAL-STANDARD-2026-12-23.md) across the eight owned repositories. It defines the shared Show Don't Tell discipline, practice-specific voice, project maturity labels, evidence requirements, accessibility, search and publication review. The [website page-by-page blueprint](https://github.com/donfelohke/donfelohke.github.io/pull/353) applies those rules to the public homepage and conversion/discovery journeys.

Editorial quality is not adjective density or visual novelty. A claim must be traceable to the owning source; a public-facing summary must expose the actual service, artifact, method, result or boundary. Keep commercial authority, participant consent, creative provenance and asset approval intact.
