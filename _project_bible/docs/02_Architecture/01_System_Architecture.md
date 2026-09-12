---
title: System Architecture
document: 02-01
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# System Architecture

Lumina is a multi-client platform supported by Firebase, Google Cloud, and server-side AI services.

## Clients

- Web client: Nuxt/Vue/TypeScript on Vercel.
- Mobile client: Flutter/Dart for iOS and Android.

## Backend

- Firebase Authentication.
- Cloud Firestore.
- Firebase Storage.
- Cloud Functions.
- Google Cloud services.

## AI Layer

AI runs behind backend functions and never directly from client apps.

## High-Level Diagram

```mermaid
flowchart TD
  Web[Nuxt Web App on Vercel]
  Mobile[Flutter Mobile App]
  Auth[Firebase Auth]
  DB[Cloud Firestore]
  Storage[Firebase Storage]
  Functions[Cloud Functions]
  AI[AI Providers: Vertex/OpenAI]

  Web --> Auth
  Mobile --> Auth
  Web --> DB
  Mobile --> DB
  Web --> Storage
  Mobile --> Storage
  Web --> Functions
  Mobile --> Functions
  Functions --> AI
  Functions --> DB
  Functions --> Storage
```
