---
type: CommandRun
title: HTTP probe to Odyssey county portal returns 302 redirect
description: curl to https://odyssey.mctx.org/County/default.aspx with custom User-Agent
resource: agentmemory://observation/obs_mudtkm6d_20d719e97194
tags: ["HTTP 302 redirect", "curl web probing", "Odyssey case management system", "commandrun"]
timestamp: 2026-09-23T08:06:51.186014+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A curl request to the Odyssey county portal returned a 302 redirect with only 182 bytes, so no HTML body was saved to odyssey.html. The follow-up grep searches for page title and script/search src attributes could not run because the output file did not exist.

## Facts
- Target URL: https://odyssey.mctx.org/County/default.aspx
- HTTP response: 302 redirect, 182 bytes downloaded
- Output file odyssey.html was not created; subsequent grep commands failed with "No such file or directory"
- User-Agent set to Mozilla/5.0 Chrome/126
- Terminal exit code was 0 despite grep failures

## Concepts
- HTTP 302 redirect
- curl web probing
- Odyssey case management system

## Files
- `/tmp/odyssey.html`

_Importance: 4 · Confidence: 1_
