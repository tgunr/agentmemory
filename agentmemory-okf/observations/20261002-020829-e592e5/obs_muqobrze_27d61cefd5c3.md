---
type: CommandRun
title: Deleted three Hermes profiles and listed remaining profiles
description: Ran hermes profile delete for personal, shop, ranch; then hermes profile list
resource: agentmemory://observation/obs_muqobrze_27d61cefd5c3
tags: ["hermes profile management", "profile deletion", "credential sharing multiplexed gateway", "commandrun"]
timestamp: 2026-10-02T08:01:01.031998+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Deleted three unused Hermes profiles (personal, shop, ranch) and confirmed the remaining seven profiles via hermes profile list. The output warns that four remaining profiles share email credentials with the default profile, which blocks multiplexed gateway migration until each gets its own bot or the token is removed.

## Facts
- Deleted profile 'personal' from /Users/davec/.hermes/profiles/personal
- Deleted profile 'shop' from /Users/davec/.hermes/profiles/shop
- Deleted profile 'ranch' from /Users/davec/.hermes/profiles/ranch
- Seven profiles remain: default, ai, cc, designer, ollama, systems, worker
- Profiles ai, cc, ollama, systems share email credentials with default, triggering multiplex gateway warnings
- Exit code 0, no errors

## Concepts
- hermes profile management
- profile deletion
- credential sharing multiplexed gateway

## Files
- `/Users/davec/.hermes/profiles/personal`
- `/Users/davec/.hermes/profiles/shop`
- `/Users/davec/.hermes/profiles/ranch`

_Importance: 4 · Confidence: 1_
