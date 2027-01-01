---
type: Fact
title: # Implement urlmem storage and capture command

source: hermes
session_id: local
description: # Implement urlmem storage and capture command

source: hermes
session_id: local-49f4ec82ce766256573ebc0119fbcf0e8970eec4d623b776c609e63f873c1136
resource: hermes://session/local-49f4ec82ce766256573eb
resource: agentmemory://memory/mem_mycs6nhg_de57d788c290
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_72a8d424"]
timestamp: 2027-01-01T09:18:59.772Z
source: agentmemory
strength: 7
---
# Content

# Implement urlmem storage and capture command

source: hermes
session_id: local-49f4ec82ce766256573ebc0119fbcf0e8970eec4d623b776c609e63f873c1136
resource: hermes://session/local-49f4ec82ce766256573ebc0119fbcf0e8970eec4d623b776c609e63f873c1136

# Conversation

- **Session ID:** `local-49f4ec82ce766256573ebc0119fbcf0e8970eec4d623b776c609e63f873c1136`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-31T09:38:08Z
- **Ended:** 2026-12-31T09:46:56Z
- **Messages:** 52
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_72a8d424`
- **Tokens:** 41607 in / 22768 out

---

### 👤 User — 2026-12-31T09:38:46Z

# Kanban task t_72a8d424: Implement urlmem storage and capture command

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_72a8d424

## Body
Goal: build the local store and the write path for the URL memory tool, per the spec produced by the data-model task.

Approach:
- Create a Python (stdlib only) CLI installed as `urlmem` (e.g. ~/bin/urlmem or a pip -e install) with subcommands `add` and `recall`; this task owns `add` plus the shared storage module.
- `urlmem add <url> --tag <tag> [--tag <tag> ...] [--note <text>] [--title <text>]` normalizes the URL, fetches the page title if not supplied (short timeout, fail soft to the host name), and appends a record to the store.
- Implement the dedup/merge rule from the spec: same normalized URL updates tags/note instead of duplicating.
- Print a one-line confirmation to stdout on success and a non-zero exit with a clear stderr message on bad input (missing URL, unreachable store).

Acceptance: `urlmem add https://playyy.ai/pricing --tag marketing` succeeds and persists a record; running it again with `--tag pricing` yields one record with both tags; malformed input exits non-zero without corrupting the store. Include a couple of unit tests for normalization and dedup.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_f7614c78 (completed just now)
Wrote ~/notes/url-memory-spec.md (303 lines): JSONL store at ~/.local/share/url-memory/urls.jsonl with deterministic u_<sha256[:12]> ids, normalization table, `urlmem add` capture contract (args, prose/JSON success, error codes + exit 2/3), `urlmem recall` tokenization/stopwords/tiered ranking/output formats, tag-merge dedup rule, and a reference implementation script that passes every spec test vector.
_metadata_: `{"artifacts": ["/home/davec/notes/url-memory-spec.md"], "capture_cli": "urlmem add <url> --tag <tag>... [--note] [--title] [--source safari-shortcut|cli|manual] [--json]", "error_codes": ["bad_args", "invalid_url", "invalid_tag", "store_unwritable"], "exit_codes": {"0": "ok / empty recall", "2": "usage or validation", "3": "store error"}, "extra_subcommands": ["urlmem tags [--json]", "urlmem path", "urlmem --help"], "fields": ["id", "url", "title", "tags", "note", "created_at", "updated_at", "source"], "id_rule": "u_ + sha256(normalized_url)[:12] lowercase hex", "normalization": "https scheme default; lowercase host, strip www., drop default ports, drop fragment, strip trailing slash, query preserved verbatim", "rank_tiers": ["1 exact-tag", "2 partial-tag-host", "3 text-match (title|note)", "within tier created_at desc then id asc"], "recall_cli": "urlmem recall [<query>] [--tag <tag>]... [--limit N] [--all] [--json]", "spec_path": "/home/davec/notes/url-memory-spec.md", "storage": "~/.local/share/url-memory/urls.jsonl (JSONL, URLMEM_STORE override, flock + atomic os.replace on merge)", "verification": "python3 ~/.hermes/cache/scratch/check_norm.py -> ALL SPEC VECTORS PASS (normalization table, idempotency, example id, acceptance-query tokenization, tag regex)", "worker_session_id": "local-f3416734a780aa9ce8a2026fb949e54bd0007293c83de2c6e09d3b016871f312", "workspace_copy": "/home/davec/.hermes/kanban/workspaces/t_f7614c78/url-memory-spec.md"}`

## Recent work by @default
- t_f7614c78 — Define URL memory data model and recall interface (2026-12-31 03:37, just now): Wrote ~
