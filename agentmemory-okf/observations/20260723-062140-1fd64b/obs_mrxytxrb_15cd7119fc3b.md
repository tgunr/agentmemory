---
type: Error
title: skill_manage write_file rejected missing file_content parameter
description: hermes-service-debugging skill attempted to write viewer proxy documentation
resource: agentmemory://observation/obs_mrxytxrb_15cd7119fc3b
tags: ["skill_manage parameter mismatch", "write_file", "viewer proxy double prefix", "/agentmemory routing", "error"]
timestamp: 2026-07-23T20:30:20.705245+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A write_file operation via skill_manage failed because the input used "content" as the parameter name while the tool expected "file_content". The intended document described a double-prefix bug in the viewer proxy where /agentmemory gets prepended twice, causing 404 errors on the dashboard.

## Facts
- skill_manage action write_file was called with parameter "content"
- Tool returned error: "file_content is required for 'write_file'."
- Target file path: references/viewer-proxy-double-prefix.md
- Skill name: hermes-service-debugging
- Intended content documented viewer/proxy /agentmemory double-prefix pitfall causing 404s

## Concepts
- skill_manage parameter mismatch
- write_file
- viewer proxy double prefix
- /agentmemory routing

## Files
- `references/viewer-proxy-double-prefix.md`

_Importance: 3 · Confidence: 1_
