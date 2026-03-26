# Contracts And Published Language

## Purpose

Use published language for stable schemas shared across bounded contexts, services, or deployments.

Typical examples:

- integration event payloads
- public API contracts
- externally consumed command or response schemas

Published language is not the same as local domain language.

## Rules

- Keep published contracts separate from local aggregates and entities
- Version contracts when compatibility matters
- Treat contract classes as integration artifacts, not domain objects
- Translate between contracts and local models at the boundary

## Placement

Possible locations:

- dedicated `contracts` module
- `infrastructure.messaging.contract`
- `interfaces.api.contract`

Choose one approach and keep it consistent.

## What Not To Do

Do not:

- reuse domain entities as event payloads
- expose internal aggregate structure directly over APIs
- put internal command objects into shared contract modules

## Shared Kernel Versus Contracts

- `shared-kernel` contains stable modeling abstractions
- `contracts` contains published schemas for inter-service or inter-context communication

If a type exists to cross a boundary, it is more likely a contract than shared kernel.
