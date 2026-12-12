# WARENA — GNU Guix Foundation, Security, Configuration and Extensibility Research

**Document ID:** R-WAR-GUIX-2026-12-12  
**Date:** 12 December 2026  
**Status:** RESEARCH / WORKING DOSSIER  
**Authority:** WARENA owns technical evaluation and implementation evidence; FELOH Corpus owns shared taxonomy, provenance and navigation.  
**Related:** [FELOH Technology Atlas](../FELOH-TECHNOLOGY-ATLAS-2026-12-06.md) · [Technology & Tooling Execution Register](../FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md) · [Software Freedom and GPL Governance Decision](../decisions/DEC-2026-11-29-002-GPL-SOFTWARE-FREEDOM-GOVERNANCE.md)  
**Governing rule:** DO NOT RECREATE WHEELS. Reuse upstream capabilities, preserve upstream lineage, and implement WARENA-specific components only against demonstrated requirements.

---

## 1. Executive assessment

GNU Guix is a strong candidate for WARENA's reference system-construction and package-management foundation because it combines functional package management, declarative system and home configuration, Scheme programmability, channels, build isolation, substitute authentication, and generation-based rollback/provenance.

That assessment is not an installation decision. The existing Technology Atlas already records Guix System as the preferred research baseline while Gate A (read-only host inventory and recovery readiness) remains unexecuted. This dossier does not authorize installation, partitioning, firmware changes, service activation, migration, or deployment.

The three supplied 2026 upstream articles form a coherent engineering sequence:

1. **Security:** trust in substitutes, the daemon boundary, channel inputs and update tooling must be designed explicitly.
2. **Configuration:** Guix services provide typed, composable configuration abstractions; complex configuration often requires deliberate data modelling and serialization.
3. **Extensibility:** Guix can be extended through Guile modules and discoverable command extensions; upstream extension mechanisms should be investigated before WARENA invents wrappers.

The strategic conclusion is conditional: **adopt Guix as the primary WARENA research and qualification track, not as an unquestioned universal runtime.** Retain Nix/NixOS and conventional distributions as comparators and recovery options. Qualify each target device independently.

## 2. Scope and evidence discipline

### 2.1 In scope

- Guix package management, profiles, manifests, channels and provenance.
- Guix System, Guix Home, service types, service composition and Shepherd.
- Build isolation, substitutes, substitute signatures, daemon exposure and update security.
- Guix extensions, Guile modules and extension distribution.
- Comparison with Nix/NixOS, conventional binary-package distributions, and configuration-management overlays.
- Deployment research for x86-64 and ARM64 devices in the WARENA hardware inventory.
- A staged implementation and verification plan.

### 2.2 Out of scope

- Installing or reconfiguring any machine.
- Declaring a hardware device supported without boot, kernel, firmware, graphics, networking and recovery tests.
- Creating a WARENA package repository, substitute server, custom distribution or extension before a gap is demonstrated.
- Treating a reproducible build as proof of secure provenance, a successful build as runtime validation, or a configuration file as proof of deployment.
- Replacing the existing WARENA technical authority or creating a new repository.

### 2.3 Evidence and maturity labels

Keep two independent dimensions.

**Evidence:** VERIFIED · CORROBORATED · DISPUTED · UNVERIFIED · INTERPRETATION · OPINION · TESTIMONY · PROPOSAL.

**Maturity:** LIVE · PROTOTYPE · RESEARCH · PROPOSED · UNKNOWN · SUPERSEDED.

A fact about upstream Guix does not establish that WARENA has implemented it. Each WARENA claim must identify the exact host, Guix revision, channel revisions, configuration, command, test result and date where applicable.

## 3. Upstream source review

### 3.1 ‘guix substitute’ and ‘guix pull’ Vulnerabilities — 2 July 2026

The upstream advisory reports several security issues affecting the substitute helper invoked by `guix-daemon`, plus a separate issue affecting `guix pull` and `guix time-machine`. Reported impacts include remote privilege escalation to the build-daemon user, remote store corruption, possible disclosure of files accessible to that user, and unsafe file creation or overwrite through a controlled channels file.

