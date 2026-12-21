---
type: Error
title: Memory replace failed: no matching entry for passed content
description: Hermes persistent-memory update rejected because the match key matched no stored entry
resource: agentmemory://observation/obs_mtk5qu4y_d8c122fc9a9d
tags: ["memory tool replace semantics", "persistent memory store", "Hermes gateway and launchctl", "local LLM serving (Ollama, llama.cpp)", "non-destructive CAD file varianting (SCAD/STL)", "secret handling policy", "error"]
timestamp: 2026-09-02T13:54:31.565728+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 4
confidence: 1
---
# Summary

A memory "replace" attempt failed because the entire concatenated Hermes memory blob was supplied as the match key and no stored entry matched it. The durable knowledge in that blob (machine topology, SCAD non-destructive rule, secrets policy, local model servers, himalaya filters, MCP reload path, Abacus.ai endpoint) therefore was not persisted by this call. The fix is to re-issue per-entry replaces using each existing entry's exact text, or to add/append the new sections instead of replacing the whole document.

## Facts
- Tool call: memory, action "replace", with a large multi-section content blob (sections separated by "§") intended to update the agent's persistent memory store.
- Result: {"success": false, "error": "No entry matched '...'"}, echoing the entire (truncated) content blob as the unmatched search key — i.e. the whole concatenated note was treated as the lookup target rather than a single existing entry.
- Content being written covers: Hermes 2-Mac topology (viewer=pro.local GUI, agent runtime on mini.local 32GB, gateway ~540MB on mini must not be killed — restart via launchctl, /Volumes/AI and /Volumes/work only via INTERACTIVE tab); user rule to never overwrite existing SCAD/STL (create part_variant.scad); token/cost optimization with measured `hermes mcp test` tool counts; Kilo/VS Code slash-command parity (`~/.config/kilo/command/`); secrets policy (cleartext local env OK, scrub only for upstream git push/PRs, no raw secrets in state.db); Ollama qwen3:14b at :11434 via launchd, TurboQuant-MLX retired; quick-command dispatcher expands only `$1`/`$@`; `/session-transfer <session_id_or_this> <target_profile> [project_name]`; davec passwordless sudo; mini-suspend safe apps to quit and kill-by-exact-PID rule (never `pkill -f` in a loop); BlueBubbles removal steps; himalaya `date` vs day-exclusive `after` filter plus last-run marker ~/.hermes/email-triage-lastrun.txt; root HERMES_HOME/config.yaml is live for desktop MCP and reload is `/reload-mcp now`; pve.local llama.cpp on 127.0.0.1:8080 (CPU-only, n_ctx 131072, Qwen2.5-14B-Instruct q4_K_M ~9GB, json_schema→json_object patch, ~3 tok/s, wedges on long generations); Abacus.ai API key/header/endpoint details; terminal.cwd pin removed so sessions anchor at launch dir.
- Prior memory edits in this session apparently already changed the store, so the blob no longer textually matches the stored entry.

## Concepts
- memory tool replace semantics
- persistent memory store
- Hermes gateway and launchctl
- local LLM serving (Ollama, llama.cpp)
- non-destructive CAD file varianting (SCAD/STL)
- secret handling policy

## Files
- `~/.config/kilo/command/`
- `~/.hermes/email-triage-lastrun.txt`
- `HERMES_HOME/config.yaml`

_Importance: 4 · Confidence: 1_
