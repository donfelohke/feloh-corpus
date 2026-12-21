# Repository Ownership and Dependency Audit

**Audit date:** 21 December 2026  
**Account checked:** [@donfelohke](https://github.com/donfelohke)  
**Scope:** repository ownership, external dependency attribution, portfolio directories and historical pull-request references.  
**Status:** VERIFIED INVENTORY / DOCUMENTATION CORRECTION IN REVIEW

## Executive finding

The authenticated GitHub repository inventory for @donfelohke returns **eight owned repositories**. Two additional repositories previously represented as @donfelohke-owned resolve under **engstrand-config**. They are external technical references, not portfolio repositories.

The ten-source research inventory is therefore correctly interpreted as **eight owned repositories plus two external references**, not ten owned repositories.

## Eight verified owned repositories

| Repository | Role |
|---|---|
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | Public platform |
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | Shared canon, governance and evidence |
| [WARENA](https://github.com/donfelohke/WARENA) | Engineering and infrastructure |
| [Genje](https://github.com/donfelohke/Genje) | Creative and embodied practice |
| [Ikai](https://github.com/donfelohke/Ikai) | Reflective-computing research |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | Loc-care enterprise |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset provenance and publication governance |
| [donfelohke](https://github.com/donfelohke/donfelohke) | Founder profile and repository navigation |

This is the authenticated account inventory observed on the audit date. Private or inaccessible repositories cannot be inferred from a public search result.

## Two external repositories

| Repository | Verified metadata | Correct treatment |
|---|---|---|
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) | Owner: engstrand-config; fork: true; parent: [djpohly/dwl](https://github.com/djpohly/dwl); default branch: main; not archived | External fork reference relevant to compositor research. Not owned by @donfelohke. |
| [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | Owner: engstrand-config; fork: false; default branch: main; not archived | External independently maintained Guix Home integration. Not a fork and not owned by @donfelohke. |

Do not label either as a FELOH-owned repository, a @donfelohke fork, or a separate portfolio practice. Do not attribute their commits, releases, issues or pull requests to @donfelohke.

## Stale historical references

Earlier documentation attributed the following references to repositories under @donfelohke:

- `donfelohke/dwl-guile`, including a recorded PR #20.
- `donfelohke/home-service-dwl-guile`, including a recorded PR #21.

The old-owner repository references are not present in the authenticated owner inventory. Attempts to resolve PR #20 and PR #21 under the current engstrand-config repositories also returned HTTP 404. These PR records are therefore **unverified historical references**, not active PRs. They must not be reassigned to the external repositories without evidence.

## Repositories and documents checked

- Authenticated owner inventory: eight repositories returned.
- Recursive Git trees: all eight owned repositories returned complete, non-truncated trees.
- Exact `dwl-guile` code/documentation search: eight matching files were found in `donfelohke.github.io`; the other owned repositories searched did not return matching files.
- Affected website files included `README.md`, `docs/ECOSYSTEM.md`, `docs/PUBLICATION-REGISTER.md`, historical ecosystem records, `index.html` and `tests/test_site.py`.
- The canonical Corpus manifest and cross-repository source inventory also contained incorrect owner attribution and have been reconciled in the linked documentation change.
- The open homepage redesign PR #281 removes the obsolete repository directory; this audit does not overwrite that redesign.

## Required repository-reference policy

1. **Ownership is not inferred from a name.** Verify the full repository name and owner from GitHub metadata.
2. **Separate owned repositories from external dependencies.** External references do not count toward the portfolio total.
3. **Classify forks accurately.** Record the owner, fork flag and parent repository when GitHub provides them. Do not call an independent repository a fork.
4. **Validate PRs under the exact repository owner.** A PR number from an old repository path is not transferable to a renamed, transferred or similarly named repository.
5. **Treat 404 carefully.** It establishes that the requested resource is not accessible at that path; it does not prove that no private, transferred or historical resource ever existed.
6. **Preserve historical records.** Append dated corrections rather than silently rewriting old audit snapshots to imply that they were originally accurate.
7. **No false maturity claims.** Repository existence, a README, a merged PR or a green CI check does not by itself prove a working build, deployment or runtime.
8. **No replacement repositories.** Correct references and ownership records; do not create duplicate repositories.

## Limitations

This audit verifies repository inventory and selected ownership references. It is not a complete content-level audit of every file, a source-code security review, a build qualification, a deployment test or a full external-link crawl. Open PRs unrelated to this ownership correction were left untouched. Branch protections, account settings and production deployment were not changed.

**Disposition:** correct the website and Corpus ownership records; retain the two external repositories as explicitly external technical references; leave unresolvable PR references marked unverified.
