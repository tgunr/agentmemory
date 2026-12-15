---
type: Search
title: Session Search for 'ollama'
description: Finding historical context regarding GPU price monitor automation
resource: agentmemory://observation/obs_mxnlwkhi_636dc7394002
tags: ["cron automation", "script wrapping", "GPU price monitoring", "shell scripting", "search"]
timestamp: 2026-12-14T18:29:00.726316+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The user searched for 'ollama' to recover information about a previously automated GPU price monitoring routine. The search revealed that a cron job was set up to run a script in the ollama profile, using a wrapper to bypass cron symlink restrictions.

## Facts
- Session 20261213_064417_3aaf79 contains automation for a GPU price monitor.
- The script is located at ~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh.
- A wrapper script exists at ~/.hermes/scripts/gpu_price_monitor.sh to satisfy cron requirements.
- The monitor tracks prices for RTX 3090, 4090, 4080 Super, Tesla P40, and RTX A4000 via GPUDojo, SecondHandSilicon, and TheComparator.

## Concepts
- cron automation
- script wrapping
- GPU price monitoring
- shell scripting

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`
- `~/.hermes/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
