---
type: CommandRun
title: browser_exec failed: unregistered 'browser-use' plugin
description: Hermes tools browser misconfiguration blocks Kilo pricing fetch
resource: agentmemory://observation/obs_mt2zedm9_ae39578c1b7a
tags: ["browser plugin configuration", "hermes tools", "browser-use", "tool execution error", "commandrun"]
timestamp: 2026-08-21T13:24:47.598454+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

The browser_exec tool attempted to execute Python code to fetch the Kilo AI pricing page via curl, but failed before any network request. The Hermes tools browser is configured to use a 'browser-use' plugin that is not registered, causing the entire execution to error out. This is a configuration issue rather than a code issue.

## Facts
- Tool browser_exec raised a ValueError during post_tool_call hook
- Error: browser configured to use 'browser-use' but no registered browser plugin has that name
- Suggested fix: run 'hermes tools' to change config or fix config key spelling
- Attempted code tried to curl https://kilo.ai/pricing and grep pricing-related terms

## Concepts
- browser plugin configuration
- hermes tools
- browser-use
- tool execution error

_Importance: 5 · Confidence: 1_
