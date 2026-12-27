---
type: CommandRun
title: Web content extraction failed due to Brave Search backend limitation
description: execute_code tool raised KeyError 'results' when calling web_extract
resource: agentmemory://observation/obs_my1itsxy_c8b51d6b5ef2
tags: ["web content extraction", "web_extract", "Brave Search backend", "content extraction backend configuration", "commandrun"]
timestamp: 2026-12-24T12:11:39.334514+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

The execute_code tool ran Python that called hermes_tools.web_extract on an Apple Insider article about fixing Apple Music error 54 on macOS. The call failed because the configured Brave Search (Free) backend is search-only and cannot extract page content, causing a KeyError when the code tried to access the missing 'results' key. The error message recommends switching to firecrawl, tavily, keenable, exa, or parallel for content extraction.

## Facts
- Tool: execute_code, task_id run_a8648240c08a43c5964870262840e1e0, tool_call_id call_159f035a8df56e2d3a9459d0
- Code called hermes_tools.web_extract on https://appleinsider.com/inside/apple-music/tips/how-to-fix-the-apple-music-error--54-on-macos with char_limit=8000
- web_extract error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested extraction backends: firecrawl, tavily, keenable, exa, or parallel
- KeyError: 'results' at line 3 when accessing r["results"]; exit_code 1, duration 223ms
- Kernel runner path: /home/davec/.hermes/cache/scratch/hermes_kernel_a6ss6e63/hermes_kernel_runner.py

## Concepts
- web content extraction
- web_extract
- Brave Search backend
- content extraction backend configuration

## Files
- `/home/davec/.hermes/cache/scratch/hermes_kernel_a6ss6e63/hermes_kernel_runner.py`

_Importance: 4 · Confidence: 1_
