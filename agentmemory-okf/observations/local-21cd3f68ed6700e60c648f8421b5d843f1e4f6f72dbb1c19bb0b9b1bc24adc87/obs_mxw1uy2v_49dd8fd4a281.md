---
type: FileRead
title: Read opportunity scanner example config YAML
description: post_tool_call hook for read_file on config.example.yaml
resource: agentmemory://observation/obs_mxw1uy2v_49dd8fd4a281
tags: ["YAML configuration", "opportunity scanner", "Reddit keyword scraping", "dedupe window", "fileread"]
timestamp: 2026-12-20T16:17:48.295483+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 3
confidence: 1
---
# Summary

Read the example configuration file for an opportunity scanner tool that monitors Reddit and web sources for keyword matches related to CNC, laser cutting, signage, and cabinetry. The file documents global run settings, source definitions with include/exclude keyword filters, and security practices for credentials. The output was truncated after the web-example source entry.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/config.example.yaml
- Config version: 1
- Global settings: timezone America/Chicago, run_hour 7, output_dir ~/opportunities, max_items_per_source 25, rate_limit_delay_seconds 2.5, dedupe_window_days 30
- Sources include Reddit: lasercutting, CNC, signshop, cabinetry, woodworking (with keyword include/exclude lists)
- Placeholder web/RSS source web-example-rss is disabled by default
- Security note: credentials go in auth_env as env var names only, never values
- Validation command: python -m opportunity_scanner config.yaml

## Concepts
- YAML configuration
- opportunity scanner
- Reddit keyword scraping
- dedupe window

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/config.example.yaml`

_Importance: 3 · Confidence: 1_
