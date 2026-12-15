---
type: Error
title: Hermes profile list command failed
description: Attempted to list Hermes profiles using a JSON pipe to Python
resource: agentmemory://observation/obs_muqkqmg1_7f5c7a59fe9b
tags: ["JSON decoding error", "CLI profile management", "hermes-agent", "error"]
timestamp: 2026-10-02T06:20:35.230435+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 3
confidence: 1
---
# Summary

An attempt to list Hermes profiles by piping the JSON output into a Python formatter failed because the input was not valid JSON. The error likely stems from the `hermes profile list` command returning an empty string or an error message instead of the expected JSON structure.

## Facts
- The command `hermes profile list --json` failed to produce valid JSON output.
- Python raised a `json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)`.
- The error suggests the command output was empty or contained non-JSON text.
- Security scan flagged the command for piping into an interpreter.

## Concepts
- JSON decoding error
- CLI profile management
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
