# Research atlas reconciliation — 21 December 2026

**Status:** INTEGRATION COMPLETE · FINAL CURRENT-HEAD CI RERUN REQUIRED · NOT YET MERGED  
**Base:** current `main` at branch creation  
**Purpose:** preserve substantive research from conflicting research PRs while avoiding stale index, manifest and snapshot overwrites.

## Integration decisions

| Source PR | Decision | Treatment |
|---|---|---|
| #176 — Africa justice, sovereignty and self-determination | Ported research baseline | New standalone research document retained. Incremental source and claim records were appended to the Corpus-wide registers; identifier deduplication and source-level validation remain required. The manifest was updated additively, not overwritten. |
| #154 — Land Before Kenya evidence refresh | Ported updated Volume III records | Uses the newer evidence-refresh branch, not the older overlapping #143 snapshot. |
| #153 — Black International Solidarity Track C | Ported programme, dossier, source/claim and C01/C02 research records | Standalone records retained; taxonomy and index updates consolidated here rather than copying stale snapshots. |
| #145 — World History and African Heritage | Ported programme charter, execution plan, index, architecture, decision/consolidation registers and research dossiers | Research status remains RESEARCH; no programme launch or completed validation is implied. |
| #144 — World Today and Africa Today | Ported baseline atlas, regional systems, historical context, strategic futures, Kenya profile and source framework | Country profiles remain evidence-limited; this is not a live news feed or current operational intelligence product. |
| #148 — identity/status/portfolio navigation | Selectively reconciled | Applied founder-approved operating-location and fixed-price corrections to the sovereign master corpus, and clarified Eldoret as current operating locality in the canonical synthesis. Did not import dated portfolio snapshots or obsolete repository inventories. |
| #143 — original Land Before Kenya atlas | CLOSED as superseded | No duplicate older Volume III content imported; the newer #154 refresh is selected and ported through #189. |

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

## Evidence and publication controls

1. The documents retain their authored dates and stated status. A 6–13 December research snapshot is not automatically current as of 21 December.
2. Institutional announcements, treaty text, secondary analysis, modelled scenarios, oral histories and author interpretation must remain separately identified.
3. Do not convert programme charters, strategic futures or proposed actions into claims of implementation, impact or government policy.
4. Country-level claims require country-level sources; continental aggregates must not be attributed to individual states.
5. The Land Before Kenya framework must preserve site-specific chronology, provenance and uncertainty. Archaeological evidence does not by itself establish modern ethnic, linguistic or direct-descent claims.
6. Research source/claim registers embedded in specialist documents are retained. Their entries have not yet been merged into the Corpus-wide `docs/source-register.md` and `docs/claim-register.md`; deduplication and identifier validation remain a pre-merge gate.
7. Existing topic taxonomy and corpus manifest were deliberately not replaced with stale PR snapshots. A separate manifest/index update must follow after all path and identifier checks.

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

- Knowledge base documentation validation: **PASSED** on head `82eab5e48d9da5d64e37ebb91e50bb1c74c18759`.
- Ecosystem link integrity baseline: **PASSED** on the same head after correcting all broken relative links and the missing evidence-standards target.
- PR #189 was mergeable at the last check; no unresolved review threads were found. The final documentation-index edits require a fresh workflow run before merge.

## Pre-merge gates

- Confirm the source/claim register audit on the final head: 45 new source definitions and 28 new claim definitions relative to the integration base; no new duplicate definitions found. A full reference scan of all 28 new claims found no references to missing source IDs.
- Review additive updates to `docs/corpus-manifest.yml`, `DOCUMENTATION-TREE.md`, `docs/MASTER-TOPIC-REGISTER.md` and `docs/MASTER-RESEARCH-PROGRAMME-REGISTER-2026-12-06.md` for path and taxonomy accuracy.
- Run documentation validation and ecosystem-link integrity checks; investigate rather than ignore cancelled or failed checks.
- Review all evidence claims whose underlying sources are summaries, access-limited pages, trackers or modelled estimates.
- Only then mark this integration ready for merge.

**All changed paths from the six source PRs are accounted for in the integration. No research programme is represented as launched, no source as fully verified beyond its stated scope, and no live operational status is inferred from this documentation integration.**
