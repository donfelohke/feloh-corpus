# FELOH Communication & Design Doctrine

**Issued:** 27 December 2026  
**Status:** Owner-directed working standard; formal institutional ratification remains pending.  
**Authority:** FELOH Corpus maintains shared doctrine and terminology. Specialist repositories remain authoritative for their own service facts, implementation, research, creative records, operations and asset rights.  
**Scope:** FELOH public identity and portfolio; NAKEBUSEN, WARENA, IKAI, GENJE, Gallery, the public website, repository front doors, interfaces, documentation, research publications and campaigns.

> **COMMUNICATION IS DESIGN. DESIGN IS COMMUNICATION.**  
> **SHOW DON'T TELL.**

This doctrine consolidates the existing FELOH copy system, public editorial standard, designcopy/techcopy playbook and technical-documentation guidance into one shared framework. It establishes a common philosophy and operating model; it does not replace specialist records, create services, certify capabilities, ratify the Corpus Charter or imply implementation or deployment.

## 1. Purpose and governing philosophy

Communication is part of the work, not a finishing layer applied after research, design or engineering. Language, visual hierarchy, interaction, technical explanation, evidence and navigation jointly determine whether people can understand, evaluate and use a body of work.

FELOH communication must:

- make complexity understandable without making it shallow;
- make technical capabilities meaningful without distorting their substance;
- make beauty purposeful rather than decorative;
- make knowledge accessible without compromising intellectual rigour;
- make commercial propositions compelling without exaggeration;
- make systems understandable, usable, inspectable and reproducible.

**Beauty attracts. Clarity earns trust. Experience proves the promise.**

"Show" does not mean avoiding explanation. Demonstration earns attention; precise explanation makes the demonstration useful.

## 2. Six connected disciplines

These disciplines have different jobs but share one editorial foundation.

| Discipline | Primary responsibility | Reader or user outcome |
|---|---|---|
| **Designcopy** | Language as visual design, hierarchy and interaction | Understand what matters, where to look and what can be done. |
| **Techcopy** | Translate technical capability into human and operational value | Understand what a system enables, how it works and why it matters. |
| **Technical communication** | Maintain accurate, structured, usable technical knowledge | Inspect, operate, reproduce, test and maintain the work. |
| **Adcopy** | Communicate positioning, value and a relevant offer | Understand why an offer matters and how to respond. |
| **UX microcopy** | Guide interaction and reduce uncertainty at the point of use | Complete the next step with confidence and without avoidable friction. |
| **Research communication** | Present questions, methods, evidence, findings and uncertainty | Evaluate the reasoning and trace claims to their sources. |

Webcopy is the application of these disciplines to web journeys, pages, search snippets and conversion paths; it is not a separate institutional voice.

## 3. Three foundations: content, audience and voice

Every communication artefact must account for all three.

### 3.1 Content — what is being communicated?

Understand the subject before writing about it. Verify terminology, facts, implementation state, source quality, dependencies, constraints and uncertainty. Separate what exists from what is proposed, researched, prototyped, tested or deployed.

### 3.2 Audience — who needs it?

Identify the reader's context, knowledge, task, decision and likely questions. Adapt the level of explanation without changing the underlying truth.

| Audience | Primary concern | Useful emphasis |
|---|---|---|
| Customer or general user | What can I do, what does it cost, what happens next? | Outcomes, scope, terms and clear action. |
| Developer | What is it, how does it work, how can I inspect it? | Architecture, interfaces, examples, source and tests. |
| Operator / administrator | Can I deploy, recover and maintain it? | Dependencies, procedures, observability, security boundaries and rollback. |
| Executive / organisation | What value, cost, risk and operational change are involved? | Outcomes, evidence, trade-offs, TCO and accountability. |
| Researcher | What is the question, method and strength of evidence? | Sources, methodology, reproducibility, limitations and competing interpretations. |
| Reviewer / procurement | What is delivered, supported, licensed and contractually bounded? | Scope, obligations, provenance, licence and support boundaries. |

### 3.3 Voice — whose identity is expressed?

FELOH's shared voice is precise, assured, warm, culturally conscious, curious, disciplined, technically literate and human.

Prefer:
- concrete verbs over abstract adjectives;
- confident statements over boastful claims;
- distinctive expression over fashionable clichés;
- cultural context and attribution over decorative shorthand;
- accessible explanations without intellectual dilution;
- expressive rhythm without unnecessary verbosity;
- evidence-led authority over unsupported certainty.

