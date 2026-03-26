# Consistency And Sagas

## Default Rule

Keep strong consistency inside one aggregate boundary whenever possible.

## Transaction Boundaries

- Application services define transaction boundaries
- One command should usually modify one aggregate root
- Cross-aggregate updates inside one database transaction should be rare and justified

## Eventual Consistency

Use eventual consistency when:

- a workflow spans multiple aggregates
- multiple bounded contexts participate
- remote systems are involved

Use domain events, integration events, or process managers to coordinate follow-up steps.

## Sagas Or Process Managers

Use a saga or process manager when:

- the workflow is long-running
- multiple steps may fail independently
- compensation or retries are required
- state transitions must be coordinated across boundaries

Keep saga logic in application or workflow coordination code, not in aggregates.

## What Not To Do

Do not:

- create giant transactions across bounded contexts
- let one context directly manipulate another context's persistence model
- hide distributed workflow complexity inside repositories
