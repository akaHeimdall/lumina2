---
title: API and Functions
document: 02-08
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# API and Functions

## Function Categories

### Content Processing

- `processContentSource`
- `processSession`

### Knowledge Generation

- `generateKnowledgeAssets`
- `generateAssessment`
- `regenerateLearningJourney`

### Community

- `createInviteCode`
- `joinCommunity`
- `shareKnowledgeAsset`

### Subscription and Limits

- `checkUsageLimit`
- `recordUsageEvent`

## Function Rules

- Validate auth.
- Validate ownership.
- Validate limits.
- Write job status updates.
- Return predictable errors.