Avoid generic luxury language, empty innovation claims, forced slang, ungrounded cultural tropes, default Rasta shorthand, gratuitous cyberpunk/AI styling and claims of superiority.

## 4. Eight quality principles

1. **Clarity before cleverness.** Meaning must survive stylistic ambition.
2. **Outcome before architecture.** Lead with the user's result when addressing non-specialists; lead with mechanism when the technical audience needs it.
3. **Precision before jargon.** Use specialist terminology when it adds information; define it when the audience needs help.
4. **Evidence before hype.** Substantive claims require suitable, inspectable support.
5. **Hierarchy before decoration.** Typography, spacing, grouping, contrast and sequence should guide attention.
6. **Brevity before redundancy.** Remove material that adds no meaning, proof, orientation or action. Length is determined by the task, not by a universal short-copy rule.
7. **Accessibility without dilution.** Simplify presentation, not intellectual substance.
8. **Integrity before conversion.** Never promise more than the actual offer, system or experience delivers.

## 5. Message architecture: outcome → mechanism → evidence

Use this as the default structure for product and technology messaging, adapting the order to the audience.

1. **Outcome:** What becomes possible or improves?
2. **Mechanism:** What capability, process or design produces that result?
3. **Evidence:** What source, artifact, test, measurement or demonstration supports the claim?
4. **Boundary:** Under what conditions does it apply, and what remains unsupported?

Example:

- Feature: declarative system configuration.
- Benefit: reconstruct environments from defined configurations.
- Outcome: reduce configuration drift and make deployments easier to reproduce.
- Evidence: published configuration, build instructions, test environment, result and limitations.

Do not turn an illustrative benefit into a guaranteed outcome. For example, a billing workflow cannot promise a payment-speed improvement unless that result is measured and properly scoped.

## 6. Designcopy: make the interface communicate

Designcopy covers headings, labels, page structure, visual hierarchy, navigation, interface states, interaction prompts and the relationship between language and layout.

Requirements:
- Hierarchy before ornament; the primary message and action must be findable.
- Functional eye-candy: rhythm, sensory precision, typography, contrast and restrained depth reinforce meaning.
- Microcopy names the real action and explains material consequences.
- Every interactive state—selected, expanded, unavailable, pending, error and success—uses accurate language.
- Essential information must remain understandable with animation and decorative effects disabled.
- Use semantic structure, keyboard access, visible focus, descriptive names, sufficient contrast, responsive reflow and reduced-motion support.
- Validate accessibility against WCAG 2.2 where applicable; do not claim conformance from visual inspection alone.

Review questions:
- Can the user identify the primary action without hunting?
- Does the hierarchy still work without decorative effects?
- Are controls named by their actual action?
- Can keyboard and assistive-technology users reach and understand each interaction?
- Does every visual element support meaning, proof, navigation or action?

## 7. Techcopy: make engineering legible and inspectable

Techcopy applies to repository descriptions, READMEs, project summaries, landing pages, release notes, proposals, product messaging and technical case studies.

For every material technical claim, record as applicable:
- **Claim:** the exact behaviour or capability.
- **Scope:** version, platform, workload, environment and boundary.
- **Mechanism:** relevant architecture or implementation.
- **Evidence:** source path, commit, test, benchmark, trace, output or authoritative citation.
- **Method:** how evidence was produced and whether it can be reproduced.
- **Maturity:** current state, stated narrowly.
- **Limitations:** dependencies, unsupported cases, uncertainty and remaining work.

A README should answer:
1. What is this repository?
2. Who is it for, and what problem or question does it address?
3. What is actually present today?
4. What is its current maturity and scope?
5. Where is the fastest meaningful demonstration or source record?
6. How can a reader install, run, reproduce, test or inspect it?
7. What are its dependencies, limitations, licence and contribution route?
8. Where should the reader go next?

Do not use "production-ready", "secure", "high-performance", "fully automated", "industry-leading" or "works everywhere" without scoped, reproducible evidence.

## 8. Technical communication: make knowledge reusable

Technical documentation should be organised around reader intent. Use the Diátaxis distinction where appropriate:

- **Tutorials** teach through a guided learning experience.
- **How-to guides** help a reader complete a specific task.
- **Reference** describes interfaces, options and machinery accurately.
- **Explanation** provides context, rationale, architecture and trade-offs.

Examples must state versions, dependencies, environment, privileges and expected output where relevant. Mark pseudocode, illustrative output and unexecuted commands. Record verification environment and date. Treat code snippets as unverified until executed or otherwise checked. Document failure modes, recovery and destructive-operation safeguards.

