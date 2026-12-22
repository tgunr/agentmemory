---
type: CommandRun
title: Polled hermes diagnostic result; python yaml module missing across configs
description: Terminal command checked for /tmp/hermes-why-result.json every 2s; found after ~2s
resource: agentmemory://observation/obs_muur4s1u_c01774e86a3b
tags: ["Python ModuleNotFoundError yaml module resolution", "Hermes agent path configuration diagnostics", "shell polling loop for result file", "security scan nested executable body auto-approval", "commandrun"]
timestamp: 2026-10-05T04:30:38.077281+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A shell polling loop waited for /tmp/hermes-why-result.json, which appeared after ~2 seconds. The associated stdout log shows Python yaml module import failures across multiple Hermes agent path configurations (no-pythonpath, pythonpath-agent, pythonpath-tmp) from both /tmp and /Users/davec/hermes-webui, all with agent status OK. The command was security-flagged as HIGH for an unresolvable nested executable body but auto-approved.

## Facts
- Command looped up to 20 iterations sleeping 2s, breaking when /tmp/hermes-why-result.json existed
- Result file appeared after ~2 seconds and was written ("WROTE /tmp/hermes-why-result.json")
- stdout showed ModuleNotFoundError: No module named 'yaml' for configs: no-pythonpath, pythonpath-agent, pythonpath-tmp at cwd=/tmp and cwd=/Users/davec/hermes-webui
- All diagnostic lines reported "agent: OK" with site path /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages
- stderr was empty; exit code 0
- Command was flagged HIGH by security scan for unresolved nested executable body and auto-approved by smart approval
- Log files: /tmp/hermes-why.out.log and /tmp/hermes-why.err.log

## Concepts
- Python ModuleNotFoundError yaml module resolution
- Hermes agent path configuration diagnostics
- shell polling loop for result file
- security scan nested executable body auto-approval

## Files
- `/tmp/hermes-why-result.json`
- `/tmp/hermes-why.out.log`
- `/tmp/hermes-why.err.log`

_Importance: 5 · Confidence: 1_
