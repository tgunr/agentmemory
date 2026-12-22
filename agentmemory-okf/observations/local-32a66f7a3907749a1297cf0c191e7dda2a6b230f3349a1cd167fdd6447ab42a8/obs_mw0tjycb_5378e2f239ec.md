---
type: Error
title: browser_use module not found during eBay RTX 3090 search
description: Python script failed with ModuleNotFoundError when trying to import browser_use
resource: agentmemory://observation/obs_mw0tjycb_5378e2f239ec
tags: ["Python module import error", "browser automation", "browser_use", "ModuleNotFoundError", "error"]
timestamp: 2026-11-03T15:04:44.694014+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 4
confidence: 1
---
# Summary

A browser automation script intended to search eBay for used RTX 3090 24GB graphics cards failed because the browser_use Python module is not installed in the target environment. The ModuleNotFoundError occurred during import before any browser interaction could take place, blocking the intended eBay page load and search.

## Facts
- Tool: browser_exec attempted to open eBay for used RTX 3090 24GB listings
- Error: ModuleNotFoundError: No module named 'browser_use'
- Import failed at line 2 of executed code: from browser_use import *
- Harness path: /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/lib/python3.14/site-packages/browser_harness/run.py
- Target script referenced: /Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py
- Exit code: 1, success: false

## Concepts
- Python module import error
- browser automation
- browser_use
- ModuleNotFoundError

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/lib/python3.14/site-packages/browser_harness/run.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 4 · Confidence: 1_
