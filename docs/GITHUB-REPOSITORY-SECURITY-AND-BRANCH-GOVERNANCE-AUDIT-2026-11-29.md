# GitHub Repository Security and Branch Governance Audit

**Audit date:** 2026-11-29  
**Scope:** Ten existing public repositories under @donfelohke  
**Status:** READ-ONLY AUDIT · CONTROL CHANGES NOT APPLIED  
**Programme:** [Coordinated revamp · Issue #78](https://github.com/donfelohke/feloh-corpus/issues/78)

## 1. Executive result

The authenticated GitHub integration can read repository rulesets but cannot read legacy branch-protection settings: requests to each repository's main-branch protection endpoint returned HTTP 403, “Resource not accessible by integration”. Therefore, the audit can confirm the rulesets returned by GitHub, but cannot conclude that no additional legacy protection exists.

Two repositories have an active repository ruleset named protect-main. The other eight returned no repository rulesets. This is not equivalent to proving that their main branches have no legacy branch protection.

## 2. Verified ruleset inventory

| Repository | Repository rulesets returned | Verified active rules |
|---|---|---|
| donfelohke.github.io | protect-main | Applies to refs/heads/main; blocks deletion and non-fast-forward updates |
| feloh-corpus | protect-main | Applies to refs/heads/main; blocks deletion and non-fast-forward updates |
| NAKEBUSEN | None returned | Legacy branch protection unreadable |
| WARENA | None returned | Legacy branch protection unreadable |
| Ikai | None returned | Legacy branch protection unreadable |
| Genje | None returned | Legacy branch protection unreadable |
| Gallery | None returned | Legacy branch protection unreadable |
| donfelohke | None returned | Legacy branch protection unreadable |
| dwl-guile | None returned | Legacy branch protection unreadable |
| home-service-dwl-guile | None returned | Legacy branch protection unreadable |

### 2.1 Current ruleset limitations

The two active protect-main rulesets contain only:
- deletion prevention;
- non-fast-forward update prevention.

The retrieved ruleset definitions do not include:
- pull-request requirement;
- required status checks;
- required approving reviews;
- code-owner review requirement;
- conversation-resolution requirement;
- signed-commit requirement;
- linear-history requirement.

Both rulesets include a repository-role bypass actor with bypass mode always, and the API reports that the current user can bypass. This means the rulesets are useful safeguards against deletion and history rewriting but do not establish a complete review-and-check gate.

## 3. Recommended baseline for all ten main branches

Adopt a consistent, least-privilege ruleset baseline, tailored where a repository's workflow requires it:

1. Require changes to main to arrive through a pull request.
2. Require at least one approval for substantive code, policy, security, legal or asset-rights changes; allow documented owner-only emergency handling with a post-change review.
3. Require the repository's relevant validation workflows before merge.
4. Require review conversations to be resolved.
5. Prevent branch deletion and force pushes.
6. Restrict bypass to a narrowly defined emergency role; avoid always-on broad bypass where the repository plan permits.
7. Keep release/deployment workflows distinct from pull-request validation.
8. Preserve upstream contribution and maintainer workflows in dwl-guile and home-service-dwl-guile.
9. Keep Gallery's asset publication approval separate from code merge approval.
10. Review the ruleset quarterly and after changes to workflows or maintainers.

Do not require a check name until the check exists, is stable and has been observed on the default branch. Do not make a ruleset that permanently blocks all merges because a required workflow is missing.

## 4. Existing branch inventory and cleanup boundary

The current branch search shows multiple historical and maintenance branches in the website, Corpus, WARENA, IKAI and GENJE repositories, while several other repositories have only main and the maintenance branch. Branch names alone do not prove that a branch is obsolete or safe to delete.

No branch was deleted, renamed, force-updated or rebased during this audit. Before retirement, compare each candidate against main, inspect open pull requests and commit provenance, confirm that changes are merged or intentionally archived, and preserve any useful research branch.

## 5. Account-level settings

The connected integration exposes repository and pull-request operations but does not provide profile-editor, pinned-repository, repository-description or topic-edit operations. The profile README is covered by the repository PR; account bio, pinned order, descriptions and topics remain manual account-level actions.

Intended pinned order from the programme:
1. donfelohke.github.io
2. NAKEBUSEN
3. WARENA
4. feloh-corpus
5. Ikai
6. Genje

## 6. Execution status

This is a read-only audit and proposed baseline. It does not change repository settings, branch protections, rulesets, repository metadata, account settings or branch refs.

Before applying security settings:
- obtain an integration or owner session with the required repository administration permissions;
- read both rulesets and legacy branch protection;
- inspect required workflows and merge strategies;
- apply a staged ruleset to a test repository or low-risk repository first;
- verify the effective policy and successful pull-request merge path;
- record the resulting ruleset IDs and test evidence.

**Decision:** preserve the two existing rulesets; do not weaken them. Commission a complete, consistent protection baseline for the other repositories once the unreadable legacy settings and available administrative permissions have been resolved.
