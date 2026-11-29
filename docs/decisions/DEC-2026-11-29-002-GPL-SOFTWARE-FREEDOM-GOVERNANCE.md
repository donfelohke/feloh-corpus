# Software Freedom and GPL Governance Decision

**Decision date:** 2026-11-29  
**Decision authority:** Founder-approved direction  
**Status:** ADOPTED GOVERNANCE POLICY · IMPLEMENTATION RECONCILIATION IN PROGRESS  
**Programme:** [Coordinated ecosystem revamp · Issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)  
**Supersedes:** No existing upstream licence, copyright notice or repository-specific licence declaration.

## 1. Decision

The GNU General Public License (GPL) is the binding software-freedom baseline for original software authored and controlled within the FELOH / WARENA ecosystem, subject to the exact licence version and notices governing each work.

The GPL is not merely a preference label. It is a binding governance constraint on software selection, development, modification, distribution, packaging and release. No project may silently relicense third-party code or remove rights already granted by upstream authors.

For newly authored software where the copyright holder has authority to choose, use GPL-3.0-only as the default unless a dated, explicit decision approves another compatible free-software licence or a specific later-version grant. Do not infer permission to use later versions from a GPLv3 text file alone.

## 2. What this decision governs

- Original software authored for the ecosystem where the relevant copyright is controlled by the project or contributor granting the licence.
- Modifications and derivative works, subject to the upstream licence and applicable copyright law.
- Source distribution, binary distribution, packaging, deployment artefacts and corresponding-source obligations where GPL provisions apply.
- Dependency selection, licence compatibility review, notices, attribution and release records.
- Software freedom requirements for WARENA and WARENA-governed IKAI infrastructure.

The policy is libre-first, not GNU-exclusive. GPL is the default copyleft instrument for original software, not a reason to reject compatible free-software components or to misrepresent non-GNU projects as GNU software.

## 3. What this decision does not automatically relicense

The GPL does not automatically govern every item in a repository or ecosystem. Assess and declare the licence or rights basis separately for:

- Third-party and upstream source code.
- Documentation, manuals, research writing and datasets.
- Photographs, illustrations, audio, video, fonts and other media.
- Trademarks, names, logos and brand identity.
- Hardware designs, schematics, firmware and physical products.
- Personal information, participant contributions and confidential material.
- Generated output, where copyright and the terms applicable to the output require separate analysis.

The FSF explains that the GPL can be applied to copyrightable works when the preferred source form is clear, while recommending the GNU Free Documentation License for manuals and textbooks. This ecosystem policy does not silently change documentation or media rights. Each such class needs an explicit rights statement and source-of-truth record.

## 4. Upstream and repository rules

1. Preserve upstream copyright notices, licence texts, authorship and provenance.
2. Never replace an upstream licence file merely to make a repository appear uniformly GPL-licensed.
3. Keep mixed-licence projects mixed where upstream components require it; record file- or component-level boundaries.
4. Review compatibility before combining, linking, copying or distributing components. If obligations cannot be satisfied together, do not convey the combined work.
5. Keep a third-party notices / software bill of materials record proportionate to the project.
6. Mark locally modified upstream files and dates where the upstream licence requires it.
7. Preserve source and build/install scripts needed to satisfy applicable corresponding-source obligations.
8. Do not impose additional restrictions that conflict with GPL rights.
9. Do not imply that using GPL makes a project an official GNU package.
10. Do not claim compliance based solely on the presence of a LICENSE file; inspect source headers, dependencies, build artefacts and distribution practices.

## 5. Current repository inventory — initial file-level check

This is a preliminary inventory of root-level licence files, not a complete file-by-file licence audit.

| Repository | Observed root licence state | Required treatment |
|---|---|---|
| donfelohke.github.io | GPL version 3 text present | Preserve; inspect website source, third-party actions and media rights separately |
| feloh-corpus | GPL version 3 text present | Preserve; determine documentation-specific rights explicitly |
| NAKEBUSEN | GPL version 3 text present | Preserve software licence; separately declare brand, photography and customer-content rights |
| WARENA | GPL version 3 text present | Preserve; apply software policy and component-level dependency review |
| Ikai | GPL version 3 text present | Preserve; separately govern research text, participant data and media |
| Genje | GPL version 3 text present | Preserve; separately govern music, performances, notation, samples and media |
| Gallery | GPL version 3 text present | Preserve code licence; asset rights, consent and approval remain asset-specific gates |
| donfelohke | No root LICENSE file found in this check | Profile README content rights remain unspecified; do not infer GPL |
| dwl-guile | GPLv3-or-later project notice plus separate upstream licence files | Preserve mixed upstream licensing; audit each imported component and local delta |
| home-service-dwl-guile | GPL version 3 text present | Preserve; verify package/source provenance and any copied upstream material |

The inventory was obtained from the ten repositories' current default-branch root paths on 2026-11-29. A repository-level LICENSE does not prove that every file is covered by that licence.

## 6. Required release checks

Before a software release or distribution:

- [ ] Identify copyright holder(s) and contributor provenance.
- [ ] Identify exact SPDX licence expression for each first-party component.
- [ ] Preserve and review upstream licence and notice files.
- [ ] Check dependency and combined-work compatibility.
- [ ] Include required licence and copyright notices.
- [ ] Confirm corresponding source and build/install scripts are available where required.
- [ ] Record modifications to upstream files.
- [ ] Separate software licensing from documentation, data, media and trademark rights.
- [ ] Record the reviewed commit, dependency set, distribution form and reviewer.
- [ ] Escalate ambiguity to qualified legal counsel before distribution.

## 7. Interpretation and legal limits

This is an internal governance and engineering policy, not a legal opinion or a substitute for advice on a specific distribution, linking, firmware, hardware or commercial arrangement. GPL obligations depend on the work, copyright ownership, licence text, technical relationship between components and the acts of copying, modifying and conveying.

The policy does not itself change any existing licence, transfer copyright, establish ownership of third-party work, or prove that any repository is currently compliant.

## 8. Authoritative references

- [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html)
- [GNU GPL Frequently Asked Questions](https://www.gnu.org/licenses/gpl-faq.html) — including GPL scope, aggregate works, other kinds of works, manuals and hardware.
- [GNU Licenses](https://www.gnu.org/licenses/licenses.html)
- [SPDX License List](https://spdx.org/licenses/)

## 9. Follow-up

- Reconcile repository-specific README and contribution guidance with this policy without overwriting upstream notices.
- Add a machine-readable licence inventory and dependency review to the Corpus and WARENA release process.
- Decide separately whether documentation should use GFDL, CC BY-SA or another appropriate licence; do not silently change existing documentation rights.
- Review the profile repository and any unlicensed assets before making public licensing claims.

**Governing principle:** Software freedom is an enforceable design and release constraint. Preserve the freedoms granted by upstream; grant the freedoms the project controls; never claim rights the project does not own.
