---
type: CommandRun
title: Hermes agent process check reveals running server
description: Terminal ps/grep/awk query for hermes_cli.main processes
resource: agentmemory://observation/obs_mt38a6ss_a64e3f9abeef
tags: ["process monitoring", "hermes agent", "Python virtual environment", "CLI server", "commandrun"]
timestamp: 2026-08-21T17:33:28.679914+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list running processes matching hermes_cli.main. The result confirms exactly one hermes agent server process is active (PID 46922), consuming 8.1% CPU, launched via the project's virtualenv Python interpreter.

## Facts
- PID 46922 is running /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve
- CPU usage is 8.1% for the hermes agent server process
- The process runs inside a Python virtual environment at .hermes/hermes-agent/venv

## Concepts
- process monitoring
- hermes agent
- Python virtual environment
- CLI server

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 3 · Confidence: 1_
