# FELOH Designcopy, Techcopy, Webcopy & Adcopy Playbook

**Issued:** 24 December 2026  
**Status:** Proposed companion playbook for review; remains non-binding after merge until separately ratified  
**Applies to:** FELOH public website, founder profile, all owned repository front doors and documentation, NAKEBUSEN service and campaign copy, WARENA technical communication, IKAI research presentation, GENJE creative communication, and Gallery asset descriptions.

**Governance boundary:** Merging this document only places the proposed text in the repository. It does not adopt or make it binding FELOH policy. Adoption requires a separate, recorded governance decision identifying the approving authority, scope, version and effective date.

**Governing concept: BEAUTY × TECH × CREATIVE — SHOW, DON'T TELL.**

This playbook turns the active [FELOH Public Copy & Editorial Standard](FELOH-PUBLIC-COPY-AND-EDITORIAL-STANDARD-2026-12-23.md) into practical production rules for four connected disciplines. It complements the proposed [Technical Documentation & Evidence-Led Case Study Standard](FELOH-TECHNICAL-DOCUMENTATION-AND-CASE-STUDY-STANDARD-2026-12-24.md); it does not replace specialist authority or claim that a proposed standard has been adopted.

## 1. The governing rule

Make the work visible, understandable and inspectable.

- Replace unsupported adjectives with observable details.
- Replace broad claims with a source, artifact, process, result or explicit limitation.
- Replace vague calls to action with a real next step.
- Replace decorative complexity with hierarchy, rhythm and useful interaction.
- Explain what cannot be demonstrated; do not conceal uncertainty.
- Keep the reader's task ahead of the author's desire to sound impressive.

**Show** is not a ban on explanation. Demonstration earns attention; clear explanation makes the demonstration usable.

## 2. Four disciplines, four jobs

| Discipline | Primary job | The reader should leave knowing |
|---|---|---|
| **Designcopy** | Make the experience communicate | Where to look, what matters, what can be done and what happens next. |
| **Techcopy** | Make engineering inspectable | What exists, how it works, why it was chosen, how to reproduce or verify it, and what remains unknown. |
| **Webcopy** | Route intent to the right destination | What this page offers, who it serves, what proves it and which action is appropriate. |
| **Adcopy** | Make a relevant offer memorable and actionable | Why this matters now, what is actually offered, what it costs or requires, and how to respond. |

These are not four unrelated voices. They share one editorial foundation, while the context determines the register.

## 3. Designcopy — show through the interface

Designcopy is the language of visual identity, information architecture, interaction, interface states and spatial composition.

### 3.1 Rules

1. **Hierarchy before decoration.** Size, position, contrast, spacing and grouping must communicate priority.
2. **The interface is evidence.** Show the real service menu, actual source links, working configuration, process or artefact.
3. **Every interaction has a reason.** A reveal, tab, dock, disclosure or animation must reduce effort or improve orientation.
4. **Microcopy describes outcomes.** Prefer “View the service scope” to “Discover more”; prefer “Call NAKEBUSEN” to an unlabeled icon.
5. **States are content.** Explain selected, expanded, unavailable, pending, error and success states accurately.
6. **Functional eyecandy.** Use typography, contrast, texture, rhythm, borders and restrained depth to reinforce meaning. Never make effects carry essential information.
7. **Accessible by construction.** Use semantic structure, keyboard access, visible focus, descriptive names, sufficient contrast, reflow and reduced-motion support. Validate against WCAG 2.2 rather than claiming conformance from appearance.

### 3.2 Designcopy review

- Can the user identify the primary action without hunting?
- Does the hierarchy still work with blur, animation and decorative styling disabled?
- Are controls labelled by their real action?
- Can keyboard and assistive-technology users reach and understand every interaction?
- Does every visual element support content, navigation, proof or action?
- Are mobile safe areas, narrow widths and touch targets considered?

**Avoid:** “beautiful interface”, “seamless experience”, “next-generation design” and “premium feel” when the layout itself should demonstrate craft.

## 4. Techcopy — prove through engineering

Techcopy covers repository descriptions, READMEs, architecture records, specifications, code comments, CLI help, API references, changelogs, release notes, incident records and technical case studies.

### 4.1 Technical claim structure

For every material claim, record as applicable:

- **Claim:** the exact behaviour or capability being described.
- **Scope:** version, platform, workload, environment and boundary.
- **Evidence:** source path, commit, test, benchmark, trace, output or authoritative citation.
- **Method:** how the evidence was produced and whether it can be reproduced.
- **Status:** proposed, researched, designed, prototyped, implemented, tested, deployed, independently reproduced, archived or unknown.
- **Limitations:** dependencies, unsupported cases, uncertainty and remaining work.

Do not collapse these maturity states. A passing CI run proves only what that workflow tested. A merged PR does not prove deployment. A deployment does not prove a user outcome. A proposal is not an implementation.

### 4.2 Repository front door

