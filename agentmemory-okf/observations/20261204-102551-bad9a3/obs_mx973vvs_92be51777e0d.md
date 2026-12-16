---
type: discovery
title: Skill Discovery: web-perf
description: Retrieved capabilities for web performance auditing
resource: agentmemory://observation/obs_mx973vvs_92be51777e0d
tags: ["web performance", "Core Web Vitals", "Chrome DevTools MCP", "LCP (Largest Contentful Paint)", "INP (Interaction to Next Paint)", "CLS (Cumulative Layout Shift)", "discovery"]
timestamp: 2026-12-04T16:26:01.384094+00:00
source: agentmemory
session_id: 20261204_102551_bad9a3
importance: 3
confidence: 1
---
# Summary

The agent discovered the 'web-perf' skill, which provides a structured workflow for auditing web performance. This skill enables deep analysis of Core Web Vitals and network dependencies using Chrome DevTools via MCP.

## Facts
- Skill name is 'web-perf'
- Uses Chrome DevTools MCP to measure Core Web Vitals (LCP, INP, CLS) and supplementary metrics
- Requires 'chrome-devtools' MCP server to be configured with npx chrome-devtools-mcp@latest
- Key tools include navigate_page, performance_start_trace, performance_analyze_insight, and list_network_requests

## Concepts
- web performance
- Core Web Vitals
- Chrome DevTools MCP
- LCP (Largest Contentful Paint)
- INP (Interaction to Next Paint)
- CLS (Cumulative Layout Shift)

_Importance: 3 · Confidence: 1_
