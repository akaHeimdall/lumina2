---
title: ADR-002 Server-Side AI
document: ADR-002
version: 0.4
status: Accepted
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# ADR-002: Server-Side AI

## Decision

AI processing runs only through backend services.

## Rationale

This protects API keys, supports consistent governance, centralizes usage limits, and prevents clients from bypassing security controls.

## Consequences

Clients submit jobs and display status. Cloud Functions perform AI orchestration and write results to Firestore.
