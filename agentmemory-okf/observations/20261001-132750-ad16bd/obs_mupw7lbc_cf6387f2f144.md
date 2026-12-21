---
type: Search
title: Profile description and kanban roster documentation
description: Searched kanban docs and hermes_cli for profile describe/roster behavior
resource: agentmemory://observation/obs_mupw7lbc_cf6387f2f144
tags: ["profile description", "kanban roster", "decomposer routing", "hermes CLI profile describe", "search"]
timestamp: 2026-10-01T18:53:56.514726+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Searched the kanban user guide and hermes_cli to understand how profile descriptions affect roster inclusion and task routing. Confirmed that undocumented profiles remain in the roster and routable by name, while descriptions improve decomposer precision; the CLI exposes describe via hermes profile describe with --text and --auto flags backed by the auxiliary.profile_describer model.

## Facts
- website/docs/user-guide/features/kanban.md line 782: kanban decomposer reads profile roster with descriptions and fans tasks into child tasks routed to best-fit specialists.
- website/docs/user-guide/features/kanban.md line 822: profiles without descriptions still appear in roster and are routable by name, just less precisely.
- website/docs/user-guide/features/kanban.md line 822: decomposer never assigns assignee=None; falls back to kanban.default_assignee, root task assignee, or active default profile.
- website/docs/user-guide/features/kanban.md line 843: auxiliary.profile_describer model auto-generates profile descriptions via hermes profile describe --auto.
- website/docs/user-guide/features/kanban.md line 887: POST /profiles/:name/describe-auto generates description and persists description_auto: true for dashboard review badge.
- hermes_cli/main.py line 2508/2513: describe_holder registered as CLI subcommand for reading/setting profile description.

## Concepts
- profile description
- kanban roster
- decomposer routing
- hermes CLI profile describe

## Files
- `website/docs/user-guide/features/kanban.md`
- `hermes_cli/main.py`

_Importance: 5 · Confidence: 1_
