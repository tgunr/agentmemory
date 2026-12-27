---
type: Error
title: Browser exec failed: no CDP endpoint from BrowserUseBrowserProvider
description: Attempted to open Claude export URL in cloud browser
resource: agentmemory://observation/obs_mti5ek6c_6c77c28375e3
tags: ["browser automation", "CDP endpoint", "Cloudflare challenge", "error"]
timestamp: 2026-09-01T04:09:26.433032+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

The browser_exec call failed because the cloud browser provider (BrowserUseBrowserProvider) did not return a CDP endpoint, preventing Browser Use mode from driving the browser. The attempted operation was fetching a Claude export download URL. The recommended fix is to switch to built-in browser tools instead.

## Facts
- Tool browser_exec failed with error: Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint, so Browser Use mode cannot drive it
- Suggested remediation: switch to built-in browser tools for this provider
- Attempted to open URL https://claude.ai/export/abff1189-619a-44e1-85dc-40353df7068f/download/71859e970485a4597f77ce11c9f02518 in new tab
- Code included 12-second sleep to let Cloudflare challenge run and intended to print page_info and document.title

## Concepts
- browser automation
- CDP endpoint
- Cloudflare challenge

_Importance: 4 · Confidence: 1_
