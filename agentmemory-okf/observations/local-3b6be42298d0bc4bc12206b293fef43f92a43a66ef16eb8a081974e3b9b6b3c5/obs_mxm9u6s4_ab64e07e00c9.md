---
type: CommandRun
title: Searched SKILL.md for troubleshooting patterns
description: Post-tool-call observation of search_files on Hermes desktop skill doc
resource: agentmemory://observation/obs_mxm9u6s4_ab64e07e00c9
tags: ["Hermes desktop troubleshooting", "passive read backend warmup", "sandbox_extension_issue symlink", "macOS TCC signing identity", "SKILL.md documentation", "commandrun"]
timestamp: 2026-12-13T20:03:28.084184+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A search_files command was executed against the Hermes desktop SKILL.md document to locate troubleshooting sections on slow boot, passive read errors, sandbox extension issues, and macOS signing identity. The search returned 6 matches documenting known pitfalls and diagnostic procedures, including explanations for benign sandbox symlink warnings and TCC grant persistence via stable signing identity.

## Facts
- Tool: search_files, pattern: "Diagnosing a slow|Passive read|sandbox_extension_issue|macos_signing_identity|## Pitfalls|## Introspect"
- File: /Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md
- Found 6 matches across 3 sections: Diagnosing slow/failed boot (line 181), Introspect LIVE gateway (line 193), Pitfalls (line 400)
- Pitfall line 401: "Passive read: no warm backend" error is expected pre-backend-ready behavior, not gateway failure
- Pitfall line 402: sandbox_extension_issue on /Applications/Hermes.app indicates app bundle is a symlink; benign, replacing symlink breaks pack→live dev loop
- Pitfall line 403: ad-hoc rebuilds reset TCC grants unless signing identity is stable; hermes desktop --setup-tcc-identity creates self-signed "Hermes Local Signing" cert
- Search completed: 6 result rows in 1 file, no additional matches in hidden/gitignored files

## Concepts
- Hermes desktop troubleshooting
- passive read backend warmup
- sandbox_extension_issue symlink
- macOS TCC signing identity
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`

_Importance: 5 · Confidence: 1_