A README should answer, in this order:

1. What is this repository?
2. Who is it for, and what problem or question does it address?
3. What is actually present today?
4. What is the current maturity and scope?
5. Where is the fastest meaningful demonstration, source record or result?
6. How can a reader install, run, reproduce, test or inspect it?
7. What are the dependencies, limitations, licence and contribution route?
8. Where should the reader go next?

Use reader-intent documentation: tutorials teach; how-to guides solve a task; reference describes the machinery; explanation gives context and rationale. Keep these purposes distinct even when grouped by topic.

### 4.3 Case-study structure

Use **Context → Role → Constraints → Decisions → Work → Evidence → Maturity → Open questions**.

Show the actual contribution. Attribute upstream work and collaborators. Include before/after comparisons only when both states are documented. Publish metrics only with a definition, measurement period, method and source. If outcomes are unknown, say so.

**Avoid:** “production-ready”, “secure”, “high-performance”, “fully automated”, “industry-leading” or “works everywhere” without scoped, reproducible evidence.

## 5. Webcopy — route intent to action

Webcopy includes page titles, metadata, navigation, headings, service descriptions, landing pages, portfolio entries, FAQs, forms, error messages, contact routes and search snippets.

### 5.1 Five-layer page composition

Every major page or section should contain:

1. **Signal:** a short, distinctive headline or label.
2. **Meaning:** a plain sentence that says what this is.
3. **Proof:** scope, price, process, source, artefact, method, status or documented constraint.
4. **Action:** a real, working next step.
5. **Boundary:** a clear qualification wherever payment, booking, availability, privacy, consent, rights, maturity or authority could be misunderstood.

### 5.2 Audience routing

| Audience | Immediate question | Appropriate route |
|---|---|---|
| NAKEBUSEN customer | What service, price, scope and location? | Services → safeguards → call / WhatsApp enquiry. |
| Engineering collaborator | What system work and evidence exist? | WARENA → technical records → scoped conversation. |
| Creative collaborator | What sound, movement, code or practice is present? | GENJE → practice records → collaboration conversation. |
| Research reader | What is the question, method, evidence and uncertainty? | IKAI or Corpus → source records. |
| Developer / reviewer | Where is the code, licence, history and contribution path? | GitHub profile → specialist repository → documentation. |
| Asset reviewer | Who created this, what rights and consent exist, and what use is approved? | Gallery → provenance and approval record. |

Do not force all audiences through one generic CTA. Preserve the authority of each destination.

### 5.3 Search and link copy

- Use unique, accurate page titles and concise descriptions.
- Put the real service, subject, project or location in visible page copy where relevant.
- Use descriptive link text that predicts the destination.
- Keep metadata consistent with the page's actual content.
- Link to authoritative specialist records instead of duplicating them.
- Avoid keyword stuffing, doorway pages, fabricated location details and unsupported ranking promises.
- Treat search snippets and indexing as outcomes to monitor, not guarantees to advertise.

## 6. Adcopy — make the offer concrete

Adcopy covers posters, campaign concepts, social posts, launch announcements, service promotions, product placements and paid or organic advertisements.

### 6.1 Campaign sequence

1. **Audience:** who needs this and in what context?
2. **Attention:** one headline with a recognisable point of view.
3. **Relevance:** name the need, occasion or problem.
4. **Offer:** state exactly what is available, included, excluded and priced where applicable.
5. **Proof:** show a real detail, process, source, demonstration or approved asset.
6. **Action:** one clear CTA and a working destination.
7. **Qualification:** dates, location, availability, eligibility, terms and other material conditions.

### 6.2 Creative rules

- One campaign, one central idea, one primary action.
- Let the headline carry the hook; let the body clarify the offer.
- Make price, location, inclusions and conditions easy to find.
- Adapt copy to the channel without changing the underlying facts.
- Use urgency only when a real deadline or capacity limit exists.
- Use testimonials, customer imagery, logos and endorsements only with evidence and appropriate permission.
- Never fabricate scarcity, discounts, results, endorsements, credentials or social proof.
- Do not make an advertisement more persuasive by hiding a material limitation.

### 6.3 Copy anatomy

**Headline** — memorable and specific.  
**Subhead** — what is offered.  
**Proof line** — why the reader can trust the detail.  
**Offer / terms** — scope, price, date or qualification.  
**CTA** — the action the reader can actually take.

## 7. Brand registers and worked examples

### NAKEBUSEN · GRACE

**Register:** tactile, dignified, restrained, service-specific.

- Weak: “The ultimate premium hair experience.”
- Better: “Retouch. Retie. Install. Three loc-care services in Eldoret, with published prices and scope agreed before work begins.”
- Proof: Retouch & Styling — KES 700; Sisterlocs Retie — KES 1,500; Artificial Locs Installation — KES 3,500, mid-back with required materials included.
- Action: call or WhatsApp to enquire.
- Boundary: an enquiry is not a booking; additional work requires prior agreement and approval.

