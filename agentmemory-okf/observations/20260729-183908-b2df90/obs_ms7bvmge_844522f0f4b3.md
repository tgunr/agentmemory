---
type: discovery
title: Skill Discovery: Fork Integration Workflow
description: View details of the feature fork management skill
resource: agentmemory://observation/obs_ms7bvmge_844522f0f4b3
tags: ["Git cherry-pick", "Upstream synchronization", "Architectural adaptation", "Feature fork management", "Conflict resolution", "discovery"]
timestamp: 2026-07-30T09:45:29.959226+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'feature fork integration' skill, which provides a structured methodology for keeping local forks updated with upstream changes. This is crucial for managing divergent codebases where structural refactors in upstream require manual adaptation rather than simple merges.

## Facts
- Skill focuses on "cherry-pick then adapt" strategy for maintaining feature forks.
- Key workflow steps: identify local commits, create clean integration branch from upstream, cherry-pick, and architectural adaptation.
- Adaptation involves porting features to new upstream architectures (renamed functions, moved imports, refactored data structures).
- Specific adaptation examples include handling Slash command API changes and controller removal in favor of per-profile polling.

## Concepts
- Git cherry-pick
- Upstream synchronization
- Architectural adaptation
- Feature fork management
- Conflict resolution

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
