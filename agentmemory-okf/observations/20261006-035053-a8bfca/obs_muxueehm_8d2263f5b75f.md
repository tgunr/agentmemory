---
type: CommandRun
title: Checked local image tagger service health and models
description: Service on 127.0.0.1:5017 responded successfully
resource: agentmemory://observation/obs_muxueehm_8d2263f5b75f
tags: ["health check", "model catalog", "local AI service", "commandrun"]
timestamp: 2026-10-07T08:25:24.437864+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

The local image tagging service is running and healthy. It exposes CLIP zero-shot tagging plus Florence-2 base and large VLM models, all currently supported.

## Facts
- GET /health returned {"status":"ok"}.
- GET /api/models returned 3 supported models: clip, microsoft/Florence-2-base, and microsoft/Florence-2-large.
- The command also tailed /tmp/hermes-imgtagplus-srv.log, but no log lines were shown in the captured output.

## Concepts
- health check
- model catalog
- local AI service

## Files
- `/tmp/hermes-imgtagplus-srv.log`

_Importance: 4 · Confidence: 1_
