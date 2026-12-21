---
type: CommandRun
title: Set Hermes browser.use_gateway to false
description: Config update in /Users/davec/.hermes/config.yaml with verification greps
resource: agentmemory://observation/obs_mudtvlg1_a9a33d444525
tags: ["Hermes configuration", "browser.use_gateway", "YAML config validation", "commandrun"]
timestamp: 2026-09-23T08:15:23.470468+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

The command attempted to disable the browser gateway through Hermes configuration. It reported success but warned that the key is unrecognized and may not be read; verification did not show use_gateway under the browser section, so the change may not have applied as intended.

## Facts
- Ran hermes config set browser.use_gateway false from /Users/davec/.hermes.
- Hermes reported: ✓ Set browser.use_gateway = False in /Users/davec/.hermes/config.yaml.
- Warning: 'browser.use_gateway' is not a recognized config key; it was saved anyway, but Hermes may not read it; --force was suggested to skip the notice.
- Verification under browser: showed lines 242-245 as browser:, inactivity_timeout: 120, command_timeout: 30, record_sessions: false, with no browser.use_gateway entry in that block.
- Grep for use_gateway found lines 241 (true), 260 (false), 497-498 (true), 513-515 (true), and 1203 (true).
- Command exited with code 0.

## Concepts
- Hermes configuration
- browser.use_gateway
- YAML config validation

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
