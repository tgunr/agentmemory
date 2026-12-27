---
type: CommandRun
title: web_extract fails with KeyError 'results' due to Brave Search backend limitation
description: Hermes agent kernel code execution error during URL content extraction
resource: agentmemory://observation/obs_mxymwy7h_7fa3e7f8eaf8
tags: ["web content extraction", "Brave Search backend limitation", "web.extract_backend configuration", "Hermes agent", "commandrun"]
timestamp: 2026-12-22T11:42:46.061162+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

Code attempted to extract content from Hermes documentation URLs using web_extract with the Brave Search backend, which only supports search and cannot extract page content. The missing 'results' key in the response caused a KeyError. The fix is to set web.extract_backend to a content extraction backend such as firecrawl, tavily, keenable, exa, or parallel.

## Facts
- KeyError: 'results' raised at line 3 of executed cell when iterating over r["results"]
- web_extract returned error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Recommended backends: firecrawl, tavily, keenable, exa, or parallel
- Target URLs: https://hermes-agent.nousresearch.com/docs/user-guide/secrets/ and https://hermes-agent.nousresearch.com/docs/user-guide/configuration
- Kernel execution_count: 59, mode: session, reused: true, duration_seconds: 0.3
- Total duration_ms: 4558, exit_code: 1
- Traceback file: /home/davec/.hermes/cache/scratch/hermes_kernel__eq8m6ht/hermes_kernel_runner.py line 197

## Concepts
- web content extraction
- Brave Search backend limitation
- web.extract_backend configuration
- Hermes agent

## Files
- `/home/davec/.hermes/cache/scratch/hermes_kernel__eq8m6ht/hermes_kernel_runner.py`

_Importance: 4 · Confidence: 1_
