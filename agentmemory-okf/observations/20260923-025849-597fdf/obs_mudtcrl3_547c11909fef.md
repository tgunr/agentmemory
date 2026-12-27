---
type: CommandRun
title: curl fetch of jailroster.mctx.org returned HTTP 522
description: POST_TOOL_CALL hook, terminal tool, auto-approved after HIGH security flag
resource: agentmemory://observation/obs_mudtcrl3_547c11909fef
tags: ["HTTP 522 error", "plain HTTP security risk", "curl web scraping", "commandrun"]
timestamp: 2026-09-23T08:00:44.963111+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

An attempt to download the McLennan County jail roster page over plain HTTP failed with HTTP 522 and only 16 bytes received, indicating a connection or origin timeout rather than valid HTML. The security scanner flagged the unencrypted URL as HIGH risk, but the command was auto-approved. No page title or form elements were extracted.

## Facts
- Target URL: http://jailroster.mctx.org/ (plain HTTP, no TLS)
- curl flags: -sL -m 25, user-agent 'Mozilla/5.0 Chrome/126', output to /tmp/mctx_jail.html
- HTTP response: 522, size 16 bytes (no usable HTML content)
- grep for form/input/iframe/a/title tags produced no matches; title field empty
- Security scan flagged as HIGH: unencrypted HTTP URL in execution context
- Command was auto-approved by smart approval; exit code 0, no error

## Concepts
- HTTP 522 error
- plain HTTP security risk
- curl web scraping

## Files
- `/tmp/mctx_jail.html`

_Importance: 4 · Confidence: 1_
