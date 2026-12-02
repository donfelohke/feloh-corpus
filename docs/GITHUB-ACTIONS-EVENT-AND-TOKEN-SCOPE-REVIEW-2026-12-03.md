# GitHub Actions Event and Token-Scope Review

**Review date:** 2026-12-03  
**Scope:** Workflow definitions in the ten-repository FELOH portfolio  
**Status:** Static workflow-source review; no account or repository settings changed  
**Programme:** [Coordinated revamp · Issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)

## Executive result

No use of the `pull_request_target` event was found in the workflow files inspected. The reviewed workflows use `pull_request`, `push`, `workflow_dispatch` and/or `schedule`. The reviewed workflow files declare `contents: read` permissions.

GitHub announced enforcement beginning 2 December 2026 of the default policy blocking `pull_request_target` in affected public repositories unless an applicable event policy explicitly allows it. Since no inspected workflow uses that event, no workflow migration or event-policy exception is indicated by this source review.

## Scope and inventory

The ten repositories reviewed were:

- `donfelohke.github.io`
- `NAKEBUSEN`
- `WARENA`
- `Ikai`
- `Genje`
- `Gallery`
- `donfelohke` (profile)
- `dwl-guile`
- `home-service-dwl-guile`
- `feloh-corpus`

Workflow files found and inspected:

| Repository | Workflow files | Events observed |
|---|---:|---|
| donfelohke.github.io | 3 | `push`, `pull_request`, `workflow_dispatch` |
| WARENA | 1 | `pull_request`, `push` |
| Genje | 1 | `pull_request`, `push` |
| Ikai | 1 | `pull_request`, `push`, `workflow_dispatch` |
| NAKEBUSEN | 1 | `pull_request`, `push` |
| Gallery | 1 | `pull_request`, `push` |
| feloh-corpus | 2 | `pull_request`, `push`, `workflow_dispatch`, `schedule` |
| Profile, dwl-guile, home-service-dwl-guile | 0 | No workflow files found in the default-branch tree |

Total: ten workflow files across seven repositories. Three repositories had no workflow files in the inspected default-branch tree.

## Findings

1. **No `pull_request_target`:** none of the ten workflow files contains this trigger.
2. **Least-privilege baseline:** each reviewed workflow file declares `permissions: contents: read` at workflow scope. Any future job needing write access should declare only the specific permission at job scope and document why it is required.
3. **Fork handling:** the reviewed PR workflows use `pull_request`, not privileged `pull_request_target`. Continue to treat pull-request content as untrusted input; do not expose secrets or privileged tokens to untrusted code.
4. **Action pinning:** several workflows pin `actions/checkout` to a full commit SHA. Continue pinning third-party actions to verified immutable SHAs and review updates deliberately. Some workflows use version tags for actions; these should be assessed separately before adopting a stricter pinning rule.
5. **No settings claim:** this source review does not inspect or prove the effective account/repository Actions event policies, secrets, environment protections, runner isolation, or all branch-protection settings. The earlier branch-governance audit records its API permission limitations.

## Maintenance controls

- Keep PR validation on `pull_request` unless a documented requirement justifies another event.
- Avoid `pull_request_target` for workflows that execute or check out untrusted pull-request code.
- If a privileged metadata-only workflow genuinely requires `pull_request_target`, do not check out or execute pull-request code; scope permissions narrowly and explicitly review the applicable event policy.
- Set explicit minimal `permissions` and prefer job-level write permissions only where needed.
- Pin third-party actions to verified full commit SHAs; record the upstream release/version in a comment.
- Review workflow triggers and permissions whenever a workflow is added or materially changed.

## Sources

- [GitHub Changelog: pull_request_target enforcement begins December 2](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- [GitHub Docs: Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- [GitHub Docs: Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)

**Conclusion:** no immediate trigger migration is required by the reviewed source. Keep the least-privilege and untrusted-input controls as ongoing requirements. This is not a complete security assessment or proof of effective repository settings.
