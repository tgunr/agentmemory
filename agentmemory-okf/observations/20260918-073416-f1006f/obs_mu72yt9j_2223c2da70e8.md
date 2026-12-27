---
type: CommandRun
title: Explored agentmemory-hermes-integration skill and curator ledger
description: Terminal listing and patch audit for autonomous-ai-agents skill
resource: agentmemory://observation/obs_mu72yt9j_2223c2da70e8
tags: ["Hermes skill directory structure", "curator ledger audit logging", "SHA256 file integrity tracking", "agent memory integration", "OKF export mirror", "commandrun"]
timestamp: 2026-09-18T14:55:26.882829+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

The command listed the agentmemory-hermes-integration Hermes skill directory and queried .curator_ledger.jsonl. The ledger shows a patch action by agent actor on 2026-09-18 targeting references/okf-mirror.md within session 20260918_073416_f1006f, with before-state SHA256 digests for SKILL.md and twelve reference markdown files. This establishes an audit trail for skill file modifications and inventories the skill's reference and script contents.

## Facts
- Skill directory /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/ contains references/, scripts/, and SKILL.md
- References include okf-mirror.md, okf-export.md, agentmemory-debian-server.md, compression-tuning.md, engine-registry-corruption.md, hermes-conversation-export.md, memory-status-artifact.md, observer-audit-notes.md, session-db-fix.md, title-sync-stuck-active.md, viewer-firstrun.md, okf-export-invocation-stopped.md
- Scripts include am_export_diag.sh, am_export_to_okf.sh, audit_profile_configuration.py, audit_profile_defaults.py, audit-kilo-profiles.py, check-rest-endpoint-parity.sh, runtime-diagnostics.sh, verify-observer-secret.py
- Curator ledger entry id 30f76fbbb41e at 2026-09-18T13:53:43.115276+00:00 records actor "agent" action "patch" on skill autonomous-ai-agents/agentmemory-hermes-integration
- Patch evidence references session_id 20260918_073416_f1006f and file references/okf-mirror.md
- Before-state SHA256 hashes recorded for SKILL.md and all twelve reference files

## Concepts
- Hermes skill directory structure
- curator ledger audit logging
- SHA256 file integrity tracking
- agent memory integration
- OKF export mirror

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-mirror.md`
- `/Users/davec/.hermes/skills/.curator_ledger.jsonl`

_Importance: 4 · Confidence: 1_
