---
type: file_edit
title: Added Kilo Code provider to models CLI subcommand
description: freefall/src/freefall/cli.py patch updated --provider choices and help text
resource: agentmemory://observation/obs_mxw0ya77_af3384f0e41a
tags: ["argparse subcommand", "CLI provider catalog", "freefall CLI", "file_edit"]
timestamp: 2026-12-20T15:52:24.355302+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A patch extended the "models" subparser in freefall's CLI to support the Kilo Code catalog vendor. The --provider argument now accepts "kilo" as a third choice alongside openrouter and vercel, and the help text was updated accordingly. The edit applied cleanly with no lint errors.

## Facts
- Modified /Users/davec/Work/freefall/src/freefall/cli.py via patch tool
- Added "kilo" to --provider choices list (was ["openrouter", "vercel"], now ["openrouter", "vercel", "kilo"])
- Updated help string to mention "Kilo Code" alongside OpenRouter and Vercel AI Gateway
- Patch succeeded; lint status ok; duration 228ms
- dest remains "catalog_vendor", argument is required

## Concepts
- argparse subcommand
- CLI provider catalog
- freefall CLI

## Files
- `/Users/davec/Work/freefall/src/freefall/cli.py`

_Importance: 5 · Confidence: 1_
