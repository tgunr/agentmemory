---
type: CommandRun
title: Hermes gateway mirror test passed
description: Verified gateway.run resolves Hermes CLI and --version succeeds
resource: agentmemory://observation/obs_mun5ewi1_f74609d8fe62
tags: ["gateway.run", "Hermes CLI", "subprocess execution", "version check", "commandrun"]
timestamp: 2026-09-29T20:48:15.622479+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A temporary Python test script confirmed that the gateway.run module is importable and can resolve the Hermes binary launcher via _resolve_hermes_bin(). Executing the resolved argv with --version succeeded (return code 0), printing Hermes Agent v0.21.5+3699.g09e6f93.dirty, proving the gateway mirror path works end-to-end.

## Facts
- gateway.run module found: True
- ARGV[0] resolved to /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- --version returned RC 0 with "Hermes Agent v0.21.5+3699.g09e6f93.dirty (2026.9.24) · upstream 7cadfaa6 · local"
- Test script output ended with "GATEWAY MIRROR OK"
- Test executed via /Users/davec/.hermes/hermes-agent/.venv/bin/python

## Concepts
- gateway.run
- Hermes CLI
- subprocess execution
- version check

## Files
- `/tmp/hermes_gw_test.py`

_Importance: 5 · Confidence: 1_
