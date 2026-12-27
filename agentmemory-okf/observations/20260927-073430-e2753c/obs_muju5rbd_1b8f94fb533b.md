---
type: FileRead
title: Model selection routing skill documentation
description: Read SKILL.md lines 239-298 covering YAML/Ollama pitfalls, routing behavior, and /route reuse workflow
resource: agentmemory://observation/obs_muju5rbd_1b8f94fb533b
tags: ["model selection routing", "YAML block-style lists", "Ollama API overlay /api/tags", "router script and CLI /route", "prompt re-prompting workflow", "fileread"]
timestamp: 2026-09-27T13:09:54.690601+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The documentation explains the model-selection-routing skill's preflight workflow and implementation pitfalls. It emphasizes live Ollama metadata, models.yaml as the routing source of truth, scoring all candidates rather than returning the first, and re-sending the original prompt after applying a /route suggestion.

## Facts
- YAML cannot start a flow-sequence item with @; use block-style lists or quote values. @nous model IDs require block-style lists in models.yaml.
- The router calls the live Ollama /api/tags endpoint to fetch metadata including parameter_size, context_length, capabilities, and size instead of hardcoding estimates. If the API is unreachable, it falls back to registry-only and may pick a hosted model even when a local model would be cheaper; --no-api forces registry-only behavior when you do not want the network call.
- Editing models.yaml is the correct place to change routing. The CLI shells out fresh on every /route call, with no reload, cache, or profile-aware resolution.
- pick_model() returning models[0] makes the rest of the candidate list dead text; the router must score every candidate against the current prompt's needs and pick the smallest adequate one.
- /route reuse workflow: copy the prompt from REPROMPT / "Prompt to reuse:", apply the suggestion with /model <provider/model> in TUI/CLI or select the provider/model in the desktop status-bar picker, then send the copied prompt as the next user message.
- scripts/router.py prints REPROMPT: <original prompt>, while the CLI /route handler prints "Prompt to reuse: <original prompt>" under the router output so users can immediately re-send the same prompt after switching models.
- Use scripts/router.py for command-line routing output for scripting or copy/paste; example: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "refactor this module".
- The skill is intended as a short preflight step before the main task. If routing changes provider/model, report selected provider, selected model, task type, and one-line rationale; otherwise manually copy the provider/model into /model for the session rather than relying only on the recommendation.
- Before recommending a model/provider, verify the selected model id is present in the user's available catalog/options and the provider id is configured in this profile; if unsure, recommend a safe fallback and flag uncertainty.
- Linked references: references/router-template.md for router prompt template/example output, references/slash-command-surfacing.md for making /route appear in autocomplete/slash menus, and references/cli-dispatch.md for where the script runs in the Hermes core repo and troubleshooting for "looks broken".

## Concepts
- model selection routing
- YAML block-style lists
- Ollama API overlay /api/tags
- router script and CLI /route
- prompt re-prompting workflow

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
