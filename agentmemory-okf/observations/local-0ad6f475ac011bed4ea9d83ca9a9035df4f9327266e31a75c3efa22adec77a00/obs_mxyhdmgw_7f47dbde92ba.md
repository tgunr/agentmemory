---
type: CommandRun
title: Hermes project list and profile status inspection
description: Ran hermes project list under default and develop profiles, plus hermes profile list
resource: agentmemory://observation/obs_mxyhdmgw_7f47dbde92ba
tags: ["Hermes CLI profile management", "Hermes project listing", "multiplexed gateway credential sharing", "commandrun"]
timestamp: 2026-12-22T09:07:46.304759+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

Inspected Hermes CLI project and profile state to understand current project organization and active model/gateway configuration. The output revealed project folders under default and develop profiles, and warned that the 'systems' profile duplicates the default profile's email credential, which prevents multiplexed gateway migration until resolved.

## Facts
- Command executed: HERMES_HOME=/Users/davec/.hermes hermes project list and hermes profile list with exit code 0
- Default profile projects: website, openwarp, dxf, develop, hermes
- Develop profile projects: freefall
- Active profiles listed: Paid (default), ctc, desktop, develop, documents, free, mini, systems — all running
- Profile 'systems' shares email credential with default profile, causing a multiplexed gateway warning
- Duration: 11068ms, no errors

## Concepts
- Hermes CLI profile management
- Hermes project listing
- multiplexed gateway credential sharing

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/profiles/develop`

_Importance: 4 · Confidence: 1_
