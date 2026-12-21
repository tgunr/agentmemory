---
type: Fact
title: # Implement Reddit source collector

source: hermes
session_id: local-0362aa14a0
description: # Implement Reddit source collector

source: hermes
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
resource: hermes://session/local-0362aa14a05beb2bd39dcd2cf062472d
resource: agentmemory://memory/mem_mxx2c9ob_06bcd10db57a
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_c9a13b5c"]
timestamp: 2026-12-21T09:18:59.604Z
source: agentmemory
strength: 7
---
# Content

# Implement Reddit source collector

source: hermes
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
resource: hermes://session/local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e

# Conversation

- **Session ID:** `local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-20T16:16:19Z
- **Ended:** 2026-12-20T16:35:23Z
- **Messages:** 72
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c`
- **Tokens:** 286214 in / 56682 out

---

### 👤 User — 2026-12-20T16:17:10Z

# Kanban task t_c9a13b5c: Implement Reddit source collector

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_c9a13b5c

## Body
Build a Reddit collector that reads enabled `reddit` sources from the config, fetches recent posts/comments for each subreddit (use Reddit's JSON endpoints or PRAW; respect User-Agent and rate limits), filters by configured keywords and time window, normalizes each item to `{source_id, source_type, url, title, text, author, created_utc, fetched_at}`, and persists a dedupe state so the same item is not reprocessed. Handle 429/5xx with backoff, log counts, and support a `--dry-run` mode. Acceptance: running against one subreddit writes normalized JSONL and updates state; rerun produces no duplicates; disabled sources are skipped.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_5539956c (completed just now)
Built the opportunity-scanner configuration layer: a validated YAML/JSON schema (`opportunity_scanner/config.py`) with defaults, full field documentation (`docs/CONFIG.md`), and `config.example.yaml` covering the five subreddits (r/lasercutting, r/CNC, r/signshop, r/cabinetry, r/woodworking), placeholder web URLs, and topics for laser cutting, CNC, sign making, cabinetry, automation plus adjacent skills. 39 stdlib unittest tests pass; the example validates via CLI and a deliberately broken config yields 14 path-prefixed, hinted errors (exit 2) with nothing hard-coded as a secret (`auth_env` accepts only an env-var name).
_metadata_: `{"acceptance": {"invalid_entries_actionable": "bad config -> 14 problems, each '<path>: <message> Hint: <fix>', exit 2", "no_secrets_hard_coded": "no credentials in config; auth_env only accepts ^[A-Z][A-Z0-9_]{0,63}$ and rejects secret-looking values", "sample_config_validates": "python3 -m opportunity_scanner config.example.yaml -> exit 0, '8 sources (5 enabled), 8 topics'"}, "artifacts": ["/home/davec/.hermes/kanban/attachments/t_5539956c/opportunity-scanner-config-layer-0.1.0.tar.gz", "/home/davec/.hermes/kanban/attachments/t_5539956c/config.example.yaml", "/home/davec/.hermes/kanban/attachments/t_5539956c/CONFIG.md", "/home/davec/.hermes/kanban/attachments/t_5539956c/config.py", "/home/davec/.hermes/kanban/attachments/t_5539956c/test_config.py"], "changed_files": ["opportunity_scanner/config.py", "opportunity_scanner/__init__.py", "opportunity_scanner/__main__.py", "config.example.yaml", "docs/CONFIG.md", "tests/test_config.py", "README.md", "pyproject.toml", "dist/opportunity-scanner-config-layer-0.1.0.tar.gz"], "deliverable_attachments": "~/.hermes/kanban/attachments/t_5539956c/ (tarball preserves package layout)", "downstream_interface": {"core_topic_ids": ["laser-cutting", "cnc", "sign-making", "cabinetry", "automation"], "entry_points": ["opportunity_scanner.load_config(path)", "opportunity_scanner.validate(mapping)"], "helpers": ["config.enabled_sources()", "config.source_by_id(id)", "config.topic_by_id(id)", "config.effective_max_items(source)", "config.resolved_output_dir()"], "model": "ScannerConfig(timezone, run_hour, output_dir, max_items_per_source, rate_limit_delay_seconds, dedupe_window_days, user_agent, sources, topics, warnings)", "source_fields": ["id", "type", "enabled", "subreddit", "url", "include_keywords", "exclude_keywords", "max_items", "notes", "auth_env"], "topic_fields"
