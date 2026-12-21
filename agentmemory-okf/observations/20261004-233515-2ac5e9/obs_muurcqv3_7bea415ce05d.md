---
type: CommandRun
title: Fetched Hermes Agent memory documentation via curl
description: Retrieved and stripped HTML from Hermes docs pages on persistent memory and mindgraph plugin
resource: agentmemory://observation/obs_muurcqv3_7bea415ce05d
tags: ["Persistent Memory", "system prompt injection", "MEMORY.md", "USER.md", "frozen snapshot pattern", "Hermes Agent", "commandrun"]
timestamp: 2026-10-05T04:36:49.788644+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 6
confidence: 1
---
# Summary

A shell command used curl to fetch Hermes Agent documentation pages about persistent memory and the mindgraph plugin, then stripped HTML tags to extract readable text. The output describes Hermes' bounded, curated memory system: MEMORY.md and USER.md stored in ~/.hermes/memories/, loaded as a frozen snapshot into the system prompt at session start, managed via a memory tool with strict character limits and no auto-compaction. This matters because it defines the agent's long-term memory architecture and session boundary behavior.

## Facts
- Command fetched https://hermes-agent.nousresearch.com/docs/user-guide/features/memory and https://hermes-agent.nousresearch.com/docs/plugins/mindgraph
- Hermes Agent persistent memory uses two files: MEMORY.md (2,200 chars/~800 tokens) and USER.md (1,375 chars/~500 tokens)
- Memory files are stored in ~/.hermes/memories/ and injected into the system prompt as a frozen snapshot at session start
- Agent manages memory via a memory tool supporting add, replace, and remove operations
- Memory does not auto-compact; exceeding the char limit returns an error and the agent must make room before retrying
- System prompt format shows store name, usage percentage/char counts, and entries separated by § delimiters
- Disk writes persist immediately but only appear in the system prompt at the next session start (frozen snapshot pattern)
- Warning: one agent process per Hermes home directory; sharing causes compounded uncontrolled memory writes

## Concepts
- Persistent Memory
- system prompt injection
- MEMORY.md
- USER.md
- frozen snapshot pattern
- Hermes Agent

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/features/memory`
- `https://hermes-agent.nousresearch.com/docs/plugins/mindgraph`
- `~/.hermes/memories/MEMORY.md`
- `~/.hermes/memories/USER.md`

_Importance: 6 · Confidence: 1_
