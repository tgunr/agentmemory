---
type: CommandRun
title: PopClip extensions skill docs reviewed
description: execute_code listed active and archived skill dirs and printed SKILL.md header
resource: agentmemory://observation/obs_mxyjy7yg_92ab9363a60e
tags: ["PopClip extensions", "Config.plist", "shell script automation", "XML escaping", "minimal environment PATH", "plutil verification", "commandrun"]
timestamp: 2026-12-22T10:19:46.504587+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

A code execution command inspected the active and archived popclip-extensions Hermes skills and printed the top of SKILL.md. The documentation covers creating snippet extensions via Config.plist, XML escaping pitfalls for shell script bodies, minimal environment PATH handling, and plutil verification. This establishes the pattern for Hermes-agent-driven PopClip automation on macOS.

## Facts
- Tool execute_code ran a Python snippet using hermes_tools.terminal to ls two popclip-extensions directories and head SKILL.md
- Active skill at /home/davec/hermes/skills/apple/popclip-extensions; archived copy at /home/davec/.hermes/skills/.archive/popclip-extensions
- SKILL.md is 3749 bytes in both locations; documents building PopClip snippet extensions that shell out to a CLI like Hermes Agent
- Config.plist lives at ~/Library/Application Support/PopClip/Extensions/@<id>.popclipext/Config.plist and uses a plist dict with Actions array
- Selected text arrives via $POPCLIP_TEXT; stdout is shown by PopClip; exit code must be 0
- Gotcha: unescaped ampersands and angle brackets in Shell Script XML text break plutil -lint; use || short-circuits or escape as XML entities
- Gotcha: PopClip runs with minimal PATH; resolve binary paths explicitly instead of relying on command -v
- Verification: plutil -lint "$PLIST" must print OK; simulate with POPCLIP_TEXT

## Concepts
- PopClip extensions
- Config.plist
- shell script automation
- XML escaping
- minimal environment PATH
- plutil verification

## Files
- `/home/davec/hermes/skills/apple/popclip-extensions/SKILL.md`
- `/home/davec/.hermes/skills/.archive/popclip-extensions/SKILL.md`
- `~/Library/Application Support/PopClip/Extensions/@<id>.popclipext/Config.plist`

_Importance: 4 · Confidence: 1_
