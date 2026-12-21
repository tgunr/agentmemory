---
type: CommandRun
title: Scrolled BoltAI Providers settings showing Kilo provider config
description: computer_use scroll down 50 in BoltAI "Providers" window captured accessibility tree
resource: agentmemory://observation/obs_mwjizucz_298e79129eaf
tags: ["BoltAI", "provider configuration", "accessibility tree", "local LLM endpoint", "Kilo provider", "settings UI", "computer_use scroll", "commandrun"]
timestamp: 2026-11-16T17:16:47.561559+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 3
confidence: 1
---
# Summary

The agent scrolled down inside BoltAI's Providers settings window and captured the accessibility tree. The view reveals a "Kilo" provider configured against a local server at http://127.0.0.1:8931/v1 with model kilo-auto/efficient, streaming option, and Verify/Skip-Verification save actions; the API key field contains a JWT that must not be stored. This documents the current provider wiring the app will use.

## Facts
- Window: BoltAI settings, title "Providers", 800x580, capture mode "som"
- Toolbar buttons: General, Providers, Appearance, Commands, Assistants, Prompts
- Left sidebar is an AXOutline with ~10 AXRow provider entries plus Add (AXMenuButton), Remove, and Options controls
- Provider detail tabs: General and Models radio buttons
- Configured provider name field: "Kilo"
- Base URL field: http://127.0.0.1:8931/v1 (local endpoint)
- API key field is populated with a JWT credential (redacted)
- Default model field: kilo-auto/efficient
- Buttons available: "Load Models", "Verify and Save", "Save (Skip Verification)"
- Checkbox "Stream Responses?" present
- After scrolling, several form fields have negative y bounds, indicating they scrolled above the visible viewport

## Concepts
- BoltAI
- provider configuration
- accessibility tree
- local LLM endpoint
- Kilo provider
- settings UI
- computer_use scroll

_Importance: 3 · Confidence: 1_
