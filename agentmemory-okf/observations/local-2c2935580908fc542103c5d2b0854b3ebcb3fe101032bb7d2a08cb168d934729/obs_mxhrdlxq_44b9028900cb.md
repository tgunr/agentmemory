---
type: CommandRun
title: Typecheck in apps/desktop failed: missing test/dev dependencies
description: Running pnpm typecheck in ~/.hermes/hermes-agent/apps/desktop surfaced unresolved modules in tests-js scripts
resource: agentmemory://observation/obs_mxhrdlxq_44b9028900cb
tags: ["TypeScript typecheck", "TS2307 cannot find module", "TS7016 missing declaration file", "implicit any TS7006/TS7031", "pnpm workspace dependencies", "vitest", "@playwright/test", "zod", "commandrun"]
timestamp: 2026-12-10T16:15:36.782835+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A typecheck of the desktop app under ~/.hermes/hermes-agent/apps/desktop failed because test helper scripts depend on vitest, @playwright/test, and zod that are not installed or resolved, and js-yaml lacks type declarations. The implicit-any errors in mock-server.ts and mock-provider-config.ts are downstream of the missing zod types. The underlying fix is installing the missing dev dependencies (or adding declaration files) and re-running typecheck.

## Facts
- Command: cd ~/.hermes/hermes-agent/apps/desktop && pnpm run typecheck 2>&1 | tail -20; process exited with reason "exited", but typecheck itself failed with exit code 2 ([ELIFECYCLE] Command failed); tool-reported exit_code 0 because piping to tail masks the real exit status.
- TS2307 Cannot find module 'vitest' in tests-js/scripts/desktop-smoke.test.ts, tests-js/scripts/desktop-transcript.test.ts, and tests-js/scripts/launch-from-spec.test.ts.
- TS2307 Cannot find module '@playwright/test' (tests-js/scripts/e2e-driver-deps.ts:4) and 'zod' (e2e-driver-deps.ts:5, mock-provider-config.ts:6, mock-server.ts:30).
- TS7016 in mock-provider-config.ts: js-yaml@4.3.2 (node_modules/.pnpm/js-yaml@4.3.2/node_modules/js-yaml/dist/js-yaml.mjs) has no declaration file; fix suggested: npm i --save-dev @types/js-yaml or add a .d.ts with declare module 'js-yaml'.
- Cascade implicit-any errors from untyped zod: TS7006 mock-provider-config.ts(71,49) 'entry', mock-server.ts(635,26) 'part' and (636,13) 'part'; TS7031 tests/install/e2e-assets/desktop-smoke.ts(243,46) 'electronApp'.
- The process_manage wait requested 400s but was clamped to the configured 180s limit; the job had already exited before the timeout.

## Concepts
- TypeScript typecheck
- TS2307 cannot find module
- TS7016 missing declaration file
- implicit any TS7006/TS7031
- pnpm workspace dependencies
- vitest
- @playwright/test
- zod
- js-yaml type declarations

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `../../tests-js/scripts/desktop-smoke.test.ts`
- `../../tests-js/scripts/desktop-transcript.test.ts`
- `../../tests-js/scripts/e2e-driver-deps.ts`
- `../../tests-js/scripts/launch-from-spec.test.ts`
- `../../tests-js/scripts/mock-provider-config.ts`
- `../../tests-js/scripts/mock-server.ts`
- `../../tests/install/e2e-assets/desktop-smoke.ts`

_Importance: 4 · Confidence: 1_
