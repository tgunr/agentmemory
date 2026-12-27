---
type: CommandRun
title: Hermes curator status check
description: Ran hermes curator status in the home directory and inspected curator health and skill counts
resource: agentmemory://observation/obs_murajqjk_ff8931fdb426
tags: ["Hermes curator", "curator-managed skills", "stale and archive retention", "LLM consolidation", "skill provenance", "commandrun"]
timestamp: 2026-10-02T18:23:03.965911+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The command reported a healthy but prune-only curator state with recent automated maintenance and no LLM consolidation. It showed 66 managed skills with 18 stale and none archived, plus 68 unmanaged skills excluded from automatic staling or archiving. This establishes current retention thresholds and skill provenance for later curator or adoption actions.

## Facts
- Command ran cd ~ then hermes curator status and exited 0.
- curator is ENABLED with 15 runs; last run was 12m ago.
- Last summary: auto marked 8 stale, archived 11, reactivated 10; llm skipped because consolidation is off.
- Last report path is /Users/davec/.hermes/logs/curator/20261002-181022.
- Curator interval is every 7d; stale after 14d unused; archive after 30d unused; consolidation is off (prune-only, LLM merge pass opt-in).
- 66 curator-managed skills: 54 agent-created and 12 bundled; 48 active, 18 stale, 0 archived.
- 68 unmanaged skills have no provenance marker: 4 pre-date marker and 64 are foreground-created; they are never auto-staled or archived, and hermes curator adopt <name> hands one over.
- Least active examples: hermes-plugin-management activity 7 use 3 view 3 patches 1 last 12d ago; hermes-gateway-platforms activity 7 use 2 view 2 patches 3 last 12d ago; xcode-agents activity 40 use 13 view 13 patches 14 last 10d ago; api-access activity 6 use 2 view 2 patches 2 last 9d ago; hermes-cron-troubleshooting activity 10 use 5 view 5 patches 0 last 9d ago.
- Most active examples: email-inbox-triage activity 1029 use 1010 view 18 patches 1 last 3d ago; hermes-agent activity 452 use 212 view 212 patches 28 last 13h ago.

## Concepts
- Hermes curator
- curator-managed skills
- stale and archive retention
- LLM consolidation
- skill provenance

## Files
- `/Users/davec/.hermes/logs/curator/20261002-181022`

_Importance: 3 · Confidence: 1_
