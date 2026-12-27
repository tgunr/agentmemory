---
type: CommandRun
title: Read opportunity_scanner config.py lines 40-230
description: Terminal command viewed scanner configuration module
resource: agentmemory://observation/obs_mxw2pwy4_046a642f2db2
tags: ["Python configuration module", "dataclass(frozen=True)", "regex validation patterns", "opportunity scanner", "commandrun"]
timestamp: 2026-12-20T16:41:53.164836+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

A terminal command displayed lines 40-230 of the opportunity scanner config module, revealing its validation patterns, core topics, source types, default settings, key frozensets, ConfigError exception class, and the frozen SourceConfig dataclass model used to represent scan targets.

## Facts
- Command: sed -n 40,230p base/opportunity_scanner/config.py in /home/davec/.hermes/kanban/workspaces/t_8742a3cd
- ID_PATTERN regex: ^[a-z0-9][a-z0-9_-]{0,63}$
- SUBREDDIT_PATTERN regex: ^[A-Za-z0-9_]{1,50}$
- ENV_VAR_PATTERN regex: ^[A-Z][A-Z0-9_]{0,63}$
- REDDIT_HOSTS set includes reddit.com, www.reddit.com, old.reddit.com, np.reddit.com
- CORE_TOPICS tuple: laser-cutting, cnc, sign-making, cabinetry, automation
- SOURCE_TYPES tuple: reddit, web
- DEFAULTS dict includes timezone America/Chicago, run_hour 7, output_dir ./out, max_items_per_source 25, rate_limit_delay_seconds 2.0, dedupe_window_days 30
- GLOBAL_KEYS = frozenset(DEFAULTS) | {"sources", "topics"}
- SOURCE_KEYS frozenset: id, type, enabled, subreddit, url, include_keywords, exclude_keywords, max_items, notes, auth_env
- TOPIC_KEYS frozenset: id, label, keywords, skills, weight, notes
- ConfigError class raises ValueError with path and list of problem strings
- SourceConfig dataclass(frozen=True) has fields id, type, enabled, subreddit, url, include_keywords, exclude_keywords, max_items, notes, auth_env

## Concepts
- Python configuration module
- dataclass(frozen=True)
- regex validation patterns
- opportunity scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/config.py`

_Importance: 4 · Confidence: 1_
