---
type: Error
title: hermes-desktop patch failed: skill 'patch' not found in default profile
description: Tool call call_a30de5f6946748c8918303f5 aborted and rolled back all touched skills
resource: agentmemory://observation/obs_mxm5t9gq_f9ecf37339ad
tags: ["Hermes desktop agent", "skill patching", "git rebase strategy", "conflict markers", "release build", "error"]
timestamp: 2026-12-13T18:10:46.442293+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

A patch operation targeting the 'patch' skill failed because that skill is not present in the active 'default' profile, so the whole batch aborted and all touched skills were rolled back. The patch content was a detailed Hermes desktop upgrade procedure using git rebase onto upstream tags, conflict checking, and rebuild commands. This failure means the skill documentation was not updated and the agent must resolve the missing skill before retrying.

## Facts
- hermes-desktop operation[0] with action patch on name 'patch' failed: Skill 'patch' not found in active profile 'default'.
- The batch was aborted and all touched skills were rolled back; status is error and task_id is 9da748d7-e9c9-41de-88c7-ff07f22159a5.
- The intended patch was to the Hermes desktop/agent skill document 'Upgrading to an upstream release tag'.
- Intended guidance included rebasing onto the upstream tag instead of reset --hard when a personal patch stack exists, creating a backup branch first, and never pulling from the stale origin fork.
- Intended guidance included grepping the whole tree for committed conflict markers after every resolution step before rebuilding.
- Intended guidance included noting that hermes update --plan applies config migrations v54 to v58 and refreshes apps/desktop/release/mac-arm64 mtimes, rebuilding with CSC_IDENTITY_AUTO_DISCOVERY=false npm run pack, and that the lefthook pre-commit hook requires source ./activate.

## Concepts
- Hermes desktop agent
- skill patching
- git rebase strategy
- conflict markers
- release build

_Importance: 3 · Confidence: 1_
