---
type: FileRead
title: Read config header of abacus_to_okf.py conversion script
description: Lines 14-25 of 241 show imports, source/output paths, and project ID mapping
resource: agentmemory://observation/obs_mtj5vtwi_4b4125b821e8
tags: ["Python script configuration", "data conversion pipeline", "project ID mapping", "OKF format", "file path constants", "fileread"]
timestamp: 2026-09-01T21:10:38.367807+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

Read the opening configuration section of the abacus_to_okf.py script, which converts an Abacus export at /tmp/abacus-export/full into OKF files under ~/data/consolidated-okf/incoming/abacus. The header defines a project ID-to-name lookup (three IDs map to "AI Vault", one to "chatllm-teams") plus a partially visible dependency-name map. Reading continued at offset=26.

## Facts
- Script: /Users/davec/.hermes/scripts/abacus_to_okf.py (241 lines total, 8509 bytes; read truncated at line 25, next offset=26)
- Imports: json, os, re, sys, glob, and datetime/timezone from datetime
- SRC = "/tmp/abacus-export/full" (source export directory)
- OUT = os.path.expanduser("~/data/consolidated-okf/incoming/abacus") (output directory)
- PROJ mapping: "8c5cbe314" → "AI Vault", "93e37339e" → "AI Vault", "9b6a28428" → "AI Vault", "14dbc716dc" → "chatllm-teams"
- A DEP_NAME dict starts at line 25 and was cut off by the read limit

## Concepts
- Python script configuration
- data conversion pipeline
- project ID mapping
- OKF format
- file path constants

## Files
- `/Users/davec/.hermes/scripts/abacus_to_okf.py`

_Importance: 3 · Confidence: 1_
