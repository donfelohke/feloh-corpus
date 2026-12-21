# Dossier, Claim and Evidence Register Specification

**Status:** PROPOSED specification · 6 December 2026  
**Authority:** Existing FELOH Corpus evidence and provenance standards

## 1. Purpose

Define minimum structures for dossiers and atomic claim records so conclusions can be traced to evidence, reviewed, challenged and corrected. This extends existing Corpus registers and templates; it does not create a parallel master register.

## 2. Dossier front matter

Every substantial dossier records:
- stable dossier ID allocated through the existing master register;
- precise title, programme and Track A / Track B / comparative classification;
- lifecycle status and evidence status as separate fields;
- version, date, author/editor and material AI assistance;
- primary research question, supporting questions and scope;
- geography, chronology, populations, concepts and exclusions;
- methods, disciplines and limitations;
- source IDs, review depth and inaccessible sources;
- claim IDs and status distribution;
- related topics, dossiers, people, places, languages and polities;
- ethics, rights, consent and access conditions;
- change history and reasons for revision.

## 3. Atomic claim record

A claim should be one proposition that can be evaluated. Do not combine chronology, identity, causation and influence into one sentence.

| Field | Meaning |
|---|---|
| claim_id | Stable unique identifier |
| proposition | Exact bounded claim |
| claim_type | Observation, chronology, classification, causal, comparative, attribution, interpretation, testimony |
| geography | Place/region and precision |
| time_span | Event/process date, convention and uncertainty |
| entity | Population, person, site, polity or object; preserve source terminology |
| evidence_status | VERIFIED / CORROBORATED / DISPUTED / UNVERIFIED / INTERPRETATION / OPINION / TESTIMONY / PROPOSAL |
| confidence | Calibrated assessment with rationale |
| supporting_sources | Source IDs and pinpoint references |
| counter_sources | Material counterevidence and alternatives |
| method | How claim was assessed |
| dependencies | Claims or datasets on which it relies |
| limitations | Sampling, dating, translation, preservation, bias or access constraints |
| reviewer | Reviewer and review date |
| next_action | Specific verification task |
| revision_history | Previous wording/status, date and reason |

Repeated publications are not independent corroboration if they derive from the same source.

## 4. Confidence grades

Use a reasoned grade alongside the evidence label. It is not a statistical probability unless a statistical model justifies that interpretation.

| Grade | Meaning |
|---|---|
| A — High | Strong, directly relevant evidence; clear provenance/method; serious alternatives addressed |
| B — Moderate-high | Good evidence with bounded limitations or incomplete independent corroboration |
| C — Moderate | Plausible interpretation with material uncertainty, indirect evidence or competing explanations |
| D — Low | Weak, sparse, indirect or poorly resolved evidence |
| E — Unassessed | Not yet adequately evaluated |

Do not convert E to D because a claim is old or popular. Confidence and evidence status answer different questions.

## 5. Source record

Record author/creator/institution; original and published title; date and edition; source type and language; publisher/archive/repository; DOI/stable URL/catalogue/accession; exact pages/folios/lines/figures/tables/sample IDs; original/translation status and translator; primary/secondary/tertiary designation with rationale; purpose/audience/context; method/data provenance; rights/licence/access; review depth and last checked date; source dependencies; limitations and conflicts of interest.

A web page is not stable merely because it has a URL. Record access date and archival/DOI information where possible.

## 6. Six non-substitutable evidence classes

Maintain the six adopted classes:
1. **Archaeological and material:** sites, stratigraphy, artefacts, architecture, tools, mortuary contexts and production.
2. **Bioarchaeological and genetic:** human remains, ancient DNA, isotopes, osteology and biological relationships, subject to sampling and ethical limits.
3. **Linguistic:** classification, reconstruction, sound change, borrowing, contact and historical linguistics.
4. **Oral and documentary historical:** oral traditions, testimony, inscriptions, manuscripts, archives, chronicles and administrative records.
5. **Environmental and earth science:** palaeoclimate, sediments, pollen, phytoliths, isotopes, geomorphology, hydrology and ecology.
6. **Comparative and interpretive scholarship:** disciplinary syntheses, historiography, theory and critical analysis.

These classes are complementary, not interchangeable. State why a class is relevant or unavailable. Absence is a limitation to assess, not a reason to invent findings.

## 7. Source-to-claim graph

Required traceability:

**Dossier → Claim → Source → Specific evidence location → Method → Assessment → Counterevidence → Revision.**

For scientific claims include dataset/sample accession and analytical method. For manuscripts include archive, shelfmark, folio and edition/translation. For oral testimony include consent, context, preferred attribution and access level. For archaeology include site, context, stratigraphy, dating and publication.

## 8. Causation and transmission

For causal or transmission claims, record proposed mechanism; temporal order; geographic route/contact context; agents/intermediaries where evidenced; independent corroboration; alternative explanations (including convergence and independent invention); and evidence that would weaken or falsify the claim.

Chronological priority alone does not establish transmission. Similarity alone does not establish borrowing. Co-occurrence alone does not establish causation.

## 9. Review gates

Scope; source identity/provenance/relevance; claim traceability; counterevidence; ethics and rights; editorial clarity; integration with existing indexes; public/private release boundary. No gate is waived because a claim is politically or culturally desirable.

## 10. Correction protocol

Record prior wording/status; new evidence or method; why the earlier assessment was inadequate; revised wording/confidence; affected dossiers/maps/publications; reviewer and date. Preserve superseded versions where practical.

## 11. Structured exports

CSV/JSON/YAML exports may be produced after field models stabilise. Human-readable Markdown remains authoritative unless Corpus governance designates another format. Validate IDs, controlled vocabularies, dates, links and references before release.

## 12. Prohibited shortcuts

No citation without checking the cited passage; no search snippet as source inspection; no abstract represented as full-text review; no secondary account labelled primary; no unexamined translation; no ethnicity/language inferred from artefact style alone; no genetic ancestry equated with ethnicity; no blanket acceptance or dismissal of oral tradition; no AI summary used as a source; no unexplained numerical confidence.
