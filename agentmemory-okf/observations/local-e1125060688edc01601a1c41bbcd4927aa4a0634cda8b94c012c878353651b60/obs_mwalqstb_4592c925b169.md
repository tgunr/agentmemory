---
type: Observation
title: Added multi-repo history import guidance to git-workflows skill
description: skill_manage applied 3 operations: two patches and one new reference file, with advisory lint warnings
resource: agentmemory://observation/obs_mwalqstb_4592c925b169
tags: ["git history import", "octopus merge", "git filter-repo subdirectory filter", "multi-parent commit", "TREESAME log simplification", "git log --full-history", "git bundle", "Hermes skill frontmatter", "observation"]
timestamp: 2026-11-10T11:23:48.905411+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 7
confidence: 1
---
# Summary

The agent extended the git-workflows skill with a repeatable procedure for joining histories of many formerly separate repos into one tree-identical octopus import commit, and documented the concrete FactorWork-to-Bitbucket join in a reference file. The work succeeded but produced advisory lint warnings about incomplete skill frontmatter and a missing When to Use section.

## Facts
- Patched the git-workflows skill with a section on importing histories of split-out repos via a single multi-parent octopus commit whose tree equals current HEAD.
- Procedure: fetch refs without cloning, prefix-rewrite each history in a throwaway bare repo using git filter-repo --to-subdirectory-filter, skip tips already ancestors via git merge-base --is-ancestor, then create one commit-tree with multiple parents (41 in this case) instead of per-repo git merge -s ours commits.
- Verification steps: git diff --stat base HEAD must be empty, git rev-list --parents -n1 HEAD | wc -w equals parents+1, git fsck --no-dangling, and git log --follow reaching the imported repo's first commit.
- Note that default log TREESAME simplification hides imported lineage; use git log --full-history or git rev-list --count --full-history HEAD -- dir to enumerate it.
- Guidance to run on Linux with local disk rather than the SAMBA checkout because 40 fetches plus 40 filter-repo runs exceed tool timeout; transfer back with git bundle create --all and git fetch, and fast-forward master only if it has not moved due to concurrent UI commits.
- Wrote references/multi-repo-history-join.md recording the FactorWork to bitbucket.org/tgunr history import: commit eefdc7f, 41 parents, tree unchanged, plus a table mapping 35 bitbucket repos to monorepo directories including facl to acl, fc-types to c-types-ext, and factorwork superproject to root.
- write_file returned lint warnings: missing frontmatter version, author, license, metadata.hermes.tags and metadata.hermes.related_skills, and no ## When to Use section; these are advisory authoring-convention findings, not blockers.

## Concepts
- git history import
- octopus merge
- git filter-repo subdirectory filter
- multi-parent commit
- TREESAME log simplification
- git log --full-history
- git bundle
- Hermes skill frontmatter

## Files
- `references/multi-repo-history-join.md`

_Importance: 7 · Confidence: 1_
