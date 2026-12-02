# GitHub Account Revamp — Manual Settings and Copy

**Updated:** 2 December 2026 · original guide 24 November 2026  
**Programme:** [Coordinated revamp issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Status:** Copy and order proposal for manual GitHub account settings  
**Authority:** Founder-approved identity and repository architecture

The connected GitHub integration can update repository files and create pull requests, but it does not expose the account profile editor, pinned repository reorder, repository description editor or topic editor. Apply the following settings manually in GitHub.

## 0. Current metadata audit — 26 November 2026

Authenticated GitHub API recheck on 27 November 2026 confirmed the following across all ten existing public repositories:

- **7/10 repositories have no description.**
- **3/10 have descriptions:** `donfelohke`, `dwl-guile` and `home-service-dwl-guile`.
- **10/10 have no repository topics.**
- **10/10 have no homepage URL set** in repository metadata.
- All ten are public, unarchived and use `main` as their default branch.

The connected GitHub integration can update repository files but does not expose repository description, homepage URL, topic, profile or pin writes. The copy-ready descriptions and topics below therefore remain manual account actions; no metadata change is claimed as applied. Set a repository homepage URL only when that repository has a real, maintained public destination; do not fill the field with the umbrella website merely to remove an empty value.

**Current pillar mapping:** GRACE → NAKEBUSEN; GRIT → WARENA; GLORY → GENJE / GENJENESS. GENJE's authored English interpretation is GREATNESS; WARENA's authored English interpretation is THE POWERFUL. These are distinct authored brand interpretations, not interchangeable synonyms or literal dictionary translations. FELOH remains the founder and author, with decision authority. IKAI integrates NAKEBUSEN + WARENA through reflective-computing R&D / WIP; it is not a separate practice or transaction domain. **ONLY NAKEBUSEN TRANSACTS.**

See the [current identity clarification](IDENTITY-CANONICAL-CLARIFICATION-2026-11-26.md) for the shared source of record.

## 1. Profile presentation

**Current GitHub display name (API observed 2 December 2026):** F3L0H #HisGenjeness. Preserve the short public identity; use Felix Lwova only where legal or formal attribution is needed.

**Bio (copy-ready):**
```text
Founder · CTO · Loctician · Creative Technologist | Kenya
```

**Website:**
```text
https://donfelohke.github.io/
```

**Location:** Kenya (or leave blank if a more specific public location is not deliberately chosen). Do not infer the account holder's current location from the business address.

**Social link:** X — https://x.com/donfelohke

Use the profile README as the detailed introduction. Do not duplicate the entire brand constitution in the short bio.

## 2. Pinned repositories — exact order

Pin these six repositories in this order:

1. `donfelohke.github.io` — public website and primary entry point
2. `NAKEBUSEN` — primary enterprise and only transaction interface
3. `WARENA` — systems engineering and infrastructure
4. `feloh-corpus` — shared canon, evidence and provenance
5. `Ikai` — reflective-computing research
6. `Genje` — creative and embodied practice

Keep `Gallery`, `dwl-guile` and `home-service-dwl-guile` discoverable in the repository list, but do not let supporting infrastructure displace the six primary public destinations.

## 3. Repository descriptions

Use concise descriptions that explain the actual project without claiming unverified release status.

| Repository | Suggested description |
|---|---|
| `donfelohke.github.io` | Public home for Don Feloh: NAKEBUSEN enterprise, WARENA systems engineering, IKAI research, GENJE creative practice and FELOH Corpus |
| `NAKEBUSEN` | Loc care and natural-hair craft in Eldoret, Kenya — the primary beauty enterprise and sole transaction interface |
| `WARENA` | Libre-first, local-first systems engineering, GNU/Linux, infrastructure and reproducible computing |
| `feloh-corpus` | Shared canon, research governance, evidence, provenance and cross-project indexes |
| `Ikai` | Reflective-computing, mirror-systems and human-directed interaction research — work in progress |
| `Genje` | Genge-rooted sound, livecoding, movement, choreography and embodied creative practice |
| `Gallery` | Asset provenance, rights, consent and approval records for the FELOH ecosystem |
| `donfelohke` | Profile README and public project index for F3L0H / @donfelohke |
| `dwl-guile` | Guile-configurable dwl Wayland compositor with REPL — supporting WARENA engineering project |
| `home-service-dwl-guile` | GNU Guix Home service for dwl-guile configuration in Guile Scheme |

## 4. Suggested repository topics

Topics are discovery metadata, not proof of implementation or release. Add only the topics that accurately match the repository's current contents. The website topics below describe its static, bilingual public-home implementation; they do not imply a web-application runtime.

| Repository | Suggested topics |
|---|---|
| `donfelohke.github.io` | `github-pages`, `static-site`, `html`, `css`, `accessibility`, `bilingual`, `portfolio` |
| `NAKEBUSEN` | `loc-care`, `eldoret`, `kenya`, `beauty-services`, `natural-hair-care`, `small-business` |
| `WARENA` | `gnu-linux`, `guile`, `scheme`, `reproducible-builds`, `infrastructure`, `local-first`, `libre-software` |
| `feloh-corpus` | `research-governance`, `provenance`, `documentation`, `knowledge-management`, `evidence` |
| `Ikai` | `reflective-computing`, `human-computer-interaction`, `optics`, `mirror-systems`, `privacy`, `research` |
| `Genje` | `livecoding`, `genge`, `algorithmic-music`, `choreography`, `movement-notation`, `creative-coding` |
| `Gallery` | `asset-provenance`, `rights-management`, `consent`, `approval-workflow`, `creative-assets` |
| `donfelohke` | `profile-readme`, `portfolio`, `personal-website` |
| `dwl-guile` | `wayland`, `dwl`, `guile`, `scheme`, `linux`, `compositor` |
| `home-service-dwl-guile` | `guix`, `guix-home`, `guile`, `scheme`, `wayland`, `dwl` |

## 5. Manual application steps

1. Open https://github.com/settings/profile.
2. Set the display name, bio, location, website and social link using the values above.
3. Open https://github.com/donfelohke.
4. In the pinned repositories section, select **Customize your pins**.
5. Pin the six repositories in the exact order above and save.
6. Open each repository's **About** section, edit its description and topics, then save.
7. Revisit the profile page in a signed-out/private browser window and confirm the public first impression and pinned order.

## 6. Copy and governance rules

- The profile is the founder-and-author landing page; the website is the primary public home.
- NAKEBUSEN leads commercially. **ONLY NAKEBUSEN TRANSACTS.**
- WARENA is capability, IKAI is research, GENJE is creative practice and FELOH Corpus is governance/provenance.
- Do not call IKAI a released product, GENJE a WARENA subsidiary or Gallery a live public gallery.
- Do not imply every repository is a finished product.
- Keep profile copy concise; send technical detail to the specialist README and Corpus.


## 7. Recheck record — 27 November 2026

The authenticated GitHub API was queried again for all ten repositories. The result remains:

- **7 repositories without descriptions**; only the profile README repository and the two supporting Guile repositories have descriptions.
- **10 repositories without topics**.
- **10 repositories without a homepage URL** (null or empty).
- The six-repository pin order above remains the intended public discovery order.

The API recheck does not prove that profile display name, bio, location, website, X link or pins have been changed. Verify those manually after application, using a signed-out browser session. Do not report the account presentation as complete until that check is recorded.

## 8. Fields not changed or not independently verified — 27 November 2026

The authenticated GitHub connector confirmed the account login as `donfelohke`, the current connected display name as `F3L0H #HisGenjeness`, and the current avatar resource URL. It does not expose the account profile editor or a reliable public rendering of every manual profile field.

Treat the following carefully:

- **Display name:** current connected value is `F3L0H #HisGenjeness`; preferred public display name is `F3L0H 🇰🇪` as recorded in the 29 November direction below. Apply manually only if the owner still wants that exact change.
- **Bio, company, location, website, social links, pronouns and status:** not independently read back from the public profile in this pass. Apply only the approved copy in this guide; do not report completion before a signed-out verification.
- **Company:** no new company value is prescribed here. Do not imply WARENA is the parent company of NAKEBUSEN or the other practices.
- **Pronouns:** no value was supplied for this audit. Leave unchanged rather than infer.
- **Status message:** no new status text was approved. Leave unchanged rather than inventing an availability or hiring claim.
- **Avatar:** the account avatar resource was retrieved, but its visual quality, identity suitability and crop were not independently reviewed. Do not replace it without a separate visual review and explicit selection.
- **Public email:** an email value returned by an authenticated connector is not evidence that the address is publicly visible. Do not copy it into the public profile or expose it as a contact route without explicit confirmation.

## 9. Completion record

| Area | State |
|---|---|
| Public website and README alignment | MERGED |
| Specialist README and research documentation updates | MERGED |
| Profile README | MERGED |
| Account display name / bio / location / website / social fields | MANUAL APPLICATION PENDING |
| Six pinned repositories | MANUAL APPLICATION PENDING |
| Repository descriptions and topics | MANUAL APPLICATION PENDING |
| Company / pronouns / status / avatar | NOT CHANGED; owner decision or visual review required |
| Signed-out public profile verification | PENDING |

Do not mark the account revamp complete until the manual fields, pins and repository About metadata are applied and the public profile is checked while signed out.


## 10. Profile README refresh — 27 November 2026

The profile README at [donfelohke/README.md](https://github.com/donfelohke/donfelohke/blob/main/README.md) was refreshed directly on the default branch after the latest account and research audit.

**Commit:** [9391e5104d191d692fbcee99b8c1bde3a5868daa](https://github.com/donfelohke/donfelohke/commit/9391e5104d191d692fbcee99b8c1bde3a5868daa)

The update:
- preserves the founder-approved six-repository discovery and pin order;
- records WARENA's current recursive expansion, **Warena Architecture Re Network/ed Artefact**, and distinguishes it from the authored English interpretation **THE POWERFUL**;
- adds the 27 November cross-domain synthesis on cooperative/federated computing and embodied interaction;
- adds the current GENJE livecoding research record;
- adds the FSF machine-learning freedom announcement as an external research lead, not as a claim of completed evaluation or implementation;
- identifies Utility Shell Kernel as exploratory architecture discussion, not an implemented kernel;
- retains research/implementation/deployment evidence boundaries and **ONLY NAKEBUSEN TRANSACTS**.

**Verification:** the updated README was fetched again from the default branch. The canonical expansion, research links, Utility Shell Kernel maturity boundary and six-repository order were confirmed in the returned content.

This file update does not change account-level profile fields, repository About metadata, topics or pinned repositories. Those remain manual actions described above.


## 11. Account-wide documentation revamp — 27 November 2026

The account-wide documentation and page-source tranche is recorded in [Repository Documentation Revamp](REPOSITORY-DOCUMENTATION-REVAMP-2026-11-27.md). It covers all ten public repositories, exact files changed, the new Corpus canonical synthesis, WARENA research briefs, website pricing/copy reconciliation, broken-link corrections and CI evidence.

The profile README and repository documentation are committed. Account-level About fields, topics, homepage metadata and the six pinned-repository order remain separate GitHub settings actions; repository file commits do not change those settings.


## 12. Current account direction and verified state — 29 November 2026

This section supersedes the earlier display-name proposal and records the latest live API and workflow checks. Historical entries above are retained as provenance.

### Public identity direction

- **Preferred public display name:** `F3L0H 🇰🇪`.
- **Profile identifier:** `@donfelohke`.
- **Identity marker:** `#HisGenjeness`.
- **Creative identity:** `GENJE ZA WARENA`; this is preferred over GENJE WORKS as the lead public identity.
- **Profile README heading:** `F3L0H 🇰🇪`.
- **Role line:** `Founder · CTO · Loctician · Creative Technologist`.
- **Bio proposal:** `Founder · CTO · Loctician · Creative Technologist · #HisGenjeness`.
- Keep Felix Lwova for formal attribution and legitimacy where needed; do not make the full legal name the dominant public heading.
- Do not reuse the superseded verb-sequence “FELOH generates. NAKEBUSEN grounds. IKAI reflects. WARENA enables. GENJE embodies.”

### Current repository metadata recheck

Authenticated GitHub API recheck on 29 November 2026 confirms:

- All ten repositories remain public, unarchived and on `main`.
- **7/10 descriptions are empty**; the other three are the profile repository and the two Guile support repositories.
- **10/10 topics are empty.**
- **10/10 homepage fields are null or empty.**
- Immediately before this follow-up tranche, the per-repository checks returned zero open PRs across all ten repositories; this update now has Corpus PR #125 and profile PR #31 open for review.
- The ten-repository documentation/governance tranche recorded in Corpus issue #78 was merged on 29 November. The current main-branch validation snapshot is recorded below.

### Current main-branch validation snapshot

| Repository | Latest observed main commit | Latest observed workflow result |
|---|---|---|
| `donfelohke.github.io` | `f158c759120874877fb415b52b1596efcf1f1ebf` | Static site validation PASS; GitHub Pages workflow PASS |
| `feloh-corpus` | `aeed76bc2cb6d7633cd7af49faf188531f7e0035` | Knowledge-base documentation validation PASS |
| `NAKEBUSEN` | `5715a8206bbebfbfd955b80639f34896523cccc3` | Repository baseline validation PASS |
| `WARENA` | `d127d6e5773f4e154fe45b43e80ab9f177b6dec9` | Repository baseline validation PASS |
| `Ikai` | `7c286fa822d00680c8a21f8759335d548f3ab8f3` | Validation and portal build PASS |
| `Genje` | `161e02cdf5c0ee63df1d0a53d3cee2bab8f6c9a7` | Repository baseline validation PASS |
| `Gallery` | `e748d317c11338f02e58476c5327074e3798a16d` | Gallery governance baseline PASS |
| `donfelohke` | — | No workflow runs returned |
| `dwl-guile` | — | No workflow runs returned |
| `home-service-dwl-guile` | — | No workflow runs returned |

These results establish the reported workflow outcomes for the listed revisions; they do not replace manual browser/accessibility review, Guix evaluation/build/activation, compositor runtime tests or signed-out profile verification.

### Security and branch governance boundary

The 29 November security audit confirms repository rulesets on the public website and FELOH Corpus only. Both currently prevent deletion and non-fast-forward updates, but do not provide a complete required-review/status-check gate. No rulesets were returned for the other eight repositories. Legacy branch-protection reads returned HTTP 403 for all ten repositories, so their absence cannot be asserted.

No branch-protection or ruleset settings were changed. Do not weaken the two existing rulesets. A complete protection baseline requires an authorized administrative session, inspection of legacy protection, and staged verification against actual workflow checks.

### Manual account actions still outstanding

The connected GitHub integration cannot write profile fields, pinned-repository order, repository descriptions, topics or homepage metadata. Apply and verify these manually:

1. Set the profile display name and bio using the current direction above.
2. Set the public website URL and the supplied X profile link.
3. Pin the six repositories in the exact order in section 2.
4. Apply the copy-ready descriptions and relevant topics in sections 3 and 4.
5. Set a repository homepage only where that repository has a maintained, relevant public destination; do not populate every homepage field with the umbrella website.
6. Verify the public profile and repository About panels in a signed-out/private browser session.

Do not mark the GitHub account overhaul complete until those settings are applied and independently verified.


## 6. Recheck · 2 December 2026

The authenticated GitHub account is @donfelohke. The GitHub profile API currently returns the display name **F3L0H #HisGenjeness**. The profile README repository is the detailed public introduction. At the time of this 29 November snapshot, its architecture update was still proposed in [profile PR #34](https://github.com/donfelohke/donfelohke/pull/34); that proposal was superseded by [profile PR #36](https://github.com/donfelohke/donfelohke/pull/36), merged on 2 December. The current main-branch README heading is **F3L0H 🇰🇪**.

The connected GitHub actions available in this workflow can read profile data and repository content, create branches/commits and update files. They do **not** expose writes for the account display name, bio, location, social links, pinned-repository order, repository descriptions, repository topics or repository homepage metadata. Those settings remain manual GitHub web actions. No account metadata or pin changes are claimed as completed here.

### Copy-ready repository descriptions

| Repository | Description |
|---|---|
| donfelohke.github.io | Public home for Don Feloh: NAKEBUSEN loc care, WARENA systems, GENJE creative practice and ecosystem research |
| NAKEBUSEN | Loc care, beauty craft and customer operations in Eldoret, Kenya |
| WARENA | Libre-first systems engineering, computing infrastructure and technology R&D |
| feloh-corpus | Shared identity, governance, research evidence, provenance and cross-project architecture |
| Ikai | R&D into the NAKEBUSEN + WARENA integration through local-first reflective computing and modular interfaces |
| Genje | Genge-rooted sound, livecoding, music, movement and creative technology |
| Gallery | Asset provenance, rights, consent, curation and publication approval |
| donfelohke | Founder profile and public overview of the FELOH practice |
| dwl-guile | Guile-configurable dwl compositor project and GNU/Linux desktop engineering |
| home-service-dwl-guile | GNU Guix Home service for configuring and managing dwl-guile |

### Suggested topic sets

Use only relevant topics, not keyword stuffing:

- **Website:** personal-website, github-pages, nakebusen, loc-care, eldoret, kenya, bilingual
- **NAKEBUSEN:** loc-care, beauty, dreadlocks, hair-care, eldoret, kenya
- **WARENA:** systems-engineering, gnu-linux, libre-software, infrastructure, reproducible-builds, local-first
- **FELOH Corpus:** governance, research, provenance, knowledge-management, documentation, evidence
- **IKAI:** reflective-computing, human-computer-interaction, local-first, privacy, mirror-interface, research
- **GENJE:** genge, livecoding, creative-coding, dance, movement, choreography, performance
- **Gallery:** digital-asset-management, provenance, consent, copyright, curation
- **dwl-guile:** guile, scheme, dwl, wayland, linux, window-manager
- **home-service-dwl-guile:** guix, guix-home, guile, dwl, linux

### Pin order

1. donfelohke.github.io
2. NAKEBUSEN
3. WARENA
4. feloh-corpus
5. Ikai
6. Genje

Do not pin Gallery or supporting compositor repositories ahead of these six primary discovery destinations. Set repository homepage URLs only where a maintained public destination genuinely exists; do not use the umbrella website to fill every blank field.


## 13. Connected-account recheck — 2 December 2026

The authenticated profile read returned the current display name **F3L0H #HisGenjeness** and account login **donfelohke**. The preferred public display name remains **F3L0H 🇰🇪**; the profile editor and pin controls are not exposed through the connected GitHub integration. No account-level change is claimed.

The NAKEBUSEN repository description above has been narrowed to the actual loc-care beauty enterprise. Do not describe NAKEBUSEN as a general technology-services umbrella; WARENA owns the systems-engineering capability.


## 14. Portfolio quality release — 2 December 2026

The ten-repository portfolio quality tranche has been merged. The public website's main-branch static validation, ten-test regression suite, GitHub Pages build and deployment workflows passed. The exact merge commits, per-repository CI outcomes, source-level checks, link-audit status and release limitations are recorded in the [Portfolio Quality Release Record](PORTFOLIO-QUALITY-RELEASE-RECORD-2026-12-02.md).

**Still manual:** preferred display name, profile bio and public fields; six pinned repositories; repository descriptions/topics; and signed-out profile verification. The connected profile still reads **F3L0H #HisGenjeness**; the preferred public display name remains **F3L0H 🇰🇪**. Do not mark account settings complete until the manual steps are applied and verified.
