---
type: FileRead
title: Read Kilo Code credits and billing FAQ
description: Documentation lines 30304-30373 from /tmp/kilo_llms.txt
resource: agentmemory://observation/obs_mudyqvxl_986eaaed48a1
tags: ["Kilo Code billing", "Codestral 2508", "Autocomplete", "BYOK", "Mistral API key", "environment switching", "credit balance", "VAT invoices", "fileread"]
timestamp: 2026-09-23T10:31:41.862550+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

Read the Kilo Code credits and billing FAQ, covering Codestral 2508 background Autocomplete requests, BYOK configuration, disabling Autocomplete, and billing implications. It also documents that credit balances are isolated by Personal or Organization environment and explains how to switch environments in the IDE and CLI.

## Facts
- Kilo Code uses Codestral 2508 by Mistral AI for Autocomplete, optimized for speed and low latency.
- Autocomplete keeps Codestral active in the background whenever the feature is enabled, even if Kilo Chat is not in use.
- Autocomplete can run without consuming Kilo credits by adding a Mistral Codestral API key via BYOK; Mistral offers a free tier for Codestral.
- Background requests can be stopped by opening Kilo Settings, navigating to the Autocomplete tab, and toggling the feature Off, which disables all ghost-text suggestions.
- Kilo credits are not shared between Personal and Organization environments, so using the wrong environment can show a low balance or warning.
- In the IDE, the environment selector dropdown switches accounts; in the CLI, run /teams and choose the environment.
- Each environment maintains its own balance and usage tracking for billing and access control.
- A VAT number can be added during the credit purchase process.
- The file has 32,738 total lines; this read was truncated at line 30373.

## Concepts
- Kilo Code billing
- Codestral 2508
- Autocomplete
- BYOK
- Mistral API key
- environment switching
- credit balance
- VAT invoices

## Files
- `/tmp/kilo_llms.txt`

_Importance: 2 · Confidence: 1_
