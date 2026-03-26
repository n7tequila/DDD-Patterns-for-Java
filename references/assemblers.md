# Assemblers

## Purpose

Use an assembler for pure type conversion so controllers, application services, persistence adapters, and ACL code do not become bloated with repetitive mapping logic.

An assembler is a conversion component, not a business component.

## What Belongs In An Assembler

Good assembler responsibilities:

- Request DTO to command conversion
- Domain object to response DTO conversion
- Persistence entity to domain conversion
- Domain object to persistence entity conversion
- Foreign payload to local snapshot or local value object conversion inside an ACL

Assemblers should be deterministic and side-effect free whenever possible.

## What Does Not Belong In An Assembler

Do not put these in an assembler:

- Aggregate invariants
- Domain decisions
- Transaction boundaries
- Repository calls
- Service orchestration
- Authorization rules
- Multi-step business workflows

If a class chooses what the business should do, it is not an assembler.

## Placement Rules

Place assemblers next to the boundary they serve.

Recommended locations:

- `interfaces/.../assembler`
- `application/assembler`
- `infrastructure/persistence/assembler`
- `infrastructure/acl/...`

Avoid one global `assembler` package shared by unrelated layers. That usually hides ownership and mixes concerns.

## Relationship To ACL

An ACL may contain translators or assemblers, but ACL and assembler are not the same concept.

- `Assembler` answers: how do these two types convert?
- `ACL` answers: how do we protect this bounded context from a foreign model?

So:

- Every ACL usually contains translation components
- Not every assembler belongs to an ACL

Example:

- `OrderRequestAssembler`: interface-layer conversion, not ACL
- `OrderPersistenceAssembler`: persistence mapping, not ACL
- `CatalogProductSnapshotTranslator`: ACL translation, because it protects `Orders` from `Catalog`

## Design Rules

Follow these rules:

- Keep methods intention-revealing and directional
- Prefer explicit field mapping over hidden reflection-based magic
- Keep mapping logic small and testable
- Return local types owned by the target boundary
- Let invalid business state be rejected by domain constructors or factories, not silently normalized in assemblers

If conversion requires external I/O, split the work:

- Client or adapter performs I/O
- Assembler performs conversion

## Naming

Use names that show both purpose and boundary:

- `PlaceOrderRequestAssembler`
- `OrderResponseAssembler`
- `OrderPersistenceAssembler`
- `CatalogProductSnapshotTranslator`

Use `Translator` when emphasizing cross-context or foreign-to-local semantic translation. Use `Assembler` for more general boundary-local mapping. Either is acceptable if the role is clear.
