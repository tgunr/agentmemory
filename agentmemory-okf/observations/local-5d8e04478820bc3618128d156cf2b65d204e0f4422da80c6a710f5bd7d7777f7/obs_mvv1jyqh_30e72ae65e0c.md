---
type: Error
title: Browser script execution failed
description: ModuleNotFoundError during eBay scraping attempt
resource: agentmemory://observation/obs_mvv1jyqh_30e72ae65e0c
tags: ["ModuleNotFoundError", "web scraping", "browser automation", "Python imports", "error"]
timestamp: 2026-10-30T14:02:05.076564+00:00
source: agentmemory
session_id: local-5d8e04478820bc3618128d156cf2b65d204e0f4422da80c6a710f5bd7d7777f7
importance: 4
confidence: 1
---
# Summary

An attempt to automate eBay searching for GPUs using a custom Python script failed because the required 'browser_helpers' module could not be found in the environment. This prevented the extraction of product titles, prices, and links.

## Facts
- The script attempted to import 'browser_helpers' to scrape RTX 3090 listings from eBay.
- The execution failed with ModuleNotFoundError: No module named 'browser_helpers'.
- The error occurred during the execution of a Python script via browser_exec.

## Concepts
- ModuleNotFoundError
- web scraping
- browser automation
- Python imports

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 4 · Confidence: 1_
