---
type: CommandRun
title: Viewed CLI argument definitions in src/freefall/cli.py
description: Terminal command printed lines 1540-1620 of the freefall CLI module
resource: agentmemory://observation/obs_mxxav86h_4f8059cc1467
tags: ["Python argparse CLI subcommands", "command-line interface design", "commandrun"]
timestamp: 2026-12-21T13:17:44.105432+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal command inspected lines 1540-1620 of src/freefall/cli.py, revealing the argparse-based CLI structure for the freefall tool. The output displays argument definitions for multiple subcommands including bench, serve, speech-model, mcp, and notes, plus an update subparser. This provides insight into the tool's command-line interface, default values, and available options for benchmarking, serving, speech-to-text management, and MCP exposure.

## Facts
- Working directory: /Users/davec/Work/freefall
- Command: sed -n '1540,1620p' src/freefall/cli.py
- Output shows argparse subcommand definitions including bench, serve, speech-model, mcp, notes, and update parser
- bench subcommand arguments include --clients, --live-provider, --planner, --decider, --stt, --freefall, --fixture, --wav, --timeout (default 40.0), --pause (default 2.0), --out-dir, --json
- serve subcommand binds to host 127.0.0.1 port 8765 and accepts --provider, --decider, --stt, --config, --app-provider, --stt-language, --runs-dir, --pointer, --only-named-hosted
- speech-model subcommand supports actions install/status/remove with models parakeet:v3, canary:180m-flash, whisper:small, whisper:turbo
- mcp subcommand exposes local brain tools over stdio or HTTP via --http flag
- Code imports add_update_parser from .update module for update check/download functionality

## Concepts
- Python argparse CLI subcommands
- command-line interface design

## Files
- `/Users/davec/Work/freefall/src/freefall/cli.py`

_Importance: 3 · Confidence: 1_
