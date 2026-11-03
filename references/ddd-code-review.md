# DDD Code Review

## Purpose

Review existing Java code against Domain-Driven Design principles. Unlike the design checklist, which verifies your own work before delivery, this reference guides a critical review of code you did not necessarily write, where design intent may not be documented and problems must be inferred from the code itself.

## When To Use

- Reviewing a pull request for DDD adherence
- Auditing an existing codebase for architectural health
- Evaluating legacy code before a refactoring initiative
- Assessing whether a team's code follows their stated DDD conventions

## Review Workflow

Follow this sequence:

1. **Map the structure.** Identify packages, modules, and dependency directions before reading method bodies.
2. **Locate the domain.** Find where business logic lives and where it has leaked.
3. **Check layer boundaries.** Verify that each layer only depends on layers closer to the domain.
4. **Evaluate tactical patterns.** Assess whether entities, value objects, aggregates, and services are used correctly.
5. **Assess strategic alignment.** Determine whether bounded context boundaries are respected.
6. **Report findings.** Use the severity model and code smell catalog below.

Do not skip step 1. Reviewing method-level details without understanding the structural picture leads to shallow findings.

## Severity Model

| Level | Meaning | Action |
|-------|---------|--------|
| CRITICAL | Business logic is lost, invariants are unprotected, or a layer boundary is fundamentally broken | Must fix before merge or before the next feature touches this area |
| HIGH | DDD pattern is misapplied in a way that will cause maintenance pain or subtle bugs | Should fix soon; flag for the next iteration |
| MEDIUM | Design drift that reduces clarity but does not immediately risk correctness | Track and address when the area is next modified |
| LOW | Naming, style, or minor structural improvement | Optional; fix opportunistically |

Assign severity based on the consequence of the problem, not how easy it is to spot.

## Code Smell Catalog

### Layer Violations

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Domain depends on infrastructure | Domain package imports Spring, JPA, messaging, or external client classes | CRITICAL | Extract an interface in domain or application; move the implementation to infrastructure |
| Controller calls repository directly | Controller injects and uses a repository for write operations | CRITICAL | Introduce an application service; controller delegates to it |
| Business logic in controller | Controller contains validation rules, state decisions, or workflow branching | CRITICAL | Move logic to domain or application service; controller only maps and delegates |
| Business logic in repository adapter | Repository implementation contains filtering, calculation, or decision logic | HIGH | Move domain logic to the aggregate or a domain service; keep the adapter as pure persistence |
| Application service contains domain policy | Application service makes business decisions that belong on an aggregate or value object | HIGH | Extract the policy into the aggregate or a domain service; application service only coordinates |
| Persistence model leaks into domain | Domain entity carries JPA annotations, lazy-loading proxies, or ORM-specific collection types that shape its design | HIGH | Separate domain model from persistence entity; use an assembler at the boundary |
| DTO or command object contains business logic | Request/response objects have validation or computation methods beyond simple formatting | MEDIUM | Move logic to domain or application layer; keep DTOs as pure data carriers |

### Anemic Domain Model

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Entity is all getters and setters | Entity exposes state through setters with no guarding behavior; all logic lives in services | CRITICAL | Identify invariants; add intention-revealing methods to the entity that enforce them; remove or restrict setters |
| Service does what the entity should | A service method loads an entity, reads its fields, makes a decision, and calls setters on it | HIGH | Move the decision method onto the entity; the service only loads and invokes |
| Value object is mutable | Value object has setters or mutable fields | HIGH | Make it immutable; use record or final fields; return new instances on change |
| No behavior on aggregates | Aggregate root is a data container; all operations are performed externally | CRITICAL | Identify the commands that change aggregate state; add methods to the root that enforce invariants and emit events |
| Validation only at DTO boundary | Business rules exist only as `@Valid` or `@NotNull` annotations on request objects | HIGH | Duplicate essential invariants inside the domain model; DTO validation is input sanitization, not business enforcement |

### Aggregate Design

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Aggregate too large | One aggregate root owns many unrelated entities; loading it is expensive; transactions frequently conflict | HIGH | Split into smaller aggregates connected by identity references; use domain events for cross-aggregate consistency |
| Aggregate boundary missing | No clear root; external code modifies child entities directly | CRITICAL | Designate a root; enforce that all writes go through root methods; make internal collections unmodifiable |
| Cross-aggregate object reference | One aggregate holds a direct object reference to another aggregate instead of an identity reference | HIGH | Replace with ID reference; load the other aggregate through its own repository when needed |
| Repository per entity instead of per aggregate | Every entity has its own repository regardless of aggregate membership | HIGH | Remove repositories for non-root entities; access child entities only through the aggregate root repository |
| Transaction spans multiple aggregates | One transactional method modifies two or more aggregate roots | MEDIUM | Evaluate whether the aggregates should be one; if not, use eventual consistency with domain events or a saga |

