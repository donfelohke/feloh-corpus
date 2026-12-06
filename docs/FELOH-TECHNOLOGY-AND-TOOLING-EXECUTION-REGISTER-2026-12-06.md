# FELOH Technology & Tooling Execution Register — 6 December 2026

**Status:** Portfolio baseline; research and coordination register.  
**Authority:** FELOH Corpus governs shared taxonomy, portfolio boundaries, evidence and navigation. Specialist repositories own implementation and domain evidence.  
**Rule:** Naming a technology does not mean it is selected, installed, funded, integrated, benchmarked or production-approved.

## 1. Method

Derive technology from actual work, in this order: **Pursuit → Activity → Capability → Tool → Adoption decision → Evidence**.

Use explicit maturity states: RESEARCHED, PROPOSED, SELECTED, PROTOTYPED, IMPLEMENTED, VERIFIED, DEPLOYED, RETIRED. Never promote a state without evidence. A successful evaluation is not a build; a build is not runtime validation; a passing unit test is not end-to-end acceptance; a document is not deployment.

## 2. Portfolio ownership

| Element | Pursuit / responsibility | Canonical owner | Boundary |
|---|---|---|---|
| FELOH | Human authorship, direction, research and governance | FELOH Corpus | Not a separate technical runtime or commercial practice |
| NAKEBUSEN · ROOT / GRACE | Loc care, beauty, heritage, craft, dignity and enterprise | NAKEBUSEN | Sole customer-facing transaction interface |
| WARENA · CAPABILITY / GRIT | Libre-first systems engineering, infrastructure, reproducibility and technical enablement | WARENA | Technical capability; no independent checkout |
| GENJE · EXPRESSION / GLORY | Genge-rooted sound, E-Genge, livecoding, movement, choreography and performance | GENJE | Creative and embodied practice; no separate checkout |
| IKAI · MIRROR / INTEGRATION | Reflective computing, optical/display systems, embodied interaction and privacy-preserving perception | IKAI | R&D / WIP; not a released product or transaction domain |
| FELOH Corpus | Shared canon, terminology, evidence, provenance and navigation | FELOH Corpus | Governance and knowledge layer, not a fifth practice |
| Gallery | Asset rights, consent, provenance, integrity and approval | Gallery | Supporting repository; not public CDN or automatic publication source |
| dwl-guile | Guile-configurable Wayland compositor experiment | dwl-guile | Supporting WARENA project; preserve upstream lineage and licence |
| home-service-dwl-guile | GNU Guix Home integration | home-service-dwl-guile | Supporting WARENA integration; build, activation and runtime are separate gates |
| Public website | Public information and NAKEBUSEN-first customer journey | donfelohke.github.io | Static publication; not a second source of truth |

**ONLY NAKEBUSEN TRANSACTS.** An enquiry is not a booking. Service facts, prices, scope and payment safeguards remain governed by NAKEBUSEN source records and the website Public Facts Register.

## 3. Pursuit-to-capability register

### WARENA — systems engineering

| Activities | Required capabilities | Candidate tools | Disposition |
|---|---|---|---|
| Workstation operation/recovery | Hardware inventory, firmware awareness, boot/recovery, rollback, power/thermal visibility | HP EliteBook 835 G8 reference family; UEFI; fwupd; dmidecode; smartmontools; lm-sensors; upower | Gate A plan; exact user machine unverified |
| GNU/Linux construction | Declarative configuration, provenance, rollback, service supervision | GNU Guix / Guix System; Guix Home; Shepherd; RDE; Nonguix only when required | Guix preferred research baseline; no installation claimed |
| Packaging/builds | Pinned inputs, isolation, reproducibility | Guix; Nix/Nixpkgs as comparative tools; containers where appropriate | Guix primary; Nix is not NixOS |
| Desktop/interaction | Display compatibility, compositor, input, accessibility, session reliability | X.Org; XLibre; Gershwin; Guile-WM/dwl-guile; Niri; Noctalia | X11 compatibility-first baseline; Wayland is separate qualification track |
| Development | Native toolchains, debugging, tests, source control | GCC, Clang/LLVM, Guile/Scheme, C23, Objective-C/GNUstep, Rust, Emacs, Geiser, Org, Git, Meson, Make, GDB, Valgrind | Choose per workload |
| Storage/recovery | Integrity, encryption, snapshots, offline backup and tested restore | Btrfs, ext4, LUKS, Restic, SQLite | Proposed; choose by workload and restore evidence |
| Network/security | Segmentation, encrypted transport, identity and local-first operation | nftables, WireGuard, OpenSSH, DNS, TLS, KeePassXC, pass, Podman, Bubblewrap | Architecture/research; no service deployment claimed |
| Operations | Logs, monitoring, update discipline, incident and provenance records | Shepherd; journald/syslog alternatives; exporters only where justified | Evaluate per target |

