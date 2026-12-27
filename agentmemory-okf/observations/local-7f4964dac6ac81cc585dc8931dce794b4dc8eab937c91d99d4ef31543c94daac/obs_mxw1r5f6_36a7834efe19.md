---
type: CommandRun
title: opportunity_scanner rejects invalid YAML config with 14 errors
description: Terminal ran python3 -m opportunity_scanner against intentionally bad config; exit=2
resource: agentmemory://observation/obs_mxw1r5f6_36a7834efe19
tags: ["YAML config validation", "opportunity_scanner", "configuration schema", "commandrun"]
timestamp: 2026-12-20T16:14:51.186406+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

An opportunity_scanner config validation test was run with a deliberately invalid YAML file. The scanner emitted 14 specific schema violations covering timezone, run_hour, source ids/types/urls, duplicate ids, missing subreddit, keyword list format, and four missing core topics, then exited with code 2 without loading anything.

## Facts
- Command created /home/davec/.hermes/cache/scratch/osc-demo.fKzhKu/bad.yaml with malformed settings
- 14 validation problems found; nothing was loaded; exit code 2
- Errors: unknown timezone 'Mars/Olympus', run_hour 99 must be <= 23, invalid source id 'Reddit CNC!', unsupported type 'twitter', URL missing http(s) scheme, web source missing url, duplicate id 'dup', reddit source missing subreddit, keywords as string not list, missing core topics cnc/sign-making/cabinetry/automation
- Tool output path shown: /home/davec/.hermes/cache/scratch/osc-demo.fKzhKu/bad.yaml

## Concepts
- YAML config validation
- opportunity_scanner
- configuration schema

## Files
- `/home/davec/.hermes/cache/scratch/osc-demo.fKzhKu/bad.yaml`

_Importance: 5 · Confidence: 1_
