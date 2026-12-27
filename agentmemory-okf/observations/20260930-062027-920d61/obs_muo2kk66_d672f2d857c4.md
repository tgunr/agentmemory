---
type: CommandRun
title: Hermes config check reveals moa model upgrade
description: Config version 49 verified; moa model changed from longcat-2.0 to longcat-2.5-preview
resource: agentmemory://observation/obs_muo2kk66_d672f2d857c4
tags: ["Hermes config check", "YAML config diff comparison", "moa model upgrade", "commandrun"]
timestamp: 2026-09-30T12:16:26.907092+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Ran hermes config check which confirmed configuration version 49 is valid with all required fields satisfied. A diff between a backup config and the live config at /Users/davec/.hermes/config.yaml revealed the moa model was updated from meituan/longcat-2.0:free to meituan/longcat-2.5-preview:free in two places.

## Facts
- Config version: 49 (valid)
- Required fields satisfied
- Optional missing: NOUS_BASE_URL, HERMES_ANON_API_SECRET, GOOGLE_API_KEY, GEMINI_BASE_URL, VERTEX_CREDENTIALS_PATH
- Optional present: OPENROUTER_API_KEY, GEMINI_API_KEY
- Backup file: /tmp/config.yaml.bak-20260930
- Current config: /Users/davec/.hermes/config.yaml
- Diff shows model changed from meituan/longcat-2.0:free to meituan/longcat-2.5-preview:free in two moa config locations

## Concepts
- Hermes config check
- YAML config diff comparison
- moa model upgrade

## Files
- `/Users/davec/.hermes/config.yaml`
- `/tmp/config.yaml.bak-20260930`

_Importance: 5 · Confidence: 1_
