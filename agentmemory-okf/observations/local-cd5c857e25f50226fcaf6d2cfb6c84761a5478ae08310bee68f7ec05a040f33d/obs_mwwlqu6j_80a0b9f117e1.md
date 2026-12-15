---
type: CommandRun
title: Read verification instructions from SKILL.md
description: Using sed to extract specific lines from a documentation file
resource: agentmemory://observation/obs_mwwlqu6j_80a0b9f117e1
tags: ["vitest", "unit testing", "UI testing", "linting", "session state management", "commandrun"]
timestamp: 2026-11-25T20:54:46.603258+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The agent extracted verification steps from the SKILL.md file to ensure the recent changes to session-row and sidebar rendering are correctly tested. This provides a roadmap for testing unit, UI, linting, and build integrity.

## Facts
- Unit tests for order de-duplication: `npx vitest run src/app/chat/sidebar/order.test.ts`
- Sidebar UI tests: `npx vitest run src/app/chat/sidebar`
- Session state logic tests: `npm run test:ui -- src/store/session.test.ts`
- Linting targets: `src/app/chat/sidebar/order.ts` and `src/app/chat/sidebar/projects/entered-content.tsx`
- Build verification: `npm run build` (tsc + vite)

## Concepts
- vitest
- unit testing
- UI testing
- linting
- session state management

## Files
- `~/.hermes/skills/software-development/hermes-desktop/SKILL.md`
- `src/app/chat/sidebar/order.test.ts`
- `src/app/chat/sidebar/session-actions-menu.test.tsx`
- `src/store/session.test.ts`
- `src/app/chat/sidebar/order.ts`
- `src/app/chat/sidebar/projects/entered-content.tsx`

_Importance: 3 · Confidence: 1_