Case studies should use: **Context → Role → Constraints → Decisions → Work → Artifact → Verification → Maturity → Learning / Open questions.** Attribute upstream work and collaborators. Quantitative claims require definitions, measurement periods, methods and sources.

## 9. Adcopy and commercial communication: make value actionable

Advertising must communicate a real offer to a relevant audience. It must not invent scarcity, guarantees, customers, testimonials, credentials, partnerships, availability or outcomes.

A campaign or commercial page should make clear:
- who the offer serves;
- what is included and excluded;
- price or pricing basis where approved;
- location, eligibility and practical requirements;
- what happens after the reader responds;
- whether an enquiry, booking, agreement or payment has actually occurred.

Calls to action must describe a real next step. Avoid generic "Learn More" where a more specific action is available. Do not make research, creative exploration or technical capability look like a commercial checkout.

**Commercial boundary: ONLY NAKEBUSEN TRANSACTS.** WARENA provides capability; IKAI remains research; GENJE is creative expression; the Corpus is not a booking, checkout or payment interface. Voluntary support for independent works is distinct from payment for services.

## 10. UX microcopy: remove avoidable friction

Microcopy should anticipate hesitation at the point it occurs.

- Use action-specific labels rather than generic labels.
- Explain irreversible or consequential actions before confirmation.
- State what information is required and why.
- Preserve entered information when errors occur where feasible.
- Give errors a cause and a recovery path.
- Make empty states explain what belongs there and how to begin.
- Distinguish enquiry received, appointment agreed, appointment confirmed and payment received.
- Never imply success before the system has confirmed it.

Example patterns:
- Prefer **"Call NAKEBUSEN"** to an unlabeled phone icon.
- Prefer **"Review service scope"** to a vague **"Learn more"**.
- Prefer **"Keep editing"** to an ambiguous cancellation label when that is the actual action.

## 11. Research communication: make evidence accessible

Research communication must preserve the distinction between source, fact, interpretation, opinion, testimony, hypothesis, proposal, implementation and unknown.

Use the Corpus evidence and provenance standards. Cite primary sources where available; record source date, author or institution, method, access limitations and relevant counterevidence. A citation proves that a source exists and supports the cited proposition only to the extent that it is relevant and reliable; it does not prove local implementation.

For claims and public-facing summaries, use the existing claim-status vocabulary and provenance records. Do not force a single evidence hierarchy onto every discipline: standards, source code, tests, measurements, testimony and historical records establish different kinds of propositions.

## 12. Claim maturity and proof rules

Keep claim status separate from implementation maturity.

**Claim / editorial status:** VERIFIED, CORROBORATED, DISPUTED, UNVERIFIED, INTERPRETATION, OPINION, TESTIMONY, PROPOSAL, UNKNOWN.

**Implementation / work maturity:** CONCEPT, RESEARCH, DESIGNED, PROTOTYPE, IMPLEMENTED, TESTED, DEPLOYED, LIVE, HISTORICAL, SUPERSEDED, UNKNOWN.

A successful CI run proves only the checks it ran. A merged PR proves a source change entered a branch. A deployment workflow proves that workflow reported a deployment. None alone proves usability, accessibility, security, production readiness or user outcomes. State what was checked, where, when and with what limitations.

## 13. Integrated production workflow

1. **Research:** understand the subject, sources, evidence, context and constraints.
2. **Audience:** identify readers, users, operators, buyers and their tasks.
3. **Positioning:** establish purpose, proposition, differentiation and intended outcome.
4. **Architecture:** organise information, terminology, hierarchy and navigation.
5. **Expression:** develop copy, design, technical explanation and interaction language.
6. **Implementation:** integrate communication into the actual product, system or publication.
7. **Validation:** check accuracy, comprehension, usability, accessibility and claims.
8. **Maintenance:** keep communication aligned with evolving systems, research, decisions and actual operations.

Communication participates in discovery and architecture; it is not deferred until release.

## 14. FELOH ecosystem application

