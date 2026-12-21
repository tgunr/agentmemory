---
type: CommandRun
title: Inspected Hermes profile configs for gateway and Telegram settings
description: Grepped ~/.hermes/profiles/*/config.yaml for telegram, gateway, and profile_route keys.
resource: agentmemory://observation/obs_mucx6p0w_29d4d055c401
tags: ["Hermes profiles", "Telegram gateway configuration", "gateway dispatch", "config.yaml", "commandrun"]
timestamp: 2026-09-22T17:00:13.995402+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

A diagnostic grep across five Hermes profile configs found shared gateway timeouts and multiple Telegram sections, with ranch and systems pointing to the Kilo gateway API. Most profiles disable gateway use except systems, which has gateway enabled in two places. This helps clarify which profiles route through the gateway and dispatch messages inside it.

## Facts
- Command looped over profiles ai, cc, ollama, ranch, shop, and systems and grepped each config.yaml for telegram, gateway, and profile_route.
- No profile_route matches were reported in any profile.
- The ai profile only matched line 108 with use_gateway: false; it showed no gateway_timeout, dispatch_in_gateway, or telegram matches in the grep output.
- Profiles cc, ollama, ranch, shop, and systems all include gateway_timeout: 1800, gateway_timeout_warning: 900, gateway_notify_interval: 180, and gateway_auto_continue_freshness: 3600.
- ranch and systems set base_url: https://api.kilo.ai/api/gateway (ranch line 5, systems line 4).
- use_gateway is false in ai, cc, ollama, ranch, and shop at multiple locations, while systems has use_gateway: true at lines 198 and 1123 and false at lines 217 and 461.
- dispatch_in_gateway: true appears in cc line 781, ollama line 702, ranch line 696, shop line 227, and systems line 255; ai has no match.
- Each profiled config contains multiple telegram sections: cc lines 373, 552, 866, 1061; ollama lines 359, 534, 787, 969; ranch lines 364, 538, 779, 975; shop lines 376, 557, 796, 992; systems lines 402, 578, 820, 1024.

## Concepts
- Hermes profiles
- Telegram gateway configuration
- gateway dispatch
- config.yaml

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
