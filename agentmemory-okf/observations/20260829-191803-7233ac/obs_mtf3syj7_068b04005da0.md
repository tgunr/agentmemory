---
type: CommandRun
title: Failed YAML patch to Hermes config.yaml
description: Attempt to add enabled: false to MCP tool configs was rejected due to invalid YAML syntax
resource: agentmemory://observation/obs_mtf3syj7_068b04005da0
tags: ["YAML configuration syntax", "Hermes MCP profile config", "patch tool validation", "commandrun"]
timestamp: 2026-08-30T01:01:20.463855+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A patch tool attempted to modify the Hermes profile config.yaml to disable MCP tools by adding enabled: false keys. The patch was rejected because inserting enabled: false at the same indentation as YAML list items under desktop-commander.tools.exclude produced invalid block mapping syntax. The file remains unchanged.

## Facts
- Target file: /Users/davec/.hermes/profiles/default/config.yaml
- Patch attempted to add enabled: false under desktop-commander.tools.exclude and under canva
- Operation failed: YAMLError - expected block end but found '-' at lines 119-120
- Cause: exclude is a list containing items like - read_file; adding enabled: false at same indentation as list items breaks YAML block mapping
- File was NOT created or modified

## Concepts
- YAML configuration syntax
- Hermes MCP profile config
- patch tool validation

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