### NAKEBUSEN — enterprise and customer operations

| Activities | Capabilities | Candidate tools / systems | Boundary |
|---|---|---|---|
| Enquiry/appointments | Accurate service info, direct contact, availability confirmation | Static website, WhatsApp, telephone, human-managed calendar | Enquiry ≠ booking; no automatic confirmation without approved process |
| Service delivery | Consultation, loc-care knowledge, scope and quality | Human craft, service catalogue, operating procedures | Human judgement remains primary |
| Payments/records | Transparent pricing, agreed amount, merchant verification | M-PESA/manual records; locally controlled records | No API, STK push, automated verification or payment-success state implied |
| Public communication | Accurate bilingual copy, accessible pages | Native HTML/CSS static site, source-controlled copy | Public facts must match NAKEBUSEN records; no unapproved Gallery media |
| Privacy | Data minimisation, purpose limitation, retention and access control | Minimal contact records; encrypted local storage where needed | No face analysis, beauty scores, ad profiling or unnecessary cloud collection |

### GENJE — creative and embodied practice

| Activities | Capabilities | Candidate tools | Boundary |
|---|---|---|---|
| Livecoding/music | Pattern authoring, synthesis, timing, MIDI/OSC, reproducibility | TidalCycles, SuperCollider, SuperDirt, SCIDE/Emacs, JACK/PipeWire | GENJE owns creative practice; WARENA owns shared infrastructure |
| Audiovisual performance | Synchronized sound, visuals, projection and capture | SuperCollider, TidalCycles, OBS Studio, GStreamer, FFmpeg, OpenGL/Vulkan candidates | Validate latency, licences and offline use |
| Movement/notation | Capture, analysis, notation, temporal structure, interchange | Laban/Bartenieff, Labanotation, BVH, OSC/MIDI; OpenCV/MediaPipe only after privacy/licence review | Performer remains author; no automated body judgement |
| Creative archive | Credits, consent, versioning, rights | Git, work records, Gallery approval workflow, checksums | Publication requires rights/consent review |

### IKAI — reflective computing

| Activities | Capabilities | Candidate tools | Boundary |
|---|---|---|---|
| Optical/display prototyping | Calibration, brightness, colour, reflection, camera/display geometry | DRM/KMS, capture interfaces, colour tools, photometric measurement | Mirror remains useful with compute off |
| Real-time media | Capture, buffer transport, composition, bounded latency | V4L2, DMA-BUF, DRM/KMS, PipeWire, GStreamer; OpenXR only if justified | End-to-end bench validation required |
| Spatial interaction | Mapping, tracking, coordinate frames | RTAB-Map baseline; ORB-SLAM3 comparison; OpenCV; depth/stereo sensors; ROS 2 only if justified | No face recognition, emotion inference, beauty score or unrequested permanent capture |
| Reflection/memory | User-directed annotation, local records, retrieval/deletion | Local-first model, SQLite, file-canonical storage, retention controls | User remains author; cloud not a dependency |
| Product engineering | Hardware/software integration and test fixtures | LinkStar H68K / RK3568 candidate; Linux; local services | Not an approved BOM or verified prototype |

### FELOH Corpus and Gallery — knowledge and asset governance

