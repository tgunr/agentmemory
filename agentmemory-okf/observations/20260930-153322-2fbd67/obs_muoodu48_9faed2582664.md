---
type: Search
title: Locate CLI server and sandbox-dir arguments in cli.py
description: grep for build_parser, start-server, restart-server, and sandbox-dir in the imgtagplus CLI
resource: agentmemory://observation/obs_muoodu48_9faed2582664
tags: ["argparse CLI arguments", "Web UI server management", "sandbox directory configuration", "grep code search", "CLI 参数解析", "search"]
timestamp: 2026-09-30T22:27:04.757560+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

A grep search in the imgtagplus CLI module located the argparse setup for the Web UI server management flags and the custom sandbox directory option. The results confirm the exact argument names, types, defaults, and help strings used by the CLI, which is useful for invoking or modifying server lifecycle and sandbox configuration behavior.

## Facts
- Line 286 defines build_parser() -> argparse.ArgumentParser
- Line 295 includes help example: $ imgtagplus --start-server
- Line 310: --start-server, action=store_true, help "Start the Web UI server in the background"
- Line 312: --restart-server, action=store_true, help "Restart the Web UI server"
- Line 325: --sandbox-dir, type=Path, default=None, help "Custom sandbox directory path (default: ./sandbox)"
- Command exited with code 0

## Concepts
- argparse CLI arguments
- Web UI server management
- sandbox directory configuration
- grep code search
- CLI 参数解析

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
