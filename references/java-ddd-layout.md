# Java DDD Layout

## Recommended Package Structure

Use a feature-oriented layout inside each bounded context.

```text
com.example.order
  domain
    model
      Order.java
      OrderLine.java
      OrderId.java
      Money.java
    event
      OrderPlacedEvent.java
    service
      PricingPolicyDomainService.java
    repository
      OrderRepository.java
  application
    assembler
      PlaceOrderCommandAssembler.java
    command
      PlaceOrderCommand.java
    query
      GetOrderQuery.java
    service
      PlaceOrderApplicationService.java
  infrastructure
    persistence
      assembler
        OrderPersistenceAssembler.java
      JpaOrderEntity.java
      SpringDataOrderJpaRepository.java
      JpaOrderRepository.java
    acl
      billing
        BillingAclClient.java
        BillingAclTranslator.java
    messaging
      OrderEventPublisher.java
  interfaces
    rest
      OrderController.java
    dto
      OrderRequest.java
      OrderResponse.java
    assembler
      OrderResponseAssembler.java
```

If the project has multiple bounded contexts, repeat this structure per context instead of creating one global `domain` package for everything.

When a bounded context integrates with a foreign model, add an `acl` package under `infrastructure` or `integration`. Keep translators, external clients, and foreign payload mapping there instead of spreading them across controllers or application services.

Place translated local snapshots or local read models in the consuming context's local model or view packages, not inside the ACL package itself. The ACL owns translation; the consuming context owns the translated type.

## Dependency Direction

Keep dependencies pointing inward toward domain intent:

- `interfaces -> application`
- `infrastructure -> application/domain`
- `application -> domain`
- `domain -> no framework-specific layer`

Avoid cyclic dependencies between bounded contexts. Use application APIs, events, or anti-corruption layers.

## Coding Conventions

Prefer these conventions:

- Aggregate root methods use business verbs: `place()`, `confirmPayment()`, `cancel()`
- Value objects validate themselves at construction time
- Repository ports express intent: `findById`, `nextIdentity`, `save`
- Application services are named by use case, not by generic entity CRUD
- DTOs stay outside the domain
- Assemblers stay near the boundary they translate for

## Spring And Persistence

If using Spring Data JPA:

- Keep Spring Data interfaces in infrastructure
- Implement domain repository ports with adapters
- Translate between persistence entities and domain objects in infrastructure
- Keep lazy-loading and ORM concerns out of business logic

If the team prefers direct JPA annotations in domain entities, allow it only when:

- The codebase already follows that style
- The user values lower mapping overhead over strict isolation

Even then, do not move application orchestration or controller concerns into the domain model.

## ACL Placement

Use an Anti-Corruption Layer when:

- A legacy system has incompatible terminology or data shape
- Another bounded context exposes concepts that do not match local language
- Third-party APIs force technical statuses or payload structures that should not enter the domain

Recommended responsibilities:

- External client calls
- Foreign request and response DTOs
- Translation into local commands, value objects, and integration events
- Isolation of retries, remote error mapping, and protocol details

Do not place aggregate rules in the ACL. The ACL protects the domain boundary; it does not replace the domain model.

## Assembler Placement

Use assemblers to keep conversion logic out of controllers, application services, and adapters when the mapping is non-trivial or repeated.

Recommended placement:

- `interfaces/.../assembler`: request DTO to command, domain/read model to response DTO
- `application/assembler`: command normalization or conversion between use-case input types
- `infrastructure/persistence/assembler`: ORM entity to domain and domain to ORM entity
- `infrastructure/acl/...`: foreign payload to local snapshot, command, or value object

Do not centralize all conversions into one global `assembler` package for the whole system. Prefer boundary-local assemblers so ownership and dependencies remain clear.

## Query Side

When the use case is read-heavy, add dedicated query-side types instead of forcing everything through aggregate repositories.

Common locations:

- `application/query`
- `application/view`
- `interfaces/dto`
- `infrastructure/projection`

Use projections, read repositories, or optimized SQL for dashboards, reports, and search. Keep aggregate repositories focused on write consistency.

## Module Layout

For medium or large systems, prefer:

- `shared-kernel`
- one module per bounded context such as `order-context`, `inventory-context`, `payment-context`
- one runtime assembly module such as `app` or `bootstrap`

Keep dependencies one-way:

- context modules may depend on `shared-kernel`
- `app` or `bootstrap` may depend on context modules
- context modules should not depend on each other's infrastructure packages
- cross-context interaction should happen through application APIs, events, or ACLs

## Response Template For Coding Tasks

When producing code, prefer this order:

1. State assumptions in 2-5 lines
2. Show package structure
3. Implement domain model
4. Implement application service
5. Implement repository port and adapter sketch
6. Implement interface layer if requested
7. End with short notes on invariants and extension points
