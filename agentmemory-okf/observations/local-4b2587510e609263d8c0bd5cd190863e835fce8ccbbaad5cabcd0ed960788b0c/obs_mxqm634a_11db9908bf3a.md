---
type: CommandRun
title: Execute probe3.py and scrape contact page
description: Running local diagnostics and web scraping for address patterns
resource: agentmemory://observation/obs_mxqm634a_11db9908bf3a
tags: ["API type error", "web scraping", "searchDIDsUSA", "invalid_type error", "commandrun"]
timestamp: 2026-12-16T20:59:43.306689+00:00
source: agentmemory
session_id: local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c
importance: 4
confidence: 1
---
# Summary

The user executed a combined command to run a local python script and scrape a web page. The python script failed with type errors during DID searches, while the web scraping successfully retrieved a specific location string.

## Facts
- python3 probe3.py returned multiple "invalid_type" errors for searchDIDsUSA queries (sanantonio and huntsville residential/business).
- curl command extracted "Conroe TX 77303" from https://carltoncrafted.com/pages/contact.php.
- The script output indicates a schema or type mismatch in the searchDIDsUSA tool/API.

## Concepts
- API type error
- web scraping
- searchDIDsUSA
- invalid_type error

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_fedb3653/probe3.py`

_Importance: 4 · Confidence: 1_
