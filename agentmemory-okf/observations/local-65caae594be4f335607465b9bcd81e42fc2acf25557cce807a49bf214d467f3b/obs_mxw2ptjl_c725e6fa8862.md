---
type: CommandRun
title: Grep class and function definitions across opportunity_scanner modules
description: Ran in /home/davec/.hermes/kanban/workspaces/t_8742a3cd, 162ms, status ok
resource: agentmemory://observation/obs_mxw2ptjl_c725e6fa8862
tags: ["Python code structure inspection", "opportunity_scanner", "grep", "class/function enumeration", "commandrun"]
timestamp: 2026-12-20T16:41:48.753643+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 3
confidence: 1
---
# Summary

A terminal grep command scanned multiple opportunity_scanner Python modules to enumerate class and function definitions, revealing config.py's configuration schema classes (SourceConfig, TopicConfig, ScannerConfig) plus validation and loading functions, while web.py exposes SourceReport, CollectResult, and WebCollector for web collection. The inspection maps the codebase structure for context.

## Facts
- Command enumerated ^def / ^class / ^    def / ^DEFAULT / ^CORE_TOPICS patterns across config.py, web.py, state.py, items.py, reddit.py, pipeline.py, classifier.py
- config.py line 50: CORE_TOPICS tuple; line 61: DEFAULTS dict; classes ConfigError, SourceConfig, TopicConfig, ScannerConfig
- config.py includes validation helpers (_err, _warn, _check_mapping, _int_field, _str_field, _bool_field, _parse_source, _parse_topic) and entry points validate, load_config, main
- web.py defines SourceReport, CollectResult, _Candidate, WebCollector with collect, collect_many, _candidates, _feed_candidates, _html_candidates methods
- Reddit, pipeline, classifier, state, and items modules were grepped; output truncated after web.py around line 376

## Concepts
- Python code structure inspection
- opportunity_scanner
- grep
- class/function enumeration

## Files
- `base/opportunity_scanner/config.py`
- `web/opportunity_scanner/web.py`
- `web/opportunity_scanner/state.py`
- `web/opportunity_scanner/items.py`
- `reddit/opportunity_scanner/reddit.py`
- `base/opportunity_scanner/pipeline.py`
- `base/opportunity_scanner/classifier.py`

_Importance: 3 · Confidence: 1_
