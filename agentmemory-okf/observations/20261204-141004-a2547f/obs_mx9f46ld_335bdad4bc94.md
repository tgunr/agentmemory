---
type: discovery
title: Loaded web-perf skill for Chrome DevTools performance auditing
description: Skill document retrieved via skill_view, defining web performance audit workflow and MCP requirements
resource: agentmemory://observation/obs_mx9f46ld_335bdad4bc94
tags: ["Core Web Vitals", "Chrome DevTools MCP", "web performance audit", "LCP INP CLS", "render-blocking resources", "Lighthouse scoring", "discovery"]
timestamp: 2026-12-04T20:10:12.193237+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 2
confidence: 1
---
# Summary

The agent loaded the web-perf skill definition to learn how to audit page performance with Chrome DevTools MCP. The document defines the tool requirements, metric thresholds to verify from current docs, and a five-phase audit checklist. This matters because it establishes the operating procedure and prerequisite MCP configuration before any real performance analysis is performed.

## Facts
- Skill name is web-perf and it analyzes web performance using Chrome DevTools MCP, measuring Core Web Vitals LCP, INP, and CLS plus supplementary FCP, TBT, and Speed Index.
- It identifies render-blocking resources, network dependency chains, layout shifts, caching issues, and accessibility gaps.
- The skill requires verifying MCP tools first by calling navigate_page or performance_start_trace; if unavailable, it instructs stopping and asking the user to add a chrome-devtools MCP server configured with npx -y chrome-devtools-mcp@latest.
- Recommended retrieval sources are web.dev/articles/vitals for Core Web Vitals thresholds, developer.chrome.com DevTools performance docs for tooling APIs, and the Lighthouse performance scoring page for score weights and thresholds.
- Audit workflow has five phases: performance trace, Core Web Vitals analysis including CLS culprits, network analysis, accessibility snapshot, and codebase analysis (skipped for third-party sites).
- Guidelines include verifying claims before stating them, quantifying estimated savings, skipping zero-impact changes, being specific with measurements, and prioritizing ruthlessly since strong metrics like 200ms LCP and 0 CLS are already excellent.

## Concepts
- Core Web Vitals
- Chrome DevTools MCP
- web performance audit
- LCP INP CLS
- render-blocking resources
- Lighthouse scoring

_Importance: 2 · Confidence: 1_
