---
type: Observation
title: Retrieved personal-assistant:pa-setup skill
description: Skill bundle guidance for guided Personal Assistant setup and review
resource: agentmemory://observation/obs_mxvvlk65_6b6d86d5f538
tags: ["Personal Assistant setup", "profile interview and grill-me workflow", "preference discovery and proposal-apply workflow", "one-question-per-message interaction pattern", "skill bundle and qualified skill invocation", "pa:setup record and pa operation wrapper", "observation"]
timestamp: 2026-12-20T13:22:32.668445+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 3
confidence: 1
---
# Summary

The agent loaded the pa-setup skill to understand how to conduct guided Personal Assistant setup or review. The skill defines one-question interviewing, immediate answer recording, proposal apply and fresh-check workflow, and strict confirmation rules for external actions.

## Facts
- Skill personal-assistant:pa-setup belongs to the personal-assistant plugin and guides setup or review, including the “grill me” profile interview.
- Use when setup is active or the user asks to set up or review PA, says “grill me”, or sends /pa setup grill; resume saved progress and do not restart a completed interview.
- Ask one question per message with a recommended answer grounded in discovery; if nothing supports a recommendation, say so and offer a clearly labelled default.
- “Skip”, “later”, and “you decide” work: skip leaves an answer unknown, later pauses, and you decide accepts the stated recommendation only, not extra authority.
- Record every section answer immediately, including corrections and delegated choices, and record skipped IDs too; never pretend an unasked question was asked.
- After apply, changed answers keep setup applied with pending_changes true; the fresh check is unaffected.
- Never write SOUL.md, USER.md, the manual, context files, or automation preferences before explicit apply; setup progress and proposals are the only interview writes.
- On pause call setup pause and stop the interview; on refusal use decline. /pa setup resumes. Neither action claims existing jobs have been paused.
- Never pay, book, send as the user, contact people, or cancel without confirmation.
- Setup status means pa(operation="setup", data={"action":"status"}); every action uses that same wrapper and no separate tools should be invented.
- Progress lives in the pa:setup record, never a state-loop event.
- Operations include start, record with answers/skipped/asked, propose with writes to soul_section or manual_skill and optional draft, applied with readbacks, fresh_check, pause, and decline.
- Answer sources are user or discovered. File targets are user_memory, soul_section, manual_skill, and context_file; pa_preferences is proposal-only.
- Response fields include status, requested_mode, next_question, answers, skipped, asked, proposal, proposal_draft, applied, fresh_check, requested_section, covered, related, sections, and profile groups/context; the observed content was truncated.
- Sibling skills include agent-wallet-payments, airline-check-in, answering-calls, browserbase-checkout-lane, daily-ops, follow-through, food-delivery-to-hotel, hotel-check-in, itinerary-intake, pa-access, personal-assistant, phone-calls, provider-message-refund, r1-trip, r2-travel-transaction, r3-refund-return, r4-calendar-meeting, r5-brief-reminders, r6-inbox-replies, r7-renewals-receipts, r8-shopping-services, research, restaurant-reservations, rideshare-booking, travel-action-orchestrator, travel-action-pack-manifest, travel-action-pack-references, travel-approval-packet, travel-connectivity, travel-email-calendar, travel-ledger, travel-mode, trip-concierge, trip-nudges, tripcom-flight-hotel-booking, and weather-trip-briefing; invoke siblings in qualified form such as personal-assistant:agent-wallet-payments.

## Concepts
- Personal Assistant setup
- profile interview and grill-me workflow
- preference discovery and proposal-apply workflow
- one-question-per-message interaction pattern
- skill bundle and qualified skill invocation
- pa:setup record and pa operation wrapper

_Importance: 3 · Confidence: 1_
