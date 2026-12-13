---
name: saas-architecture
description: Stack and architecture for building a SaaS product. Use when starting a new app, choosing a library or framework, adding a feature that needs a new layer or component, or deciding where a piece of code belongs.
---

# SaaS architecture

## Stack

| Layer | Choice |
|---|---|
| Backend | Ruby on Rails by default; Rust when the project already uses it or the work calls for it |
| Frontend bridge | Inertia.js (no separate JSON API for the app's own UI) |
| UI | React, shadcn/ui components, Tailwind CSS |
| Database | PostgreSQL |
| Tickets | Linear |
| Code and CI | GitHub and GitHub Actions |

Use what the project already has before adding anything. A new dependency needs a reason the existing stack cannot cover.

## Clean architecture

Dependencies point inward: the business rules know nothing about the web framework, the UI or the database driver.

- **Controllers are thin.** They read params, call one service object and render an Inertia page or redirect. No business rules.
- **Service objects hold the business rules.** One service does one thing, is named for the action (`CreateInvoice`, `CancelSubscription`), and exposes a single public entry point (`call`). It receives its inputs explicitly and returns a result the caller can check.
- **Models handle persistence.** Associations, validations and scopes live there. Workflows that span several models belong in a service, not in callbacks.
- **React pages render props.** Business decisions are made on the server and sent as Inertia props; components do not re-implement them.
- **External systems sit behind an adapter.** Payment, email and third-party APIs are wrapped in one class each so they can be replaced in tests.

In Rust the same shape applies: handlers are thin, the rules live in service modules, and database access sits behind its own layer.

## Simplicity

Simple is always better. Pick the most direct design that solves the ticket. Do not add a layer, abstraction, configuration option or pattern for a need that does not exist yet.