| Domain / repository | Communication priority | Authority boundary |
|---|---|---|
| **FELOH Corpus** | Shared identity, terminology, governance, evidence, provenance and navigation | Shared doctrine; not a substitute for specialist records. |
| **NAKEBUSEN** | Service clarity, care, pricing, trust, location and commercial conversion | NAKEBUSEN owns current service and customer-operation facts; it is the only transaction interface. |
| **WARENA** | Engineering precision, ownership, reproducibility, infrastructure and operational outcomes | WARENA owns technical implementation, architecture and runbooks. |
| **IKAI** | Research questions, foundations, methods, participant authority and evidence | Research / work in progress; do not imply a released product. |
| **GENJE** | Creative expression, sound, movement, livecoding and cultural context | GENJE owns its creative records; do not imply automated capabilities without evidence. |
| **Gallery** | Asset description, provenance, rights, consent and publication status | Gallery records govern asset use and approval. |
| **Public website** | Audience-facing hierarchy, navigation, accessibility and conversion | Website repository owns rendered copy, browser behaviour and deployment evidence. |

Shared doctrine is referenced by specialist repositories; it does not duplicate their source records or override their facts.

## 15. Quality and release acceptance

Review each substantial communication artefact against these tests:

- **Accuracy:** factually and technically correct.
- **Clarity:** understandable to the intended audience.
- **Credibility:** substantive claims appropriately supported.
- **Differentiation:** communicates a meaningful distinction.
- **Hierarchy:** information is prioritised correctly.
- **Usability:** supports the intended task and next step.
- **Accessibility:** usable by the intended audience, including assistive-technology users.
- **Consistency:** conforms to approved identity, terminology and voice.
- **Integrity:** promises match actual delivery and maturity.
- **Maintainability:** can be updated without creating contradictions.

Critical factual inaccuracies, unsupported material claims, misleading instructions, privacy or consent failures and false maturity claims are release blockers—not cosmetic defects.

## 16. Governance, status and maintenance

This document is an owner-directed working standard. Its publication does not itself ratify the FELOH Corpus Charter or convert every proposed companion document into binding policy. Formal institutional adoption must be recorded through the Corpus governance process with approving authority, scope, version and effective date.

Until then:
- the existing **FELOH Public Copy & Editorial Standard** remains the active public editorial baseline;
- specialist repositories remain authoritative for their facts and implementation;
- the technical documentation standard retains its separately stated proposal status;
- this doctrine provides the consolidated cross-disciplinary framework for review and implementation planning.

Changes to shared identity, commercial boundaries, technical claims policy or institutional authority require focused review and provenance. Preserve dated source documents and mark superseded material rather than silently rewriting history.

## 17. Reference lineage

This doctrine consolidates and supersedes overlapping guidance; it does not erase historical records:

- [FELOH Copy System (24 November 2026)](FELOH-COPY-SYSTEM-2026-11-24.md) — earlier working copy framework.
- [FELOH Public Copy & Editorial Standard (23 December 2026)](FELOH-PUBLIC-COPY-AND-EDITORIAL-STANDARD-2026-12-23.md) — active public editorial baseline.
- [FELOH Designcopy, Techcopy, Webcopy & Adcopy Playbook (24 December 2026)](FELOH-DESIGNCOPY-TECHCOPY-WEBCOPY-ADCOPY-PLAYBOOK-2026-12-24.md) — practical production guidance.
- [FELOH Technical Documentation & Evidence-Led Case Study Standard (24 December 2026)](FELOH-TECHNICAL-DOCUMENTATION-AND-CASE-STUDY-STANDARD-2026-12-24.md) — technical writing and case-study guidance; proposal status retained.
- [Evidence and Editorial Standards](../EVIDENCE-AND-EDITORIAL-STANDARDS.md) and [Evidence and Provenance Method](../EVIDENCE-AND-PROVENANCE-METHOD.md) — claim and source governance.

### External reading that informed the discussion

- Patrick McCormack, [Good Copy is Good Design](https://medium.com/) (25 May 2018; user-supplied article text; exact article URL was not supplied).
- [TechCopy](https://www.techcopy.net/) — technology messaging and copywriting.
- [12 Tech Copywriting Techniques to Copy](https://medium.com/startup-grind/12-tech-copywriting-techniques-to-copy-bbb899b8cc1f).
- [Tech Copywriting: Everything You Need to Know](https://www.copycatcopywriters.com/blog/tech-copywriting-everything-you-need-to-know).

External examples and articles are references, not endorsements or evidence that their claims are universally applicable. Their advice is adapted to FELOH's evidence, ownership, accessibility and sovereignty requirements.

---

**Revision record:** 2026-12-27 — consolidated six communication disciplines, shared foundations, outcome/mechanism/evidence messaging, audience routing, technical and research proof rules, commercial boundaries, quality gates and governance status.
