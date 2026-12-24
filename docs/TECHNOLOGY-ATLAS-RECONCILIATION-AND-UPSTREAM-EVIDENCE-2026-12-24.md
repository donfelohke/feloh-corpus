# FELOH Technology Atlas — Specialist Reconciliation and Upstream Evidence

**Date:** 24 December 2026  
**Status:** RESEARCH / RECONCILIATION — NOT AN ADOPTION OR QUALIFICATION DECISION  
**Parent:** [FELOH Technology & Systems Atlas](TECHNOLOGY-AND-SYSTEMS-ATLAS-2026-12-24.md)  
**Authority:** FELOH Corpus owns shared taxonomy and routing; specialist repositories own domain architecture and qualification evidence.

## 1. Purpose and method

This pass checks the initial 145-record Atlas against current specialist documentation and a bounded set of upstream release and project sources. It is not a complete audit of every record, dependency, licence, package or installed host.

Evidence labels used here:
- **Verified release/source evidence:** a dated release page, upstream project statement or build-farm record was located.
- **Partial:** useful evidence exists, but does not establish all required facts (for example, release version without compatibility or licence verification).
- **Not revalidated:** no sufficiently authoritative current evidence was captured in this pass.

An upstream release is not evidence of Guix package availability, build success, target-hardware compatibility, installation, qualification or deployment.

## 2. Specialist authority reconciliation

### WARENA

The current WARENA Technology Constitution is binding policy. Its rules materially constrain how the Atlas classifies technologies:

- WARENA and WARENA-governed IKAI architecture are native-first, libre-first, local-first, inspectable, reproducible and user-controlled.
- JavaScript is prohibited as a WARENA/IKAI systems, application, runtime, UI, build or integration dependency. Web technologies are excluded as WARENA/IKAI application architecture. Static publication and external documentation are not automatically prohibited system runtimes.
- GNU Guix is the reference foundation; Guix Home and RDE are configuration candidates. Nonguix is a conditional exception path.
- X.Org is the X11 compatibility baseline; XLibre is a separate comparison. Wayland remains a distinct research/experimental track.
- Gershwin/GNUstep/Objective-C is a first-class packaging target, not a production default. Guile-WM, WM-NG and dwl-guile are distinct research tracks.
- OpenXR is a native API candidate; WebXR is excluded.
- Btrfs/Restic are recovery candidates, not evidence of a tested backup. Independent restore is mandatory.
- No candidate becomes LIVE merely because it exists upstream, evaluates, builds or passes CI.

The WARENA Technology Qualification Matrix explicitly states Gate A for the reference workstation has not been executed. The Atlas must not promote GNU Guix System, desktop components, filesystems or backup systems to installed/qualified/live states without the specialist evidence.

### IKAI

IKAI's README states RESEARCH / WORK IN PROGRESS, not a released product. Its research boundaries require participant authority, local-first operation, no biometric authority, evidence-led interpretation and honest maturity labels. The Atlas should retain IKAI ownership for relevant spatial, perception and local-inference technologies, but not imply a working mirror, calibrated sensing pipeline, validated tracking accuracy or deployed XR system.

### GENJE

GENJE's README distinguishes creative practice from WARENA engineering and NAKEBUSEN commerce. Its technical method explicitly separates notation, observed performance, sensor measurements, animation, music timelines and interpretation. Labanotation/Kinetography Laban, Benesh Movement Notation, Motif, C3D, BVH, FBX, OSC and MIDI have different purposes and abstraction levels; conversions require adapters, provenance, coordinate/timebase metadata and loss records. Research protocols do not prove implemented parsers, converters or motion-capture pipelines.

### NAKEBUSEN

NAKEBUSEN remains the sole commercial transaction interface. Its README makes WhatsApp the enquiry channel and M-PESA the payment rail; Daraja is research, not an integration claim. Braiding and nail care are private/on-demand enquiries, not public headline offers or public prices. The Atlas should not turn those private enquiries into approved public service offers or infer a booking workflow from a messaging tool.

