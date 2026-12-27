---
type: Error
title: kanban_complete failed: declared artifact tarball unavailable
description: Task a6e7c928 (opportunity-scanner-classifier 0.2.0) artifact not a regular file
resource: agentmemory://observation/obs_mxw2mmqf_246805bf9c2f
tags: ["kanban", "artifact preservation", "tarball packaging", "opportunity scanner classifier", "error"]
timestamp: 2026-12-20T16:39:19.959853+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

The kanban_complete call for the opportunity-scanner-classifier task failed because the declared scratch artifact tarball was not found at the expected workspace path. The task remains in-flight with its scratch workspace preserved; the artifact path or storage must be corrected before retrying kanban_complete with the same handoff.

## Facts
- kanban_complete for task a6e7c928-02a0-49ff-99ff-3c796c031d9d returned status error
- Declared scratch artifact /home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz is unavailable or not a regular file
- Task remains in-flight; scratch workspace preserved
- Retry kanban_complete required after fixing artifact path or storage error, using same handoff
- Package: opportunity-scanner-classifier 0.2.0; acceptance requires 12 sample items -> 7 ranked leads (scores 84,80,80,71,59,56,54) and 5 negatives skipped
- Acceptance: no hallucinated URLs (Lead.url copied from input; assert_no_hallucinated_urls guards); 101 tests OK; runs independently from tarball extract
- Uses free model via HermesModelClient invoking `hermes chat --oneshot --provider kilocode -m kilo-auto/free`
- Changed files include opportunity_scanner/*.py, tests/*.py, fixtures/sample_input.jsonl, docs/CLASSIFIER.md, README.md, pyproject.toml

## Concepts
- kanban
- artifact preservation
- tarball packaging
- opportunity scanner classifier

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz`

_Importance: 5 · Confidence: 1_
