---
type: Fact
title: # Remember URL

source: hermes
session_id: local-378e152bffc30274ac068abcc2fd0d7
description: # Remember URL

source: hermes
session_id: local-378e152bffc30274ac068abcc2fd0d73d5d80feabf78ba28553c567e3806ffa9
resource: hermes://session/local-378e152bffc30274ac068abcc2fd0d73d5d80feabf78ba28553c5
resource: agentmemory://memory/mem_mycs6as1_9f292ded3bbc
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_ded71360"]
timestamp: 2027-01-01T09:18:43.058Z
source: agentmemory
strength: 7
---
# Content

# Remember URL

source: hermes
session_id: local-378e152bffc30274ac068abcc2fd0d73d5d80feabf78ba28553c567e3806ffa9
resource: hermes://session/local-378e152bffc30274ac068abcc2fd0d73d5d80feabf78ba28553c567e3806ffa9

# Conversation

- **Session ID:** `local-378e152bffc30274ac068abcc2fd0d73d5d80feabf78ba28553c567e3806ffa9`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-31T10:31:36Z
- **Ended:** 2026-12-31T10:37:48Z
- **Messages:** 13
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_ded71360`
- **Tokens:** 30324 in / 2512 out

---

### 👤 User — 2026-12-31T10:32:12Z

# Kanban task t_ded71360: Remember URL

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_ded71360

## Body
I want to create an app or skill that can help me remember URLs, for example this URL (playyy.ai/pricing) I would like to say, "Remember this website for marketing." Where I would enter or say that using a shortcut or something while I'm in my web browser, primarily Safari. And then later I could say, "What were some websites about marketing that I wanted to recall?"

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_59bc7c66 (completed 45m ago)
Implemented the urlmem read path: new ~/.local/lib/urlmem/recall.py (stopword tokenizer, tag/host/title/note substring matching, tiered ranking 1 exact-tag > 2 partial-tag/host > 3 text-match, newest-first then id tiebreak) plus `recall` wired into cli.py with --tag/--limit/--all/--json and the spec's prose + no-match output. 42 new recall tests pass, the 22 capture tests still pass, and on the real store `urlmem recall "what were some websites about marketing that I wanted to recall?"` returns playyy.ai/pricing at rank 1 (tier 1, terms ["marketing"]).
_metadata_: `{"acceptance": ["seeded 3-record store (playyy.ai/pricing tags [marketing,pricing], mailchimp.com [email], developer.mozilla.org [dev,reference]): recall \"what were some websites about marketing that I wanted to recall?\" -> terms ['marketing'], rank1 playyy.ai/pricing tier 1 exact-tag, rank2 mailchimp tier 3 text-match, exit 0", "real store (1 record): same query --json -> count 1, terms ['marketing'], results[0].record.url https://playyy.ai/pricing, tier 1", "recall zzzznotfound -> 'No matches for \"zzzznotfound\".' + 'Try: urlmem recall --all   |   known tags: dev, email, marketing, pricing, reference', exit 0", "recall zzzznotfound --json -> {\"ok\":true,\"query\":\"zzzznotfound\",\"terms\":[\"zzzznotfound\"],\"count\":0,\"results\":[]}, exit 0", "recall --all on empty store -> 'No saved URLs yet.', exit 0", "add playyy.ai/pricing --tag marketing + add mailchimp.com --tag email then recall -> playyy rank 1; recall --tag marketing -> playyy only"], "artifacts": ["/home/davec/.hermes/kanban/attachments/t_59bc7c66/README-recall.md", "/home/davec/.hermes/kanban/attachments/t_59bc7c66/test_recall.py"], "changed_files": ["/home/davec/.local/lib/urlmem/recall.py", "/home/davec/.local/lib/urlmem/cli.py"], "commands": ["urlmem recall [<query>] [--tag <tag>]... [--limit N] [--all] [--json]", "urlmem recall --help"], "decisions": ["whitespace-only query -> bad_args exit 2 ('query is empty')", "extra positionals -> bad_args with hint to quote the query (no silent joining)", "tag-only/--all no results on non-empty store -> 'No matches for tags: a, b.' + standard Try line; empty store + --all -> 'No saved URLs yet.'; empty store + query -> No matches block with known tags: (none)", "--all with --tag still applies the tag filter (tier 0/all), ignores the query", "matched_terms = every term that hit any field, in query order", "--limit accepts 0 (no limit); negative/non-int -> bad_args; --limit=N form accepted", "--tag values normalized via normalize_tag (invalid_tag on bad tags)", "host matching uses norm.host_of (hostname, lowercase, no www., no port)"], "next": "t_88ee5c30 can run the Safari end-to-end flow; recall is fully available", "store": "~/.local/share/url-memory
