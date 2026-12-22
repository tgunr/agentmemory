---
type: CommandRun
title: Extract web and Reddit opportunity scanner collectors into workspace
description: Hermes kanban workspace t_8742a3cd
resource: agentmemory://observation/obs_mxw2pisi_5329f315cd12
tags: ["tar extraction", "Python package structure", "opportunity scanner collector", "commandrun"]
timestamp: 2026-12-20T16:41:34.818140+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

A terminal command extracted two versioned opportunity-scanner collector archives into a Hermes kanban workspace: web collector v0.2.0 into web/ and Reddit collector v0.1.0 into reddit/. The extraction succeeded (exit code 0) and the resulting file tree was listed, showing Python modules, tests, docs, and config files for both collectors.

## Facts
- Created web/ and reddit/ directories in /home/davec/.hermes/kanban/workspaces/t_8742a3cd
- Extracted opportunity-scanner-web-collector-0.2.0.tar.gz into web/
- Extracted opportunity-scanner-reddit-collector-0.1.0.tar.gz into reddit/
- Command exit code 0, status ok, duration 136ms
- Web collector modules: cli.py, config.py, feeds.py, fetch.py, filters.py, html_extract.py, items.py, state.py, web.py
- Reddit collector module: reddit.py

## Concepts
- tar extraction
- Python package structure
- opportunity scanner collector

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/web`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/reddit`

_Importance: 4 · Confidence: 1_