The advisory's key architectural lesson is that **a substitute is not merely a convenient download**. It is an input crossing a privileged trust boundary. A system can use signed substitutes and still be exposed to flaws in the helper's parsing, extraction or handling logic. HTTPS does not by itself neutralize a vulnerability in the client-side substitute path.

The security model must distinguish:

- Transport confidentiality and integrity.
- Authentication of substitute metadata and store objects through authorized signing keys.
- Trust in the build process and build farm.
- Safety of the client-side downloader and archive extraction.
- Privilege and filesystem access available to the daemon and helper.
- Trust and evaluation of channel configuration supplied to update commands.
- Local access to the daemon socket.

The Guix manual explains that substitute signatures are checked against authorized keys. It also documents that Guix does not validate the server's X.509 certificate in the same way as a browser: substitute authentication is based on signed substitute information. Therefore, HTTPS and substitute authorization solve different problems and must not be conflated.

**Operational response:** use supported, security-fixed Guix revisions; track upstream advisories; verify the actual Guix and daemon versions on every host; review distro backports rather than relying on version strings alone; minimize daemon-socket access; and test substitute handling in a disposable environment before production use. The historical commit thresholds in an advisory must be rechecked against the current upstream release and the target distribution's patch state.

Do not copy or publish a fixed-version claim without a current upstream release/security check. The advisory initially stated that CVE identifiers were pending; this dossier does not invent identifiers.

### 3.2 Demystifying complex configurations — 7 September 2026

The article uses a Goimapnotify service to explain Guix configuration records and serialization. Guix System and Guix Home services are not just lists of packages: they model processes, files and relationships between system components.

The example illustrates several reusable ideas:

- Define typed configuration records that represent the structure of the target application's configuration.
- Use `define-configuration` when fields must be serialized to another format.
- Use `define-configuration/no-serialization` when values are consumed internally and no configuration file must be emitted.
- Use `serialize-configuration` and explicit serializers for nested records, optional values and lists.
- Use G-expressions (gexps) when generated configuration must refer to store inputs or staged code.
- Connect the service to the relevant Shepherd service through a service extension.

The example also exposes a real cost: typed configuration abstractions can make user-facing configuration more consistent while increasing service-author implementation complexity. The article identifies opportunities for better reusable serializers and field-name mapping.

**WARENA implication:** begin with existing service types and declarative options. Write a custom service only when an actual workload needs it and the configuration can be modelled, tested and maintained. Avoid generating ad hoc shell scripts or hand-edited files when a native Guix service already expresses the requirement.

### 3.3 Extending Guix — 8 October 2026

The article demonstrates that Guix can discover additional `guix` commands through `GUIX_EXTENSIONS_PATH` and Guile modules. It describes a newer versioned extension layout intended to let Guile's normal module machinery locate compiled modules, improving on the older runtime-loading arrangement.

The article's examples include commands for exploring configurations, tracking package removals, Docker Compose compatibility, querying packages/services through a REST interface, and fast package search. These examples demonstrate ecosystem activity, not a requirement for WARENA to adopt every extension.

Upstream documentation and implementation history add important detail:

- Guix command extensions expose commands through Guile modules and the Guix command interface.
- The extension path is version-sensitive; the Guix 1.5 series introduced a versioned extension directory convention.
- Guix documentation also describes extensions supplied by channels containing a `guix/extensions` subdirectory.
- Guix Home and Guix System environment setup participate in making extensions discoverable.
- The community Guix Extensions organisation is a place to investigate before creating a WARENA-specific command.

**WARENA implication:** inventory, test and package useful existing extensions first. Do not make an extension a dependency of core machine recovery or boot. Any WARENA extension must declare its Guix compatibility range, dependencies, licence, security boundary, tests and fallback behaviour.

## 4. Guix technical architecture — capability map

