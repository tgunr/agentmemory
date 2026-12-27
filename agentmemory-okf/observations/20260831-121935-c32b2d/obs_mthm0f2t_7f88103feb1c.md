---
type: CommandRun
title: Terminal command blocked by hardline blocklist
description: Attempted OKF bundle/manifest/archive verification one-liner
resource: agentmemory://observation/obs_mthm0f2t_7f88103feb1c
tags: ["command blocklist", "OKF bundle verification", "grok knowledge base", "import manifest", "archive inventory", "commandrun"]
timestamp: 2026-08-31T19:06:33.936004+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A terminal command was blocked by the agent's hardline blocklist due to parser limits on the inline payload. The command was intended to verify the OKF consolidated grok knowledge bundle (count grok__*.md files, check cooking/bucket tags), parse the import manifest JSON, list grok doc counts across three project directories, and summarize the grok archive (docs, buckets, assets, README, manifest.csv line count). The script was saved to a blocked-scripts cache file and must be executed manually outside the agent.

## Facts
- Exit code: -1, status: blocked
- Reason: BLOCKED (hardline) — command parser limit or malformed executable payload; on unconditional blocklist
- Cannot bypass with --yolo, /yolo, approvals.mode=off, or cron approve mode
- Blocked script saved to: /Users/davec/.hermes/cache/blocked-scripts/blocked-1788203193-2929cba2.sh
- Recovery instruction: run terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1788203193-2929cba2.sh")
- Command had 4 sections: OKF bundle grok docs + tags, import manifest JSON, project dirs grok doc counts, archive inventory
- Target paths included ~/data/consolidated-okf/bundle/grok__*.md, ~/data/consolidated-okf/import-manifest.json, ~/data/grok-archive/

## Concepts
- command blocklist
- OKF bundle verification
- grok knowledge base
- import manifest
- archive inventory

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788203193-2929cba2.sh`
- `~/data/consolidated-okf/bundle/grok__*.md`
- `~/data/consolidated-okf/import-manifest.json`
- `~/data/grok-archive/`

_Importance: 5 · Confidence: 1_
