---
type: file_edit
title: Add Kilo Code gateway provider to config.py
description: Inserts "kilo" provider accepting KILO_API_KEY or KILOCODE_API_KEY env vars
resource: agentmemory://observation/obs_mxw0xjzr_f8a12572af2d
tags: ["provider configuration", "API key env vars", "Kilo Code gateway", "file_edit"]
timestamp: 2026-12-20T15:51:50.391095+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A new "kilo" provider was added to the provider configuration map in config.py, supporting two possible environment variable names (KILO_API_KEY and KILOCODE_API_KEY) for the Kilo Code gateway. This allows users to authenticate via either Kilo's own naming or Hermes' spelling. The change is a small, additive config update with no lint issues.

## Facts
- File edited: /Users/davec/Work/freefall/src/freefall/config.py
- Added new provider entry "kilo" with env var names ["KILO_API_KEY", "KILOCODE_API_KEY"]
- Entry placed between "vercel" and "openai-compatible" provider entries
- Comment explains it supports Kilo's own name or Hermes' spelling of the key
- Patch applied successfully with no lint errors

## Concepts
- provider configuration
- API key env vars
- Kilo Code gateway

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 5 · Confidence: 1_
