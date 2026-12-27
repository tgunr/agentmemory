---
type: CommandRun
title: Inspect Hermes test environment activation files
description: Ran shell commands to read .hermes-test-activation and list installs/.hermes dirs
resource: agentmemory://observation/obs_muokr7bp_c3554180ac92
tags: ["test environment activation", "hermes agent", "commandrun"]
timestamp: 2026-09-30T20:45:29.939553+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Executed Python subprocess commands to inspect the Hermes agent directory structure. The .hermes-test-activation file holds the hash 977a2b64e85cdb79, and the sibling installs directory contains a bin subdirectory. No .test-environment files or .hermes contents were found at the checked depths.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent via execute_code
- .hermes-test-activation contains: 977a2b64e85cdb79
- ../installs directory contains: bin
- find for .test-environment (maxdepth 4) returned no results
- ls .hermes returned no results
- Exit code 0, output 24 bytes

## Concepts
- test environment activation
- hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes-test-activation`
- `/Users/davec/.hermes/installs`
- `/Users/davec/.hermes/hermes-agent/.hermes`

_Importance: 3 · Confidence: 1_
