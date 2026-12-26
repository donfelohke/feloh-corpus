# ChatGPT Master Website & Reference Link Register

**Register ID:** FELOH-LINK-REGISTER-001  
**Snapshot date:** 2026-12-26  
**Status:** INITIAL RECOVERY / INCOMPLETE  
**Owner:** FELOH Corpus  
**Canonical repository:** https://github.com/donfelohke/feloh-corpus

## Purpose

A durable, provenance-aware register of exact URLs recovered from ChatGPT conversation history, existing FELOH Corpus source registers, and current GitHub repository metadata. It is a recovery baseline, not a claim that every URL from every ChatGPT conversation has been extracted.

## Files

- `CHATGPT-MASTER-WEBSITE-LINK-REGISTER-2026-12-26.csv` — machine-readable URL register.
- Existing historical source register: `FELOH-MANIFEST-001-RESOURCE-REGISTER.csv` (29 URLs extracted from ten earlier source artifacts; external destinations were not independently checked).

## Recovery findings

1. The historical FELOH Corpus resource register contains 29 deduplicated explicit external URLs (RES-0001–RES-0029).
2. A prior ChatGPT conversation summary records a separate source register with 127 source IDs and 133 unique URLs. Its original workbook, `FELOH-1REF-Master-Reference-Register-Working.xlsx`, was previously referenced, but its exact Library file has not yet been recovered in the current Library search.
3. The earlier 29-URL CSV is not equivalent to the 133-URL register. Do not merge their counts or imply that one supersedes the other.
4. Current GitHub metadata and the current Corpus README confirm the profile, Corpus, public website, and specialist repository destinations included in the CSV.
5. Exact URLs recovered from conversations are separated from corpus-extracted URLs and current repository metadata.
6. A historic sandbox file path is recorded only as an artifact reference, not as a website URL. Its current availability is unverified.

## Provenance and verification rules

- Preserve the exact URL string, including meaningful query parameters and fragments.
- Never fabricate a URL from a domain name, product name, repository name, or remembered page title.
- Distinguish `EXACT_URL_RECOVERED`, `VERIFIED_CURRENT`, `EXTRACTED_NOT_LIVE_CHECKED`, `DOMAIN_ONLY`, `PATH_UNVERIFIED`, `BROKEN`, and `REDIRECTED`.
- A link appearing in a prior document does not prove that its destination is live, authoritative, safe, or still relevant.
- Record the originating conversation, source document, repository, commit or file path wherever recoverable.
- Deduplicate canonical URL variants only after preserving the original observed URL and recording the normalization decision.
- Keep external research sources, owned websites, GitHub repository links, social links, internal artifacts and sandbox paths distinguishable.

## Scope limitations

This snapshot is not a complete account-wide export. ChatGPT does not expose a single exhaustive URL index of every historical conversation through the current retrieval surface. The remaining work is to recover the original 133-URL workbook/register, inspect the full current GitHub ecosystem, search prior conversation records by research domain, and validate URLs in bounded batches.

## Next recovery sequence

1. Recover the original FELOH-1REF workbook and reconcile its 133 URLs against the 29-URL extracted Corpus register.
2. Inspect all current owned repositories and their source/reference registers, README files, documentation trees and PR descriptions.
3. Recover exact URLs from prior conversations across the research areas: Africa and international relations; history and heritage; IKAI optics and computing; GNU/Linux, Guix and Nix; NAKEBUSEN; WARENA; FELOH identity, governance and creative practice.
4. Verify status using HTTP-aware checks and authoritative source review; retain redirect chains and failures.
5. Publish a dated delta on each update; never overwrite historical provenance.
6. Only after reconciliation, issue a defensible total for unique URLs and source records.

## Current repository scope discovered

- https://github.com/donfelohke/donfelohke
- https://github.com/donfelohke/donfelohke.github.io
- https://github.com/donfelohke/feloh-corpus
- https://github.com/donfelohke/Gallery
- https://github.com/donfelohke/NAKEBUSEN
- https://github.com/donfelohke/WARENA
- https://github.com/donfelohke/Ikai
- https://github.com/donfelohke/Genje

This is the eight-repository result returned by the connected GitHub repository search in this pass. It is not silently substituted for the historical ten-repository audit.

## Acceptance criteria

- All exact URLs trace to a source.
- URL totals are reproducible from the CSV.
- Duplicates and aliases are explicit.
- Link health is dated and evidence-backed.
- Unverified names/domains are not converted into guessed URLs.
- The register remains a research asset, not an automatic permission to publish every source link on a public-facing website.
