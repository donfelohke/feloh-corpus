# ChatGPT Master Website & Reference Link Register

**Register ID:** FELOH-LINK-REGISTER-001  
**Snapshot date:** 2026-12-26  
**Status:** RECOVERY BASELINE / INCOMPLETE  
**Owner:** FELOH Corpus  
**Canonical repository:** https://github.com/donfelohke/feloh-corpus

## Purpose

A durable, provenance-aware inventory of exact web URLs and repository references recovered from ChatGPT conversation records, FELOH Corpus bibliographies and registers, and GitHub repository metadata. This is not an account-wide export and must never be represented as exhaustive until the source universe has been enumerated.

## Files and source records

- `CHATGPT-MASTER-WEBSITE-LINK-REGISTER-2026-12-26.csv` — machine-readable record-level register.
- `research/bibliography/sources.csv` — existing bibliography source IDs incorporated as BIB records.
- `docs/FELOH-DOCUMENTATION-REGISTER-2026-12-03.md` — authoritative historical ten-source scope: eight owned repositories plus two external engineering references.
- `FELOH-MANIFEST-001-RESOURCE-REGISTER.csv` — historical resource register extracted from ten source artifacts; 29 URLs were represented in the prior extraction.
- `FELOH-1REF-Master-Reference-Register-Working.xlsx` — historical workbook name cited in prior ChatGPT context; exact file has not yet been recovered or reconciled.

## Recovery snapshot

The CSV now contains **103 URL-bearing records** and **103 distinct exact URL strings** at this snapshot. The count is reproducible from the CSV by counting non-empty URL fields and then distinct exact URL strings. These are record and string counts, not a count of independently verified live websites.

Record groups:
- RES — 29 URLs previously extracted from the FELOH resource register.
- CHAT — historical conversation and current GitHub destination records; repeated destinations remain separate when their provenance differs.
- BIB — 21 external bibliography references transcribed from `research/bibliography/sources.csv`, plus 31 additional exact URL records extracted from the annotated `research/bibliography/master-bibliography.md`. Nine URLs in the annotated bibliography were exact repeats of the source CSV and were not duplicated as new URL records; differing URL variants are preserved separately.
- REPO — two external engineering repositories identified by the ten-source documentation register.

The previous initial version incorrectly included a sandbox artifact path in the URL table and used a misleading aggregate description. That artifact path has been removed from the URL inventory. A sandbox path is not a web URL and must be tracked only in an artifact inventory. Historical Codex connector installation URLs remain classified as unverified prior-assistant output, not authoritative or current GitHub destinations.

## Repository scope: ten-source baseline

The Corpus documentation register establishes eight owned repositories plus two external engineering references. The eight owned repositories are:

1. https://github.com/donfelohke/feloh-corpus
2. https://github.com/donfelohke/NAKEBUSEN
3. https://github.com/donfelohke/WARENA
4. https://github.com/donfelohke/Ikai
5. https://github.com/donfelohke/Genje
6. https://github.com/donfelohke/Gallery
7. https://github.com/donfelohke/donfelohke
8. https://github.com/donfelohke/donfelohke.github.io

The two external engineering references are recorded as REPO-0001 and REPO-0002. They are not FELOH-owned repositories. This scope corrects the earlier shorthand that described eight repositories without explicitly accounting for the two external sources.

## Provenance and verification rules

- Preserve the exact observed URL string, including query parameters and fragments.
- A record is not the same as a unique destination. Preserve multiple provenance records where the same URL appears in different conversations or source documents.
- Never infer a page URL from a domain, title, product name, repository name or memory.
- Distinguish user-supplied URLs, assistant-authored links, corpus-extracted URLs, bibliography references, repository metadata and external artifact paths.
- A source document's review status is inherited as a historical statement, not upgraded to a current HTTP check by inclusion here.
- `VERIFIED_CURRENT` is reserved for a current repository or destination that was actually checked in the stated retrieval pass. It does not imply every linked page is authoritative or content-reviewed.
- Keep sandbox paths and attachment references in a separate artifact register; they are not web URLs.
- Deduplicate only by exact URL string in this baseline. Canonicalization, redirect handling, tracking-parameter removal and URL equivalence require explicit decisions recorded separately.
- A live HTTP response does not establish source quality, authenticity, relevance, or truth.

## Known limitations and unresolved recovery

1. A prior conversation summary refers to a separate 127-source-ID / 133-URL register. Its original workbook is not present in the current recovered file set. Do not combine that historical count with the counts above.
2. The previous 29-URL extraction came from ten earlier source artifacts. The source package and manifest have not yet been re-extracted end-to-end in this pass.
3. ChatGPT history available in this workflow is not an exhaustive export of every conversation. Exact URLs in unindexed or unavailable conversations remain outside this snapshot.
4. The ten-source repository inventory is a dated baseline. Repository additions, renames, forks and archived repositories require a fresh metadata audit before claiming current completeness.
5. No comprehensive live link-health run has been performed. Records marked with prior corpus review statuses are not fresh HTTP verification results.

## Next controlled work

1. Recover the original 133-URL / 127-source-ID workbook and reconcile by source ID and exact URL.
2. Extract every URL from the ten-source source package, preserving source artifact and location.
3. Reconcile all owned repositories' README files, source registers, bibliographies, docs, research records, issues and PR descriptions.
4. Search historical ChatGPT conversations by domain and topic; preserve speaker attribution (user, assistant, quoted source).
5. Run a dated link checker with redirects, TLS/network errors, status codes and retry policy; inspect high-value sources manually.
6. Generate a duplicate report separating exact duplicates, tracking variants, redirects and canonical aliases.
7. Publish incremental dated updates; do not overwrite provenance or silently normalize URLs.

## Acceptance criteria

- Every record has a stable ID and a traceable source reference.
- Record count and exact-URL count are reproducible from the CSV.
- User-provided, assistant-generated, corpus and bibliography provenance are distinguishable.
- Owned and external repositories are explicitly separated.
- No sandbox path is classified as a website.
- Link health is dated and independently evidenced.
- Incomplete recovery is clearly labelled; no unsupported claim of account-wide completeness.
