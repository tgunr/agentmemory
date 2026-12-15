---
type: CommandRun
title: Restore GPU monitoring scripts
description: Copying and preparing scripts from retired session directory
resource: agentmemory://observation/obs_mxnlyss8_9d80e311be5f
tags: ["bash scripting", "python parsing", "GPU price monitoring", "web scraping", "commandrun"]
timestamp: 2026-12-14T18:30:44.792324+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 4
confidence: 1
---
# Summary

The agent restored specific GPU monitoring tools from a retired session to the active scripts directory. The scripts are now executable and ready for use in monitoring GPU market prices.

## Facts
- Copied gpu_price_monitor.sh and gpu_cl_parse.py from /Users/davec/.hermes/_retired/ollama-20261214_003800/scripts/ to /Users/davec/.hermes/scripts/
- Applied chmod 755 to both files to make them executable
- gpu_price_monitor.sh is a bash script for monitoring GPU prices from various sources (GPUDojo, Craigslist, etc.)
- gpu_cl_parse.py is a Python script for parsing Craigslist listings

## Concepts
- bash scripting
- python parsing
- GPU price monitoring
- web scraping

## Files
- `/Users/davec/.hermes/scripts/gpu_price_monitor.sh`
- `/Users/davec/.hermes/scripts/gpu_cl_parse.py`

_Importance: 4 · Confidence: 1_
