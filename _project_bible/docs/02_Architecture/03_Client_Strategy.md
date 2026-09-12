---
title: Client Strategy
document: 02-03
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Client Strategy

## Decision

Lumina uses separate optimized clients for web and mobile.

## Web Client

The web client is built with Nuxt, Vue, TypeScript, and deployed to Vercel.

The web experience is optimized for:

- dashboards
- long-form editing
- transcript review
- Knowledge Asset management
- assessments
- administration
- SEO-enabled public pages in future versions

## Mobile Client

The mobile client is built with Flutter and Dart.

The mobile experience is optimized for:

- capture
- scanning
- recording
- flashcards
- notifications
- quick review
- learning on the go

## Shared Backend

Both clients use the same backend, domain model, security rules, and AI processing layer.
