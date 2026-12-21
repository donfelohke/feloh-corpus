# Research atlas reconciliation — 21 December 2026

**Status:** MERGED · 21 DECEMBER 2026  
**Base:** current `main` at branch creation  
**Purpose:** preserve substantive research from conflicting research PRs while avoiding stale index, manifest and snapshot overwrites.

## Integration decisions

| Source PR | Decision | Treatment |
|---|---|---|
| #176 — Africa justice, sovereignty and self-determination | CLOSED as superseded by #189 | Research baseline, comparative assessment, workstream index, annotated bibliography additions, and source/claim records integrated. |
| #154 — Land Before Kenya evidence refresh | CLOSED as superseded by #189 | Newer evidence refresh integrated; uses this source rather than the overlapping older #143 snapshot. |
| #153 — Black International Solidarity Track C | CLOSED as superseded by #189 | Programme, dossier register, source/claim register, C01/C02, and navigation integrated. |
| #145 — World History and African Heritage | CLOSED as superseded by #189 | Programme architecture, Green Sahara dossier, historical atlas, research baselines and knowledge-stewardship protocol integrated; workstream maturity remains RESEARCH. |
| #144 — World Today and Africa Today | CLOSED as superseded by #189 | Dated baseline atlas, regional systems, historical context, strategic futures, Kenya profile and source framework integrated; not a live news feed. |
| #148 — identity/status/portfolio navigation | CLOSED as superseded by #189 | Canonical identity, origin/operations, fixed-price and transaction-boundary corrections integrated. Dated portfolio snapshots are retained as historical records, not current inventory. |
| #143 — original Land Before Kenya atlas | CLOSED as superseded | No duplicate older Volume III content imported; the newer #154 refresh was selected and ported through #189. |

## Integrated research records

### Africa: justice, sovereignty and self-determination
- [Research baseline](africa-justice-sovereignty/AFRICA-JUSTICE-SOVEREIGNTY-RESEARCH-BASELINE-2026-12-13.md)

### The Land Before Kenya
- [Programme overview](../land-before-kenya/README.md)
- [Volume III evidence framework](../land-before-kenya/volume-iii/00-method-and-evidence-framework.md)
- [Chronological scaffold](../land-before-kenya/volume-iii/01-chronological-scaffold.md)
- [Zone A evidence matrix](../land-before-kenya/volume-iii/zones/zone-a-turkana-marsabit-northern/evidence-matrix.md)
- [Zone A overview](../land-before-kenya/volume-iii/zones/zone-a-turkana-marsabit-northern/overview.md)
- [Zone A source register](../land-before-kenya/volume-iii/zones/zone-a-turkana-marsabit-northern/sources.md)

### Black International Solidarity
- [Research programme](../BLACK-INTERNATIONAL-SOLIDARITY-RESEARCH-PROGRAMME-2026-12-09.md)
- [Dossier register](../BLACK-INTERNATIONAL-SOLIDARITY-DOSSIER-REGISTER-2026-12-09.md)
- [Sources and claims](../BLACK-INTERNATIONAL-SOLIDARITY-SOURCES-AND-CLAIM-REGISTER-2026-12-09.md)
- [C01 — concepts, definitions and contested terms](BLACK-INTERNATIONAL-SOLIDARITY-C01-CONCEPTS-DEFINITIONS-AND-CONTESTED-TERMS-2026-12-09.md)
- [C02 — historiography](BLACK-INTERNATIONAL-SOLIDARITY-C02-HISTORIOGRAPHY-2026-12-09.md)

### World History and African Heritage
- [Programme charter](WORLD-HISTORY-AFRICAN-HERITAGE-PROGRAMME-CHARTER.md)
- [Programme execution plan](WORLD-HISTORY-AFRICAN-HERITAGE-PROGRAMME-EXECUTION-PLAN.md)
- [Programme index](WORLD-HISTORY-AFRICAN-HERITAGE-PROGRAMME-INDEX.md)
- [Corpus architecture](WORLD-HISTORY-AFRICAN-HERITAGE-CORPUS-ARCHITECTURE.md)
- [Decision register](WORLD-HISTORY-AFRICAN-HERITAGE-DECISION-REGISTER.md)
- [Consolidation register](WORLD-HISTORY-AFRICAN-HERITAGE-CONSOLIDATION-REGISTER.md)
- [African historical atlas: regions and chronology](AFRICAN-HISTORICAL-ATLAS-REGIONS-AND-CHRONOLOGY.md)
- [Green Sahara / African Humid Period dossier](GREEN-SAHARA-AFRICAN-HUMID-PERIOD-DOSSIER-2026-12-06.md)
- [Kenya and East Africa research baseline](KENYA-EAST-AFRICA-HISTORICAL-AND-CONTEMPORARY-RESEARCH-BASELINE-2026-12-06.md)
- [Contemporary Black Worlds developments](CONTEMPORARY-BLACK-WORLDS-DEVELOPMENTS-2026-12-06.md)
- [Comprador mentalities, Black elites and class power](COMPRADOR_MENTALITIES_BLACK_ELITES_CLASS_POWER_AND_INTELLECTUAL_SOVEREIGNTY.md)
- [Source acquisition, oral history and knowledge stewardship](SOURCE-ACQUISITION-ORAL-HISTORY-AND-KNOWLEDGE-STEWARDSHIP.md)
- [Dossier and claim-register specification](DOSSIER-AND-CLAIM-REGISTER-SPECIFICATION.md)