| Layer | Upstream capability | WARENA use case | Main qualification |
|---|---|---|---|
| Package definitions | Scheme package records, derivations and build phases | Reproducible developer and runtime environments | Build availability, licence and source provenance |
| Profiles | Independent package environments and generations | User, project and toolchain separation | Storage growth and profile lifecycle |
| Manifests | Declarative package selections | Rebuildable workload environments | Pinning and channel provenance |
| Channels | Versioned package and Guix source collections | Controlled upstream and WARENA overlays | Authentication, review and update policy |
| Guix Home | User-level services and configuration | Portable developer environment | Desktop/session integration |
| Guix System | Declarative operating-system construction | Reference workstation and appliance OS | Hardware support and recovery |
| Services | Typed configuration and service composition | Daemons, system files and dependencies | Correct service semantics and tests |
| Shepherd | Service supervision and lifecycle | Native service orchestration | Dependency graph and operational observability |
| Build isolation | Controlled build environments | Reproducible builds and development | Kernel/daemon boundary and build assumptions |
| Substitutes | Signed prebuilt store objects | Reduce local build time and energy | Key trust, client security, availability |
| Provenance | Channel and generation descriptions | Auditable system reconstruction | Preserve source revisions and configuration |
| Extensions | Guile modules and additional commands | Optional WARENA operator tooling | Compatibility, code review and least privilege |

Guix System records system generations and exposes provenance through `guix system describe`. A previous generation can be selected for rollback, subject to the documented operational requirements. This is valuable but is not a substitute for independent data backup, firmware recovery or tested restoration of stateful services.

## 5. Comparative inventory: where Guix fits

This is a decision-oriented first comparison, not a claim that every distribution or deployment model has been benchmarked.

| Approach | Primary strength | Trade-off / cost | WARENA disposition |
|---|---|---|---|
| **GNU Guix / Guix System** | Functional package model, Scheme-native configuration, channels, generations, system and home services | Smaller hardware/vendor support surface than mainstream distributions; learning curve; service authoring complexity; substitute and daemon security must be managed | **Primary research baseline** |
| **Nix / NixOS** | Functional store, declarative system modules, generations and rollback; large ecosystem | Different language and ecosystem; separate governance and operational learning; do not assume Nix and Guix package definitions interoperate | **Required comparator; no migration decision** |
| **Debian + APT/dpkg** | Broad hardware support, mature binary archive, extensive operational familiarity and package availability | Configuration is not universally captured as one declarative OS specification; reproducibility and rollback need additional mechanisms | **Recovery / compatibility comparator** |
| **Fedora / RPM ecosystem** | Current Linux platform, broad hardware and upstream integration | Release lifecycle and system configuration approach differ; reproducibility needs explicit build/configuration tooling | **Optional comparator for hardware and desktop qualification** |
| **Ansible / Puppet / Salt** | Cross-distribution configuration and fleet orchestration | Layered on top of an OS; does not itself provide a functional package store or fully immutable system model | **Complement only if multi-host orchestration requires it** |
| **OCI containers / Podman** | Application isolation and portable deployment units | Not a complete host OS, firmware, kernel or recovery strategy | **Workload isolation, not Guix System replacement** |
| **OSTree / bootc-style image systems** | Image-oriented, atomic host deployment patterns | Different image/update model; requires separate ecosystem and hardware assessment | **Research only if appliance-style deployment emerges** |

### 5.1 Decision criteria

Score each candidate against the same workload and host, not against abstract feature lists:

1. Hardware boot and recovery support.
2. Package and application availability.
3. Reproducibility and provenance.
4. Security update latency and vulnerability response.
5. Offline operation and local rebuild feasibility.
6. Storage, RAM, CPU and energy overhead.
7. Firmware, graphics, Wi-Fi, audio and peripheral support.
8. Service configuration and operational complexity.
9. Licensing, upstream health and governance.
10. Exit cost, portability and data recovery.

A distribution should not win merely because its package model is elegant. The system must remain usable and recoverable on the actual hardware.

## 6. Security architecture and controls

### 6.1 Threat surfaces

