---
type: Search
title: Provider pattern search across Python codebase
description: Searched for memory provider / provider-related patterns in *.py files
resource: agentmemory://observation/obs_mtbkbmrx_eeefcd57e6d2
tags: ["provider configuration", "model provider routing", "code search pattern matching", "search"]
timestamp: 2026-08-27T13:32:40.841755+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A code search was performed to locate all provider-related references in the Hermes agent Python codebase. The query matched provider field access, routing configuration, and model provider resolution across cron scheduling, model tools, and TUI gateway modules. This establishes where provider configuration is read and applied throughout the system.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent, pattern matched load_memory_provider|memory\.provider|get(.provider.|add_provider(
- 25 total matches found across 4 files
- cron/jobs.py has 3 matches around lines 1866, 1881, 2349 referencing job provider fields
- cron/scheduler.py has 12 matches spanning lines 4865-6370 involving provider routing, validation, and runtime provider resolution
- model_tools.py has 1 match at line 688 extracting provider from model_cfg
- tui_gateway/methods_session.py has 7 matches across lines 52-2750 handling provider overrides and params
- tui_gateway/methods_profiles.py has 2 matches at lines 466 and 554 for provider on params and dst_model

## Concepts
- provider configuration
- model provider routing
- code search pattern matching

## Files
- `/Users/davec/.hermes/hermes-agent/cron/jobs.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/model_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_profiles.py`

_Importance: 5 · Confidence: 1_
