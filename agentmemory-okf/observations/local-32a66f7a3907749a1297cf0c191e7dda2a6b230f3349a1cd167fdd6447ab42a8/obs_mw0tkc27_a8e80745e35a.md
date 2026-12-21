---
type: CommandRun
title: eBay page returned server error during browser automation
description: browser_exec JS call to read document.body.innerText
resource: agentmemory://observation/obs_mw0tkc27_a8e80745e35a
tags: ["browser automation", "eBay scraping", "server error handling", "automatización de navegador", "raspado de eBay", "commandrun"]
timestamp: 2026-11-03T15:05:02.476163+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 4
confidence: 1
---
# Summary

A browser automation script attempted to read eBay page content via JavaScript, but eBay returned a generic server error page instead of the expected content. This indicates the scraping target is currently blocked or unavailable, which matters because any downstream logic depending on eBay data will fail. The command itself executed successfully; the failure is at the application/website level.

## Facts
- Tool: browser_exec with code "result = js('document.body.innerText'); print(result[:500])"
- Output: eBay error page showing "SORRY - Something went wrong on our end" with error ID "0.b025c017.1793718295.bd0ebefb"
- Copyright notice: "Copyright © 1995-2026 eBay Inc. All Rights Reserved."
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_35b106a3bf6a4bc9bcb72142782784a2
- Command succeeded (exit_code 0) but target page content is an error page, not expected eBay data

## Concepts
- browser automation
- eBay scraping
- server error handling
- automatización de navegador
- raspado de eBay

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_35b106a3bf6a4bc9bcb72142782784a2`

_Importance: 4 · Confidence: 1_
