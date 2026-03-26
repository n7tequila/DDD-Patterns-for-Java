# Output Template

## Default Response Shape

For substantial design or coding tasks, prefer this order:

1. Assumptions
2. Bounded contexts
3. Aggregates and invariants
4. Module or package layout
5. Commands, queries, events, and contracts
6. Key classes or code
7. Consistency notes, ACL points, and extension points

## Why

This structure keeps the response implementation-ready and makes architectural tradeoffs explicit.

## Coding Tasks

When the user asks for code, compress sections 1-5 if needed and spend most of the response on compilable code plus short notes.

## Architecture Tasks

When the user asks for design, keep code snippets short and focus on structure, ownership, and dependency rules.