## 3. Bounded upstream evidence captured

| Technology | Evidence captured | Correct interpretation for the Atlas |
|---|---|---|
| GNU Guix | Guix build-farm records show Guix 1.5.0 package derivations being built in December 2026; one captured build failed. The Guix source history also shows active package commits on 23 Dec. | Evidence of active development and package builds, not a declaration that a new Guix 1.6.0 release is available. The previous “1.6.0 release preparation” statement is not substantiated by this evidence. |
| GNU Guile | Downstream FreeBSD port records show 3.0.12 updated 6 Dec and link to the upstream v3.0.12 NEWS file. | Record 3.0.12 as a reported current stable 3.0-series release, pending direct upstream tag/changelog and Guix package revision checks. |
| X.Org | The X.Org project explains that individual modules are released independently; the last full stack release is X11R7.7. | Do not describe X.Org as having one single current “stack version”. Track xserver, drivers, libraries and protocol modules independently. The prior “X.Org 26.1.0” wording is insufficiently precise and is not retained as a verified server version. |
| XLibre | The project release page lists xlibre-xserver-25.2.4, released 9 Dec, with explicit-sync work and several security fixes. | The earlier “25.3.0” claim is not supported by the captured release page. Use 25.2.4 as the latest release evidenced in this pass; recheck before pinning. |
| Restic | Official release announcement: 0.20.0, 19 Nov 2026. It includes two security-related restore fixes and repair/index improvements. | Strong candidate for recovery research, but WARENA must still test backup consistency, independent restore, permissions, encryption-key recovery and off-host copies. |
| Yggdrasil | Upstream release page lists 0.5.15, 24 Oct 2026; Go 1.26 is required to build it. It includes routing fixes and connection timeout changes. | Record the build-toolchain dependency and assess peer discovery, network exposure, key lifecycle, firewalling and operational complexity before any adoption. |
| SuperCollider | Upstream release page lists 3.14.1, 24 Nov 2026. Upstream project README describes scsynth, supernova, sclang, scide and Quarks. | Strong GENJE candidate, not an integrated production rig. Pin compatible extensions; upstream notes FluCoMa compatibility changes in the 3.14 line and Linux stable-release build considerations. |
| GNUnet | GNUnet announcement lists 0.29.0 in Aug 2026 and warns of compatibility breaks with 0.28.x plus unresolved usability and mobile privacy issues. | Keep research-only. Do not treat it as a drop-in network overlay or production privacy guarantee. |
| RTAB-Map | No authoritative release/tag evidence was captured in this pass. | Version remains unknown; compare upstream release, ROS package version and Guix package separately. |
| libobjc2 | No authoritative release/tag evidence was captured in this pass. | Version remains unknown; verify ABI compatibility with GNUstep Base/GUI and selected compiler/toolchain before pinning. |
| TidalCycles | No sufficient primary-source evidence captured here to establish a canonical-source migration or GitHub archival status. | Do not assert that Codeberg is the sole canonical upstream until the project itself confirms this. Verify package/source provenance and SuperDirt compatibility. |
| GNU Hurd | This pass did not independently establish the current 64-bit x86 support status. | Keep the Atlas entry research-only; verify the official Hurd status and target-hardware support before making capability claims. |

### Source links

- Guix build farm: https://bordeaux.guix.gnu.org/
- Guix source history snapshot: https://view.qaq.land/guix/-/log/master
- Guile upstream NEWS tag (linked by downstream port record): https://codeberg.org/guile/guile/src/tag/v3.0.12/NEWS
- FreeBSD Guile 3 port status: https://portstatus.org/lang/guile3/
- X.Org project: https://www.x.org/
- XLibre releases: https://github.com/X11Libre/xserver/releases
- Restic 0.20.0 announcement: https://restic.net/blog/2026-11-19/restic-0.20.0-released/
- Yggdrasil releases: https://github.com/yggdrasil-network/yggdrasil-go/releases
- SuperCollider releases: https://github.com/supercollider/supercollider/releases
- SuperCollider project architecture: https://github.com/supercollider/supercollider
- GNUnet 0.29.0 announcement: https://stage.gnunet.org/en/news/2026-08-0.29.0.html

