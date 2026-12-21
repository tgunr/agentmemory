---
type: Search
title: Search found OKF hook references in Hermes skills
description: Searched *.md/*.sh under /Users/davec/.hermes for agentmemory-kilo-hooks references
resource: agentmemory://observation/obs_mt5kszez_eff366d63fe9
tags: ["agentmemory-kilo-hooks", "OKF bridge", "okf_mirror.sh", "okf_bridge.py", "Hermes skills", "search"]
timestamp: 2026-08-23T08:59:33.320954+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A file content search revealed that multiple Hermes skills and scripts integrate with agentmemory-kilo-hooks, specifically the OKF bridge (okf_bridge.py) and mirror script (okf_mirror.sh). These hooks transform /agentmemory/export JSON into OKF v0.1 markdown bundles and handle export, transform, commit, push, and parent-bump workflows. This indicates an established integration pattern between Hermes autonomous agents and the OKF knowledge format.

## Facts
- 9 total matches across 5 files referencing okf_mirror.sh and/or okf_bridge.py under /Volumes/AI/agentmemory-kilo-hooks/
- am_export_to_okf.sh sets BRIDGE="/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py" to convert /agentmemory/export JSON to OKF v0.1 markdown bundles
- okf-mirror.md documents both Bridge (okf_bridge.py) and Mirror script (okf_mirror.sh: export → transform → commit → push → bump parent)
- samba-mount-access/SKILL.md references okf_mirror.sh via guish.sh; agentmemory-hermes-integration/SKILL.md references okf_bridge.py and a redacted export script
- okf-export.md invokes python3 /Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py

## Concepts
- agentmemory-kilo-hooks
- OKF bridge
- okf_mirror.sh
- okf_bridge.py
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/macos/samba-mount-access/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/scripts/am_export_to_okf.sh`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-mirror.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-export.md`

_Importance: 5 · Confidence: 1_
