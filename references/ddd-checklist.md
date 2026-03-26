# Java DDD Checklist

## Strategic Design

### Bounded Contexts

- [ ] Domain boundaries are identified and documented
- [ ] Context map shows relationships such as ACL, Conformist, Published Language, or Shared Kernel
- [ ] Each bounded context has clear ownership
- [ ] Ubiquitous language is defined per bounded context
- [ ] Integration style is explicit: synchronous API, asynchronous event, batch, or anti-corruption layer

### Published Language And Contracts

- [ ] Shared contracts are explicit and versioned when required
- [ ] Published schemas are separated from local domain entities and aggregates
- [ ] Cross-context DTOs or event payloads are not mistaken for internal domain models

### Anti-Corruption Layer

- [ ] An ACL is introduced when upstream language would otherwise pollute the local model
- [ ] ACL responsibilities are explicit: client, translator, foreign DTOs, error mapping
- [ ] Translation happens at the boundary rather than inside aggregates or controllers
- [ ] Foreign enums, statuses, and payload objects do not leak into the local domain
- [ ] The ACL protects the local ubiquitous language instead of becoming a second business layer
- [ ] Context-specific snapshots or local value objects are used when upstream data is needed locally without importing the upstream aggregate model

### Ubiquitous Language

- [ ] Code uses domain terminology instead of technical jargon
- [ ] Core domain terms are documented in a glossary or architecture note
- [ ] Terms are context-specific rather than treated as globally universal
- [ ] Class, method, package, and event names reflect the agreed language

## Tactical Design

### Entities

- [ ] Each entity has stable identity
- [ ] Equality and identity rules are explicit
- [ ] Business behavior lives on the entity or aggregate, not only in services
- [ ] State changes happen through intention-revealing methods, not unrestricted setters
- [ ] Significant business changes can emit domain events when useful

### Value Objects

- [ ] Value objects are immutable
- [ ] Equality is based on attributes
- [ ] Validation happens at construction time
- [ ] No identity field exists
- [ ] Operations return new instances instead of mutating existing state

### Aggregates

- [ ] Aggregate root is clearly identified
- [ ] All external write access goes through the aggregate root
- [ ] Invariants are enforced inside the aggregate boundary
- [ ] References to other aggregates are by identity
- [ ] Aggregate size matches consistency needs and is not inflated by read convenience

### Repositories

- [ ] Repository interface is defined as a domain or application boundary
- [ ] Repository implementation lives in infrastructure
- [ ] Repository returns domain objects, not ORM entities
- [ ] Query methods reflect domain intent instead of generic table access
- [ ] Transaction boundaries are handled in the application layer

### Domain Events

- [ ] Events represent meaningful business facts
- [ ] Event names use past tense
- [ ] Event payloads avoid leaking full aggregate graphs
- [ ] Event publication responsibility is explicit
- [ ] Domain events are not used as a substitute for every CRUD update

### Domain Services

- [ ] Domain service is used only when behavior does not fit an entity or value object
- [ ] Service logic is domain-specific, not orchestration-heavy infrastructure code
- [ ] Service is stateless or effectively stateless
- [ ] Name reflects domain meaning rather than technical mechanics

## Layered Architecture

### Domain Layer

- [ ] No dependency on Spring, web, persistence, or messaging frameworks
- [ ] Contains entities, value objects, domain events, domain services, and repository ports when appropriate
- [ ] Domain rules can be tested without infrastructure

### Application Layer

- [ ] Use cases or application services coordinate workflows
- [ ] Transaction boundaries are declared here
- [ ] Authorization, orchestration, and integration coordination live here
- [ ] DTO or command mapping does not leak into the domain
- [ ] Repeated or non-trivial type conversion is extracted into boundary-local assemblers
- [ ] Cross-aggregate or cross-context workflows use events, process managers, or sagas where appropriate

### Infrastructure Layer

- [ ] Repository adapters, ORM mappings, external clients, and messaging publishers live here
- [ ] Infrastructure adapts to domain ports rather than redefining domain behavior
- [ ] Persistence concerns do not leak into core business logic
- [ ] ACL code is isolated from core domain logic and grouped under integration or infrastructure
- [ ] Persistence mapping is isolated in dedicated assemblers or translators when needed

### Interface Layer

- [ ] Controllers or handlers accept requests and delegate to application services
- [ ] Input validation happens at the boundary
- [ ] Response shaping stays outside the domain
- [ ] Controllers do not contain business rules
- [ ] Request and response conversion is moved into boundary-local assemblers when mapping becomes non-trivial

### Query Side

- [ ] Query models are separated from write-side aggregates when read use cases differ significantly
- [ ] Dashboards, reports, and search endpoints are not forced through aggregate repositories
- [ ] Read-side models are optimized for retrieval rather than write invariants

## Java And Spring Specifics

- [ ] Package or module dependencies point inward toward the domain
- [ ] `record` is used for simple immutable value objects where appropriate
- [ ] JPA entities are kept in infrastructure unless the existing codebase intentionally couples domain and ORM
- [ ] Spring stereotypes such as `@RestController`, `@Service`, and `@Repository` do not define the domain model
- [ ] Lazy loading, transaction semantics, and mapping concerns do not drive aggregate design
- [ ] Assemblers remain pure conversion components without business branching or transaction logic

## Testing

- [ ] Domain logic has focused unit tests
- [ ] Application services have workflow or integration tests
- [ ] Repository adapters are tested against realistic persistence behavior
- [ ] Domain events and invariants are verified in tests
- [ ] ACL translators and assemblers have focused mapping tests
- [ ] Query-side projections or read repositories have tests for result shape and filtering

## Error Handling

- [ ] Domain invariant failures are distinct from integration or transport failures
- [ ] Application layer maps failures into use-case level outcomes
- [ ] Integration failures are isolated from domain exceptions
- [ ] Interface layer maps internal failures to stable API responses

## Anti-Patterns Avoided

- [ ] No anemic domain model
- [ ] No business logic in controllers, mappers, or repository adapters
- [ ] No direct repository access from controllers for write flows
- [ ] No circular dependency between bounded contexts
- [ ] No aggregate boundaries designed purely around database tables
- [ ] No framework annotations or persistence shortcuts that obscure domain intent without clear reason