| Activities | Capabilities | Candidate tools | Boundary |
|---|---|---|---|
| Research synthesis | Source discovery, claim tracking, citation, revision | Markdown, Git, Org, bibliography tools, SQLite, Recoll, ripgrep | Distinguish primary sources, scholarship, testimony and authored interpretation |
| Knowledge organisation | Stable identifiers, terminology, relations, provenance | Markdown, YAML/JSON metadata, SQLite; RDF/OWL only if justified | Do not mandate a graph database without a query need |
| Cultural/linguistic work | Consent, attribution, translation review, participant authority | Oral-history protocols, controlled glossary, human/community review | Do not infer meanings from brand copy alone |
| Asset curation | Rights, consent, integrity, context, approval | Gallery manifests, SHA-256, metadata tools, versioned originals | Upload does not equal approval |

## 4. Cross-cutting technology inventory

This is a candidate register, not a procurement list.

- **Operating systems/package management:** GNU/Linux, GNU Guix, Guix System, Guix Home, Nonguix, RDE, Nix, Nixpkgs, NixOS, Debian, Fedora, Fedora Silverblue, Flatpak. Distinguish distribution, package manager, configuration framework and app sandbox.
- **Display/desktop:** X.Org, XLibre, X11, Wayland, wlroots, Smithay, dwl, dwl-guile, Gershwin, Guile-WM, Niri, Hyprland, Noctalia, Quickshell. A compositor is not a shell; a shell is not an OS.
- **Languages/toolchains:** Guile/Scheme, C/C23, Objective-C/GNUstep, Rust, Python for bounded tools, Emacs Lisp, POSIX shell; GCC, Clang/LLVM, Meson, Make, CMake where upstream requires, GDB, Valgrind, strace, perf, sanitizers.
- **Storage/data:** Btrfs, ext4, LUKS, SQLite, Restic, Git, content hashes, snapshots.
- **Network/security:** nftables, WireGuard, OpenSSH, TLS, DNS, Podman, Bubblewrap, KeePassXC, pass, hardware keys where available.
- **Media/creative:** TidalCycles, SuperCollider, SuperDirt, PipeWire, JACK, ALSA, MIDI, OSC, OBS Studio, GStreamer, FFmpeg, OpenGL, Vulkan.
- **Movement/spatial:** Labanotation, Laban/Bartenieff, BVH, OpenCV, RTAB-Map, ORB-SLAM3, V4L2, DMA-BUF, DRM/KMS, OpenXR (conditional).
- **Knowledge/research:** Org, Markdown, BibTeX, Zotero/JabRef candidates, Recoll, ripgrep, SQLite, RDF/OWL (conditional).
- **Web publication:** HTML, CSS, static hosting and browser-native semantics. JavaScript is not an approved WARENA/IKAI application runtime; static publication is a separate case.

## 5. Desktop and packaging decisions

| Candidate | Category | Strength | Risk / missing proof | Disposition |
|---|---|---|---|---|
| GNU Guix | Package manager and Guix System foundation | Guile-native, declarative, rollback/reproducibility | Hardware, firmware, app coverage and recovery need qualification | Preferred WARENA baseline |
| Nonguix | External Guix channel | Addresses firmware gaps | External trust and freedom/licence trade-off | Explicit conditional exception |
| RDE | Guix configuration framework | Structured configuration | Maintenance and channel compatibility | Candidate layer, not OS |
| Nix/Nixpkgs | Package/build ecosystem | Broad packages, reproducible environments | Different language/store/operations | Comparative reference |
| NixOS | Linux distribution | Integrated declarative OS | Different system and migration cost | Not selected |
| X.Org | X11 server | Compatibility baseline | Workload and modern session checks | Baseline |
| XLibre | X server project in X.Org lineage | Alternative X11 development | Driver, security, packaging and maintenance | Experiment |
| Gershwin | GNUstep-oriented desktop | Native Objective-C/GNUstep direction | App/session/packaging maturity | Research target |
| Guile-WM/dwl-guile | Wayland compositor experiment | Guile integration | wlroots/Wayland/runtime compatibility | Experimental |
| Niri | Scrollable-tiling Wayland compositor | Distinct workflow; v26.04 upstream release includes background effects | Portals, accessibility, media, power and packaging need tests | Candidate, not default |
| Noctalia | Desktop shell for supported compositors | Widgets, theming and integrations; v5.6.0 release includes plugin/API and packaging changes | PAM/helper packaging, plugins, IPC and offline behavior | Optional shell only |
| Fedora Silverblue | Atomic Linux distribution | Operational comparison | Not WARENA's Guix-first direction | Reference |
| Flatpak | App packaging/sandbox | App isolation/distribution | Portals, permissions and runtime duplication | Per-app exception |

