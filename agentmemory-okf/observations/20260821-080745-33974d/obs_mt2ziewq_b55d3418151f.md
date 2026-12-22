---
type: CommandRun
title: Find gateway Python files and web_dist contents
description: Searched ~/.hermes/hermes-agent/hermes_gateway/ for .py files and listed web_dist/
resource: agentmemory://observation/obs_mt2ziewq_b55d3418151f
tags: ["file discovery", "hermes_gateway", "Python package structure", "commandrun"]
timestamp: 2026-08-21T13:27:55.893443+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The terminal command searched for Python source files in the hermes_gateway package and checked for a web_dist directory, but both returned empty results. This suggests the hermes_gateway package is either not installed, not yet built, or located elsewhere on the system.

## Facts
- Command used find to locate *.py files under ~/.hermes/hermes-agent/hermes_gateway/ excluding node_modules, __pycache__, and test paths
- Command also listed contents of ~/.hermes/hermes-agent/hermes_gateway/web_dist/
- No .py files were found in the gateway directory
- web_dist directory was empty or did not exist
- Exit code was 0 with no error

## Concepts
- file discovery
- hermes_gateway
- Python package structure

## Files
- `~/.hermes/hermes-agent/hermes_gateway/`
- `~/.hermes/hermes-agent/hermes_gateway/web_dist/`

_Importance: 3 · Confidence: 1_
