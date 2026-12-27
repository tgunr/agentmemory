---
type: Error
title: Browser automation failed - no CDP endpoint
description: TDCJ offender search attempt using BrowserUseBrowserProvider
resource: agentmemory://observation/obs_mudtb4fv_a021caa81242
tags: ["Browser automation", "CDP endpoint", "BrowserUseBrowserProvider", "TDCJ offender search", "error"]
timestamp: 2026-09-23T07:59:28.312272+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

An automated browser script intended to search the Texas Department of Criminal Justice offender database for James West failed at startup. The BrowserUseBrowserProvider did not return a CDP endpoint, so Browser Use mode could not control the cloud browser, and the system advised switching to built-in browser tools.

## Facts
- Tool: browser_exec attempted to search TDCJ offender database for James West (male)
- Target URL: https://offender.tdcj.texas.gov/OffenderSearch/start.jsp
- Error: Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint
- Browser Use mode cannot drive the cloud browser; system advises switching to built-in browser tools

## Concepts
- Browser automation
- CDP endpoint
- BrowserUseBrowserProvider
- TDCJ offender search

_Importance: 4 · Confidence: 1_
