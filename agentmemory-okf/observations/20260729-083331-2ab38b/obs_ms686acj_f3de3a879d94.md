---
type: CommandRun
title: Search profile.ts for selectProfile usage
description: Ripgrep in ~/.hermes/hermes-agent targeting apps/desktop/src/store/profile.ts
resource: agentmemory://observation/obs_ms686acj_f3de3a879d94
tags: ["ripgrep grep search", "TypeScript store / state management", "profile selection logic", "$showAllProfiles flag", "commandrun"]
timestamp: 2026-07-29T15:14:02.849024+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 4
confidence: 1
---
# Summary

A targeted ripgrep of the desktop profile store was run to locate profile-selection logic before editing it. The search confirmed selectProfile is exported and invoked at three call sites in profile.ts, but related clearFinished/unreadFinished/$projects.set symbols were not found in the returned results, so further inspection may be needed.

## Facts
- File searched: apps/desktop/src/store/profile.ts (repo: ~/.hermes/hermes-agent)
- Line 336: export function selectProfile(name: string): void
- Line 352: comment explains an alternative view that unlike selectProfile leaves $showAllProfiles untouched
- Line 394: calls selectProfile(def ? def.name : 'default')
- Line 407: calls selectProfile(target.name)
- Line 423: calls selectProfile(keys[next])
- No matches for clearFinished, unreadFinished, or $projects.set were shown in the output

## Concepts
- ripgrep grep search
- TypeScript store / state management
- profile selection logic
- $showAllProfiles flag

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 4 · Confidence: 1_
