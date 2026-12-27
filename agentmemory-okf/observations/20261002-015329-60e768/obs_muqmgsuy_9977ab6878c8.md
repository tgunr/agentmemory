---
type: CommandRun
title: apply_classify.py dry-run fails on missing --disable flag
description: Temporary MCP config test for classify/scripts/apply_classify.py
resource: agentmemory://observation/obs_muqmgsuy_9977ab6878c8
tags: ["Python argparse CLI validation", "MCP server configuration", "dry-run testing", "apply_classify.py", "commandrun"]
timestamp: 2026-10-02T07:08:56.215090+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

A terminal verification created a temporary YAML MCP server config and attempted a dry run of apply_classify.py while trying to enable iMCP and disable apple-mcp. The script failed because argparse did not recognize --disable, so the intended configuration change was not exercised. The config remained unchanged, although the wrapping shell still reported exit_code 0.

## Facts
- Created temp config at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-cfg-XXXXXX.yaml.uhTcHnVgcL with apple-mcp enabled: true and command foo, and iMCP enabled: false and command bar.
- Ran /usr/bin/python3 on /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py with --config, --enable iMCP, --disable apple-mcp, and --dry-run.
- apply_classify.py rejected the command with argparse error: unrecognized arguments: --disable apple-mcp; the Python command exited with EXIT=2.
- Usage showed supported options --enable [SERVER ...], --config CONFIG, --dry-run, and --apply, but no --disable option.
- After the failed dry-run, the config file was unchanged: apple-mcp remained enabled true and iMCP remained enabled false.
- The script path was saved to /tmp/hermes-verify-cfg-path.txt, and the terminal command overall returned exit_code 0 despite the inner Python exit 2.

## Concepts
- Python argparse CLI validation
- MCP server configuration
- dry-run testing
- apply_classify.py

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-cfg-XXXXXX.yaml.uhTcHnVgcL`
- `/tmp/hermes-verify-cfg-path.txt`

_Importance: 2 · Confidence: 1_
