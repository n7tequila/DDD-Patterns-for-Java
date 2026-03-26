# Query Side

## Purpose

Separate read-side concerns from write-side aggregate modeling when the read use case has different shape, latency, or filtering needs.

## When To Use

Use dedicated query-side models when:

- dashboards need flattened data
- reports span many aggregates
- search requires denormalized fields
- list endpoints need paging, sorting, and filtering not suited to aggregate loading

## Rules

- Keep aggregate repositories focused on write consistency
- Use projections, read repositories, or specialized SQL for read-heavy paths
- Allow query DTOs or view models to differ from domain object shape
- Do not push read-model convenience fields back into aggregate design

## Placement

Common locations:

- `application/query`
- `application/view`
- `infrastructure/projection`
- `interfaces/dto`

## Query Side Versus Domain

The domain model enforces invariants.
The query side optimizes retrieval.

Do not require query models to preserve aggregate boundaries if they are read-only projections.
