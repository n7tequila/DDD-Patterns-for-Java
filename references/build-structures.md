# Build Structures

## Goal

Use the build structure to reinforce bounded-context boundaries and dependency direction.

Prefer a multi-module layout for medium or large systems. For very small services, a single module is acceptable if package boundaries are still kept strict.

## Recommended Modules

A typical DDD build may use:

- `shared-kernel`
- one module per bounded context such as `order-context`, `inventory-context`, `payment-context`
- one runtime module such as `app` or `bootstrap`

Optional modules:

- `contracts` for published language schemas when truly shared and versioned
- `test-support` for fixtures and builders used across modules

Do not create modules just to mirror every layer mechanically. Create modules to reflect stable architectural boundaries.

## Maven Structure

Recommended root layout:

```text
pom.xml
shared-kernel/
  pom.xml
contracts/
  pom.xml
order-context/
  pom.xml
inventory-context/
  pom.xml
payment-context/
  pom.xml
app/
  pom.xml
```

Root `pom.xml` example shape:

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>commerce-platform</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>pom</packaging>

  <modules>
    <module>shared-kernel</module>
    <module>contracts</module>
    <module>order-context</module>
    <module>inventory-context</module>
    <module>payment-context</module>
    <module>app</module>
  </modules>
</project>
```

Typical dependencies:

- `order-context -> shared-kernel`
- `inventory-context -> shared-kernel`
- `payment-context -> shared-kernel`
- `contracts -> no business context modules`
- `app -> shared-kernel, order-context, inventory-context, payment-context`

Prefer keeping Spring Boot packaging only in `app` unless the user explicitly wants each bounded context to be independently deployable.

## Gradle Structure

Recommended root layout:

```text
settings.gradle.kts
build.gradle.kts
shared-kernel/
  build.gradle.kts
contracts/
  build.gradle.kts
order-context/
  build.gradle.kts
inventory-context/
  build.gradle.kts
payment-context/
  build.gradle.kts
app/
  build.gradle.kts
```

`settings.gradle.kts` example:

```kotlin
rootProject.name = "commerce-platform"

include(
    "shared-kernel",
    "contracts",
    "order-context",
    "inventory-context",
    "payment-context",
    "app"
)
```

Root `build.gradle.kts` usually centralizes plugin and version management. Keep dependency wiring explicit in each module.

Example dependency direction:

```kotlin
dependencies {
    implementation(project(":shared-kernel"))
}
```

For `app`:

```kotlin
dependencies {
    implementation(project(":shared-kernel"))
    implementation(project(":contracts"))
    implementation(project(":order-context"))
    implementation(project(":inventory-context"))
    implementation(project(":payment-context"))
}
```

## Module Responsibilities

### contracts

Use this module only for published language artifacts that must be shared across contexts or deployments, such as:

- integration event schemas
- public API contracts
- versioned message payloads

Do not place local domain entities, aggregates, or internal command objects here.

### shared-kernel

Contains only stable abstractions shared by multiple bounded contexts, such as:

- `Identifier`
- `DomainEvent`
- `AggregateRoot`
- `ValueObject`

Do not place business-specific aggregates, repositories, or Spring configuration here.

### Context Modules

Each bounded-context module may contain:

- `domain`
- `application`
- `infrastructure`
- `interfaces` when the context owns its own API surface

If the project keeps all HTTP entrypoints in one runtime module, interfaces may live in `app`. In that case, do not let the runtime module absorb business logic.

### App Or Bootstrap Module

Use this module for:

- Spring Boot main application
- runtime wiring
- configuration
- controller registration if APIs are centralized
- infrastructure assembly across modules

This module should compose contexts, not redefine them.

## Choosing Maven Versus Gradle

Default to Maven when:

- the team is Spring-heavy and prefers conventional enterprise builds
- simplicity and predictability matter more than build flexibility

Default to Gradle when:

- the team already uses Gradle
- richer build customization or convention plugins are desired

Do not redesign the build tool without a reason. Follow the existing repository if one already exists.

## Dependency Rules

Apply these rules regardless of build tool:

- context modules may depend on `shared-kernel`
- context modules may depend on `contracts` only for published language artifacts
- `app` may depend on all context modules
- contexts should not depend directly on each other's infrastructure
- if one context needs another context, prefer application contracts, events, or ACLs
- keep tests from introducing illegal production dependencies

## When Single Module Is Enough

A single module can still be acceptable when:

- the service is small
- there is only one clear bounded context
- the team is early in discovery

Even then, keep package boundaries explicit so the code can be split later without a rewrite.
