# Error Handling

## Purpose

Separate failure types by layer so business errors, integration failures, and transport responses do not collapse into generic exceptions.

## Failure Categories

- Domain failures: invariant violations and invalid state transitions
- Application failures: use-case level policy or orchestration failures
- Integration failures: remote system, messaging, or infrastructure failures
- Interface failures: API or transport mapping concerns

## Rules

- Do not expose raw infrastructure exceptions directly to the domain
- Map integration failures at the boundary
- Map internal failures to stable API responses at the interface layer
- Avoid generic `RuntimeException` as the default language of failure

## Placement

Possible locations:

- `domain.exception`
- `application.exception`
- `infrastructure.exception`
- `interfaces.error`
