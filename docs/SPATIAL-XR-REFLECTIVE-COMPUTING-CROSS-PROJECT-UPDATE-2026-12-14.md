# FELOH Corpus — Spatial XR and Reflective Computing Cross-Project Update

**Date:** 2026-12-14  
**Status:** RESEARCH SYNTHESIS / CROSS-PROJECT ROUTING  
**Authority:** FELOH Corpus owns shared governance, evidence, provenance and cross-project relationships. Specialist repositories remain authoritative for their domains.

## 1. Purpose and canonical relationships

This record reconciles WARENA XR research, IKAI reflective-computing work and GENJE movement/creative research. It provides shared navigation and governance without moving specialist technical authority into the Corpus.

- **WARENA — CAPABILITY:** systems engineering, GNU/Linux, graphics/runtime, spatial services, device interfaces, packaging and reproducibility.
- **IKAI — REFLECTION:** reflective interaction, participant experience, privacy and personal-data semantics.
- **GENJE — EXPRESSION:** movement, choreography, music, performance and creative authorship.
- **FELOH Corpus — GOVERNANCE:** shared terminology, evidence standards, provenance, rights and cross-project decisions.
- **NAKEBUSEN — ROOT:** sole commercial transaction interface. XR research creates no new checkout, service offer or commercial commitment.

## 2. Specialist records proposed for review

