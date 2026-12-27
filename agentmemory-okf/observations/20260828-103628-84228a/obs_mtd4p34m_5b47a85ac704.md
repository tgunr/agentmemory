---
type: discovery
title: No setting exists to choose gateway-switcher placement; fleet rail vs statusbar switcher history
description: Search across desktop src found no railMode/switcherPosition/gatewaySwitcher config; SSH to pro.local returned no fleet rail strings
resource: agentmemory://observation/obs_mtd4p34m_5b47a85ac704
tags: ["gateway switcher placement", "fleet profile rail", "StatusbarGatewaySwitcher", "desktop feature availability", "discovery"]
timestamp: 2026-08-28T15:50:47.058902+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The investigation confirms there is no user-facing setting to choose gateway-switcher placement (rail vs statusbar). The fleet profile rail is a recent feature (2026-08-26) while the statusbar switcher appears tied to an earlier refactor. The pro.local deployment (0.0.1) does not contain the fleet rail in its built dist, so it predates or lacks that feature.

## Facts
- Grep for railMode|fleetRail|gatewaySwitcher|switcherPosition|railStyle|sidebarGateway|leftSwitcher|placement in apps/desktop/src found only unrelated "placement" references (popover, composer popout, project/session lane placement); no gateway-switcher placement setting exists.
- Fleet profile rail landed in commit fd565c80e9 on 2026-08-26 08:39:45 -0700 ("feat(desktop): fleet profile rail — every registered gateway's agents on one strip").
- Only StatusbarGatewaySwitcher reference found in apps/desktop/src is commit c41ec9c588 ("refactor(desktop): scope gateway context to Sessions").
- SSH probe to pro.local (davec@pro.local) for "fleet-rail|profile-rail-gateway|at-rest" in apps/desktop/dist/assets/*.js returned no matches (no fleet rail in pro dist).

## Concepts
- gateway switcher placement
- fleet profile rail
- StatusbarGatewaySwitcher
- desktop feature availability

## Files
- `apps/desktop/src`

_Importance: 5 · Confidence: 1_
