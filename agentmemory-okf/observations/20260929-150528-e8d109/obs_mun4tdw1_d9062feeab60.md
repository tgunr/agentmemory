---
type: CommandRun
title: Located projectSwitcher/status block in en.ts (marker mismatch)
description: First attempt to find exact marker failed; fallback found projectSwitcher at index 154668
resource: agentmemory://observation/obs_mun4tdw1_d9062feeab60
tags: ["i18n localization file editing", "exact string matching for patching", "commandrun"]
timestamp: 2026-09-29T20:31:31.727176+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

The exact marker string did not match due to indentation differences, but the fallback search located the projectSwitcher block. The real layout shows a 4-space-indented closing brace before status, so any edit must target the actual formatting.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- projectSwitcher block starts at character index 154668
- Actual formatting differs from assumed marker: closing brace uses 4-space indent (},\n    }) rather than 2-space
- Block contains status with unread/needsInput/working count helpers and remoteOverride following

## Concepts
- i18n localization file editing
- exact string matching for patching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
