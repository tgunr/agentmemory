---
type: task
title: Package the Amazon integration as a reusable skill with docs
description: kanban_show task t_f7cbf429 status=ready assignee=default
resource: agentmemory://observation/obs_mxued85c_9c76db273120
tags: ["kanban task", "Amazon integration", "reusable skill packaging", "model override subq-savant-latest", "task"]
timestamp: 2026-12-19T12:32:24.192224+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 4
confidence: 1
---
# Summary

The kanban_show tool retrieved task t_f7cbf429, a ready-priority task to package the completed Amazon lookup and ordering code into a reusable, discoverable agent skill. It includes documentation, security guidance, testing requirements, and acceptance criteria for offline verification against a real Amazon account.

## Facts
- Task ID: t_f7cbf429, title: "Package the Amazon integration as a reusable skill with docs"
- Status: ready, priority: 0, assignee: default, workspace_kind: scratch
- Model override: subq-savant-latest, provider_override: subq
- Created by auto-decomposer, created_at: 1797678899; promoted and model_override_set events recorded
- Child task: t_792c9df4; no parents
- Scope: skill entry point/manifest, README (setup, auth, order lookup, dry-run, session revocation), architecture & risks section (ToS, lockout, MFA, secret handling), full test suite, .gitignore entries, troubleshooting table
- Acceptance: fresh checkout installs deps, runs tests offline, completes read-only lookup against real account; skill loads and is discoverable by agent
- Recent work references: t_9f86a4a2 (credential/session/safety guardrails design doc), t_b686a659 (Newe Macbook Pro accessory research)

## Concepts
- kanban task
- Amazon integration
- reusable skill packaging
- model override subq-savant-latest

_Importance: 4 · Confidence: 1_
