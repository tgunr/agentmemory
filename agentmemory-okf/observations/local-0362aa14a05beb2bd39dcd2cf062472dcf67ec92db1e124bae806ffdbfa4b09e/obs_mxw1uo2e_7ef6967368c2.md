---
type: FileRead
title: Read example config.yaml for opportunity scanner
description: Read /home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml (tool call completed in 91ms, no error)
resource: agentmemory://observation/obs_mxw1uo2e_7ef6967368c2
tags: ["YAML configuration", "opportunity scanner", "Reddit source monitoring", "配置文件", "fileread"]
timestamp: 2026-12-20T16:17:35.318903+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 3
confidence: 1
---
# Summary

Read the example configuration file for an opportunity scanner that monitors Reddit subreddits and web sources for laser/CNC/sign/cabinet/woodworking-related posts. The file defines global run settings and a list of enabled/disabled sources with keyword filters, and explicitly notes it contains no secrets.

## Facts
- File path: /home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml
- Configuration is for an Opportunity scanner tool; version 1
- Global settings include timezone America/Chicago, run_hour 7, output_dir ~/opportunities, max_items_per_source 25, rate_limit_delay_seconds 2.5, dedupe_window_days 30
- Sources are Reddit (lasercutting, CNC, signshop, cabinetry, woodworking) and placeholder web/RSS feeds; each has id, type, enabled flag, subreddit or url, include/exclude keywords, and notes
- Comments state the file contains NO secrets; credential environment variable names go in auth_env, never values
- Validation command: python -m opportunity_scanner config.yaml

## Concepts
- YAML configuration
- opportunity scanner
- Reddit source monitoring
- 配置文件

## Files
- `/home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml`

_Importance: 3 · Confidence: 1_
