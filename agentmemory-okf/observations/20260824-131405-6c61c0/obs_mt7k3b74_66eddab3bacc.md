---
type: Observation
title: Listed running macOS applications via computer_use
description: Post-tool call enumerating installed apps on a Mac; most are installed but not running
resource: agentmemory://observation/obs_mt7k3b74_66eddab3bacc
tags: ["macOS app inventory", "computer_use list_apps", "bundle_id / launch_path mapping", "running vs installed application state", "observation"]
timestamp: 2026-08-24T18:15:07.883343+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

A computer_use list_apps call enumerated the macOS application inventory, showing six system apps actively running (Finder, Contacts, Notes, Calendar, Reminders, System Settings) and a long tail of third-party apps installed but not launched. This establishes the environment's app state for subsequent GUI automation and helps distinguish active processes from merely installed software.

## Facts
- Tool action was list_apps on computer_use, returning an app inventory with name, bundle_id, launch_path, pid, running, active, and last_used fields.
- Running apps: Finder (com.apple.finder, pid 89376), Contacts (com.apple.AddressBook, pid 88288), Notes (com.apple.Notes, pid 20765), Calendar (com.apple.iCal, pid 11597), Reminders (com.apple.reminders, pid 70170), System Settings (com.apple.systempreferences, pid 28610).
- None of the running apps currently have an active window (windows array empty for all listed).
- System apps installed and not running include QREncoder (bg.peternikolow.qrencoder), BookMacster (com.sheepsystems.BookMacster), PlanetCNCMacOS (com.planet-cnc.tngv2), CCTray (goniszewski.CCTray), Ammonite (com.soma-zone.Ammonite), Plasticity (com.electron.plasticity), Synergy (com.symless.synergy), Neo (ai.browser.Neo), DeskProto80 (com.delft-spline-systems.DeskProto80), Code Recipes (ru.obraztsov.codeSamples), Netron (com.lutzroeder.netron), and iPreview (com.findergg.iPreview).
- Most non-system apps show pid 0 and running false, indicating installed-but-not-launched; last_used dates range from 2025-06-12 to 2026-08-20, with Neo most recently used 2026-08-20T23:33:26Z.
- The response payload was truncated in the observation, so the full app list is not complete.

## Concepts
- macOS app inventory
- computer_use list_apps
- bundle_id / launch_path mapping
- running vs installed application state

## Files
- `/Applications/QREncoder.app`
- `/Applications/BookMacster.app`
- `/Applications/PlanetCNCMacOS.app`
- `/Applications/CCTray.app`
- `/Applications/Ammonite.app`
- `/Applications/Plasticity.app`
- `/Applications/Synergy.app`
- `/Applications/Neo.app`
- `/Applications/DeskProto80.app`
- `/Applications/Code Recipes.app`
- `/Applications/Netron.app`
- `/Applications/iPreview.app`

_Importance: 2 · Confidence: 1_
