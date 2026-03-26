# Anti-Corruption Layer

## Purpose

Use an Anti-Corruption Layer (ACL) to prevent foreign models from leaking into the local bounded context.

Typical triggers:

- Integrating with a legacy monolith
- Calling a third-party API with incompatible terminology
- Consuming another bounded context whose concepts do not align with local ubiquitous language
- Migrating from table-centric or service-centric designs into a richer local domain model

An ACL is a translation boundary, not just an HTTP client or DTO mapper.

## What The ACL Should Do

An ACL may contain:

- External clients
- Request and response DTOs for foreign systems
- Translators between foreign payloads and local commands, value objects, or read models
- Error and status mapping
- Retry, timeout, and protocol handling that belongs to the integration boundary

An ACL should protect the local domain language. Local application services should work with local concepts after translation.

## What The ACL Should Not Do

Do not use the ACL for:

- Core aggregate invariants
- Local domain behavior
- Replacing application services
- Shared kernel abstractions
- Generic mapper utilities with no boundary ownership

If the code still speaks in upstream terms after crossing the boundary, the ACL is incomplete.

## Placement In A Java Project

Prefer placing ACL code in `infrastructure.acl` or `integration.acl`.

Example:

```text
com.example.order
  application
    service
      SyncBillingStatusApplicationService.java
  infrastructure
    acl
      billing
        BillingApiClient.java
        BillingStatusTranslator.java
        BillingInvoicePayload.java
        BillingErrorMapper.java
```

Responsibilities:

- `BillingApiClient`: speak the external protocol
- `BillingInvoicePayload`: represent the foreign contract
- `BillingStatusTranslator`: convert foreign statuses into local commands or value objects
- `BillingErrorMapper`: convert remote failures into local integration exceptions or result types

For cross-context reads, prefer introducing a local snapshot or local value object rather than reusing the upstream entity model.

Example:

```text
order/domain/model/ProductSnapshot.java
order/infrastructure/acl/catalog/CatalogProductTranslator.java
```

The `Orders` context may need product name, SKU, and price at order time, but it should not depend on the `Catalog` aggregate structure. Translate foreign product data into a local `ProductSnapshot` owned by the `Orders` context.

## Translation Rules

Apply these rules:

- Translate foreign IDs into local identifier types where needed
- Translate foreign statuses into local enums or value objects
- Translate remote timestamps, money, and codes into local types
- Reject or quarantine payloads that cannot be expressed safely in the local model
- Keep translation explicit rather than hidden in generic reflection-based mappers

If translation is lossy, document the tradeoff and keep the loss at the boundary.

## Relationship To Other DDD Elements

- `Shared Kernel` is for truly shared stable abstractions; ACL is for separating mismatched models
- `Application Service` orchestrates the use case; ACL performs foreign-to-local translation
- `Domain Model` enforces invariants after translated input enters the local context
- `Repository` persists local aggregates; it should not speak foreign protocol language

## Shared Kernel Versus ACL

Choose `Shared Kernel` when:

- Both contexts are controlled by closely aligned teams
- The abstraction is stable and genuinely shared
- Coordination cost is acceptable

Choose `ACL` when:

- The upstream model changes on its own cadence
- The local context needs only a translated subset of upstream data
- The same real-world concept has different meaning across contexts
- You want to preserve local ubiquitous language without inheriting upstream design

Do not move context-specific snapshots such as `ProductSnapshot` into the shared kernel merely because multiple services integrate with products. If the object exists to protect one context from another, it belongs to the consuming context plus its ACL.

## Decision Test

Use an ACL when one or more of these are true:

1. The upstream model uses terms your local domain should not adopt
2. The upstream lifecycle or status model does not match your aggregate lifecycle
3. You need explicit translation, validation, or sanitization before invoking local domain logic
4. Direct reuse of upstream DTOs would leak technical or business coupling into the domain

If none of these are true, a plain adapter may be enough. If they are true, prefer a named ACL over informal scattered mapping code.
