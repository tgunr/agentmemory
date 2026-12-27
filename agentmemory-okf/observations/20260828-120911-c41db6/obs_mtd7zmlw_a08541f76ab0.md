---
type: discovery
title: Deployed app.asar contains mount marker; ConnectionSwitcher identifier not found by name
description: Diagnostic comparing source sidebar against deployed Hermes.app asar bundle
resource: agentmemory://observation/obs_mtd7zmlw_a08541f76ab0
tags: ["asar bundle inspection", "deployed vs source verification", "minified bundle identifiers", "ConnectionSwitcher", "discovery"]
timestamp: 2026-08-28T17:22:57.713578+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Compared the desktop source against the deployed Hermes.app asar to verify whether a recently added ConnectionSwitcher mount actually shipped. The mount marker string survived into the deployed JS bundle, confirming the new code is present in the running app, while the component name itself is gone (expected after minification). The chip styling class also shipped in both CSS and JS.

## Facts
- Source file src/app/chat/sidebar/index.tsx imports ConnectionSwitcher from './connection-switcher' at line 154
- Source mounts ConnectionSwitcher at line 1485 inside wrapper div 'flex px-0.5 pb-1.5 pt-0.5' at line 1483
- Extracted /Applications/Hermes.app/Contents/Resources/app.asar to temp dir successfully
- Mount marker string 'pb-1.5 pt-0.5' found in deployed bundle dist/assets/index-DyrQPU4l.js
- grep for 'ConnectionSwitcher' across extracted asar returned no matches (likely minified/bundled under different identifier)
- 'ui-control-surface-background' chip class present in both deployed CSS (index-CDpVJ8kA.css) and JS (index-DyrQPU4l.js)

## Concepts
- asar bundle inspection
- deployed vs source verification
- minified bundle identifiers
- ConnectionSwitcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
