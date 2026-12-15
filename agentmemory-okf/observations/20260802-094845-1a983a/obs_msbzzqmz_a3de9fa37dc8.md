---
type: file_write
title: Create test script for hermes CLI
description: Writing /tmp/test_hermes.py to test CLI execution
resource: agentmemory://observation/obs_msbzzqmz_a3de9fa37dc8
tags: ["CLI testing", "mocking sys.argv", "hermes_cli", "llamacpp", "file_write"]
timestamp: 2026-08-02T16:11:37.495301+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 3
confidence: 1
---
# Summary

A temporary Python script was created to programmatically invoke the hermes CLI with specific provider and model arguments. This allows for automated testing of the CLI's interaction with llama.cpp and llama3.2:3b models.

## Facts
- Script mocks sys.argv to simulate command: hermes -z 'Say OK' --provider llamacpp --model llama3.2:3b
- Script imports and executes hermes_cli.main.main
- Includes error handling for SystemExit and general Exceptions

## Concepts
- CLI testing
- mocking sys.argv
- hermes_cli
- llamacpp

## Files
- `/tmp/test_hermes.py`

_Importance: 3 · Confidence: 1_
