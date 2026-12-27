---
type: Search
title: Search for PermissionsModel usage in app sources
description: grep for Permissions.open/allGranted and .open("Privacy_") in Swift files
resource: agentmemory://observation/obs_mxw362vp_abd2a3ee01cc
tags: ["PermissionsModel", "macOS Privacy preferences", "ScreenCapture permission", "Accessibility permission", "Microphone permission", "search"]
timestamp: 2026-12-20T16:54:27.349811+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A grep across app/Sources for PermissionsModel.open and allGranted returned only three call sites in SettingsView.swift, each opening a specific macOS Privacy preference pane (ScreenCapture, Accessibility, Microphone). No usages of allGranted were found, suggesting permission aggregation may be handled elsewhere or not yet implemented.

## Facts
- 3 matches found, all in app/Sources/FreefallApp/SettingsView.swift
- Line 279: PermissionsModel.open("Privacy_ScreenCapture")
- Line 282: PermissionsModel.open("Privacy_Accessibility")
- Line 292: PermissionsModel.open("Privacy_Microphone") (inside Task { await mic.resolve { ... } })
- No matches found for .allGranted anywhere in app/Sources

## Concepts
- PermissionsModel
- macOS Privacy preferences
- ScreenCapture permission
- Accessibility permission
- Microphone permission

## Files
- `app/Sources/FreefallApp/SettingsView.swift`

_Importance: 3 · Confidence: 1_
