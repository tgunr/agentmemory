---
type: FileRead
title: PopClip Extensions skill documentation read
description: read_file on SKILL.md for apple/popclip-extensions
resource: agentmemory://observation/obs_mxyjxd8m_378016535f2f
tags: ["PopClip extensions", "Config.plist", "XML escaping", "minimal environment PATH", "plutil -lint", "fileread"]
timestamp: 2026-12-22T10:19:06.694871+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

The agent read the PopClip Extensions skill SKILL.md, which documents creating snippet extensions that run shell scripts against selected text and display stdout. Critical details include XML-escaping `&`/`<`/`>` in plist script bodies and resolving the Hermes binary from absolute paths because PopClip runs with a stripped environment.

## Facts
- Tool read_file read /home/davec/hermes/skills/apple/popclip-extensions/SKILL.md (task_id api-60cb742706742e28, duration 455ms)
- Documentation covers building PopClip snippet extensions that shell out to a CLI (Hermes Agent) via Config.plist
- XML gotcha: `&`, `<`, `>` characters in Shell Script values break plist parsing unless escaped or avoided; plutil -lint reports unknown ampersand-escape sequence
- PopClip provides minimal `$PATH`; hermes binary must be resolved from known absolute paths before invocation
- Verification: `plutil -lint "$PLIST"` must print OK; simulate by exporting `POPCLIP_TEXT` and running the script body

## Concepts
- PopClip extensions
- Config.plist
- XML escaping
- minimal environment PATH
- plutil -lint

## Files
- `/home/davec/hermes/skills/apple/popclip-extensions/SKILL.md`

_Importance: 4 · Confidence: 1_