### Bounded Context

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| One giant context | Single package or module contains unrelated domain concepts with different ubiquitous language | HIGH | Identify language boundaries; split into separate bounded contexts with explicit integration |
| Foreign model leaks in | Code in one context directly uses enums, DTOs, or entity types from another context or external system | CRITICAL | Introduce an Anti-Corruption Layer; translate foreign types into local domain concepts at the boundary |
| Shared database as integration | Two contexts read and write the same tables directly | HIGH | Define owned tables per context; integrate through APIs, events, or published contracts |
| Context coupling is hidden | Two contexts depend on each other but no integration point is documented or explicit | HIGH | Make the relationship explicit in a context map; define the integration mechanism and direction |
| Shared kernel is bloated | Shared module contains context-specific logic, persistence, or business rules | MEDIUM | Trim to truly shared, stable abstractions; move context-specific code into its owning context |

### Domain Events

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| CRUD events | Events named `*Updated`, `*Saved`, `*Changed` with no business meaning | MEDIUM | Replace with events that name the business fact: `OrderPlaced`, `PaymentCaptured` |
| Event carries full aggregate | Event payload includes the entire aggregate graph | MEDIUM | Include only the data needed by consumers; use identity references for related aggregates |
| Event used as command | Event name is imperative; handler makes the original caller's decision | HIGH | Use a command for the request; reserve events for completed facts |
| No events for cross-aggregate workflow | Aggregates are loaded and modified in one transaction to maintain consistency | MEDIUM | Evaluate whether eventual consistency with domain events is more appropriate for the workflow |

### Repositories

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Generic CRUD repository | Repository interface exposes `save`, `delete`, `findAll` with no domain intent | MEDIUM | Add intention-revealing query methods; hide generic operations behind domain-specific names |
| Repository returns persistence type | Repository method returns a JPA entity or projection instead of a domain object | HIGH | Return domain types; convert at the adapter boundary using an assembler |
| Query model forced through aggregate repository | Read-heavy or reporting queries go through the same repository used for aggregate persistence | MEDIUM | Introduce a separate query-side repository or read model |
| Repository interface in infrastructure | Domain or application defines a port but the interface lives in infrastructure | MEDIUM | Move the interface to domain or application; infrastructure provides the implementation |

### Error Handling

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Generic RuntimeException everywhere | Domain invariant violations throw `RuntimeException` or `IllegalStateException` | HIGH | Introduce domain-specific exception types or result types that name the failure |
| Infrastructure exception leaks to domain | Domain code catches or throws persistence or transport exceptions | CRITICAL | Catch infrastructure exceptions at the boundary; translate to domain or application failure types |
| Silent failure | Catch block is empty or only logs; business operation silently does not happen | CRITICAL | Propagate the failure; map to an appropriate error type; never swallow exceptions that affect business state |
| Error type mismatch at layer boundary | Application service returns a domain exception type to the interface layer | MEDIUM | Map domain and application failures to API-appropriate response types at the interface layer |

### Naming And Language

| Smell | Signs | Severity | Fix |
|-------|-------|----------|-----|
| Technical names in domain | Domain classes named `*Manager`, `*Handler`, `*Processor`, `*Util` | MEDIUM | Rename to reflect domain language; use terms from the ubiquitous language |
| Generic method names | Methods named `process`, `handle`, `execute`, `update` with no domain intent | MEDIUM | Rename to intention-revealing names: `placeOrder`, `capturePayment`, `reserveInventory` |
| Inconsistent language across contexts | Same concept has different names in different contexts with no explicit translation | MEDIUM | Document the translation in the context map; ensure each context uses its own language consistently |

## Reverse-Engineering Guidance

When reviewing code without design documentation, reconstruct the domain model before judging it:

1. **Find the nouns.** Class names and field names reveal the implicit ubiquitous language. List them.
2. **Find the verbs.** Public method names on services and controllers reveal the implicit commands and use cases.
3. **Trace the writes.** Follow every path that modifies state. Determine which object guards the invariant and whether it actually does.
4. **Map the dependencies.** Draw the actual import graph between packages. Compare it to the intended layer direction.
5. **Identify the seams.** Find where integration happens between what appear to be different domains. Determine whether the seam is explicit or accidental.

After reconstruction, compare the implicit model to the DDD ideal. Gaps are findings.

## Review Output Template

Structure the review report as follows:

```
## DDD Code Review: [Scope]

### Structure Summary
- Brief description of what was reviewed (packages, modules, key classes)
- Dependency direction assessment (correct or violated)

### Findings

#### [CRITICAL] Title
- Location: package.Class:lineNumber
- Problem: what is wrong
- Evidence: specific code pattern or import
- Fix: concrete remediation step

#### [HIGH] Title
...

#### [MEDIUM] Title
...

#### [LOW] Title
...

### Overall Assessment
- One paragraph summarizing the most important structural issues
- Prioritized list of what to fix first

### Positive Observations
- Patterns that are done well and worth preserving
```

Do not list every minor issue at the top. Lead with the findings that have the highest consequence.

## Integration With Other References

- Use [tactical-patterns.md](./tactical-patterns.md) to determine whether the correct building block was chosen for a given concept.
- Use [java-ddd-layout.md](./java-ddd-layout.md) to verify package and module structure.
- Use [ddd-checklist.md](./ddd-checklist.md) as a lighter-weight self-check after fixes are applied.
- Use [anti-corruption-layer.md](./anti-corruption-layer.md) when evaluating cross-context integration points.
- Use [error-handling.md](./error-handling.md) when evaluating exception and failure patterns.
- Use [testing-strategy.md](./testing-strategy.md) when evaluating whether tests align with DDD layer responsibilities.
