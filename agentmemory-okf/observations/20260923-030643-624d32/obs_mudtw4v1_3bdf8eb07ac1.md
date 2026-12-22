---
type: CommandRun
title: Verified BrowserUseBrowserProvider configuration and availability
description: Ran Python snippet to inspect provider config after loading Hermes dotenv
resource: agentmemory://observation/obs_mudtw4v1_3bdf8eb07ac1
tags: ["BrowserUseBrowserProvider", "browser automation provider configuration", "dotenv environment loading", "commandrun"]
timestamp: 2026-09-23T08:15:48.634048+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

A diagnostic Python command confirmed that the BrowserUseBrowserProvider is available and properly configured with an API key and base URL pointing to the Browser-Use cloud API, while managed mode remains disabled. This verifies the browser automation provider integration is operational in the Hermes agent environment.

## Facts
- BrowserUseBrowserProvider.is_available() returned True
- managed_mode is False
- base_url is https://api.browser-use.com/api/v3
- api_key is present in configuration
- Dotenv loaded from /Users/davec/.hermes/.env
- Command executed in /Users/davec/.hermes/hermes-agent using .venv Python

## Concepts
- BrowserUseBrowserProvider
- browser automation provider configuration
- dotenv environment loading

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`
- `/Users/davec/.hermes/.env`

_Importance: 3 · Confidence: 1_
