---
type: CommandRun
title: Inspected Hermes memory files and session logs
description: Post-tool check of ~/.hermes memory storage sizes
resource: agentmemory://observation/obs_muqhvevu_3825aa7152b1
tags: ["Hermes agent memory", "per-profile memory directories", "memory file sizes", "session logs", "commandrun"]
timestamp: 2026-10-02T05:00:19.864114+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

Inspected Hermes session logs and memory file sizes as part of a post-tool check. No session JSONL files were present, while memory files totaled 25842 bytes across the default and per-profile memory directories. This maps the agent's persistent memory layout and file distribution.

## Facts
- No ~/.hermes/sessions/*.jsonl session files were found; the ls output was empty before the memory section header
- ~/.hermes/memories/MEMORY.md is 4090 bytes and ~/.hermes/memories/USER.md is 1378 bytes
- Profile memory directories exist for personal, ranch, shop, ai, designer, cc, ollama, and systems
- Profile MEMORY.md sizes range from 1372 bytes (ai) and 1979 bytes (cc) to 4017 bytes (designer); profile USER.md sizes range from 266 bytes (ranch) to 1372 bytes (ai)
- Total memory content across all listed .md files is 25842 bytes

## Concepts
- Hermes agent memory
- per-profile memory directories
- memory file sizes
- session logs

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/memories/USER.md`
- `/Users/davec/.hermes/profiles/personal/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/ranch/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/ranch/memories/USER.md`
- `/Users/davec/.hermes/profiles/shop/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/shop/memories/USER.md`
- `/Users/davec/.hermes/profiles/ai/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/ai/memories/USER.md`
- `/Users/davec/.hermes/profiles/designer/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/designer/memories/USER.md`
- `/Users/davec/.hermes/profiles/cc/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/cc/memories/USER.md`
- `/Users/davec/.hermes/profiles/ollama/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/ollama/memories/USER.md`
- `/Users/davec/.hermes/profiles/systems/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/systems/memories/USER.md`

_Importance: 2 · Confidence: 1_