## 4. Atlas data-quality findings

1. The 145-record register is a useful discovery baseline, not a complete technology inventory or SBOM.
2. The 0.2.0 schema now supports optional upstream version, release date, source-level evidence and secondary functional roles. Package availability, dependency/interface edges, security-advisory state, specialist canonical-document paths and qualification-test references remain to be modelled.
3. Several licence fields are necessarily provisional. A project-level licence must not be substituted for component, plugin, firmware or transitive-dependency licences.
4. Maturity and adoption status are separate. Evidence sources are now recordable, but named qualification tests and specialist review gates are not yet machine-enforced.
5. The operations-automation category has only one record in this initial set; operational monitoring, logging, service lifecycle, deployment, restore drills and configuration management require fuller coverage.
6. The Atlas currently needs explicit entries or references for WARENA's Guix Home, Guix Shepherd, WM-NG, dwl-guile, Nix/Nixpkgs comparator, Magit, Eglot and native OpenXR implementation/runtime candidates.
7. GENJE format coverage should include Benesh Movement Notation, Motif, C3D, BVH and FBX as distinct formats/methods, not collapse them into a generic motion-capture entry.
8. IKAI's optical/display stack, camera interfaces, calibration, sensor synchronisation, local inference and privacy controls need to link to its M1 bench and research protocol.
9. NAKEBUSEN operational tools must remain limited to documented customer communication, payments and records; no CRM/ERP or automated booking dependency is implied.
10. The initial duplicates for BagIt, Zotero and Pandoc have been consolidated into one canonical record per technology. Secondary functional roles now represent cross-category use without duplicate identities.

## 5. Recommended next changes

### P0 — Correctness and authority
- Preserve WARENA's JavaScript and web-architecture exclusions as policy metadata, not as an ordinary technology recommendation.
- Preserve the distinctions X.Org/XLibre, Gershwin/GNUstep, Guile-WM/WM-NG/dwl-guile, OpenXR/WebXR and Guix/Nonguix.
- Correct the XLibre release note to 25.2.4 where the dated upstream page is the evidence basis.
- Remove any unsupported Guix 1.6.0, X.Org 26.1.0, RTAB-Map, libobjc2 or TidalCycles current-version/source-migration assertions.

### P1 — Data contract
The 0.2.0 schema now adds optional upstream_version, release_date, evidence_sources[] and secondary_functions fields. Remaining fields for a reviewed future schema revision:
- upstream_ref and immutable source commit/tag;
- package_sources[] with distribution/channel and package revision;
- dependencies[] and interfaces[];
- security_status with advisory references and review date;
- specialist_record with canonical repository path;
- qualification_tests[] with test ID, target, result and evidence path.

Do not bulk-fill these fields with inferred or undated values.

### P2 — Specialist reconciliation
- WARENA: reconcile against Stack Register, Technology Constitution, Desktop Architecture, qualification matrix and current PRs.
- IKAI: reconcile against M1 optical/display bench, mirror validation, I/O research, privacy model and research protocol.
- GENJE: reconcile against movement IR, notation/interoperability validation, TidalCycles/SuperCollider research and creative provenance.
- NAKEBUSEN: reconcile against service catalogue, customer journey, privacy/operations and payment safeguards.
- FELOH/Gallery: reconcile shared source provenance, rights and approval metadata.

## 6. Explicit disposition

This report records evidence and discrepancies only. It does not approve procurement, installation, configuration changes, package pinning, migration, service integration, qualification or deployment. The Atlas remains PROPOSED / RESEARCH REGISTER.

**AI suggests. The human decides.**
