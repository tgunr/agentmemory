---
type: CommandRun
title: Freefall process and app support directory inspected
description: Terminal command checked running Freefall process and Library/Application Support/Freefall contents
resource: agentmemory://observation/obs_mxw24hbf_d42c45060fc0
tags: ["Freefall local AI service", "Application Support directory", "brain.json", "commandrun"]
timestamp: 2026-12-20T16:25:13.131054+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the Freefall local service is running and to inspect its application support directory. The output confirmed an active Freefall server process listening on port 8765 using the kilo:kilo-auto/efficient app provider, along with the presence of brain.json, history.json, readiness.json, and signing-keychain.pass in the support directory.

## Facts
- Freefall is running as PID 2687 via /Users/davec/Work/freefall/.venv/bin/python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider kilo:kilo-auto/efficient
- Application Support directory at /Users/davec/Library/Application Support/Freefall/ contains brain.json, history.json, models/, readiness.json, signing-keychain.pass
- Command exit code was 0 with no error

## Concepts
- Freefall local AI service
- Application Support directory
- brain.json

## Files
- `/Users/davec/Work/freefall/.venv/bin/python`
- `/Users/davec/Library/Application Support/Freefall/brain.json`
- `/Users/davec/Library/Application Support/Freefall/history.json`
- `/Users/davec/Library/Application Support/Freefall/readiness.json`
- `/Users/davec/Library/Application Support/Freefall/signing-keychain.pass`

_Importance: 4 · Confidence: 1_
