---
type: CommandRun
title: Failed job lookup in Hermes cron jobs
description: Python script could not find job id '4146a8cc1cca' in jobs.json; sed on config.yaml also chained
resource: agentmemory://observation/obs_mxw15sje_d40e6218c07a
tags: ["Hermes cron jobs", "JSON job lookup", "terminal command chaining", "script execution approval", "commandrun"]
timestamp: 2026-12-20T15:58:14.714601+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to inspect a Hermes cron job by id '4146a8cc1cca' from jobs.json, but the id was not present, causing an IndexError. The traceback nevertheless printed the list of known job ids. A sed command targeting ~/.hermes/config.yaml lines 1060-1080 was also part of the same command string. The invocation was auto-approved under a prior 'always' rule for -c script execution.

## Facts
- Tool: terminal, task_id local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a, duration 253ms, status ok
- Python script loaded /home/davec/.hermes/cron/jobs.json and searched for job id '4146a8cc1cca', raising IndexError: list index out of range
- Error output listed available job ids: ascii-video, audiocraft-audio-generation, baoyu-infographic, blogwatcher, claude-code, claude-design, codex, design-md, excalidraw, findmy, heartmula, himalaya, kanban, llm-wiki, manim-video, maps, mcp-router-guide, minecraft-modpack-server, obsidian, opencode, openhue
- Command chain included sed -n '1060,1080p' ~/.hermes/config.yaml
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval
- exit_code 0, no error in tool result wrapper despite Python traceback

## Concepts
- Hermes cron jobs
- JSON job lookup
- terminal command chaining
- script execution approval

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
