---
type: CommandRun
title: Hermes curator status shows gateway restart warning and skill inventory
description: Terminal output from `hermes curator status` after a prior update
resource: agentmemory://observation/obs_mu73m5ke_f99821fa940e
tags: ["Hermes curator", "gateway restart", "mixed sys.modules", "skill maintenance", "stale and archive thresholds", "unmanaged skills", "commandrun"]
timestamp: 2026-09-18T15:13:35.914885+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

Ran `hermes curator status` and found a warning that a prior update did not restart gateways, so running processes may still load pre-update modules. The curator is enabled but has not run for 7 days, consolidation is off, and it inventories 110 managed skills plus 63 unmanaged skills with limited provenance. This matters because gateway version mixing and stale/unmanaged skill maintenance may affect reliability and cleanup.

## Facts
- Command `hermes curator status 2>&1 | head -30` exited with code 0.
- Status warned that a previous `hermes update` pulled new code but did not restart running gateways, so gateways may still be serving pre-update modules with mixed sys.modules; it recommends running `hermes update` or `hermes gateway restart`.
- Curator is ENABLED with 12 runs; last run was 7d ago; last summary was auto: 3 marked stale, 5 reactivated; llm: skipped because consolidation is off.
- Last curator report path is /Users/davec/.hermes/logs/curator/20260911-145758; interval is every 7d; stale after 14d unused; archive after 30d unused; consolidation is off (prune-only; LLM merge pass opt-in).
- Curator-managed skills total 110: 91 agent-created and 19 bundled; active 84, stale 26, archived 0.
- Unmanaged skills with no provenance marker total 63: 9 pre-date the marker and 54 are foreground-created; they have never been auto-staled or archived, and `hermes curator adopt <name>` hands one over.
- Least recently active top 5: parked-session-behavior (activity=118, use=45, view=45, patches=28, last_activity=36d ago), local-llm-benchmark (activity=5, use=1, view=1, patches=3, last_activity=35d ago), macos-python-setup (activity=1, use=0, view=0, patches=1, last_activity=35d ago), xcode-ai-agents (activity=14, use=5, view=5, patches=4, last_activity=33d ago), and mcp-remote-setup (activity=40, use=18, view=18, patches=4, last_activity=30d ago).

## Concepts
- Hermes curator
- gateway restart
- mixed sys.modules
- skill maintenance
- stale and archive thresholds
- unmanaged skills

## Files
- `/Users/davec/.hermes/logs/curator/20260911-145758`

_Importance: 6 · Confidence: 1_
