---
type: CommandRun
title: Inspected Freefall app installation and support files
description: macOS terminal command listing app data and LaunchServices registrations
resource: agentmemory://observation/obs_mxw2mr7q_815a5e7c9906
tags: ["macOS LaunchServices lsregister", "CFBundleIdentifier", "Application Support directory", "Freefall app", "commandrun"]
timestamp: 2026-12-20T16:39:25.766832+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Freefall application's macOS installation, listing its Application Support directory contents, checking for running processes, and dumping LaunchServices registrations. Multiple app bundle locations were registered under identifiers ai.freefall.app and ai.freefall.fixture, including the installed /Applications copy and several build artifacts. No Freefall process was active at the time.

## Facts
- Command ran in ~/Library/Application Support/Freefall/ with duration 9055ms and exit code 0
- Support directory contains: brain.json, history.json, models/, readiness.json, signing-keychain.pass
- pgrep showed no Freefall process currently running
- lsregister found Freefall.app registrations at /Applications/Freefall.app, build/Freefall.app, build/FixtureApp.app, build/Freefall-previous-installed.app, and temp update folders
- Bundle identifiers observed: ai.freefall.app and ai.freefall.fixture

## Concepts
- macOS LaunchServices lsregister
- CFBundleIdentifier
- Application Support directory
- Freefall app

## Files
- `$HOME/Library/Application Support/Freefall/brain.json`
- `$HOME/Library/Application Support/Freefall/history.json`
- `$HOME/Library/Application Support/Freefall/readiness.json`
- `$HOME/Library/Application Support/Freefall/signing-keychain.pass`
- `/Applications/Freefall.app`

_Importance: 5 · Confidence: 1_
