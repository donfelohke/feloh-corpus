# Terminology, Naming & Translation Register

**Status:** RESEARCH METHOD / REGISTER SPECIFICATION  
**Owner:** FELOH Corpus  
**Prepared:** 2026-12-02  
**Related:** [Core Glossary](glossary.md) · [Knowledge, Meaning & Systems Atlas](KNOWLEDGE-MEANING-SYSTEMS-ATLAS-2026-12-02.md)

## 1. Purpose

This register defines how the Corpus records words, names, concepts, translations, cultural expressions and authored terminology without confusing different kinds of evidence. It is a documentation method, not a claim that the Corpus has completed linguistic fieldwork or validated every recorded name.

## 2. Record types

| Record type | What it records | Minimum evidence expectation |
|---|---|---|
| Lexical entry | A word or lexical unit in a named language/variety | Dictionary, corpus, grammar, scholarly source or attributed speaker evidence |
| Proper-name record | A personal, place, organisation or project name | Attested form, naming context and source; privacy safeguards where needed |
| Etymology hypothesis | A proposed historical origin or development | Comparative and historical linguistic evidence; explicit uncertainty |
| Translation | A rendering between specified languages | Competent language evidence and contextual fit; alternatives where necessary |
| Concept mapping | A relationship between concepts across languages or vocabularies | Documented scope comparison; relation may be exact, partial, broader, narrower or disputed |
| Community usage record | A term's use by a defined community or group | Attributed testimony, published usage or corpus evidence with date and context |
| Authored interpretation | A founder/creator's chosen meaning or intended association | Explicit author attribution and date |
| Brand / creative expression | A phrase or identity created for a particular practice | Approved canon and authorship; not presented as a dictionary definition |
| Historical form | A spelling, pronunciation or sense associated with a historical period | Dated primary source or reputable historical scholarship |

Do not promote an authored interpretation into a lexical entry or an etymology hypothesis into a fact without new evidence.

## 3. Required record fields

Use this template for substantive entries:

```yaml
record_id: TERM-<stable-id>
headword: ""
record_type: lexical-entry | proper-name | etymology-hypothesis | translation | concept-mapping | community-usage | authored-interpretation | brand-expression | historical-form
language:
  name: ""
  identifier: ""
  variety_or_dialect: ""
  script: ""
  orthographic_form: ""
  pronunciation:
    value: ""
    notation_system: ""
    source: ""
meaning_or_definition: ""
gloss: ""
part_of_speech: ""
domain: ""
geographic_scope: ""
community_or_speaker_attribution: ""
period_or_date_range: ""
usage_examples: []
translation_candidates: []
semantic_relations:
  broader: []
  narrower: []
  related: []
  contrasting: []
sources:
  - citation: ""
    source_type: ""
    author_or_institution: ""
    publication_date: ""
    page_or_locator: ""
    url: ""
    access_date: ""
evidence_status: documented | attributed | provisional | disputed | unknown
confidence_rationale: ""
alternative_analyses: []
limitations: []
authorship_or_approval: ""
reviewed_by: []
last_reviewed: ""
change_history: []
```

Empty fields are allowed when information is unavailable. Use explicit values such as unknown, not applicable or not yet researched; do not silently infer missing values. Do not invent language identifiers, IPA pronunciations, translations, dialect labels or speaker credentials.

## 4. Evidence hierarchy and triangulation

No single source hierarchy works for every language or historical question. Evaluate sources for the actual claim and record the method. Potential evidence includes:

1. Primary linguistic data: recordings, transcripts, texts, inscriptions and dated documents, with permission and provenance.
2. Reputable dictionaries, grammars, linguistic corpora and language documentation projects.
3. Peer-reviewed historical or descriptive linguistics research.
4. Attributed testimony from competent speakers and relevant community knowledge holders.
5. Institutional catalogues and authority records for name forms and subject concepts.
6. Secondary reference works and educational resources.
7. Informal online usage, which may be useful as a lead but rarely settles etymology by itself.

A dictionary can document a current sense without proving a word's ultimate origin. A speaker can authoritatively describe their own usage without establishing that every speaker or region uses the word identically. Multiple independent sources strengthen a claim only when they are genuinely independent and address the same sense, period and variety.

## 5. Translation and semantic-equivalence rules

Never assume a one-to-one mapping between words in different languages. Record the relationship explicitly:

- exact-equivalent — close equivalence within a defined context and scope.
- near-equivalent — substantial overlap, with a known difference.
- broader-than — source concept covers a wider range.
- narrower-than — source concept covers a more specific range.
- overlapping — partial semantic intersection without containment.
- related — association without equivalence.
- untranslatable-in-context — no concise equivalent preserves the relevant distinctions; provide an explanation instead.
- disputed — credible sources or speakers disagree.
- unknown — evidence is insufficient.

These are register relation labels, not universal linguistic categories. A translation should include context, register, audience, time period and intended use.

## 6. Naming and cultural authority

- Identify who supplied or approved a name interpretation.
- Distinguish founder testimony, community testimony, published scholarship and independent verification.
- Do not treat a single informant as representing an entire people or language community.
- Record local variation, pronunciation variants and contested forms respectfully.
- Seek permission before publishing sensitive, sacred, restricted or personally identifying knowledge.
- Do not extract or commercialise community knowledge without appropriate consent, attribution and benefit considerations.
- Do not flatten distinct African languages, peoples or intellectual traditions into a single category.

## 7. FELOH canon examples

These examples demonstrate record separation; they do not replace the detailed source records.

| Expression | Record type | Current treatment |
|---|---|---|
| GENJE | Authored interpretation + cultural/lexical research | Authored English interpretation: **GREATNESS**. Documented and contextual Sheng uses are a separate research question. |
| WARENA | Authored interpretation + technical name | Authored English interpretation: **THE POWERFUL**. Technical expansion: **Warena Architecture Re Network/ed Artefact**. This expansion is not the etymology of the Sheng word. |
| GENJE ZA WARENA | Brand / creative expression | Preferred creative identity. Do not assert a literal translation or collapse the separate GENJE and WARENA meanings. |
| IKAI | Founder-provided proper-name interpretation | Recorded as a Turkana female name meaning **home**, attributed to the founder; independent linguistic/community validation is not claimed unless separately documented. |
| NAKEBUSEN | Proper-name / naming research + authored brand expression | Founder-selected Turkana-rooted name associated with beauty. Exact `nakebusen` is attested in contemporary Ng'aturkana text; Ohta (1989) and Kinyua (2020) document related forms. Preserve original spellings and source context; exact morphology, tone, pronunciation and sentence-level gloss remain open. See [canonical name evidence record](research/TURKANA-LANGUAGE-LEXICAL-AND-NAKEBUSEN-NAMING-EVIDENCE-2026-12-12.md). |

## 8. Review and change control

A record should be reviewed when a better primary source becomes available; a speaker/community member provides a materially different account; a dictionary or scholarly reference is corrected or superseded; a language identifier, script or transcription is corrected; an authored brand interpretation changes; or a translation is being reused in a higher-stakes context.

Preserve prior values in change history. Correct errors transparently; do not erase contested history or silently rewrite source attribution.

## 9. Publication gate

Before a term is used in public brand copy, educational content, product documentation or historical claims, verify that the record type is correct; the language and variety are identified where known; the definition is supported by a source or explicitly attributed; translation equivalence is not overstated; the relevant community/context is not misrepresented; the public wording does not conflict with current FELOH canon; and uncertainty and limitations are visible where material.