| Surface | Threat | Required control / evidence |
|---|---|---|
| Substitute server | Malicious or compromised server supplies hostile content | Authorized keys, fixed client, source-build fallback, independent verification |
| Network path | MITM, downgrade or metadata manipulation | HTTPS where appropriate plus signature validation; do not treat TLS as substitute authentication |
| Substitute helper | Parser/archive extraction flaw | Patched Guix, regression tests, least privilege, incident response |
| Build daemon | Privileged helper or socket abuse | Restrict socket access to necessary principals; inspect service permissions and daemon configuration |
| Channels | Malicious package definitions or channel file | Authenticated channel introductions, pinned revisions, review before deployment |
| `guix pull` / `time-machine` | Untrusted channel metadata or configuration input | Supported fixed revision; trusted-channel policy; do not execute arbitrary downloaded channel files |
| Build farm | Compromised or incorrect build output | Rebuild/challenge where practical; independent build comparisons; source availability |
| Local store | Corruption, disk failure or malicious local modification | Store verification, filesystem health checks, backups and restore tests |
| Extension command | Unreviewed code runs with operator privileges | Source review, narrow scope, pinned package, explicit user invocation, tests |
| Secret handling | Credentials embedded in derivations/configuration or logs | Keep secrets out of public store paths and source; use appropriate local secret-management design |

### 6.2 Minimum WARENA policy

- Track upstream Guix security announcements and distribution backports.
- Record the exact Guix executable, daemon, channel revisions and host architecture.
- Pin channel introductions and revisions for reproducible deployments.
- Keep the authorized substitute-key set small and documented.
- Use only substitute servers whose trust and availability are understood.
- Preserve the ability to build locally where hardware, time and energy permit.
- Restrict access to the daemon socket; verify actual permissions on each target.
- Keep secrets out of package derivations, public manifests and store-visible generated files.
- Test updates, rollback and recovery in a disposable VM or spare device before changing a working host.
- Maintain independent backups; store generations are not backups of user data.
- Maintain a vulnerability register with affected version, fix revision, patch source, test and closure evidence.

### 6.3 Reproducibility is not a single guarantee

Distinguish at least four claims:

- **Declarative reconstruction:** configuration and inputs are recorded.
- **Build reproducibility:** independent builds can produce bit-identical outputs.
- **Provenance:** the source revisions and build context are identifiable.
- **Operational integrity:** the deployed machine and its running services behave as intended.

Each needs different evidence. A signed substitute can be authentic to an authorized key and still embody an upstream source defect. A reproducible malicious build remains malicious. A successful rebuild does not prove that the running machine has not drifted.

## 7. Configuration architecture for WARENA

### 7.1 Recommended layers

1. **Upstream base:** Guix channel and upstream service definitions; do not fork by default.
2. **Shared WARENA modules:** reusable machine classes, common service composition and policy defaults.
3. **Host profiles:** exact hardware-specific configuration and explicit deviations.
4. **Home profiles:** user tools, editor, shell, development environment and user services.
5. **Workload profiles:** project-specific packages and isolated build environments.
6. **Secrets and mutable state:** separately managed; never confuse immutable store content with mutable user data.
7. **Validation:** evaluation, build, VM boot, service health, hardware test, rollback and restore.

### 7.2 Configuration repository layout — proposal

```text
warena-system/
├── channels/
│   ├── channels.scm
│   └── trusted-channels.scm
├── modules/
│   ├── base/
│   ├── services/
│   ├── desktop/
│   └── hardware/
├── systems/
│   ├── x86_64/
│   └── aarch64/
├── homes/
│   └── default/
├── manifests/
│   ├── development.scm
│   └── research.scm
├── tests/
│   ├── evaluation/
│   ├── vm/
│   └── recovery/
└── README.md
```

This is a proposed layout only. Do not create a new repository or duplicate an existing WARENA structure until the specialist repository tree is audited. The canonical implementation destination remains the existing WARENA repository.

### 7.3 Configuration design rules

- Prefer upstream service types over shell-script activation.
- Model nested external configuration with typed records and explicit serializers.
- Use gexps when generated files must refer to store inputs or staged code.
- Separate system services from user services.
- Keep host-specific facts out of generic modules.
- Make defaults conservative and overrides explicit.
- Test configuration evaluation and generated output.
- Inspect service extension graphs and Shepherd dependency graphs.
- Treat configuration migrations as code changes with review and rollback.

## 8. Extension strategy

### 8.1 Reuse-first sequence

