---
type: Search
title: Locate "profiles" key blocks in i18n/en.ts
description: Search for section markers in desktop i18n English translation file
resource: agentmemory://observation/obs_mun59nxb_bad51a84d950
tags: ["i18n translation file", "nested key blocks", "search"]
timestamp: 2026-09-29T20:44:11.226992+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A Python script scanned en.ts for key block headers including profiles, status, projectSwitcher, and remoteOverride. Only "profiles: {" matched, appearing twice at different indentation levels (line 3149 and line 5582), indicating nested profiles sections in different parts of the translation tree.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Two "profiles: {" blocks found: Line 3149 (2-space indent) and Line 5582 (6-space indent)
- Other searched keys (status:, projectSwitcher:, remoteOverride:) were not found by this command

## Concepts
- i18n translation file
- nested key blocks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
