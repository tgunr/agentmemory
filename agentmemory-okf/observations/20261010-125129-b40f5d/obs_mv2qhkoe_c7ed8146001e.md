---
type: CommandRun
title: Baseline desktop build failed due to missing root dependencies
description: npm run build in apps/desktop worktree at HEAD f86276d2eb
resource: agentmemory://observation/obs_mv2qhkoe_c7ed8146001e
tags: ["desktop build", "worktree verification", "npm ci", "assert-root-install", "commandrun"]
timestamp: 2026-10-10T18:34:44.841786+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A baseline verification attempt created a detached worktree at the current HEAD and ran the desktop app build. The build did not reach compilation; it failed an install-integrity assertion because the root workspace dependencies (electron, blobatar, @rolldown/plugin-babel) are missing, likely due to a partial root install. The worktree and symlink remain in place for a follow-up npm ci and rebuild.

## Facts
- Created detached git worktree at /tmp/hermes-verify-baseline.EMnYqP from HEAD commit f86276d2eb ("nous portal reasoning content echo")
- Symlinked node_modules from ~/.hermes/hermes-agent into the worktree
- Desktop build (npm run build) failed at assert-root-install step: electron, blobatar, and @rolldown/plugin-babel are not provided by the current install
- Build script suggests reinstalling from worktree root with npm ci

## Concepts
- desktop build
- worktree verification
- npm ci
- assert-root-install

## Files
- `apps/desktop/scripts/build.mjs`
- `apps/desktop/scripts/assert-root-install.mjs`

_Importance: 4 · Confidence: 1_
