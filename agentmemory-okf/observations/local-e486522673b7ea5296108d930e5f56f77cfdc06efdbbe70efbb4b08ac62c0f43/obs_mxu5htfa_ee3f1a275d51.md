---
type: CommandRun
title: Inspected agent memory state stores via Python script
description: Compared old and live memory databases using terminal heredoc
resource: agentmemory://observation/obs_mxu5htfa_ee3f1a275d51
tags: ["agent memory state store", "JSON deserialization", "heredoc script execution", "agentmemory", "commandrun"]
timestamp: 2026-12-19T08:24:01.846888+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A Python script was run through the terminal to deserialize and compare two agent memory state store binary files. The old local store has 19 memories while the live MCP store has 8040 memories, both using mem_ prefixed keys in dictionary format. The inspection completed successfully with no errors, though the heredoc execution triggered an approval flag that was auto-approved.

## Facts
- Executed Python script via terminal to load and inspect two agent memory binary files
- Old store at /home/davec/data/agentmemory/state_store.db/mem%3Amemories.bin contains 19 memory entries
- Live store at /opt/mcp/agentmemory/data/state_store.db/mem%3Amemories.bin contains 8040 memory entries
- Both files are JSON-serialized dictionaries with mem_ prefixed keys
- Command completed with exit code 0 and no errors
- Command was flagged for heredoc script execution but auto-approved via saved 'always' approval

## Concepts
- agent memory state store
- JSON deserialization
- heredoc script execution
- agentmemory

## Files
- `/home/davec/data/agentmemory/state_store.db/mem%3Amemories.bin`
- `/opt/mcp/agentmemory/data/state_store.db/mem%3Amemories.bin`

_Importance: 5 · Confidence: 1_
