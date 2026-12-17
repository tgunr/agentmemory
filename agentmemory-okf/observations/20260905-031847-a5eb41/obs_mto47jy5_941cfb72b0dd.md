---
type: CommandRun
title: Failed hermes config extraction
description: Attempting to parse hermes model configuration via python
resource: agentmemory://observation/obs_mto47jy5_941cfb72b0dd
tags: ["JSON parsing error", "CLI configuration", "hermes config", "commandrun"]
timestamp: 2026-09-05T08:22:36.985524+00:00
source: agentmemory
session_id: 20260905_031847_a5eb41
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve and parse the hermes configuration using a python one-liner failed because the input provided to the JSON decoder was empty or invalid. This suggests 'hermes config get' returned no output or non-JSON content.

## Facts
- Command: hermes config get | python3
- Error: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Exit code: 0 (indicating the shell command completed, but the pipeline failed)

## Concepts
- JSON parsing error
- CLI configuration
- hermes config

_Importance: 3 · Confidence: 1_
