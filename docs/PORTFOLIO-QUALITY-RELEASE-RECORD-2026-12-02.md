# FELOH GitHub Portfolio Quality — Release Record

**Date:** 2 December 2026  
**Scope:** Historical ten-source tranche (eight portfolio-owned repositories plus two external engineering references), the public website, cross-project documentation navigation and GitHub account-settings guidance  
**Release branch:** `portfolio/quality-navigation-2026-12-02`  
**Release state:** Historical report recorded ten PR entries; current ownership reconciliation verifies eight owned repositories and leaves two external PR attributions unresolved. The recorded website Pages workflow passed.

## Ownership correction · 21 December 2026

The ten-source release scope included eight @donfelohke-owned repositories and two external projects now verified under engstrand-config. Historical PR #18 and #19 references below cannot be resolved under the former owner and are not reassigned to the external repositories. Preserve the original report as history, not as current ownership or PR proof.

## 1. Outcome

The historical tranche was recorded as a ten-repository portfolio merge. The 21 December ownership reconciliation establishes that its scope should be read as eight owned repositories plus two external references; the two external PR attributions are not verified. It establishes a shared experience, documentation and assurance standard; links that standard from the repository READMEs and documentation indexes; reconciles current NAKEBUSEN service facts; and updates the public website's loc-care FAQ and CSS design-token structure.

**Commercial and identity boundaries preserved:**

- **NAKEBUSEN** remains the loc-care beauty enterprise and the only transaction interface.
- **WARENA** owns systems engineering and infrastructure capability.
- **GENJE ZA WARENA** remains the creative identity and practice.
- **IKAI** remains reflective-computing research / work in progress, not a released product or transaction surface.
- **FELOH** remains the founder and author.
- Nails and braiding remain private on-demand enquiries, not public menu items.
- An enquiry does not confirm a booking.

## 2. Repositories merged

The historical release record listed ten PR entries. Eight rows belong to the current owned portfolio; the two external project rows are preserved as unverified historical references and are not counted as verified owned-repository merges.

