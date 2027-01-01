---
type: Fact
title: # Implement urlmem recall query and natural-language lookup

source: hermes
sess
description: # Implement urlmem recall query and natural-language lookup

source: hermes
session_id: local-f44054c02ba4722c4f446b3506b71cd8826c186129e3fa99b414b1e3409444b7
resource: hermes://session/local-f44054c0
resource: agentmemory://memory/mem_mycs9m7o_c91b23a3c58f
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_59bc7c66"]
timestamp: 2027-01-01T09:21:18.056Z
source: agentmemory
strength: 7
---
# Content

# Implement urlmem recall query and natural-language lookup

source: hermes
session_id: local-f44054c02ba4722c4f446b3506b71cd8826c186129e3fa99b414b1e3409444b7
resource: hermes://session/local-f44054c02ba4722c4f446b3506b71cd8826c186129e3fa99b414b1e3409444b7

# Conversation

- **Session ID:** `local-f44054c02ba4722c4f446b3506b71cd8826c186129e3fa99b414b1e3409444b7`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-31T09:42:10Z
- **Ended:** 2026-12-31T09:51:10Z
- **Messages:** 62
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_59bc7c66`
- **Tokens:** 58837 in / 21729 out

---

### 👤 User — 2026-12-31T09:42:45Z

# Kanban task t_59bc7c66: Implement urlmem recall query and natural-language lookup

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_59bc7c66

## Body
Goal: build the read path so the user can ask 'what were some websites about marketing that I wanted to recall?' and get a useful answer.

Approach:
- Implement `urlmem recall <query>` per the spec: tokenize the query, strip filler words ('what', 'were', 'some', 'websites', 'about', 'that', 'I', 'wanted', 'to', 'recall'), and match remaining terms against tags, title, note, and URL host.
- Apply the ranking rules from the spec (exact tag match > substring match, newest first within a tier) and print a readable list: title, URL, tags, saved date.
- Support `--json` for machine-readable output and `--limit N` (default 10).
- Handle the empty-result case with a helpful message suggesting `urlmem recall --all` or listing available tags.

Acceptance: after seeding the store with a few records including https://playyy.ai/pricing tagged 'marketing', `urlmem recall "what were some websites about marketing that I wanted to recall?"` returns that record ranked first; a query with no matches exits cleanly with the helpful message; `--json` output parses as valid JSON.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_72a8d424 (completed just now)
Built and installed the urlmem capture path: stdlib-only Python package at ~/.local/lib/urlmem with launcher at ~/.local/bin/urlmem (plus ~/bin/urlmem symlink), implementing `add` (normalize → title fetch with host fallback → create/merge into the JSONL store with flock + atomic replace), `tags`, and `path`; `recall` left for t_59bc7c66 via a clean COMMANDS hook. 22 unit/CLI tests pass and the real-store acceptance ran: playyy.ai/pricing created then merged to one record with tags [marketing,pricing].
_metadata_: `{"acceptance": ["urlmem add https://playyy.ai/pricing --tag marketing -> created https://playyy.ai/pricing tags=[marketing] (exit 0)", "urlmem add https://playyy.ai/pricing --tag pricing -> merged  https://playyy.ai/pricing tags=[marketing,pricing] (exit 0); store has exactly 1 line", "urlmem add https://x.com -> urlmem: bad_args: at least one --tag is required (exit 2)", "urlmem add ftp://x.com/a --tag t -> urlmem: invalid_url: unsupported scheme 'ftp' (exit 2)"], "artifacts": ["/home/davec/.hermes/kanban/attachments/t_72a8d424/README.md", "/home/davec/.hermes/kanban/attachments/t_72a8d424/test_urlmem.py"], "decisions": ["prose success line pads action to 7 chars so 'merged' gets two spaces per spec 4.2", "scheme not followed by // and not host:port (mailto:x@y.z) is invalid_url; example.com:8080/x still parses as host+port", "create uses O_APPEND, merge uses full rewrite via urls.jsonl.tmp + fsync + os.replace, both under flock(<dir>/.lock)", "recall intentionally not implemented here; cli.COMMANDS is the hook, store.load_records()/distinct_tags() are the shared readers"], "installed": ["/home/davec/.local/lib/urlmem/", "/home/davec/.local/bin/urlmem", "/home/davec/bin/urlmem"], "next": "t_59bc7c66 (recall) should edit the installed copy ~/.local/lib/urlmem/cli.py; README.md in the workspace documents the hook and shared APIs", "source_in_workspace": "/home/davec/.hermes/kanban/workspaces/t_72a8d424", "store": "~/.local/share/url-memory/urls.jsonl (dir 0700, file 0600); curre
