---
title: Data Model
document: 02-06
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Data Model

## Proposed Collections

- `users`
- `workspaces`
- `learningSpaces`
- `contentSources`
- `sessions`
- `knowledgeNodes`
- `knowledgeAssets`
- `assessments`
- `communities`
- `aiJobs`
- `usageEvents`

## Design Notes

The data model should reflect domain objects first. UI pages should not determine collection names.

## Status Fields

Long-running operations should use status fields:

- `created`
- `uploaded`
- `queued`
- `processing`
- `processed`
- `failed`
