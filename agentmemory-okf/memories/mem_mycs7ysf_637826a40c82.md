---
type: Fact
title: # Install, wire up, and end-to-end test the URL memory flow

source: hermes
sess
description: # Install, wire up, and end-to-end test the URL memory flow

source: hermes
session_id: local-ada924a8c50270d776e4263b9353310e09f5e6af04d3a926a69bff4748aee08c
resource: hermes://session/local-ada924a8
resource: agentmemory://memory/mem_mycs7ysf_637826a40c82
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_88ee5c30"]
timestamp: 2027-01-01T09:20:00.498Z
source: agentmemory
strength: 7
---
# Content

# Install, wire up, and end-to-end test the URL memory flow

source: hermes
session_id: local-ada924a8c50270d776e4263b9353310e09f5e6af04d3a926a69bff4748aee08c
resource: hermes://session/local-ada924a8c50270d776e4263b9353310e09f5e6af04d3a926a69bff4748aee08c

# Conversation

- **Session ID:** `local-ada924a8c50270d776e4263b9353310e09f5e6af04d3a926a69bff4748aee08c`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-31T10:06:26Z
- **Ended:** 2026-12-31T10:36:39Z
- **Messages:** 219
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_88ee5c30`
- **Tokens:** 113627 in / 48845 out

---

### 👤 User — 2026-12-31T10:06:56Z

# Kanban task t_88ee5c30: Install, wire up, and end-to-end test the URL memory flow

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_88ee5c30

## Body
Goal: prove the whole loop works on the user's actual macOS + Safari setup and leave it installed.

Steps:
- Install the `urlmem` CLI on PATH and confirm `urlmem --help` works from a fresh Terminal.
- Install/enable the 'Remember This Website' Safari shortcut and bookmarklet from the capture task; grant any automation/shell permissions macOS prompts for.
- End-to-end test: in Safari, open https://playyy.ai/pricing, trigger the shortcut, tag it 'marketing', confirm the notification and that the record exists in the store.
- Then run the recall query 'what were some websites about marketing that I wanted to recall?' and confirm the saved URL comes back.
- Add 2-3 extra test records with different tags to confirm filtering and ranking behave sensibly, then remove the throwaway records.
- Write a short usage note (how to save, how to recall, where the data file lives, how to back it up) and report any friction points or permission gotchas found.

Acceptance: the save-from-Safari and recall-by-question flows both work end to end on the real machine, the usage note exists, and any blockers are reported explicitly rather than silently worked around.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_59bc7c66 (completed 20m ago)
Implemented the urlmem read path: new ~/.local/lib/urlmem/recall.py (stopword tokenizer, tag/host/title/note substring matching, tiered ranking 1 exact-tag > 2 partial-tag/host > 3 text-match, newest-first then id tiebreak) plus `recall` wired into cli.py with --tag/--limit/--all/--json and the spec's prose + no-match output. 42 new recall tests pass, the 22 capture tests still pass, and on the real store `urlmem recall "what were some websites about marketing that I wanted to recall?"` returns playyy.ai/pricing at rank 1 (tier 1, terms ["marketing"]).
_metadata_: `{"acceptance": ["seeded 3-record store (playyy.ai/pricing tags [marketing,pricing], mailchimp.com [email], developer.mozilla.org [dev,reference]): recall \"what were some websites about marketing that I wanted to recall?\" -> terms ['marketing'], rank1 playyy.ai/pricing tier 1 exact-tag, rank2 mailchimp tier 3 text-match, exit 0", "real store (1 record): same query --json -> count 1, terms ['marketing'], results[0].record.url https://playyy.ai/pricing, tier 1", "recall zzzznotfound -> 'No matches for \"zzzznotfound\".' + 'Try: urlmem recall --all   |   known tags: dev, email, marketing, pricing, reference', exit 0", "recall zzzznotfound --json -> {\"ok\":true,\"query\":\"zzzznotfound\",\"terms\":[\"zzzznotfound\"],\"count\":0,\"results\":[]}, exit 0", "recall --all on empty store -> 'No saved URLs yet.', exit 0", "add playyy.ai/pricing --tag marketing + add mailchimp.com --tag email then recall -> playyy rank 1; recall --tag marketing -> playyy only"], "artifacts": ["/home/davec/.hermes/kanban/attachments/t_59bc7c66/README-recall.md", "/home/davec/.hermes/kanban/attachments/t_59bc7c66/test_recall.py"], "changed_files": ["/home/davec/.local/lib/urlmem/recall.py", "/home/davec/.local/lib/urlmem/cli.py"], "commands": ["urlmem recall [<query>] [--tag <tag>]... [--limit N] [--all] [--json]", "urlmem recall --help"], "decisions": ["whitespace-onl
