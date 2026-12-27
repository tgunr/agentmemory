---
type: CommandRun
title: Found web-lightburn-blog feed entry in config.yaml
description: Terminal grep in /home/davec/.hermes/cache/scratch/js-verify
resource: agentmemory://observation/obs_mxw3qvu1_5fb4938ac884
tags: ["YAML config parsing", "Atom feed configuration", "terminal grep", "ブログフィード設定", "commandrun"]
timestamp: 2026-12-20T17:10:37.993874+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 3
confidence: 1
---
# Summary

A terminal command inspected config.yaml in the js-verify project cache directory, confirming the web-lightburn-blog Atom feed is configured as enabled with type web. The command also listed the project structure, revealing config, docs, scripts, tests, and scheduler directories.

## Facts
- Command searched config.yaml for "web-lightburn-blog" and listed directory contents
- Entry found at config.yaml lines 67-70: id web-lightburn-blog, type web, url https://www.lightburnsoftware.com/blogs/news.atom, enabled true
- Directory contains config.example.yaml, config.yaml, docs, fixtures, scripts, tests, scheduler, opportunity_scanner, and log files
- Command exited with code 0, no error

## Concepts
- YAML config parsing
- Atom feed configuration
- terminal grep
- ブログフィード設定

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/config.yaml`

_Importance: 3 · Confidence: 1_
