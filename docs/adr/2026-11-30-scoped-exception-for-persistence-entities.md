# Scoped Exception for Framework-Mapped Persistence Entities

**Status:** Accepted

> Provenance: derived — the exception as `docs/architecture-principles.md` § Domain Core and `docs/system-design.md` § Package Structure state it.

## Context

The closed Domain Core properties require immutable domain objects, invariants enforced at construction, and no infrastructure concern on a domain type. This project's persisted types are framework-mapped entities, as the [persistence ADR](2026-07-31-relational-persistence-with-spring-data-jpa.md) records. The mapping lives on the type, the store assigns identity on insert, and rebuilding an instance needs a no-argument constructor and mutable fields. The persisted types cannot meet those three properties while the mapping stays on them.

The grant was recorded in the pipeline's handoff log, which git ignores. This record gives the decision a committed home.

## Options Considered

> Provenance: not recoverable.

## Decision

We grant a scoped exception (confirmed 2026-07-31). A type the persistence framework instantiates and populates directly is exempt from three closed properties: immutability, construction-time invariant enforcement, and freedom from the persistence mapping it carries.

The exception covers nothing else. Every other closed property binds those types. Every type the framework does not instantiate realizes the closed properties in full. The exception records where the codebase stands and does not endorse spreading the style.

## Consequences

- A reviewer applies the boundary in the architecture brief: a new mutable type the framework does not instantiate fails.
- An entity's invariants rest on bean validation and controller checks, not on its constructor.
- Tests build an entity through the framework's sequence, kept behind a named default.

## Implementation

**Requirements:** none directly — this decision is structural.

## References

- [architecture-principles.md § Scoped exception](../architecture-principles.md#scoped-exception-framework-mapped-persistence-entities) — the boundary a reviewer applies
- [testing-principles.md § One Construction API](../testing-principles.md#one-construction-api) — how tests construct an entity under the exception
- [system-design.md § Package Structure](../system-design.md#package-structure) — the standing against the architecture brief
