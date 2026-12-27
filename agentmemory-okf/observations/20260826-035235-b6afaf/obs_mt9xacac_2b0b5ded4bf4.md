---
type: CommandRun
title: Diagnose /model provider listing failed on load_config args
description: Python probe of authenticated providers in the ollama Hermes profile
resource: agentmemory://observation/obs_mt9xacac_2b0b5ded4bf4
tags: ["Hermes CLI", "model switching", "authenticated providers", "Python TypeError", "config loading API mismatch", "ollama profile", "commandrun"]
timestamp: 2026-08-26T10:00:03.249593+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A diagnostic script tried to enumerate authenticated providers for the ollama Hermes profile, but it failed before printing results because load_config was called with a positional config path even though the function accepts no positional arguments. The immediate blocker is the config-loading API signature mismatch; the zero exit status means exit-code checks alone would not reveal the failure.

## Facts
- Command ran in /Users/davec and used a Python heredoc to simulate a /model provider lookup.
- It inserted /Users/davec/.hermes/hermes-agent into sys.path, imported list_authenticated_providers from hermes_cli.model_switch, and imported load_config from hermes_cli.config.
- The intended target was /Users/davec/.hermes/profiles/ollama/config.yaml, with provider and model counts printed.
- Execution stopped with TypeError: load_config() takes 0 positional arguments but 1 was given at line 7, so the profile config was not loaded and no provider/model output was produced.
- The shell reported exit_code 0 despite the Python traceback.

## Concepts
- Hermes CLI
- model switching
- authenticated providers
- Python TypeError
- config loading API mismatch
- ollama profile

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
