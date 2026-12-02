# FELOH Corpus — knowledge governance and publication assurance

**Review date:** 2026-12-03  
**Role:** shared authority for identity, terminology, evidence, provenance, cross-project navigation and governance. Specialist repositories retain ownership of their detailed implementation and domain records.

## Information architecture

Organise the Corpus around reader tasks, not chronological accumulation:

1. **Start here:** canonical identity, project map and current priorities.
2. **Knowledge atlas:** concepts, controlled vocabulary, glossaries and linked entities.
3. **Research library:** source-led literature reviews, evidence assessments and datasets.
4. **Governance:** policies, decisions, authority boundaries and publication rules.
5. **Programme register:** work packages, dependencies, milestones and acceptance evidence.
6. **History:** superseded decisions and dated research retained for provenance.

The README should orient and route. It should not duplicate entire research documents. Each major subject should have one canonical record and clearly labelled derivative summaries.

## Evidence and editorial controls

Every substantive research claim should carry an evidence status, source, date/access context and limitation. Distinguish primary sources, peer-reviewed research, institutional publications, secondary scholarship, oral/community knowledge, founder-authored interpretation and unresolved hypotheses. Do not convert interpretation into established fact through repetition.

Use explicit lifecycle states: draft, research, reviewed, approved, superseded and archived. A superseded document remains discoverable but must identify its successor. Keep author, contributor, source-community and rights attribution visible.

## Discovery and interoperability

- Maintain stable document IDs and canonical paths.
- Keep a human-readable index and machine-checkable link inventory.
- Use established metadata and exchange standards where appropriate; do not invent a bespoke ontology without a demonstrated need.
- Link specialist records rather than copying them.
- Separate public, internal, sensitive and restricted materials.
- Design for repository cloning and offline reading.

## Quality gates

- Validate Markdown and local links on every pull request.
- Detect duplicate titles, missing metadata and orphaned documents.
- Check that referenced source files exist and are reachable.
- Require evidence and attribution for factual research claims.
- Require a successor link when a canonical document is superseded.
- Run cross-repository link checks after coordinated merges.
- Publish a changelog for changes to canonical identity, policies or public facts.

## Full-proof standard

A documentation workflow proves structural checks only. It does not prove factual accuracy, source quality, community consent, legal rights or completeness. Those require human review and recorded evidence. Keep automated results, editorial review and owner approval as separate fields.

## Immediate priorities

1. Keep the portfolio quality standard as the shared baseline.
2. Reconcile the master audit, execution register and current PR/issue state.
3. Reduce duplicate and stale navigation without deleting historical evidence.
4. Build a canonical source register and claim-level evidence index.
5. Add offline and export checks to the knowledge-system roadmap.
6. Track all project-level work through issue #78 and linked implementation PRs.

## Related records

- [Portfolio-wide experience, documentation and assurance standard](FELOH-GITHUB-PORTFOLIO-QUALITY-AND-ASSURANCE-STANDARD-2026-12-02.md)
- [Repository security and branch governance audit](GITHUB-REPOSITORY-SECURITY-AND-BRANCH-GOVERNANCE-AUDIT-2026-11-29.md)
- [GitHub Actions event and token-scope review](GITHUB-ACTIONS-EVENT-AND-TOKEN-SCOPE-REVIEW-2026-12-03.md)
- [Canonical GitHub account and repository metadata settings](GITHUB-ACCOUNT-SETTINGS-CANONICAL-2026-12-03.md)
- [Coordinated revamp execution register](ECOSYSTEM-REVAMP-EXECUTION-REGISTER-2026-11-26.md)
