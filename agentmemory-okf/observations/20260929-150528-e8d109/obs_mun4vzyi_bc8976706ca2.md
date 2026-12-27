---
type: CommandRun
title: Read en.ts i18n profile and fleet strings
description: Terminal sed output from the Hermes desktop English locale file
resource: agentmemory://observation/obs_mun4vzyi_bc8976706ca2
tags: ["i18n localization", "profile switching", "gateway fleet UI", "project switcher", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-29T20:33:33.639594+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A terminal command read lines 3163-3195 of the desktop app English i18n file. The output exposes translation strings and parameterized message builders for profile switching, gateway/fleet display, and project selection. This is routine localization content relevant to UI wording and translation keys.

## Facts
- Command used: sed -n '3163,3195p' /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts, with exit code 0.
- Profile i18n keys include allProfiles, showAllProfiles, switchToProfile, switchToConnection, switchConnectionFailed, manageProfiles, and connectGateway.
- switchToProfile and switchToConnection are parameterized functions that render a switch-to-name message; switchConnectionFailed renders a connect-failure message including the name.
- fleet includes allOnGateway, gateway, gatewayUnreachable, onGateway, switchTo, deleteOn, localDevice, switchDeviceTitle, switchDeviceDesc, switchDeviceConfirm, installDeviceTitle, installDeviceDesc, installDeviceConfirm, and connectExistingInstead.
- localDevice describes this device local backend installing Hermes if missing or opening a fresh session; installDeviceDesc states nothing is installed until confirmation.
- projectSwitcher includes title, allProjects, and newProject.

## Concepts
- i18n localization
- profile switching
- gateway fleet UI
- project switcher
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
