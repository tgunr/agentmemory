---
type: CommandRun
title: SSH config and feed check on pve.local
description: Verified Hermes status_bar config, kilo usage feed, and gateway server.py on remote host
resource: agentmemory://observation/obs_mu9qfwne_8618adfc2f3a
tags: ["Hermes status_bar configuration", "kilo usage feed", "Nous (French for "We")", "tui_gateway server.py", "commandrun"]
timestamp: 2026-09-20T11:28:07.943227+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 4
confidence: 1
---
# Summary

Ran an SSH command against pve.local to inspect Hermes configuration and usage feed state. The status_bar config includes provider_usage, the kilo usage feed exists with French-language output ("Nous · 32.3k in / 10.4k out"), and the gateway server.py does not define _provider_usage_fields or _PROVIDER_USAGE_FEED.

## Facts
- SSH to pve.local succeeded with exit code 0
- ~/.hermes/config.yaml contains status_bar section with provider_usage field
- ~/.hermes/scripts/kilo_usage_status.txt contains "Nous · 32.3k in / 10.4k out"
- ~/.hermes/hermes-agent/tui_gateway/server.py has no matches for _provider_usage_fields or _PROVIDER_USAGE_FEED

## Concepts
- Hermes status_bar configuration
- kilo usage feed
- Nous (French for "We")
- tui_gateway server.py

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/scripts/kilo_usage_status.txt`
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
