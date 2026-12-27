---
type: conversation
title: Viewed personal-assistant skill definition
description: Skill view for personal-assistant:personal-assistant plugin
resource: agentmemory://observation/obs_mxyruzhm_42fc101fc9c7
tags: ["personal-assistant plugin", "Hermes control plane", "checkpoint action_upsert", "Japanese keigo です/ます", "Korean 존댓말 합니다/해요", "conversation"]
timestamp: 2026-12-22T14:01:12.490476+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

The agent retrieved the personal-assistant skill definition to understand the Personal Assistant plugin architecture for Hermes. The documentation describes a persistent control plane that manages durable context, receipts, and reconciliation while Hermes retains provider tools and credentials. Language guidelines for Japanese and Korean provider interactions and checkpoint-based resumable workflows are included.

## Facts
- Skill name: personal-assistant:personal-assistant, part of the personal-assistant plugin
- PA owns durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes retains provider tools, credentials, scheduling, normal policy, and conversation transport
- Language rules: Japanese keigo (です/ます, お願いいたします) and Korean 존댓말 (합니다/해요) for provider forms, messages, and calls
- Checkpoints saved via pa(operation="action_upsert", data={action_type: "note", ...}) for resumable workflows
- Sibling skills include agent-wallet-payments, airline-check-in, phone-calls, travel-action-orchestrator, and others
- Installation starts no jobs; Daily Ops and conversation delivery are opt-in

## Concepts
- personal-assistant plugin
- Hermes control plane
- checkpoint action_upsert
- Japanese keigo です/ます
- Korean 존댓말 합니다/해요

## Files
- `skill:personal-assistant:personal-assistant`

_Importance: 5 · Confidence: 1_
