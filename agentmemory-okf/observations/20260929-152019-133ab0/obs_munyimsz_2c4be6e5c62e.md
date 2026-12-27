---
type: Observation
title: Memory Git entry replacement exceeded char limit
description: Attempt to replace user memory with patch-stack Git workflow failed; shorten or remove memory entries to retry.
resource: agentmemory://observation/obs_munyimsz_2c4be6e5c62e
tags: ["Git patch-stack model", "rebase.autoStash", "branch.main.rebase", "pre-push hook", "memory char limit", "skill naming", "observation"]
timestamp: 2026-09-30T10:22:58.543990+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

A memory replacement for the Git workflow in ~/.hermes/hermes-agent failed because the new content would exceed the memory limit. The system returned current entries and usage, so the next step is to shorten the Git text or remove less important entries before retrying in the same turn.

## Facts
- Memory replace action failed: proposed Git content would put memory at 1,433/1,375 chars; current usage is 1,360/1,375.
- Required retry strategy: shorten new content or remove other stale/less important entries, then retry in the same turn.
- Proposed Git memory for ~/.hermes/hermes-agent uses a patch-stack model: local main = upstream HEAD plus personal commits; branch.main.rebase=true and rebase.autoStash=true keep plain git pull current.
- Published fixes go to fork tg (tgunr/hermes-agent) on topic branches; origin is upstream and unpushable because of a pre-push hook; old local branch is retired.
- Existing Git memory said commit to local main tracking tg/main (upstream HEAD plus personal commits), push fixes as topic branches to fork tg, origin is upstream NousResearch and unpushable, old local branch retired.
- Other memory: prefer class-level/umbrella skill names over session/domain-specific names; narrow only when domain is narrow; flag overlapping skills for curator consolidation.
- Other memory: 3D printing via PrusaSlicer modifies printable parts from STL and uses epoxy molds/resin over prints; clean GitHub installs and class-level skill names.
- Other memory: user davec (davec@mac.com) on macOS; Hermes multi-gateway with GUI/viewer on mini.local and SSH gateways pro.local (192.168.88.128) and pve.local (10.1.2.1) with davec key-auth; pro.local mDNS returns unreachable ULA so use literal IPv4 in connections.json.
- Other memory: working on Abacus (/Volumes/AI/Abacus, abacus.ai); heavy slash-command user (/optimize,/route,/classify); dispatch bugs are the real bug; patient/persistent and values working tools; dislikes horizontal/cluttered status bars and prefers pop-up menus for gateway/profile switching.

## Concepts
- Git patch-stack model
- rebase.autoStash
- branch.main.rebase
- pre-push hook
- memory char limit
- skill naming

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
