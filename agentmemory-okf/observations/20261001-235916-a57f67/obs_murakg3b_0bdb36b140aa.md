---
type: CommandRun
title: Measured skills prompt token overhead across 60 requests
description: Python analysis of Hermes request dumps estimated skills-block cost and potential savings from archiving unused skills
resource: agentmemory://observation/obs_murakg3b_0bdb36b140aa
tags: ["skills prompt token overhead", "Hermes session request dumps", "unused skill archiving", "security approval scanning", "commandrun"]
timestamp: 2026-10-02T18:23:37.076269+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script measured the system prompt's Skills section token cost in recent Hermes requests and extrapolated savings if unused skills were archived. The result shows the skills block is a meaningful per-request token cost, though individual skills are small on average. The command passed smart approval despite a high security flag for nested executable analysis.

## Facts
- Skills block averaged 7,040 tokens per request across 60 request dumps.
- 198 skills are present on disk.
- Average skills block per skill is about 36 tokens.
- Archiving 10 unused skills would save about 356 tokens/request; 25 would save about 889; 50 would save about 1,778.
- The command scanned ~/.hermes/sessions/request_dump_*.json, excluding _cron_ dumps, using the 60 most recently modified valid request bodies.
- The terminal command was flagged HIGH for nested executable body that security scanning could not resolve, then auto-approved by smart approval.

## Concepts
- skills prompt token overhead
- Hermes session request dumps
- unused skill archiving
- security approval scanning

## Files
- `~/.hermes/sessions/request_dump_*.json`

_Importance: 4 · Confidence: 1_