| Repository | Record | Specialist scope |
|---|---|---|
| [WARENA](https://github.com/donfelohke/WARENA) | [XR, Spatial Computing and RSI Research Update](https://github.com/donfelohke/WARENA/blob/research/xr-spatial-rsi-update-2026-12-14/docs/research/WARENA-XR-SPATIAL-COMPUTING-AND-RSI-UPDATE-2026-12-14.md) | Open standards, runtime, Linux compatibility, MAVERIK recovery, Guix feasibility and proposed RSI services |
| [IKAI](https://github.com/donfelohke/Ikai) | [Reflective Spatial Interface Architecture](https://github.com/donfelohke/Ikai/blob/research/reflective-spatial-interface-2026-12-14/docs/IKAI-REFLECTIVE-SPATIAL-INTERFACE-ARCHITECTURE-2026-12-14.md) | Optical classes, coordinate frames, reflection geometry, participant authority, privacy and validation |
| [GENJE](https://github.com/donfelohke/Genje) | [Spatial Movement, Choreography and Performance Interoperability](https://github.com/donfelohke/Genje/blob/research/spatial-movement-interoperability-2026-12-14/docs/GENJE-SPATIAL-MOVEMENT-AND-PERFORMANCE-INTEROPERABILITY-2026-12-14.md) | Movement data layers, notation, timebases, creative provenance, cultural governance and human authorship |

These records are proposed on specialist branches. They are not merged, implemented or deployed by virtue of being listed here.

## 3. Shared architectural principle

**The mirror is the interface. The physical environment is the canvas.**

Reflective spatial computing relates a physical environment, mirror plane, reflected scene, sensors, virtual objects and optical output. It is a device/interaction architecture, not a claim that every project needs a headset.

**Reflective Spatial Interface (RSI)** is a proposed WARENA/IKAI research abstraction. It is not an existing Khronos, W3C or ISO standard. Keep it labelled PROPOSED until a reviewed interface contract and test implementation exist.

## 4. Evidence and maturity discipline

Evidence status and lifecycle status are separate.

| Evidence status | Meaning |
|---|---|
| VERIFIED | Supported by an inspected primary source or reproducible observation |
| CORROBORATED | Supported by multiple independent sources |
| INTERPRETATION | Reasoned reading, not the source's direct statement |
| PROPOSAL | Recommended architecture or policy, not implemented |
| UNVERIFIED | Awaiting adequate evidence |
| DISPUTED | Credible sources or interpretations conflict |
| UNKNOWN | Evidence absent or insufficient |

Lifecycle labels remain LIVE, PROTOTYPE, RESEARCH, CONCEPT, HISTORICAL, SUPERSEDED and UNKNOWN.

For this programme:
- OpenXR specifications and release records are verified as published specifications; runtime support remains implementation/device-specific.
- Monado is an upstream Linux XR runtime project; no WARENA hardware qualification is claimed.
- GNU/MAVERIK 6.5 archive and detached-signature-file availability are verified at the archive listing; signature validation and buildability remain unverified.
- RSI is a proposal, not a standard or implementation.
- Mirror-related publications are research precedents, not proof of a ready-made device.
- Movement format names do not prove implemented converters or lossless interoperability.
- No benchmark or performance result is claimed.

## 5. Cross-project governance requirements

### Participant authority and privacy
- No face identification, biometric identity matching, appearance scoring, diagnosis, emotion inference or covert monitoring.
- Explicit purpose, permission, processing location, retention, export and deletion.
- Sensor activation must be visible and revocable.
- Local/offline operation remains a design requirement.
- Synthetic data and non-personal fiducials precede participant sensing.

### Creative and cultural rights
- Preserve creator, performer, choreographer, notator, community and source attribution.
- Record permissions, licence, intended use and restrictions.
- Separate raw observations, derived pose, authored notation and human interpretation.
- Cultural knowledge is not presumed public or freely reusable.
- Community-defined governance must travel with assets and derivatives.
- Do not assert one universal African movement tradition or unsupported cultural continuity.

### Human authorship
Computational systems may assist with visualisation, transformation and annotation. They do not become the author or final interpreter by default. Automated movement notation and cultural interpretation require qualified human validation.

## 6. Standards and technology routing

| Technology | Correct description | Specialist owner |
|---|---|---|
| OpenXR | XR application/runtime interoperability API | WARENA |
| Monado | Open-source XR runtime candidate for Linux | WARENA |
| WebXR | Browser XR API; standards comparator under native-first policy | WARENA |
| Godot / Bevy | Application engines with different architectures | WARENA |
| Blender | 3D authoring and processing | WARENA / GENJE |
| Vulkan | Graphics/compute API | WARENA |
| glTF | Runtime 3D asset interchange | WARENA / GENJE |
| OpenUSD | Scene description and composition | WARENA |
| SLAM / spatial mapping | Localisation, mapping and perception | WARENA |
| Labanotation / Benesh / Motif | Movement notation and compositional representation | GENJE |
| C3D / BVH / FBX | Motion-capture, skeletal animation and 3D interchange | GENJE |
| OSC / MIDI | Real-time creative/media and musical event communication | GENJE |
| RSI | Proposed reflective spatial device abstraction | WARENA + IKAI |

Do not treat a standard, runtime, engine, scene format, notation system and transport protocol as interchangeable products.

## 7. Primary source routes

- [OpenXR specification changelog](https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md)
- [OpenXR SDK releases](https://github.com/KhronosGroup/OpenXR-SDK/releases)
- [Khronos runtime extension inventory](https://github.khronos.org/OpenXR-Inventory/runtime_extension_support.html)
- [Monado](https://monado.freedesktop.org/)
- [W3C WebXR publication history](https://www.w3.org/standards/history/webxr/)
- [GNU MAVERIK archive](https://ftp.gnu.org/gnu/maverik/)
- [Godot release archive](https://godotengine.org/download/archive/)
- [Bevy 0.20 release](https://bevy.org/news/bevy-0-20/)
- [Blender 5.3 release](https://www.blender.org/releases/5-3/)
- [Vulkan registry](https://registry.khronos.org/vulkan/specs/latest/html/vkspec.html)
- [glTF registry](https://registry.khronos.org/glTF/)
- [OpenUSD releases](https://github.com/PixarAnimationStudios/OpenUSD/releases)
- [Reflected Reality, ACM UbiComp 2024](https://doi.org/10.1145/3631431)
- [Mirror-transcending aerial imaging research](https://doi.org/10.1002/jsid.70045)

## 8. Next review gates

1. Review the WARENA OpenXR extension/runtime matrix and verify exact Monado inventory entries.
2. Recover and validate the MAVERIK 6.5 archive, signature and historical build dependencies.
3. Review RSI coordinate frames, reflection parity, calibration and uncertainty before implementation.
4. Define GENJE format-adapter and movement-data provenance requirements using synthetic fixtures.
5. Review IKAI sensor permissions, retention and participant stop/deletion procedures.
6. Maintain a shared register of source identifiers, claims, evidence status and specialist document paths.

**No canonical project boundary is changed by this record. No implementation, hardware procurement, participant study, data collection or publication is authorised here.**
