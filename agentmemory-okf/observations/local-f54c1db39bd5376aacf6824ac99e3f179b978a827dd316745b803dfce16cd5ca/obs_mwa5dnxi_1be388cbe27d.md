---
type: Error
title: Terminal command blocked by pre-execution guard
description: Attempt to scan Ollama model manifest sizes on /Volumes/ai/ollama/.ollama/models
resource: agentmemory://observation/obs_mwa5dnxi_1be388cbe27d
tags: ["Ollama models", "manifest scanning", "terminal pre-execution guard", "process-identity probe", "error"]
timestamp: 2026-11-10T03:45:42.242628+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 2
confidence: 1
---
# Summary

A Python script was launched to enumerate Ollama model manifests and report disk usage by model. The execution was blocked before any command ran because the terminal's pre-execution guard hung on a process-identity probe. No model size data or totals were obtained, so the disk-usage audit remains incomplete.

## Facts
- Command was intended to walk the manifests directory and print each model's total layer size in GB plus a grand total.
- The terminal pre-execution guard did not finish within 120s, reporting a wedged process-identity probe.
- The command was not run; exit_code was -1 and no output was returned.

## Concepts
- Ollama models
- manifest scanning
- terminal pre-execution guard
- process-identity probe

## Files
- `/Volumes/ai/ollama/.ollama/models/manifests`

_Importance: 2 · Confidence: 1_
