---
type: CommandRun
title: Check Hermes agent tool selection and account status
description: Executing diagnostic script to verify tool access and Nous account permissions
resource: agentmemory://observation/obs_mudtsmbj_533923ec8585
tags: ["tool selection configuration", "account entitlements", "Nous portal", "tool gateway", "commandrun"]
timestamp: 2026-09-23T08:13:04.636475+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

The diagnostic command checks the configuration of tool selection and the user's Nous portal account permissions. While the user is logged in, they lack tool gateway entitlements, and managed Nous tools are disabled.

## Facts
- read_selection(browser) is set to 'nous'
- read_selection(web) is set to 'nous'
- read_selection(image_gen) is set to 'nous'
- managed_nous_tools_enabled() returned False
- User is logged in (logged_in = True)
- User is NOT entitled to tool gateway (tool_gateway_entitled = False)

## Concepts
- tool selection configuration
- account entitlements
- Nous portal
- tool gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/nous_account.py`

_Importance: 5 · Confidence: 1_
