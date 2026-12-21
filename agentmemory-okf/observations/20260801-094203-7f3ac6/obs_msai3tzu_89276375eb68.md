---
type: CommandRun
title: Git log lists 50 commits between local/main and my_main
description: Branch divergence inspection in the hermes-agent repo
resource: agentmemory://observation/obs_msai3tzu_89276375eb68
tags: ["git log branch comparison", "atomic self-update / atomic staging swap", "venv interpreter probing", "ReDoS backtracking prevention", "prompt caching boundaries", "MCP server background discovery", "ACP late MCP refresh", "desktop session focus/cwd", "commandrun"]
timestamp: 2026-08-01T15:03:09.203357+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

The agent compared the my_main branch against local/main in the hermes-agent repo to review unmerged local commits. The list is dominated by a focused series hardening the self-update path (atomic ZIP swapping, venv interpreter probing, staging cleanup, non-destructive import checks), plus prompt-caching consolidation, MCP/ACP background startup, and desktop session/focus UX fixes.

## Facts
- Repository path: /Users/davec/.hermes/hermes-agent
- Command: git log --oneline local/main..my_main | head -50, exit code 0
- Head commit: 470cf66b0 "fix(update): discard staging litter when the commit phase fails"
- Significant cluster of update-atomicity fixes: bbe93ab8a (restore mid-swap backup before clearing staging leftovers), 66ba36ec8 (callers pass platform verdict to venv helpers), c1f36f529 (atomicity to top-level files, cleanup of failed staging), 83314ca38 (atomic ZIP replace across all entries + dedupe venv layout), 15cb86eba (single definition of "first-party module"), bf18710a5 (non-destructive git-path import check), 822571fa8 (don't roll back good update over uninstalled deps), aa5d4fd6e (probe venv interpreter, not driving one), baecc840e (catch partially-updated trees that parse but can't import)
- Compression fixes: 8daf03063 adds pre-LLM feasibility check to skip costly no-op summaries; 85e007390 folds simplify-pass findings into that feasibility skip
- Security/perf: 13ad903a3 eliminates exponential backtracking (ReDoS) in config-key redaction patterns; 321cbcc2e adds YAML ReDoS test
- Prompt-caching work: e7340ea28 lazy PromptCachePlan.marker_count, af0630842 collapse triplicated destination-plan/label parsing, 7ae4a5efb consolidate static-prefix split and guard empty volatile suffix, 9fc12bf7a preserve tool-loop cache boundaries (#20880), e9d52d2bd honor prompt_caching.cache_ttl disable
- MCP/ACP startup work: 89f0b63da non-blocking startup via background MCP discovery + TUI fast path; 640de6562 and 23c13589d add bounded wait + serialized late MCP refresh; d109138ef avoids replaying historical events on startup (#13414)
- Desktop/TUI changes: statusbar cwd follows focused session, shared path display collapses home to ~, ⌘N/⌘T keep focused session's project, session switch re-selects terminal tab in cwd, ⌘-click closes terminal rail tab, thinking indicator only at thread tail, TUI preserves queued image ownership
- Misc: terminal honors explicit config keys over stale env (34c11fa68), gateway dedups model-switch markers (f09c56c00), contributor email mapping chores, several NousResearch merge PRs (#75988, #75998, #75975, #75966)
- Output was truncated after 50 lines (head -50)

## Concepts
- git log branch comparison
- atomic self-update / atomic staging swap
- venv interpreter probing
- ReDoS backtracking prevention
- prompt caching boundaries
- MCP server background discovery
- ACP late MCP refresh
- desktop session focus/cwd
- pre-LLM feasibility check

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
