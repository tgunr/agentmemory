---
type: CommandRun
title: Browser cloud provider diagnostic failed due Nous gateway
description: Diagnosed BrowserUseBrowserProvider create_session failure in /tmp
resource: agentmemory://observation/obs_mudtolzc_358a5548121c
tags: ["browser-use provider", "Nous Tool Gateway", "cloud browser session", "Python diagnostic", "hermes tools configuration", "commandrun"]
timestamp: 2026-09-23T08:09:57.573981+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 6
confidence: 1
---
# Summary

A diagnostic attempted to create a browser-use cloud browser session and resolved the provider successfully, but session creation failed due a configuration mismatch. The browser is set to use Nous while the Nous Tool Gateway is unavailable or not entitled, so the browser tool cannot establish a cloud session until the tool/gateway configuration is changed.

## Facts
- Diagnostic script imported tools.browser_tool_cloud._get_cloud_provider with HERMES_HOME=/Users/davec/.hermes and sys.path including /Users/davec/.hermes/hermes-agent and /Users/davec/.hermes/hermes-agent/tools.
- _get_cloud_provider returned a BrowserUseBrowserProvider object from plugins.browser.browser_use.provider, with name attribute browser-use and provider_id browser-use.
- Calling create_session('test-diag') raised ValueError: browser is configured to use nous (set via hermes tools), but the Nous Tool Gateway is not available (not entitled or unreachable). Run 'hermes tools' to change it.
- The terminal pipeline reported exit_code 0 because the output was piped through head, masking the underlying command failure; re-running without the pipe is needed to confirm the real exit code.

## Concepts
- browser-use provider
- Nous Tool Gateway
- cloud browser session
- Python diagnostic
- hermes tools configuration

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py`

_Importance: 6 · Confidence: 1_
