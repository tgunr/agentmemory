---
type: CommandRun
title: Browser automation hits Human Verification CAPTCHA on TylerTech portal
description: Post-tool call browser_exec navigating to portal-txpotter dashboard
resource: agentmemory://observation/obs_mudy0sdl_c2c32fb15ce7
tags: ["browser automation", "CAPTCHA / Human Verification", "TylerTech portal", "verificación humana", "commandrun"]
timestamp: 2026-09-23T10:11:24.198826+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

The browser automation attempted to load the TylerTech portal dashboard but was blocked by a Human Verification CAPTCHA page. The session state was re-checked so the user can take over and complete the CAPTCHA interactively. This is a blocker for unattended automation on this portal.

## Facts
- Navigated to https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/29
- Page title returned: "🐴 Human Verification"
- Page body text shows CAPTCHA challenge: "Let's confirm you are human / Complete the security check before continuing"
- Command succeeded (exit_code 0, success true)
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf

## Concepts
- browser automation
- CAPTCHA / Human Verification
- TylerTech portal
- verificación humana

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf`

_Importance: 5 · Confidence: 1_