### World Today and Africa Today
- [Atlas index](../world-africa-today/README.md)
- [Method and evidence framework](../world-africa-today/00-method-and-evidence-framework.md)
- [World Today baseline](../world-africa-today/01-world-today-baseline-2026-12-06.md)
- [Africa Today baseline](../world-africa-today/02-africa-today-baseline-2026-12-06.md)
- [African regional systems](../world-africa-today/03-african-regional-systems.md)
- [Historical context](../world-africa-today/04-historical-context.md)
- [Strategic futures](../world-africa-today/05-strategic-futures.md)
- [Kenya country profile](../world-africa-today/countries/kenya.md)
- [Country profile template](../world-africa-today/country-profile-template.md)
- [Country register](../world-africa-today/country-register.md)
- [Source framework](../world-africa-today/sources/README.md)

## Integration record

- **PR #189 — MERGED 21 December 2026.** Single integration PR for the six source PRs above. Merge commit: `cff76d6a12f97c9dbf15d2d6aa5b28e7149ab4e9`.

## Evidence and publication controls

1. The documents retain their authored dates and stated status. A 6–13 December research snapshot is not automatically current as of 21 December.
2. Institutional announcements, treaty text, secondary analysis, modelled scenarios, oral histories and author interpretation must remain separately identified.
3. Do not convert programme charters, strategic futures or proposed actions into claims of implementation, impact or government policy.
4. Country-level claims require country-level sources; continental aggregates must not be attributed to individual states.
5. The Land Before Kenya framework must preserve site-specific chronology, provenance and uncertainty. Archaeological evidence does not by itself establish modern ethnic, linguistic or direct-descent claims.
6. Source and claim entries are consolidated in the Corpus-wide registers. The integration added 45 source definitions and 28 claim definitions relative to its base; no duplicate new definitions were found, and all 28 new claims resolve to registered source IDs.
7. Existing topic taxonomy and corpus manifest were updated additively against current `main`; no stale PR manifest or index snapshot replaced newer records.

## Identity and commercial corrections applied

- NAKEBUSEN origin: Kanamkemer / Lodwar, Turkana County.
- Current operations: Eldoret Town, Uasin Gishu County.
- Do not conflate origin with current operations or publish unverified entrance/directions.
- Retouch & Styling: KES 700 fixed for listed scope.
- Sisterlocs Retie: KES 1,500 fixed for listed scope.
- Artificial Locs Installation: KES 3,500 fixed for listed scope; mid-back with materials included.
- Work outside listed scope requires explanation and separate approval.
- **GRACE = NAKEBUSEN; GRIT = WARENA; GLORY = GENJE / GENJENESS.**
- **ONLY NAKEBUSEN TRANSACTS.** WARENA is capability; IKAI is mirror/research; GENJE is expression.

## Final validation and merge record

- Knowledge base documentation validation: **PASSED** on final PR head `4f6d5cb8fa6d309a2225eefce8124b6944021acc` (run `50879715490`).
- Ecosystem link integrity baseline: **PASSED** on the same final head after correcting all broken relative links and the missing evidence-standards target (run `50879715412`).
- PR #189 merged successfully on 21 December 2026 as `cff76d6a12f97c9dbf15d2d6aa5b28e7149ab4e9`. No unresolved review threads were found. Source PRs #176, #154, #153, #148, #145 and #144 were closed as superseded; #143 was already closed as superseded.

## Post-merge research limitations and maintenance

- Research maturity labels and evidence limitations remain unchanged; merge does not imply programme launch, independent peer review, fieldwork, community consent or full-text reanalysis.
- Continue source-level and country-level research follow-up where the records identify abstract-only, summary-only, modelled or access-limited evidence.
- Refresh time-sensitive World Today / Africa Today indicators before presenting them as current events or current operational intelligence.
- Preserve the separation between NAKEBUSEN's Lodwar origin and Eldoret operations, and do not publish unverified entrance or directions.
- Treat this register as integration provenance; specialist source documents remain authoritative for detailed research content.

**All changed paths from the six source PRs are accounted for in the integration. No research programme is represented as launched, no source as fully verified beyond its stated scope, and no live operational status is inferred from this documentation integration.**


## Portfolio PR closure verification

The final post-merge inventory checked all eight owned repositories on 21 December 2026. **Zero open pull requests** remained in the website, Corpus, NAKEBUSEN, WARENA, GENJE, IKAI, Gallery or profile repositories. The final inventory is recorded in `docs/corpus-manifest.yml`. Historical PR snapshots elsewhere in the manifest remain dated historical records and are superseded for current-state reporting by the final inventory section.