1. Check whether core Guix already provides the command or service.
2. Search the upstream Guix Extensions organisation and existing channel ecosystem.
3. Check whether a package, Guix Home service or Guix System service solves the need without a new command.
4. If a gap remains, prototype a small Guile module using the documented extension interface.
5. Verify the extension schema for the exact supported Guix versions.
6. Package it with explicit licence, dependencies, tests and documentation.
7. Only then consider inclusion in a WARENA channel.

### 8.2 Candidate WARENA extensions — not approved for implementation

| Candidate | Potential function | Adoption gate |
|---|---|---|
| `warena inventory` | Summarize host hardware and Guix provenance | Must not change host state; read-only; redact secrets |
| `warena verify` | Run declared integrity and configuration checks | Each check must have documented semantics and exit status |
| `warena recover` | Present tested recovery procedures | Must not automate destructive actions by default |
| `warena audit` | Summarize channel, substitute and package provenance | Must distinguish unavailable evidence from failed checks |
| `warena deploy` | Coordinate a future approved deployment workflow | Requires explicit approval, dry-run, rollback and target confirmation |

Do not implement these commands simply because the extension mechanism exists. Existing commands such as `guix describe`, `guix system describe`, `guix system extension-graph`, `guix system shepherd-graph`, `guix weather` and `guix challenge` should be evaluated first.

## 9. Hardware qualification plan

The existing WARENA inventory names three candidate classes. Their exact hardware and current state remain unverified until a read-only inventory is performed.

| Target | Architecture class | Guix research question | Required qualification |
|---|---|---|---|
| HP EliteBook 835 G8 / Ryzen 5 PRO 5650U | x86-64 | Reference workstation and developer system | Exact SKU, UEFI, Wi-Fi, graphics, audio, suspend, firmware, storage, battery and recovery |
| N5105 router candidate | x86-64 | Low-power network and edge appliance | NIC chipset/driver, boot medium, thermal envelope, network throughput, watchdog and remote recovery |
| H68K RK3568 board | ARM64 | Local compute and edge system | Boot chain, device tree, kernel, GPU/VPU, storage, network, power, vendor patches and upstream support |

Architecture compatibility is not board support. Guix's availability for an architecture does not establish that a particular board boots or that all of its peripherals work.

### Qualification sequence

- **Gate A — Read-only inventory:** identify exact model, firmware, storage, network and current OS; collect recovery media and backup evidence.
- **Gate B — Disposable evaluation:** use a VM, spare storage or non-production device; evaluate package availability and system configuration.
- **Gate C — Boot and device tests:** verify display, network, audio, suspend/resume, power and peripheral support.
- **Gate D — Reproducibility:** rebuild a representative workload from pinned sources; record substitute use and local build outcomes.
- **Gate E — Recovery:** test generation rollback, boot recovery, data restore and offline operation.
- **Gate F — Adoption decision:** compare results with the existing host and alternative distributions; document explicit approval or rejection.

No gate is marked complete by this document.

## 10. Implementation roadmap

| Phase | Work | Exit evidence | Status |
|---|---|---|---|
| 0. Source and host audit | Inspect WARENA repo, current Guix notes, exact host inventory and upstream docs | File inventory, source register, host inventory | PROPOSED |
| 1. Security baseline | Review advisory fixes, daemon permissions, channel authentication, substitute keys | Version/patch matrix, threat model, security test plan | RESEARCH |
| 2. Declarative prototype | Build minimal Guix System VM and Guix Home configuration | Reproducible config, evaluation/build logs, VM boot | PROPOSED |
| 3. Service architecture | Model one real service with typed config; inspect service graphs | Tests, generated config, dependency graph | PROPOSED |
| 4. Hardware qualification | Test x86-64 reference host, then ARM64/edge candidates | Hardware test reports and recovery evidence | PROPOSED |
| 5. Extension evaluation | Inventory existing extensions; prototype only if a measured gap remains | Compatibility, licence, tests and maintenance owner | PROPOSED |
| 6. Adoption review | Compare Guix with NixOS and conventional recovery baseline | Decision record with trade-offs and dissent | PROPOSED |

### Required deliverables

- Guix version and security advisory register.
- Channel and substitute trust policy.
- Hardware compatibility matrix.
- Guix System and Guix Home reference configurations.
- Service/configuration authoring guide.
- Extension inventory and compatibility matrix.
- Reproducible build and provenance test record.
- Offline installation, rollback and restore runbook.
- Comparative adoption decision.

