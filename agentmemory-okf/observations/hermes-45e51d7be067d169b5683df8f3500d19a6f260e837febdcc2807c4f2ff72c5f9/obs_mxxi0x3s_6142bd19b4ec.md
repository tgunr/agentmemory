---
type: task
title: Swift test suite passes after clearing PYTHONPATH
description: make test-swift via app/scripts/test.sh on freefall repo
resource: agentmemory://observation/obs_mxxi0x3s_6142bd19b4ec
tags: ["PYTHONPATH environment conflict", "Swift unit testing", "PIL ImportError", "keychain signature ACL", "iOS/macOS app build", "task"]
timestamp: 2026-12-21T16:38:07Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 5
confidence: 1
---
# Summary

The test suite initially showed failures because PYTHONPATH was polluted with Hermes's Python 3.14 site-packages, causing a PIL ImportError in BrainProcessTests. Stripping PYTHONPATH and re-running produced a clean result: 103 tests, zero failures. The shipped app build includes keychain ACL fixes and speech trace instrumentation, with two behavioral observations still outstanding.

## Facts
- Initial make test-swift exit code was 0 but app/scripts/test.sh reported failures in FreefallClientTests
- BrainProcessTests failed with ImportError: cannot import name '_imaging' from 'PIL' because shell PYTHONPATH pointed at Hermes's Python 3.14 site-packages
- Re-ran with env -u PYTHONPATH app/scripts/test.sh → exit 0, 103 tests, zero failures
- app/build/Freefall.app is built with keychain signature-ACL fix (three prompts on first launch, silent after) and speech trace
- Still pending verification: whether second launch stops asking for keychain key, and whether multi-sentence readback still cuts off

## Concepts
- PYTHONPATH environment conflict
- Swift unit testing
- PIL ImportError
- keychain signature ACL
- iOS/macOS app build

## Files
- `app/scripts/test.sh`
- `app/build/Freefall.app`

_Importance: 5 · Confidence: 1_
