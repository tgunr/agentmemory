---
type: file_edit
title: README updated to describe full opportunity scanner package
description: Replaced config-only description with collector, docs, and layout details
resource: agentmemory://observation/obs_mxw2evfm_aec0a21fa94e
tags: ["documentation", "opportunity scanner", "web/RSS collector", "config validation", "file_edit"]
timestamp: 2026-12-20T16:33:17.986678+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The README was rewritten to present the opportunity scanner as a full package rather than only a configuration layer. It now documents the web/RSS collector, supporting modules, tests, CLI, and the item contract used by downstream collectors and the classifier.

## Facts
- Removed wording that the package is the config layer only.
- Added quick-start commands for dry-run collection and stdlib unittest discovery.
- Documented modules for config, items, fetch, feeds, HTML extraction, filters, state, web collector, and CLI.
- Added layout table, collector usage snippet, and normalized Item contract.

## Concepts
- documentation
- opportunity scanner
- web/RSS collector
- config validation

## Files
- `README.md`

_Importance: 5 · Confidence: 1_