## 11. Adoption recommendation

**Recommendation: retain GNU Guix as WARENA's primary research baseline and qualify it first on x86-64 in a disposable environment. Do not yet declare it the universal WARENA operating system.**

Reasons:

- It aligns with the existing Guile/Scheme and reproducibility direction.
- It provides native package, system, home and service abstractions rather than requiring all configuration to be layered onto a conventional distribution.
- It offers provenance and generation mechanisms useful for auditable reconstruction.
- The 2026 security advisory demonstrates why security operations must be part of the adoption case, not an afterthought.
- Nix/NixOS remains a meaningful functional-package and declarative-system comparator.
- Conventional distributions remain valuable for hardware support, recovery, and workloads where Guix introduces disproportionate friction.

**No decision is made here to migrate any current machine, discontinue another distribution, create a WARENA channel, operate a substitute server, or publish a custom extension.**

## 12. Open questions and research backlog

1. What exact Guix release and patched revision should be the baseline at the time of each test?
2. Which affected versions and fixes are present in distribution packages and backports?
3. What are the exact daemon socket permissions and user/group model on each host?
4. Which channels are trusted, how are introductions pinned, and who reviews updates?
5. Which substitute servers are required for the target architectures, and what happens when they are unavailable?
6. Which target workloads are actually reproducible across independent machines?
7. Which Guix Home services already cover the current desktop and development requirements?
8. Which hardware drivers, firmware and boot components require nonfree or externally sourced inputs?
9. What is the real cost of maintaining Guix and Nix knowledge in parallel?
10. Is there a measured operational gap that justifies a WARENA extension?

## 13. Source register

### Primary upstream sources

- GNU Guix blog — [‘guix substitute’ and ‘guix pull’ Vulnerabilities (2 July 2026)](https://guix.gnu.org/en/blog/2026/guix-substitute-pull-vulnerabilities/).
- GNU Guix blog — [Demystifying complex configurations (7 September 2026)](https://guix.gnu.org/en/blog/2026/demystifying-complex-configurations/).
- GNU Guix blog — [Extending Guix (8 October 2026)](https://guix.gnu.org/en/blog/2026/extending-guix/).
- GNU Guix — [Reference Manual](https://guix.gnu.org/manual/en/guix.html), especially package management, substitute authentication, channels, Guix System, services and extensions.
- GNU Guix — [Official substitute server: Bordeaux](https://bordeaux.guix.gnu.org/).
- GNU Guix — [Quality Assurance dashboard](https://qa.guix.gnu.org/).
- GNU Guix — [Community extensions](https://codeberg.org/guix-extensions).

### Comparative primary documentation

- NixOS — [NixOS Manual](https://nixos.org/manual/nixos/stable/).
- Debian — [Debian Reference: Package Management](https://www.debian.org/doc/manuals/debian-reference/ch02).
- Debian — [Debian FAQ: Package Management Tools](https://www.debian.org/doc/manuals/debian-faq/pkgtools.en.html).

### Independent security reporting

No independent secondary article is cited in this working edition. The upstream Guix security advisory remains the canonical source; add secondary reporting only when an exact article URL and its independent contribution have been verified.

**Source discipline:** upstream blog posts and manuals establish documented project behaviour at their publication or revision. They do not establish current host state, successful WARENA deployment, or that a candidate extension is secure. Recheck live documentation and release notes before implementation.

---

## 14. Review checklist

- [ ] Confirm no duplicate canonical Guix dossier exists in WARENA.
- [ ] Reconcile this shared research record with WARENA's specialist source of truth.
- [ ] Verify all advisory fixes against the current Guix release and distribution patches.
- [ ] Inspect the actual WARENA repository tree before creating implementation files.
- [ ] Add exact source revisions, test logs and host identifiers when experiments begin.
- [ ] Keep proposals separate from implemented capabilities.
- [ ] Record the final adoption decision as a dated WARENA architecture decision.

**Current disposition:** RESEARCH / WORKING DOSSIER. No host changes, deployment, extension release or production adoption is claimed.