**Category rule:** Niri is a compositor; Noctalia is a shell. Nix is a package/build ecosystem; NixOS is a distribution. Guix is a package manager and the basis of Guix System. Do not collapse these layers.

## 6. Adoption gates

**Gate 0 — Scope/evidence:** identify pursuit, activity, capability, exact hardware/source revisions, privacy, rights, safety, cost and regulatory constraints. No deployment.

**Gate A — Recoverable workstation:** read-only hardware inventory; independent backup and restore test; firmware, storage, Wi-Fi, graphics, suspend/resume and power checks; installation design review; demonstrated rollback. **NOT EXECUTED until machine evidence exists.**

**Gate B — Minimal reproducible system:** pin channels/revisions; evaluate and build a minimal profile; record package origins, firmware exceptions and services; test boot, network, graphics, audio, input, suspend/resume and recovery separately.

**Gate C — Pursuit workloads:** WARENA toolchain/network lab; GENJE audio/livecoding/MIDI/OSC; IKAI optical/display/camera pipeline; NAKEBUSEN human-reviewed operations; Corpus/Gallery provenance and restore.

**Gate D — Release:** human approval, threat model, test report, rollback, licence review, maintenance owner, known limitations and supported configuration.

## 7. Prioritised work register

| Priority | Work | Owner | Evidence required |
|---|---|---|---|
| P0 | Actual workstation inventory | WARENA | Redacted read-only output and exact SKU/components |
| P0 | Independent backup/restore | WARENA | Restore log and recovery medium |
| P0 | Source and licence provenance | Specialist repos | Exact revisions, licences and upstream mapping |
| P1 | Guix/Nonguix/RDE qualification | WARENA | Pinned evaluation/build on disposable target |
| P1 | X.Org/XLibre/Gershwin/Wayland comparison | WARENA | Hardware/workload compatibility matrix |
| P1 | Niri/Noctalia packaging experiment | WARENA | Build, PAM/session, plugin and runtime tests |
| P1 | GENJE audio/livecoding chain | GENJE + WARENA | Latency, stability and reproducible session |
| P1 | IKAI capture/display chain | IKAI + WARENA | Latency, calibration, privacy and thermal evidence |
| P2 | NAKEBUSEN operational technology review | NAKEBUSEN | Human-reviewed process map; transaction boundary preserved |
| P2 | Corpus/Gallery workflows | Corpus + Gallery | Source, rights, consent, integrity and restore tests |

## 8. Risks and non-decisions

Hardware family specifications do not prove the user's exact installed components. Libre kernel selection does not guarantee every device firmware. X11 and Wayland have different compositor, portal, capture and session assumptions. Shell plugins/helpers widen the trust boundary. Build success does not prove a working session. Movement/cultural archives require purpose-specific consent and rights. Over-automation must not displace human authority.

Not decided: OS migration; NixOS adoption; replacing X.Org; XLibre as default; replacing dwl-guile with Niri; Noctalia as default shell; cloud-dependent IKAI; autonomous booking/payment verification; public release of unapproved Gallery assets.

## 9. Source-of-truth map

FELOH Corpus owns shared terminology, portfolio architecture and this register. WARENA owns systems/desktop decisions and qualification. NAKEBUSEN owns service, customer, pricing and transaction records. GENJE owns creative practice and work provenance. IKAI owns reflective-computing protocols, privacy and product R&D. Gallery owns asset approval. Website publishes approved public content. dwl-guile and home-service-dwl-guile own their code, upstream provenance and validation.

Each adoption record must include stable ID, pursuit/activity, capability, tool/upstream, exact version/commit, licence, package source, test target, commands/environment, result, limitations, rollback, reviewer/date, decision and next review.

**Human authority remains explicit: AI suggests. The human decides.**
