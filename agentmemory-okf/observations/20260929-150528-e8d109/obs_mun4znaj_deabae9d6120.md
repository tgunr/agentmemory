---
type: CommandRun
title: pnpm tsc failed due to missing Corepack pnpm binary
description: TypeScript typecheck attempted in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mun4znaj_deabae9d6120
tags: ["Corepack", "pnpm", "TypeScript typecheck", "MODULE_NOT_FOUND", "packageManager field", "commandrun"]
timestamp: 2026-09-29T20:36:23.848531+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A TypeScript typecheck was run in the desktop app using pnpm, but Corepack could not locate the downloaded pnpm executable in its cache, causing a MODULE_NOT_FOUND error before compilation started. The pipeline's head command returned exit code 0, so the failure was hidden by exit status. This needs pnpm installation or cache repair, or explicit packageManager setup, before typechecking.

## Facts
- Command: cd /Users/davec/.hermes/hermes-agent/apps/desktop && pnpm tsc --noEmit 2>&1 | head -60
- Corepack attempted to download pnpm 12.8.1 from https://registry.npmjs.org/pnpm/-/pnpm-12.8.1.tgz
- The project did not define a packageManager field, so Corepack added one referencing pnpm@12.8.1 with sha512 f64ba907507f5ceafe06c8d38e6052d0179444580ec1279ddd5bfc11cb48aa8a2644b66598e07e761da84872a9fc57d5f902b87fa49d024198d558612aabbe45
- Execution failed with Error: Cannot find module '/Users/davec/.cache/node/corepack/v1/pnpm/12.8.1/bin/pnpm.cjs'
- Node.js version reported: v22.22.3; exit code was 0 because the pipeline head masked the failure

## Concepts
- Corepack
- pnpm
- TypeScript typecheck
- MODULE_NOT_FOUND
- packageManager field

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 2 · Confidence: 1_
