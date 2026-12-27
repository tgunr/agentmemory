---
type: CommandRun
title: Listed Hermes helper scripts directory
description: Terminal `ls ~/.hermes/scripts/ | head -30` returned a directory listing with exit code 0
resource: agentmemory://observation/obs_mti8mqyq_eb3c9bff4855
tags: ["Hermes agent scripts", "OKF format conversion", "conversation export", "MCP configuration migration", "commandrun"]
timestamp: 2026-09-01T05:39:47.325014+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

A terminal listing of the Hermes scripts directory was retrieved to inventory available helper tooling. The scripts cover OKF format conversion, conversation export, MCP configuration migration, and various maintenance tasks. This inventory establishes what automation utilities exist for future coding agent workflows.

## Facts
- Command executed: `ls ~/.hermes/scripts/ | head -30`; exit code 0, no error output
- Directory contains Python and shell helper scripts including abacus_to_okf.py, claude_to_okf.py, grok_to_okf.py, okf_to_agentmemory.py, consolidate_conversations.py, hermes_conversation_export.py, kilocode_conversation_export.py, migrate_mcp.py, remove_mcp_router.py
- Also present: action.py, am.py, ht_state.py, audit_profile_defaults.py, observation-count-report.py, git-auto-commit.py, check-skill-portability.sh, nightly_okf_index.sh, hermes-okf-mirror.sh, profile_cwd_sync.sh, mini-restore.sh, mini-suspend.sh, ollama-switch.sh
- Data/state files present: homemade_state.json, homemade_scrape.log; __pycache__ directory also listed
- One entry appeared truncated in output as am_to_...mory.py, likely a memory-conversion script

## Concepts
- Hermes agent scripts
- OKF format conversion
- conversation export
- MCP configuration migration

## Files
- `~/.hermes/scripts/`

_Importance: 2 · Confidence: 1_
