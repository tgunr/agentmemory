---
type: CommandRun
title: Extracted no Nous API key from config.yaml
description: Ran Python script from ~/.hermes to find and persist a real api_key
resource: agentmemory://observation/obs_mt4h6gs0_ac874d8adfdd
tags: ["API key extraction", "config.yaml parsing", "Nous API", "commandrun"]
timestamp: 2026-08-22T14:30:17.707466+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 2
confidence: 1
---
# Summary

A Python script scanned ~/.hermes/config.yaml for a usable Nous API key but found zero candidates after filtering out placeholders and short values. Since no real key matched, nothing was written to /tmp/.nous_key.

## Facts
- Command executed from ~/.hermes directory
- Script read ~/.hermes/config.yaml and regex-matched api_key values
- Filters applied: non-empty, not quotes/null, length > 10, not starting with ${
- Result: candidate key count: 0, no key written to /tmp/.nous_key
- Exit code: 0, no error

## Concepts
- API key extraction
- config.yaml parsing
- Nous API

## Files
- `~/.hermes/config.yaml`
- `/tmp/.nous_key`

_Importance: 2 · Confidence: 1_
