---
type: FileRead
title: Read opportunity scanner example config YAML
description: Configuration for Reddit/web opportunity scanner with source definitions
resource: agentmemory://observation/obs_mxw1up94_a1ce6900dad6
tags: ["YAML configuration", "opportunity scanner", "Reddit scraping", "config.example.yaml", "fileread"]
timestamp: 2026-12-20T16:17:36.856332+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

An example YAML configuration file for an opportunity scanner was read. It defines global run settings and source entries for scraping Reddit communities related to CNC, laser cutting, signage, and cabinetry, plus a disabled placeholder web/RSS feed. The file documents that credentials should be referenced by environment variable name only.

## Facts
- File read: /home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml
- Tool: read_file, duration 43ms, status ok, no error
- Config version: 1; timezone America/Chicago; run_hour 7; output_dir ~/opportunities
- Global settings include max_items_per_source 25, rate_limit_delay_seconds 2.5, dedupe_window_days 30
- Enabled Reddit sources: lasercutting, CNC, signshop, cabinetry, woodworking with keyword include/exclude filters
- Placeholder web/RSS source (example.com/feed.xml) is disabled
- Credentials must use environment variable names in auth_env, never values; validate with python -m opportunity_scanner config.yaml

## Concepts
- YAML configuration
- opportunity scanner
- Reddit scraping
- config.example.yaml

## Files
- `/home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml`

_Importance: 3 · Confidence: 1_
