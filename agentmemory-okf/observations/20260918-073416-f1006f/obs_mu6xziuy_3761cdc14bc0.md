---
type: CommandRun
title: Inspected okf-bridge.py structure and CLI entrypoint
description: Ran wc and grep on /Volumes/AI/agentmemory-hooks/okf-bridge.py
resource: agentmemory://observation/obs_mu6xziuy_3761cdc14bc0
tags: ["OKF bundle conversion", "argparse CLI", "file I/O", "commandrun"]
timestamp: 2026-09-18T12:36:01.975974+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Inspected the Python bridge script to understand its CLI interface and key functions. The script converts an agentmemory export JSON into an OKF bundle directory, with argparse-driven entrypoint accepting --export, --out, and --quiet flags.

## Facts
- File okf-bridge.py is 282 lines long
- Defines functions: okf_type, slugify, safe_id, fm, write_doc, iso_now, build, main
- main() uses argparse with --export, --out, and --quiet arguments
- writes documents via write_doc() using open(full, 'w', encoding='utf-8')
- reads export JSON via open(args.export, 'r', encoding='utf-8')

## Concepts
- OKF bundle conversion
- argparse CLI
- file I/O

## Files
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`

_Importance: 5 · Confidence: 1_
