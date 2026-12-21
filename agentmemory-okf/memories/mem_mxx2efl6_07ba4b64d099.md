---
type: Fact
title: # Daily job scanner

source: hermes
session_id: local-f515907c2521c524b605dae0a8
description: # Daily job scanner

source: hermes
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
resource: hermes://session/local-f515907c2521c524b605dae0a877cb465d625d7815e2c29c
resource: agentmemory://memory/mem_mxx2efl6_07ba4b64d099
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_88f1e873"]
timestamp: 2026-12-21T09:20:41.701Z
source: agentmemory
strength: 7
---
# Content

# Daily job scanner

source: hermes
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
resource: hermes://session/local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c

# Conversation

- **Session ID:** `local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-20T16:58:21Z
- **Ended:** 2026-12-20T17:17:43Z
- **Messages:** 53
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_88f1e873`
- **Tokens:** 26609 in / 17781 out

---

### 👤 User — 2026-12-20T16:58:57Z

# Kanban task t_88f1e873: Daily job scanner

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_88f1e873

## Body
Create a routine to daily scan  r/lasercutting, r/CNC, r/signshop, r/cabinetry or other topics and websites for reports of problems, questions, etc that might be oppurtunites to connect or develop solutions in my skill set that can be sold or marketed. The routine should have a configurable list of sites and URLs to be scanned.  Reference local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd for your guidelines.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_2f9f127b (completed 18m ago)
Built the opportunity classifier and lead scorer on top of the config layer: normalized JSONL items are classified by a versioned prompt (prompts/v1) sent to the free model (kilo-auto/free via the hermes CLI), then scored 0-100 from topic/skill match (35) + intent (30) + recency (20) + sellable plausibility (15), emitting the exact required schema (url, title, source, summary, problem, suggested_solution, skills_matched, score, why). 101 stdlib tests pass; the fixture set of 12 mixed items yields 7 sensibly ranked leads while 5 negatives are skipped, and the classifier runs independently (offline heuristic or live model) on sample JSONL with URLs copied from inputs only.
_metadata_: `{"acceptance": {"fixture_ranked_leads": "fixtures/sample_input.jsonl (12 mixed items) -> 7 sensibly ranked leads (scores 84,80,80,71,59,56,54); 5 negatives (show-off, meme, for-sale, unrelated pizza, keyword-in-passing dog) skipped", "no_hallucinated_urls": "Lead.url is always copied from the input item, never the model; pipeline.assert_no_hallucinated_urls raises on any non-input URL (unit-tested incl. a model that tries to inject a URL)", "runs_independently_on_sample_jsonl": "fresh extract of the tarball: python -m opportunity_scanner classify --input fixtures/sample_input.jsonl --offline -> '12 items -> 7 leads, 0 errors', exit 0; 101 tests OK", "uses_free_profile_model": "HermesModelClient invokes `hermes chat --oneshot --provider kilocode -m kilo-auto/free`; live-verified classifying 2 fixture items into high-quality leads (real summaries, problems, sellable solutions, rationale)"}, "artifacts": ["/home/davec/.hermes/kanban/attachments/t_2f9f127b/opportunity-scanner-classifier-0.2.0.tar.gz"], "changed_files": ["opportunity_scanner/classifier.py", "opportunity_scanner/scoring.py", "opportunity_scanner/pipeline.py", "opportunity_scanner/model_client.py", "opportunity_scanner/prompts.py", "opportunity_scanner/cli.py", "opportunity_scanner/__init__.py", "opportunity_scanner/__main__.py", "opportunity_scanner/prompts/v1/classify_system.txt", "opportunity_scanner/prompts/v1/classify_user.txt", "opportunity_scanner/prompts/v1/README.md", "tests/test_scoring.py", "tests/test_classifier.py", "tests/test_pipeline.py", "tests/test_prompts_and_clients.py", "fixtures/sample_input.jsonl", "docs/CLASSIFIER.md", "README.md", "pyproject.toml", "dist/opportunity-scanner-classifier-0.2.0.tar.gz"], "downstream_interface": {"cli": ["python -m opportunity_scanner classify --input ITEMS.jsonl [--output LEADS.jsonl] [--config CFG] [--threshold 40] [--offline | --limit N] [--prompt-version v1] [--now ISO] [--debug] [--json]"], "entry_points": ["LeadClassifier(config, model_client, threshold=40, 
