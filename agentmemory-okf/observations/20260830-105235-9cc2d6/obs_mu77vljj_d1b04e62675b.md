---
type: FileRead
title: Read _hermes_home.py module
description: HERMES_HOME resolution for standalone skill scripts
resource: agentmemory://observation/obs_mu77vljj_d1b04e62675b
tags: ["environment variable fallback", "hermes_constants import", "HERMES_HOME resolution", "fileread"]
timestamp: 2026-09-18T17:12:54.986980+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Read the _hermes_home.py module which resolves the Hermes home directory for standalone skill scripts running outside the Hermes process. The module attempts to import get_hermes_home from hermes_constants and falls back to reading the HERMES_HOME environment variable or defaulting to ~/.hermes.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py
- Module provides get_hermes_home() contract without requiring hermes_constants on sys.path
- Tries to import get_hermes_home from hermes_constants first
- Fallback reads HERMES_HOME env var or defaults to ~/.hermes
- File is 23 lines, 836 bytes, not truncated

## Concepts
- environment variable fallback
- hermes_constants import
- HERMES_HOME resolution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 3 · Confidence: 1_
