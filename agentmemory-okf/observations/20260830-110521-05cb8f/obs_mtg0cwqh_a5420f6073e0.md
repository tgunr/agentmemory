---
type: CommandRun
title: List Hermes utility scripts for memory and OKF tasks
description: Ran ls/grep on ~/.hermes/scripts/ to find AM, OKF, memory, consolidation, and index-related scripts
resource: agentmemory://observation/obs_mtg0cwqh_a5420f6073e0
tags: ["agent memory", "OKF synchronization", "conversation consolidation", "script inventory", "commandrun"]
timestamp: 2026-08-30T16:12:38.967175+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The user listed Python and shell scripts in the Hermes scripts directory, filtering for memory, consolidation, indexing, and OKF-related tools. The inventory reveals a pipeline for agent memory (am.py), conversation consolidation, and OKF-to-agent-memory synchronization, plus nightly indexing and mirror shell scripts. This establishes the available automation tooling for the Hermes memory system.

## Facts
- Directory /Users/davec/.hermes/scripts/ contains 21 Python scripts
- Relevant scripts include am.py, consolidate_conversations.py, okf_to_agentmemory.py
- Shell scripts present: hermes-okf-mirror.sh, nightly_okf_index.sh, ollama-switch.sh, swap-llamacpp-model.sh
- Command exit code was 0 with no errors

## Concepts
- agent memory
- OKF synchronization
- conversation consolidation
- script inventory

## Files
- `/Users/davec/.hermes/scripts/`

_Importance: 4 · Confidence: 1_
