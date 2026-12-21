---
type: Fact
title: # Wire daily orchestration, reporting, and scheduling

source: hermes
session_id
description: # Wire daily orchestration, reporting, and scheduling

source: hermes
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
resource: hermes://session/local-65caae594be4f3
resource: agentmemory://memory/mem_mxx2cw3d_0396ce75789e
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_8742a3cd"]
timestamp: 2026-12-21T09:19:29.043Z
source: agentmemory
strength: 7
---
# Content

# Wire daily orchestration, reporting, and scheduling

source: hermes
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
resource: hermes://session/local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b

# Conversation

- **Session ID:** `local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-20T16:39:58Z
- **Ended:** 2026-12-20T17:03:30Z
- **Messages:** 119
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_8742a3cd`
- **Tokens:** 350262 in / 46923 out

---

### 👤 User — 2026-12-20T16:40:38Z

# Kanban task t_8742a3cd: Wire daily orchestration, reporting, and scheduling

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_8742a3cd

## Body
Create the daily runner that loads config, runs enabled collectors, feeds new items to the classifier, and writes a dated report (Markdown + machine-readable JSON/CSV) under the configured output directory. Include dedupe across runs, per-source error isolation, run summary (sources checked, items fetched, leads found, errors), and retention/cleanup. Provide a `--once` command and install instructions for a daily schedule on macOS (launchd preferred; cron acceptable) with logs. Use reference local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd for conventions. Acceptance: `--once` produces a report from fixtures or live sources; launchd/cron plist is documented; failed source does not stop others; rerun does not duplicate leads.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_2f9f127b (completed just now)
Built the opportunity classifier and lead scorer on top of the config layer: normalized JSONL items are classified by a versioned prompt (prompts/v1) sent to the free model (kilo-auto/free via the hermes CLI), then scored 0-100 from topic/skill match (35) + intent (30) + recency (20) + sellable plausibility (15), emitting the exact required schema (url, title, source, summary, problem, suggested_solution, skills_matched, score, why). 101 stdlib tests pass; the fixture set of 12 mixed items yields 7 sensibly ranked leads while 5 negatives are skipped, and the classifier runs independently (offline heuristic or live model) on sample JSONL with URLs copied from inputs only.
_metadata_: `{"acceptance": {"fixture_ranked_leads": "fixtures/sample_input.jsonl (12 mixed items) -> 7 sensibly ranked leads (scores 84,80,80,71,59,56,54); 5 negatives (show-off, meme, for-sale, unrelated pizza, keyword-in-passing dog) skipped", "no_hallucinated_urls": "Lead.url is always copied from the input item, never the model; pipeline.assert_no_hallucinated_urls raises on any non-input URL (unit-tested incl. a model that tries to inject a URL)", "runs_independently_on_sample_jsonl": "fresh extract of the tarball: python -m opportunity_scanner classify --input fixtures/sample_input.jsonl --offline -> '12 items -> 7 leads, 0 errors', exit 0; 101 tests OK", "uses_free_profile_model": "HermesModelClient invokes `hermes chat --oneshot --provider kilocode -m kilo-auto/free`; live-verified classifying 2 fixture items into high-quality leads (real summaries, problems, sellable solutions, rationale)"}, "artifacts": ["/home/davec/.hermes/kanban/attachments/t_2f9f127b/opportunity-scanner-classifier-0.2.0.tar.gz"], "changed_files": ["opportunity_scanner/classifier.py", "opportunity_scanner/scoring.py", "opportunity_scanner/pipeline.py", "opportunity_scanner/model_client.py", "opportunity_scanner/prompts.py", "opportunity_scanner/cli.py", "opportunity_scanner/__init__.py", "opportunity_scanner/__main__.py", "opportunity_scanner/prompts/v1/classify_system.txt", "opportunity_scanner/prompts/v1/classify_user.txt", "opportunity_scanner/prompts/v1/README.md", "tests/test_scoring.py", "tests/test_classifier.py", "tests/test_pipeline.py", "tests/test_prompts_and_clients.py", "fixtures/sample_input.jsonl", "docs/CLASSIFIER.md", "README.md", "pyproje
