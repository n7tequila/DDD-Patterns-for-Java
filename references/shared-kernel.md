# Shared Kernel

## Purpose

Use a `shared-kernel` module only for domain abstractions that are:

- Stable over time
- Shared by at least two bounded contexts
- Independent from Spring, JPA, messaging, and transport layers
- Small enough that changes remain rare and carefully coordinated

Prefer duplication over premature sharing. Move code into the kernel only after the abstraction has proven stable.

## Good Candidates

These usually fit a shared kernel:

- `Identifier`
- `DomainEvent`
- `AggregateRoot`
- `Entity`
- `ValueObject`
- Versioning or concurrency marker abstractions
- Small domain-neutral result or error abstractions

Keep these abstractions minimal. They should support modeling, not force every context into a heavy inheritance tree.

## Bad Candidates

Do not place these in the shared kernel:

- Business-specific entities or aggregates
- Context-specific repository contracts
- Spring components or annotations
- JPA entities or ORM mapping utilities
- Shared service implementations with business behavior
- Utility classes created only to reduce duplication
- Base classes that expose setters, persistence state, or framework callbacks

If an abstraction contains language from one bounded context, it probably does not belong in the shared kernel.

## Design Rules

When using a shared kernel, enforce these rules:

- The module must remain smaller than any business bounded context
- Public abstractions must be intention-revealing and framework-free
- Inheritance depth should stay shallow
- Interfaces are preferred over abstract classes when behavior is minimal
- Aggregate invariants still live in the concrete domain model, not in the kernel
- Repository implementations never belong in the kernel

## Example Shape

```text
shared-kernel
  domain
    AggregateRoot.java
    Entity.java
    ValueObject.java
    DomainEvent.java
    Identifier.java
```

Example use:

- `order-context` depends on `shared-kernel`
- `inventory-context` depends on `shared-kernel`
- `payment-context` depends on `shared-kernel`

The reverse must never happen. The shared kernel cannot depend on any bounded context.

## Decision Test

Before moving something into the shared kernel, ask:

1. Is it used by at least two bounded contexts today?
2. Is the concept domain-neutral rather than business-specific?
3. Will changes to it be rare and coordinated?
4. Would duplication be safer than sharing at this stage?

If any answer is unclear, keep the code inside the bounded context for now.
