# Tactical Patterns

## Choose The Right Building Block

### Entity

Use an entity when identity matters across time.

Typical signs:

- Lifecycle updates matter
- Equality is identity-based
- The object participates in business rules over time

Example candidates: `Order`, `Customer`, `Invoice`, `Shipment`

### Value Object

Use a value object when meaning comes from attributes and validation, not identity.

Typical signs:

- Immutable after creation
- Replaced instead of updated piecemeal
- Encapsulates validation and formatting

Example candidates: `Money`, `EmailAddress`, `Address`, `OrderId`

### Aggregate

Use an aggregate to protect a consistency boundary.

Rules:

- Expose one aggregate root
- Modify internal members only through the root
- Keep transactional invariants inside the boundary
- Reference other aggregates by identity, not object graph

Do not make aggregates too large. If one write use case regularly touches many unrelated entities, the boundary is probably wrong.

### Repository

Use a repository to load and persist aggregate roots.

Rules:

- Define repository interfaces around domain intent
- Avoid generic CRUD-only contracts when the domain has richer concepts
- Keep query-specific read models separate if they do not serve aggregate consistency

### Domain Service

Use a domain service when business behavior:

- Belongs to the domain
- Uses domain concepts and rules
- Does not fit naturally on a single aggregate or value object

Do not use domain services as a dumping ground for orchestration or infrastructure code.

### Application Service

Use an application service to:

- Accept commands or use-case requests
- Load aggregates
- Coordinate transactions
- Call domain behavior
- Publish integration actions

Do not place core business policy here if it can live in the domain model.

### Domain Event

Use a domain event for a completed business fact.

Good examples:

- `OrderPlaced`
- `PaymentCaptured`
- `InventoryReserved`

Weak examples:

- `OrderUpdated`
- `CustomerSaved`

Prefer past-tense names tied to business meaning.

## Aggregate Design Heuristics

Ask these questions:

- What must be consistent immediately after a command completes?
- Which object should guard that rule?
- Which changes can happen asynchronously through eventual consistency?
- Which references should be IDs instead of nested object graphs?

If a rule spans multiple aggregates, prefer:

1. Enforcing local invariants per aggregate
2. Emitting a domain event
3. Handling downstream updates asynchronously or in an application workflow

## Common Mistakes

- Letting controllers call repositories directly
- Putting validation only in DTO annotations
- Treating entities as table-shaped data carriers
- Using setters for unrestricted mutation
- Making repositories return every table relation eagerly
- Putting transaction scripts in classes named `*DomainService`
- Publishing domain events for technical persistence actions
