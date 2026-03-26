# Testing Strategy

## Purpose

Test each layer according to its responsibility.

## Domain Tests

- Focus on invariants, state transitions, and domain events
- Keep them fast and isolated from infrastructure

## Application Tests

- Verify use-case orchestration
- Check transaction boundaries, policy decisions, and integration coordination

## Repository And Persistence Tests

- Verify mapping between persistence and domain
- Use realistic database behavior where needed

## ACL And Assembler Tests

- Verify foreign-to-local translation
- Verify DTO, command, response, and persistence mapping
- Keep tests narrow and deterministic

## Query Side Tests

- Verify projections, filtering, sorting, and result shape
- Prefer focused tests over full-stack coverage for every query

## Interface Tests

- Verify request validation and error mapping
- Do not duplicate deep domain behavior tests here
