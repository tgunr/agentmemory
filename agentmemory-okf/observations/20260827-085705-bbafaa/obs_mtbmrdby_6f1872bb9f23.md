---
type: CommandRun
title: hermes cron list JSON parse failed
description: Terminal command flagged by security scan for piping to interpreter
resource: agentmemory://observation/obs_mtbmrdby_6f1872bb9f23
tags: ["command-line JSON parsing", "hermes cron", "security scan pipe to interpreter", "commandrun"]
timestamp: 2026-08-27T14:40:54.331795+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list hermes cron jobs as JSON and parse them with python3, but hermes returned no valid JSON, causing a JSON decode error. The command was flagged by a security scan as HIGH risk for piping output directly to an interpreter, then auto-approved. No cron job data was extracted.

## Facts
- Command: hermes cron list --json piped to python3 for JSON parsing
- Result: no valid JSON from hermes; Python reported "Expecting value: line 1 column 1 (char 0)"
- Exit code 0, error null
- Security scan flagged command as HIGH risk: pipe from hermes directly to python3 interpreter
- Command auto-approved by smart approval despite security flag

## Concepts
- command-line JSON parsing
- hermes cron
- security scan pipe to interpreter

_Importance: 4 · Confidence: 1_
