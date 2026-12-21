---
type: file_edit
title: Patched hermes-browser-use-key skill with browser-use troubleshooting guide
description: skill_manage patch operation applied to hermes-browser-use-key
resource: agentmemory://observation/obs_mudtz74i_ca8fd8fb8865
tags: ["browser-use API key troubleshooting", "use_gateway configuration", "CDP endpoint diagnosis", "dotenv environment loading", "X-Browser-Use-API-Key header validation", "file_edit"]
timestamp: 2026-09-23T08:18:11.537245+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A patch operation was applied to the hermes-browser-use-key skill, expanding it from a single warning line into a comprehensive troubleshooting guide for browser-use API key issues. The documentation covers gateway misconfiguration, CDP endpoint errors, correct header validation, and dotenv loading requirements. This matters because browser.use_gateway: true is a common silent failure cause that ignores valid API keys.

## Facts
- Skill "hermes-browser-use-key" was patched with 1 operation applied successfully
- Old string was a single line about not conflating agent-browser (Kernel) with browser-use
- New string adds detailed diagnosis: browser.use_gateway: true silently ignores BROWSER_USE_API_KEY and forces managed-gateway-only mode via plugins/browser/browser_use/provider.py::_get_config_or_none
- Includes diagnostic commands for ~/.hermes/config.yaml and Python verification using BrowserUseBrowserProvider._get_config_or_none
- Instructs to validate keys with -H "X-Browser-Use-API-Key: $KEY" against https://api.browser-use.com/api/v2/browsers (HTTP 200 means key is fine)
- Notes get_secret("BROWSER_USE_API_KEY") requires load_dotenv('/Users/davec/.hermes/.env') or is_available() returns False
- No restart needed for config.yaml changes; next browser_exec picks it up

## Concepts
- browser-use API key troubleshooting
- use_gateway configuration
- CDP endpoint diagnosis
- dotenv environment loading
- X-Browser-Use-API-Key header validation

## Files
- `~/.hermes/config.yaml`
- `/Users/davec/.hermes/.env`
- `plugins/browser/browser_use/provider.py`

_Importance: 5 · Confidence: 1_
