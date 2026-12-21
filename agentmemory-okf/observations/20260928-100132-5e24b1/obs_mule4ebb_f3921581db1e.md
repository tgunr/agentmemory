---
type: CommandRun
title: Inspected CLI usage of batch_classify.py
description: Ran --help on the cad-pattern-classifier batch classification script
resource: agentmemory://observation/obs_mule4ebb_f3921581db1e
tags: ["CAD pattern classification", "CLI argument parsing", "batch processing script", "commandrun"]
timestamp: 2026-09-28T15:16:29.686600+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 2
confidence: 1
---
# Summary

The agent queried the help output of the CAD pattern classifier's batch_classify.py script to learn its command-line interface. The script accepts a list of files plus optional output directory, preview mode, and a comma-separated taxonomy of labels.

## Facts
- Script path: ~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Positional argument: files (one or more file paths)
- Optional flags: --outdir OUTDIR, --preview, --taxonomy TAXONOMY, -h/--help
- --taxonomy takes comma-separated labels
- Exit code 0, no errors

## Concepts
- CAD pattern classification
- CLI argument parsing
- batch processing script

## Files
- `~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 2 · Confidence: 1_
