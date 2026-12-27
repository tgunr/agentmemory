---
type: CommandRun
title: Force-open basic-memory vault via Obsidian URI and list front windows
description: macOS terminal command using obsidian:// URI plus osascript to identify which vault is active
resource: agentmemory://observation/obs_mtg1r0d4_f9a77c905b17
tags: ["Obsidian URI scheme", "osascript window enumeration", "vault switching", "macOS scripting", "commandrun"]
timestamp: 2026-08-30T16:51:36.467439+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A macOS command tried to force-open the basic-memory vault through an Obsidian URI, then read front window titles to confirm which vault was active. The output shows the basic-memory vault open as the "Sentry" window alongside other vaults, confirming the URI launch worked. This matters because it verifies vault identification and Obsidian URI behavior for subsequent automation.

## Facts
- Command opened the vault at /Users/davec/basic-memory using an obsidian://open?path=... URI with URL encoding applied by python3 urllib.parse.quote.
- Front window names were read via osascript querying the Obsidian application, falling back to System Events if that failed.
- Observed window titles included "Sentry - basic-memory - Obsidian v1.9.12", "Index of bbctrl-2.0 - Main - Obsidian v1.9.12", and "Start Here - Obsidian Sandbox - Obsidian v1.9.12".
- Obsidian version reported was v1.9.12 across windows; command exit code was 0.
- The command was flagged by the command parser limit or malformed executable payload and auto-approved by smart approval.

## Concepts
- Obsidian URI scheme
- osascript window enumeration
- vault switching
- macOS scripting

## Files
- `/Users/davec/basic-memory`

_Importance: 3 · Confidence: 1_