| Repository | PR | Merge commit |
|---|---:|---|
| [Public website](https://github.com/donfelohke/donfelohke.github.io) | [#243](https://github.com/donfelohke/donfelohke.github.io/pull/243) | `ab2cf06fab6f6770b8ddfce2c69592d78959819c` |
| [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) | [#138](https://github.com/donfelohke/feloh-corpus/pull/138) | `89e2132f45e33870e54283da3d2aebb1af17aaf7` |
| [WARENA](https://github.com/donfelohke/WARENA) | [#75](https://github.com/donfelohke/WARENA/pull/75) | `17206df974395c59c7f37f4b6c46a5bdcd44a13e` |
| [GENJE](https://github.com/donfelohke/Genje) | [#59](https://github.com/donfelohke/Genje/pull/59) | `e8416b3fa7d7de4ac6fb922305f40ce455b0904e` |
| [IKAI](https://github.com/donfelohke/Ikai) | [#56](https://github.com/donfelohke/Ikai/pull/56) | `1290d492d94c04c51d843fdea96f74b8fb220dab` |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | [#52](https://github.com/donfelohke/NAKEBUSEN/pull/52) | `432d750eec59ee8ab93b32a39ec67f3ae467b59f` |
| [Gallery](https://github.com/donfelohke/Gallery) | [#36](https://github.com/donfelohke/Gallery/pull/36) | `7e57ff12bc1f7ba92d191b1759d677df4eeb6f4f` |
| [Profile README](https://github.com/donfelohke/donfelohke) | [#36](https://github.com/donfelohke/donfelohke/pull/36) | `5457f1cf6627804a2dd23329b4ceb3d7f1c3cc10` |
| [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) (external) | Historical PR #18 — UNVERIFIED under former owner | SHA recorded in the 2 December report; commit ownership not independently verified |
| [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) (external) | Historical PR #19 — UNVERIFIED under former owner | SHA recorded in the 2 December report; commit ownership not independently verified |

## 3. Public website changes

The public page remains a single static, bilingual HTML/CSS publication. This tranche:

- Clarifies the home-visit FAQ as **loc-care only** across the wider Eldoret Town service area. Exact location, suitability, availability and travel costs are confirmed before arrangement.
- Updates both English and Kiswahili FAQ copy and records the approved wording in `docs/WEBCOPY.md`.
- Consolidates the effective CSS colour tokens into one global `:root` palette while preserving the responsive spacing override and existing Rooted Glass / Editorial Terminal visual direction.
- Adds regression assertions for the consolidated palette.
- Retains native HTML/CSS interactions, including the language switch, semantic FAQ disclosures, keyboard focus, reduced-motion and reduced-transparency handling.
- Adds no JavaScript runtime, analytics, tracking, remote fonts, framework, booking automation or payment API.

### Current service facts

| Public loc-care service | Fixed price |
|---|---:|
| Retouch & Styling | KES 700 |
| Sisterlocs Retie | KES 1,500 |
| Artificial Locs Installation | KES 3,500 |

Each price is fixed for its listed service scope. Additional work or scope changes must be explained and agreed before proceeding.

## 4. Verification evidence

### Public website — main branch

| Check | Result |
|---|---|
| Dependency-free publication validation · run 1127 | PASS |
| Static publication regression suite · run 22 | PASS · 10 tests |
| GitHub Pages validation · run 822 | PASS |
| GitHub Pages build · run 822 | PASS |
| GitHub Pages deployment · run 822 | PASS |

Source-level inspection of the merged page confirmed:

- SEO title: 48 characters; meta description: 137 characters.
- Viewport metadata present; exactly one H1.
- Zero script tags; zero duplicate IDs; zero unresolved internal fragment links.
- Responsive breakpoints and reduced-motion, reduced-transparency and forced-colors support are present.
- The effective core colour-token pairs sampled for contrast measured: ink/background 17.36:1; muted/panel 9.78:1; soft/panel 5.83:1; clay/forest 7.10:1; action text/action surface 9.08:1.

These contrast figures apply to the sampled token pairs, not every component, gradient, hover state or rendered screen. They are not a complete WCAG conformance certification.

### Other repositories — main branch

| Repository | Main-branch validation |
|---|---|
| FELOH Corpus · run 508 | PASS |
| WARENA · run 302 | PASS |
| GENJE · run 194 | PASS |
| IKAI · portal validation/build · run 185 | PASS |
| NAKEBUSEN · run 174 | PASS |
| Gallery · run 57 | PASS |
| Profile README | No configured workflow run returned |
| dwl-guile | No configured workflow run returned |
| home-service-dwl-guile | No configured workflow run returned |

The profile README and two external references had no reported workflow runs. No CI pass is claimed; the external references are not part of the owned portfolio.

### Cross-repository link audit

The 2 December historical Lychee workflow was explicitly configured as a **non-blocking baseline** (`continue-on-error: true`, `fail: false`, 20-minute job timeout). Run 94 was still in progress when this release record was prepared. Its report must be reviewed and genuine broken links separated from network false positives before the workflow is promoted to a required gate. This does not invalidate the successful repository validation runs above. A direct main-branch file check at that time reported the shared standard link in **10/10 root READMEs** and **9/9 documentation indexes** across the ten-source scope; this is not a count of ten owned repositories.

## 5. GitHub account settings — manual work remains

The connected GitHub profile read on 2 December returned the current display name **F3L0H #HisGenjeness**. The preferred public display name recorded in the account guide is **F3L0H 🇰🇪**.

The connected integration can read the profile and update repository files, but it does not expose writes for the account profile editor, pinned-repository order, repository descriptions, topics or homepage metadata. Therefore the following are **prepared, not applied**:

- Profile display name, bio, location, website and social link.
- Six pinned repositories in the approved order.
- Repository descriptions and topics.
- Any homepage metadata that has a real, maintained destination.

The copy-ready instructions and exact values are in [GitHub Account Revamp — Manual Settings and Copy](GITHUB-ACCOUNT-REVAMP-MANUAL-SETTINGS-2026-11-24.md). The NAKEBUSEN repository description in that guide has been corrected to describe the loc-care beauty enterprise only; WARENA owns technical capability.

## 6. Release limits and follow-up

- GitHub Pages build and deployment workflows passed. A separate live-browser smoke test, physical-device review and screen-reader review were not available in this run.
- The web retrieval client could not fetch the deployed page for an independent live-content check. Do not equate a successful deployment job with a completed visual QA pass.
- No profile, pin, About-field, topic or branch-protection settings were changed.
- No trademark/legal conclusion, customer testimonial verification, linguistic certification or product-release claim is made.
- Review the non-blocking cross-repository link-audit report when run 94 completes; triage true failures and network false positives.
- Apply and verify the manual GitHub account settings in a signed-out browser session.

**Meaning of “full proof”:** an auditable chain of source changes, tests, merge commits and deployment evidence—not a claim that a system is literally foolproof or that every live, physical and account-level state has been independently verified.
