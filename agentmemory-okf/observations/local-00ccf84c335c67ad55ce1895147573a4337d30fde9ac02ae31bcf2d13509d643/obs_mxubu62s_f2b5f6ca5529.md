---
type: CommandRun
title: Read PopClip extension configuration documentation
description: browser_exec fetched https://www.popclip.app/dev/config.md
resource: agentmemory://observation/obs_mxubu62s_f2b5f6ca5529
tags: ["PopClip extension config", "YAML config format", "localized strings", "commandrun"]
timestamp: 2026-12-19T11:21:35.812285+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 3
confidence: 1
---
# Summary

The agent executed JavaScript in a browser to load and extract the PopClip extension config documentation page. The output describes how extension configuration dictionaries are structured, the three supported serialization formats (YAML recommended), an example Config.yaml, and rules for localizable string fields and language codes. This matters for understanding how to author PopClip extensions if the agent proceeds to build one.

## Facts
- Tool: browser_exec, task_id: 65faddde-c639-45ec-8816-c5a69be9b8b0, duration_ms: 2020, status: ok
- PopClip extensions are defined by a configuration dictionary via snippet or package, with identical underlying structure
- Three config formats supported: YAML (recommended), JSON, and plist
- Example Config.yaml fields: identifier, popclipVersion, name, icon, app (name/link/checkInstalled/bundleIdentifiers), serviceName, captureHtml, description
- Localized strings can be a plain string or a dictionary mapping language codes to strings, with fallback to 'en'
- Supported language codes include en, en-gb, da, de (list truncated in output)

## Concepts
- PopClip extension config
- YAML config format
- localized strings

## Files
- `https://www.popclip.app/dev/config.md`

_Importance: 3 · Confidence: 1_
