---
title: ADR-001 Platform and Client Strategy
document: ADR-001
version: 0.4
status: Accepted
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# ADR-001: Platform and Client Strategy

## Decision

Lumina is a platform with separate optimized clients:

- Web: Nuxt/Vue/TypeScript on Vercel.
- Mobile: Flutter/Dart.

## Rationale

Nuxt provides the strongest web experience for SEO, content-heavy pages, admin workflows, dashboards, and Vercel deployment. Flutter provides the strongest mobile experience for capture, recording, scanning, and app-store distribution.

## Consequences

Both clients must share the same backend, domain model, security model, and AI processing layer.
