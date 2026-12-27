---
type: file_edit
title: Patched mcp-troubleshooting SKILL.md with profile-targeting reference
description: Skill documentation patch via skill_manage
resource: agentmemory://observation/obs_mtf4qzmd_0c254bb70777
tags: ["MCP troubleshooting", "skill documentation", "config profile targeting", "TUI banner diagnostic", "file_edit"]
timestamp: 2026-08-30T01:27:48.178196+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A skill-manage patch updated the mcp-troubleshooting SKILL.md by adding a cross-reference to a profile-targeting troubleshooting doc. This preserves the prior TUI banner diagnostic while adding guidance relevant to MCP config profile handling and enabled flag edits.

## Facts
- skill_manage action patch on skill 'mcp-troubleshooting' returned success true with message: Patched SKILL.md in skill 'mcp-troubleshooting' (1 replacement).
- The patch appended a reference to references/mcp-config-profile-targeting.md after the existing reference to references/tui-zero-connected-vs-green-test.md.
- The new reference covers the active-profile config path, keyless-servers-default-to-ON behavior, and the nonexistent hermes mcp reload gotcha; it is relevant to /classify accept and enabled:-flag edits.
- The existing TUI diagnostic note about banner 0 but hermes mcp test green was retained.

## Concepts
- MCP troubleshooting
- skill documentation
- config profile targeting
- TUI banner diagnostic

## Files
- `references/mcp-config-profile-targeting.md`
- `references/tui-zero-connected-vs-green-test.md`

_Importance: 4 · Confidence: 1_
