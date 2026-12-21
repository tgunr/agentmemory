---
type: CommandRun
title: Inspected Hermes facts and virtual environments
description: Terminal check of ~/.hermes install metadata and environment directories
resource: agentmemory://observation/obs_mxm0azgy_8ac76df3aef3
tags: ["Hermes install environment", "virtual environment", "uv lockfile", "Python launcher script", "commandrun"]
timestamp: 2026-12-13T15:36:35.602388+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 3
confidence: 1
---
# Summary

The terminal command inspected Hermes install metadata and multiple environment directories. It confirmed the active package environment and extras plus that several isolated venvs exist, which is useful for diagnosing environment selection or dependency issues.

## Facts
- facts.json schema is 1 and records package environment for venv at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/da709b325bb848bab10420736013e655/venv
- The venv extras include acp, all, audio-io, azure-identity, bedrock, computer-use, ddgs, doc-extract, edge-tts, fal, google, stt-whisper, telegram, trace-upload, tts-premium, vertex, vision, web, and youtube
- Resolved lock file is /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/da709b325bb848bab10420736013e655/workspace/uv.lock with stamp 404ac05402904c840676b914320a8cbe1fdc1bb914769060f6c8b28b09de1121
- The environments directory contains three installs: 57800bb7cd754f2b8737c0ac6db225b5, 9aa79f50304d4004b19f3c0f7042df25, and da709b325bb848bab10420736013e655
- Each environment has an executable venv/bin/hermes wrapper script that invokes a local python with the same arguments

## Concepts
- Hermes install environment
- virtual environment
- uv lockfile
- Python launcher script

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/facts.json`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/da709b325bb848bab10420736013e655/workspace/uv.lock`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/da709b325bb848bab10420736013e655/venv/bin/hermes`

_Importance: 3 · Confidence: 1_