### WARENA · GRIT

**Register:** technically exact, calm, user-agency-led.

- Weak: “Powerful, secure, future-proof technology.”
- Better: “GNU Guix configuration, Linux systems administration, networks and locally managed infrastructure—documented with dependencies, operating constraints and reproducible checks.”
- Proof: link to the exact configuration, research record, test or deployment evidence.
- Boundary: distinguish research and proposals from implemented and tested systems; do not promise universal security, recovery or performance.

### GENJE · GLORY

**Register:** rhythmic, embodied, culturally grounded and provenance-aware.

- Weak: “Revolutionising African creativity.”
- Better: “Genge-rooted sound. Benga research. Choreography. Live coding. Follow the practice through its scores, source records and experiments.”
- Proof: link to authored work, research, rehearsal or performance records, with collaborators credited.
- Boundary: do not present research or a proposal as a released performance.

### IKAI

**Register:** research-led, transparent about uncertainty and participant authority.

- Weak: “An intelligent mirror that understands you.”
- Better: “Reflective-computing research. Physical reflection first; digital information second; sensing optional.”
- Proof: research question, architecture, privacy model and validation plan.
- Boundary: research / work in progress; not a released product, diagnosis, identity system or scoring service.

### FELOH Corpus and Gallery

**Register:** institutional, evidentiary and rights-aware.

- Weak: “A complete archive of approved creative work.”
- Better: “A source register for provenance, rights, consent, attribution and channel-specific publication decisions.”
- Proof: source records, approval state, reviewer and scope.
- Boundary: unknown remains unknown; presence in a repository is not publication permission.

## 8. Shared anti-patterns

| Anti-pattern | Correction |
|---|---|
| Adjective stacks | Replace with concrete nouns, verbs and proof. |
| Generic “Learn more” links | Name the destination or action. |
| Fake buttons and placeholder CTAs | Remove them or implement the real action. |
| Unsupported performance or impact metrics | Publish method and evidence, or omit. |
| One voice across every practice | Keep the shared standard; use practice-specific registers. |
| Long manifesto before the offer | Put audience, offer and action first; move context lower. |
| Portfolio gallery without explanation | Add role, decisions, constraints, evidence and maturity. |
| Decorative UI that obscures content | Make the plain-content version fully understandable. |
| “Book now” when no booking system exists | Use “Enquire”, “Call” or “Discuss” as appropriate. |
| Research presented as a product | Label research, proposal and release status explicitly. |

## 9. Production and review workflow

1. Identify the audience, channel, task and authoritative source.
2. Select the discipline: designcopy, techcopy, webcopy or adcopy.
3. Draft the shortest useful signal and plain explanation.
4. Add evidence, scope, maturity and material boundaries.
5. Choose one real action and verify its destination.
6. Check brand register, accessibility, mobile scanning and search clarity.
7. Verify every factual statement and link against the owning repository.
8. Review the rendered page or artefact; do not approve from copy alone.
9. Record the change, test result, unresolved issue and reviewer.
10. Revisit when the source facts, offer, implementation or audience changes.

### Release checklist

- [ ] Reader and task are explicit.
- [ ] The headline is distinctive; the explanation is plain.
- [ ] The offer or technical scope is concrete.
- [ ] Every material claim is supported or qualified.
- [ ] Maturity and ownership are correct.
- [ ] The CTA works and says what happens next.
- [ ] Commercial, payment, booking, consent, privacy and rights boundaries are preserved.
- [ ] Links, titles, metadata and source references are verified.
- [ ] The page remains understandable without decorative effects.
- [ ] Keyboard, focus, contrast, reflow and reduced-motion checks are complete where applicable.
- [ ] No invented testimonial, metric, credential, release, deployment or outcome appears.
- [ ] The rendered result has been reviewed at mobile and desktop widths.

## 10. Research basis

This playbook adapts established guidance rather than inventing a proprietary substitute:

- [GitHub Docs — Using your GitHub profile to enhance your resume](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume): concise profile context, selected projects, useful READMEs, demos, tests and repository metadata.
- [Diátaxis](https://diataxis.fr/): four reader needs and documentation forms—tutorials, how-to guides, reference and explanation.
- [W3C — WCAG 2 Overview](https://www.w3.org/WAI/standards-guidelines/wcag/): perceivable, operable, understandable and robust content; use the normative WCAG 2.2 success criteria for conformance decisions.
- [Google Search Central — SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide): useful, unique and current content; descriptive titles, snippets and link text.

These sources inform the method; they do not certify this portfolio, any repository or any page as compliant or successful.

---

**SHOW, DON'T TELL. PROVE, DON'T PROMISE. MAKE THE NEXT STEP CLEAR.**

**GRACE · GRIT · GLORY**  
**ROOTED · SOVEREIGN · OPEN**  
**NAKEBUSEN · WARENA POWERED · GENJE ZA WARENA**
